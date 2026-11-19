# Spielnummer, Speichern und Fortsetzen

Stand: **19. November 2026** · pilot.16 wurde in beiden Räumen aktiviert. Nummernvergabe, Speicherung und Wiederaufnahme wurden in einer echten BBB-Konferenz geprüft; im zweiten Raum wurde die geladene Version bestätigt. **pilot.17 ist in beiden Räumen aktiviert; Zentrierung, Klappanzeige und Nummerneingabe wurden in einer frischen BBB-Konferenz geprüft.** Umsetzung von [Issue #20](https://github.com/AlexDorsten/osh-planspiel-docs/issues/20).

## Bedienung ab pilot.16

Beim Start erhält jede Partie automatisch eine eindeutige sechsstellige Zahl zwischen **100000 und 999999**. Die Nummer steht für alle sichtbar über dem Spielfeld, lässt sich kopieren und erscheint auch im Export. Speichern, Neuladen und Fortsetzen ändern sie nicht.

Die verbundene Spielleitung speichert bestätigte BBB-Aktionen automatisch auf dem Server. Die Anzeige unterscheidet ausstehende BBB-Bestätigung, laufende Speicherung, bestätigten Stand und Fehler. **Vor dem Verlassen auf „Auf dem Server gespeichert“ achten und die Nummer notieren.** Ein zusätzlich exportierter Spielstand dient als Kopie. Noch nicht bestätigte Fazitentwürfe sind nicht enthalten. Fehlt eine verbundene Spielleitung, zeigt die App die ausstehende Speicherung an.

Zum Fortsetzen in einer späteren Konferenz:

1. Im **selben Konferenzraum** mit BBB-Präsentationsrecht die App öffnen.
2. **Vor dem Spielstart**, oberhalb von „Euer Planspiel vorbereiten“, **Spiel fortsetzen oder Datei importieren** aufklappen, Nummer eingeben und **Spielstand laden** wählen. Ab pilot.17 kennzeichnen „Öffnen“ und ein Pfeil den Schalter.
3. Idee, Phase und Zeitpunkt der Speicherung prüfen.
4. Die gespeicherten Spielplätze den aktuell Anwesenden zuordnen. Eine Person kann nur einen Platz belegen; mindestens eine muss zugeordnet sein. Eindeutige Namensübereinstimmungen sind Vorschläge und werden vor dem Fortsetzen bestätigt.
5. **Zuordnung bestätigen und fortsetzen** wählen. Nicht zugeordnete Plätze pausieren; sie können später unter „Mitspielende“ wieder besetzt werden.

Die Eingabe ist nur für die Spielleitung mit Präsentationsrecht sichtbar und nur solange in dieser Konferenz noch keine Partie läuft. Für eine andere Partie eine neue Konferenz im selben Raum beginnen; bloßes Neuladen beendet eine laufende Partie nicht.

Namen, Teams, Fortschritt, Kartenreihenfolge, offene Frage, Würfelwert, Teamrotation und gespeicherte Fazits bleiben erhalten. Während eines laufenden Phasenfazits warten wieder aktivierte Figuren am Phasenende, entsprechend den bestehenden Rückkehrregeln. Eine unbekannte Nummer verändert die laufende Vorbereitung nicht. Hat sich der vorgemerkte Stand inzwischen geändert, muss er erneut geladen werden.

Eine Partie wird nur in einer Konferenz fortgeführt. Nach der Wiederaufnahme weist der Server Schreibversuche der älteren Konferenz zurück. Deren Oberfläche sperrt Spielaktionen spätestens nach der nächsten erfolgreichen Statusabfrage. Ein Export bleibt möglich. Die Nummer ist eine Kennung und ersetzt weder BBB-Anmeldung noch Präsentationsrecht.

## Import und Export

- Neue JSON-Exporte verwenden **Format 4** einschließlich Spielnummer.
- Importe akzeptieren **Format 3 und 4** und prüfen den vollständigen Zustand, einschließlich Figuren, Phase, Teamaufteilung und vollständigem, duplikatfreiem Kartenbestand. Ältere Format-3-Dateien ohne Pausenliste werden als vollständig aktive Besetzung gelesen.
- Ein Import erstellt bewusst eine **Kopie mit neuer Nummer**. Das gespeicherte Original bleibt erhalten. Für dessen Fortsetzung die Nummer verwenden.
- Dateien dürfen höchstens **512 KiB** groß sein. Während eine Aktion noch auf BBB-Bestätigung wartet, sind Exporte kurz gesperrt, damit nicht versehentlich der vorherige Stand gesichert wird.
- Partien aus älteren Versionen erhalten rückwirkend keine Nummer. Ihr gültiger Export kann als neue Kopie importiert werden.

## Speicherung und Synchronisierung

Der bestehende Python-Dienst wird um eine SQLite-Datei `games.sqlite3` neben seiner Ideen-JSON-Datei erweitert. Die Ideen bleiben unverändert. Es werden keine zusätzlichen Python-Pakete oder Rechner benötigt. Jede Anfrage prüft die aktuelle BBB-Anmeldung und die serverseitige Raumzuordnung. Nur die aktuelle Präsentatorrolle darf anlegen, speichern, Vorschauen laden oder fortsetzen. Konferenzmitglieder dürfen den zu ihrer Konferenz gehörenden Startstand und Speicherstatus lesen.

Eine Transaktion vergibt die Nummer, bindet die Partie an die interne Konferenzkennung und legt einen unveränderlichen Startstand an. Kollisionen werden geprüft; eine eindeutige Datenbankschlüsselbedingung und serialisierte Transaktionen sichern auch gleichzeitige Starts ab. Nummern werden nicht automatisch wiederverwendet. Eine wiederholte Startanfrage derselben Konferenz liefert denselben Startstand, etwa nach einer verlorenen HTTP-Antwort.

Ereignisprotokoll **5** transportiert im BBB-Kanal nur die Referenz auf diesen Startstand, Nummer und Fortsetzungsgeneration. Jeder Client lädt den unveränderlichen Stand über den authentifizierten Dienst und spielt danach bestätigte BBB-Ereignisse ab. Ein später beitretender Client sieht damit dieselbe Partie; große Fazite müssen nicht in einem einzigen BBB-Ereignis transportiert werden. Historien mit Protokoll 2/3/4 bleiben lesbar.

Die Spielleitung speichert bestätigte Revisionen mit höchstens einer laufenden Anfrage; neuere Aktionen werden anschließend nachgezogen. Fehler werden nach fünf Sekunden oder auf ausdrückliche Wiederholung erneut geprüft. Statusabfragen erfolgen ebenfalls alle fünf Sekunden. Eine höhere Fortsetzungsgeneration sperrt Schreibversuche aus älteren Konferenzen dauerhaft. Eine optimistische Versionsprüfung verhindert, dass ein inzwischen geänderter Vorschauzustand übernommen wird. Niedrigere Revisionen oder abweichende Zustände derselben Revision werden zurückgewiesen. SQLite-Transaktionen mit vollständiger Synchronisierung sichern bestätigte Stände auch über einen Dienstneustart hinweg.

Pro Konferenz gibt es weiterhin eine Partie. Eine andere Partie wird in einer neuen Konferenz geöffnet. Die Wiederaufnahme per Nummer ist zunächst **auf denselben Raum** beschränkt; ein kontrollierter raumübergreifender Zugriff ist nicht implementiert. Der gesamte Spielstand gehört in die reguläre Datensicherung des Servers. SQLite muss konsistent gesichert werden, beispielsweise über die SQLite-Backup-Funktion oder bei gestopptem Dienst.

## Prüfungen

- Typprüfung und **66 TypeScript-Tests** bestanden: Wiederaufnahme und Ereignisreihenfolge, vollständige sechsphasige Partien, Kartenintegrität, alte und neue Exportformate, Teilnehmerzuordnung, offene Besprechung, vollständige Pause, Fazitphase und serialisierte Speicherung mit Fehlerwiederholung.
- **39 Python-Tests** bestanden: Ideenrechte und Raumtrennung, parallele Nummernvergabe mit absichtlich erzwungenen Zufallskollisionen, Neustartfestigkeit, idempotente Wiederholung, konkurrierende Wiederaufnahme, unveränderliche Startstände, Schutz vor alten Revisionen/Konferenzen, große Unicode-Spielstände, HTTP-Rechte sowie Installations- und Rückwegprüfungen.
- **Sechs Ruby-Tests mit 26 Assertions** für die Raumaktualisierung bestanden.
- Im Browserprüfstand: Startnummer und Speicherung; später hinzukommender Teilnehmer; offene Frage im Teamspiel; Fortsetzen in einer zweiten Konferenz mit neuen BBB-Kennungen; Pausierung nicht zugeordneter Plätze; gleiche Nummer und exakt gleicher Fortschritt, Würfelwert, Kartenreihenfolge und offene Karte; Sperrung der alten Konferenz; Neuladen; unbekannte Nummer ohne Spielstart; Importformate 3/4 mit neuer Nummer; Darstellung und Zuordnung bei 390 Pixeln.
- Build, Paketinhalt und fünf Paketprüfsummen geprüft. [Quellen und Prüfsummen](quellstand-und-pruefungen.md).

Der Browserprüfstand verwendet den echten Speicherdienst mit simulierter BBB-Authentifizierung und simuliertem SDK-Transport. Die anschließende native Prüfung ist unten gesondert dokumentiert.

## Aktivierung und Rückweg

Das am 19. November aktivierte pilot.16-Paket aktualisiert den Dienst von pilot.15 auf pilot.16 und anschließend beide Raumverweise. Die vorhandene Konfiguration, Ideen und Spielstände werden nicht überschrieben. Das Nginx-Limit für diese Route steigt von 20 auf 512 KiB, damit vollständige Spielstände mit sechs Fazits passen; Ideenoperationen behalten im Dienst ihre bisherige Grenze. Nginx wird vor dem Neuladen geprüft. Nur der Speicherdienst wird neu gestartet; Nginx wird neu geladen. Laufende BBB-Konferenzen werden nicht beendet und laden das neue Plugin erst beim nächsten Konferenzbeginn.

Der Dienstupdater prüft den bekannten Vorgänger und stellt bei Fehlern Unit und Proxy samt vorherigem Dienst wieder her. Der Rückweg des pilot.16-Pakets setzt die Raumverweise und den Dienst auf pilot.15 zurück. Die neue SQLite-Datei bleibt erhalten; pilot.15 kann sie nicht nutzen. Vor einer Rücknahme aktive pilot.16-Partien exportieren und ausstehende Speicherbestätigungen abwarten. Ein kompletter Server- oder Datenbankverlust erfordert eine Datensicherung; die Nummer allein ersetzt sie nicht.

## Native BBB-Prüfung am 19. November 2026

Beide Raumverweise, der aktive Speicherdienst und alle zwölf über HTTPS ausgelieferten Dateien wurden geprüft. Der Dienst meldet `six-digit-number-v1`; beim pilot.16-Update wurde nur dieser Dienst neu gestartet und Nginx neu geladen. Die vorhandenen Ideen wurden vom Updater nicht verändert.

In Beispielraum A wurde eine klar gekennzeichnete Testpartie gestartet und ihre sechsstellige Nummer samt Speicherbestätigung geprüft. Ein später beigetretener Client ohne Präsentationsrecht erhielt exakt denselben Spielstand und keine fremden Zugknöpfe. Nach regulärem Austritt aller Testclients und automatischem Ende der leeren Konferenz wurde dieselbe Partie in einer neuen Konferenz per Nummer geladen, vor einem neuen Spielstart.

Der gespeicherte Platz wurde einer neuen BBB-Kennung zugeordnet. Die Spielnummer blieb gleich, die Fortsetzungsgeneration stieg von 1 auf 2. Exportvergleiche bestätigen identische Phase, Figuren, Zug, Würfelwert, offenes Gespräch, offene Karte, Kartenreihenfolge, abgelegte Karten, Fazits sowie Idee und Teamaufteilung. Der eigene Zug war anschließend bedienbar und die Speicherung bestätigt.

In Beispielraum B war eine andere Person anwesend. Dort wurde ausschließlich das Laden von pilot.16 bestätigt. Alle eigenen Testclients sind regulär ausgetreten; keine Konferenz wurde für andere beendet. Die klar gekennzeichnete Testpartie bleibt gespeichert, Ideenvorlagen wurden nicht bearbeitet.

Die spätere [Abschlussprüfung mit pilot.17](osh-planspiel-abnahme-2026-11-19.md) bestätigt die vollständige Wiederaufnahme im zweiten Raum, kontrollierten Präsentatorwechsel, Dateiimport 3/4 und Wiederholung einer unterbrochenen Speicheranfrage. Ein echter Dienstausfall oder Serverneustart sowie konkurrierende Fortsetzung bleiben nativ ungeprüft; lokale Prozess- und Konkurrenztests decken die Speicherlogik ab. Eine allgemeine Abnahme von Audio, Video oder Aufzeichnung ist damit nicht verbunden.

## Oberflächenkorrektur pilot.17

Die Fortsetzungsleiste stand links, obwohl die Vorbereitungskarte zentriert war. Ursache war eine allgemeinere `details`-Regel mit seitlichem Abstand null, die den automatischen Außenabstand überlagerte. Beide Karten erhalten jetzt dieselbe spezifische Breiten- und Zentrierungsregel. Der von der BBB-Umgebung ausgeblendete Standardmarker wird durch einen eigenen sichtbaren Pfeil und „Öffnen“ beziehungsweise „Schließen“ ergänzt. Die ganze Überschrift bleibt klickbar; native Tastaturbedienung und ein sichtbarer Fokus bleiben erhalten.

Lokal geprüft: drei Farbschemata bei 390, 800 und 1600 Pixeln, auch mit ausgeblendeten Browsermarkern. In allen neun Fällen stimmen linke Kante und Breite beider Karten überein; kein horizontaler Überlauf, Pfeil sichtbar, Öffnen mit Enter und Schließen mit Leertaste erfolgreich. Typprüfung, 66 TypeScript-, 40 Python- und sechs Ruby-Tests (26 Assertions), Build und Paketprüfsummen bestanden. Der HTTP-Grenzwerttest sendet die zu große Längenangabe ohne unnötigen Request-Body, damit die frühe Ablehnung nicht sporadisch einen Broken-Pipe-Fehler im Testclient auslöst.

pilot.17 wurde für beide Räume aktiviert. Alle zwölf HTTPS-Dateien stimmen mit dem Paket überein. In einer frischen Konferenz von Beispielraum A sind Zentrierung, Pfeil, „Öffnen/Schließen“, Klick und Tastaturbedienung nativ bestätigt; eine vorhandene Testpartie ließ sich vor Spielbeginn als Vorschau laden. Dabei wurde keine Partie gestartet oder übernommen. Der Dienst behielt seinen bisherigen Prozess und Startzeitpunkt. Der Updater verlangt den unveränderten pilot.16-Speicherdienst und ändert nur die statischen Plugin-Dateien sowie beide Raumverweise. Kein Dienstneustart und kein Nginx-Neuladen. Auch der Rückweg zu pilot.16 lässt Speicherdienst, Ideen und Spielstände bestehen. Die bereits veröffentlichten pilot.16-Dateien bleiben bytegleich.

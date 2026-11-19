# Spielnummer, Speichern und Fortsetzen

Stand: **19. November 2026** · Umsetzung von [Issue #20](https://github.com/AlexDorsten/osh-planspiel-docs/issues/20) in **0.1.0-pilot.16**. Lokal implementiert, automatisiert und im Browserprüfstand geprüft. **Noch nicht auf dem BBB-Server aktiviert oder nativ abgenommen.** Dort bleibt pilot.15 aktiv.

## Bedienung ab pilot.16

Beim Start erhält jede Partie automatisch eine eindeutige sechsstellige Zahl zwischen **100000 und 999999**. Die Nummer steht für alle sichtbar über dem Spielfeld, lässt sich kopieren und erscheint auch im Export. Speichern, Neuladen und Fortsetzen ändern sie nicht.

Die verbundene Spielleitung speichert bestätigte BBB-Aktionen automatisch auf dem Server. Die Anzeige unterscheidet ausstehende BBB-Bestätigung, laufende Speicherung, bestätigten Stand und Fehler. **Vor dem Verlassen auf „Auf dem Server gespeichert“ achten und die Nummer notieren.** Ein zusätzlich exportierter Spielstand dient als Kopie. Noch nicht bestätigte Fazitentwürfe sind nicht enthalten. Fehlt eine verbundene Spielleitung, zeigt die App die ausstehende Speicherung an.

Zum Fortsetzen in einer späteren Konferenz:

1. Im **selben Konferenzraum** mit BBB-Präsentationsrecht die App öffnen.
2. **Spiel fortsetzen oder Datei importieren** aufklappen, Nummer eingeben und **Spielstand laden** wählen.
3. Idee, Phase und Zeitpunkt der Speicherung prüfen.
4. Die gespeicherten Spielplätze den aktuell Anwesenden zuordnen. Eine Person kann nur einen Platz belegen; mindestens eine muss zugeordnet sein. Eindeutige Namensübereinstimmungen sind Vorschläge und werden vor dem Fortsetzen bestätigt.
5. **Zuordnung bestätigen und fortsetzen** wählen. Nicht zugeordnete Plätze pausieren; sie können später unter „Mitspielende“ wieder besetzt werden.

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

Der Browserprüfstand verwendet den echten Speicherdienst mit simulierter BBB-Authentifizierung und simuliertem SDK-Transport. Eine native Prüfung in beiden echten Räumen folgt erst nach gesonderter Aktivierung. Insbesondere Konferenzneubeginn, Rollenwechsel, Dienstunterbrechung und das Zusammenspiel mit BBB-Medienfunktionen sind für pilot.16 noch nativ offen.

## Aktivierung und Rückweg

Das vorbereitete Paket aktualisiert den Dienst von pilot.15 auf pilot.16 und anschließend beide Raumverweise. Die vorhandene Konfiguration, Ideen und Spielstände werden nicht überschrieben. Das Nginx-Limit für diese Route steigt von 20 auf 512 KiB, damit vollständige Spielstände mit sechs Fazits passen; Ideenoperationen behalten im Dienst ihre bisherige Grenze. Nginx wird vor dem Neuladen geprüft. Nur der Speicherdienst wird neu gestartet; Nginx wird neu geladen. Laufende BBB-Konferenzen werden nicht beendet und laden das neue Plugin erst beim nächsten Konferenzbeginn.

Der Dienstupdater prüft den bekannten Vorgänger und stellt bei Fehlern Unit und Proxy samt vorherigem Dienst wieder her. Der reguläre Rückweg setzt die Raumverweise und den Dienst auf pilot.15 zurück. Die neue SQLite-Datei bleibt erhalten; pilot.15 kann sie nicht nutzen. Vor einer Rücknahme aktive pilot.16-Partien exportieren und ausstehende Speicherbestätigungen abwarten. Ein kompletter Server- oder Datenbankverlust erfordert eine Datensicherung; die Nummer allein ersetzt sie nicht.

# Aktueller Stand und Abnahme

**13. Dezember 2026 · 0.1.0-pilot.20.** SDK **1.0.0-beta.3**, Ereignisprotokoll **5** (Historien 2/3/4 lesbar), Export **4**, Import **3/4**. Die [Releaseprüfung](osh-planspiel-pilot20.md) umfasst den Build und einen Browserprüfstand mit simulierten BBB-Ereignissen. Die nachfolgenden nativen Tests beziehen sich jeweils auf die angegebene Version.

## Implementiert

- pilot.20 ergänzt den Startbereich vor dem Ring, sichtbare Perspektiven belegter Felder, eine schaltbare Legende und das OSH-Zahnrad. Alle sechs persönlichen Pläne besitzen einen Phasenzoom. [Mobile Bedienung](osh-planspiel-bedienungsanleitung-online.md#auf-dem-smartphone-spielen).
- Seit pilot.16 aktiviert: sechsstellige Spielnummer, dauerhafter Spielspeicher, Fortsetzen im selben Raum mit neuer Teilnehmerzuordnung, Import 3/4 als neue Kopie. [Details und Grenzen](osh-planspiel-spielnummer-2026-11-19.md).

- Alternative Original-/Individualauswahl; sechs Sets: zwei unveränderte mit je 47 und vier neue mit je 87 phasenbezogenen Fragen, gemeinsamer Set-Kennung und Wiederherstellung beim späteren Beitritt.

- Ideenverwaltung mit Titel, Beschreibung, Auswahl und drei Aktionsbuttons; raumweise gegliederte, dauerhafte JSON-Datei auf demselben BBB-Server. Ab pilot.15 können alle aktuell angemeldeten Konferenzmitglieder vor dem Start gespeicherte Titel und Beschreibungen lesen und unabhängig auswählen. Der Server prüft die Raumzugehörigkeit für jeden Zugriff und zusätzlich das Präsentatorrecht für Speichern und Löschen.
- TypeScript-/React-Plugin im BBB-Hauptbereich mit sechs persönlichen Ansichten: drei in 2D (1–3) und drei vollständige Bitmap-Spielpläne (7–9) mit fester Perspektive.
- Lokale Auswahl je BBB-Kennung, Hütchen ausschließlich in 3D, runde Figuren weiterhin in 2D. 48 Felder ohne Feldnummern in allen 3D-Ansichten; Bitmap-Figuren folgen den gemessenen Markermittelpunkten. Schwebende Seitenleiste in allen 3D-Ansichten.
- Überarbeitete Tischszenen ausschließlich in den bestehenden Ansichten 7–9: passende Bitmap-Oberflächen, Papierkarte, bestätigter Würfelwert und reale Kartenanzahl. Glatte Körperkonturen und räumlicher Würfel mit Augen auf allen sichtbaren Flächen; Ansichten 4–6 entfernt, gespeicherte Auswahl wird migriert. Ansichten 1–3 bleiben erhalten.
- Synchronisierung über zwei native BBB-Datenkanäle; kein zusätzlicher Spielserver.
- 1–6 Personen; eigene Figuren oder Teams ab vier Personen: 2+2, 2+3, 2+2+2 oder 3+3.
- Vorauswahl aktueller Konferenzteilnehmer sowie Leitungsverwaltung der Besetzung im laufenden Spiel: Pausieren, Wiederaufnahme und neue Spielplätze bis zur Grenze von sechs einschließlich pausierter Plätze.
- Eigene Zugbedienung durch die aktive Person; Teammitglieder wechseln sich ab.
- Spielleitung mit BBB-Präsentationsrecht für Vorbereitung, Fazits und Phasenwechsel. Kein automatischer Präsentatorwechsel.
- Sechs gleich große Sektoren mit acht Feldern; dritte Phase „Verteilung“, getrennte Frage-/Weißfelder in allen Bitmap-Ansichten. Halt auf Feld 8, gemeinsames gespeichertes Fazit vor dem Phasenwechsel.
- Markdown-Fazitexport und JSON-Spielstandexport.
- Wiederaufnahme mit gleicher oder neuer BBB-ID, Teamübernahme offener Züge, ausdrücklicher Abschluss pausierter Besprechungen und wiederaufnehmbarer Zustand bei vollständiger Pause.
- Begrenzter Mischwert zur Vermeidung des beobachteten BBB-Startfehlers.

## Geprüft

| Ebene | Nachweis |
| --- | --- |
| pilot.20, Browserprüfstand | 6 Ansichten auf großer und kleiner Fläche, Phasenzoom, Legende, Lesen, Querformat und Zugwechsel. 78 TypeScript-, 41 Python- und 6 Ruby-Tests bestanden. [Prüfprotokoll](osh-planspiel-pilot20.md). |
| Abschlussprüfung pilot.17, nativ | Zweiter Raum: Fortsetzen nach Konferenzende, zwei neue Kennungen, Leitungswechsel, vollständig abwesendes Team, Aufnahme im Fazit, Phasenwechsel und Speicherfehler mit Wiederholung. Importformate 3/4, Raumtrennung, Kopieren und 27 Zustandsprüfungen bestanden. [Nachweis und Grenzen](osh-planspiel-abnahme-2026-11-19.md). |
| Oberflächenkorrektur pilot.17, lokal | Zentrierung und sichtbare Klappanzeige in neun Browserfällen, Tastatur, Typprüfung, 66 TypeScript-, 40 Python- und sechs Ruby-Tests sowie Paket geprüft; anschließend für beide Räume aktiviert und in Beispielraum A nativ geprüft. |
| Spielnummer pilot.16, nativ | Beide Raumversionen und zwölf HTTPS-Dateien bestätigt; in Beispielraum A Nummer, Speicherung, späterer Client und exakte Wiederaufnahme nach Konferenzneubeginn geprüft. [Umfang und Grenzen](osh-planspiel-spielnummer-2026-11-19.md#native-bbb-prüfung-am-19-november-2026). |
| Spielnummer pilot.16, lokal | 66 TypeScript-, 39 Python- und sechs Ruby-Tests, Typprüfung, Build/Paket und Browserprüfung mit zwei Konferenzen, neuen Kennungen, Import und schmaler Ansicht bestanden. [Details](osh-planspiel-spielnummer-2026-11-19.md). |
| Aktivierung und native Ideensammlung pilot.15 | Beide Raumverweise und zwölf HTTPS-Dateien bestätigt; ausschließlich Ideen-Dienst neu gestartet. Teilnehmer ohne Präsentationsrecht sehen Titel und Beschreibungen in beiden echten Räumen. Gespeicherte Änderungen, Entwurfsschutz, Raumtrennung, Löschen, Neuladen und manuelles Aktualisieren geprüft; Testidee entfernt, ursprüngliche Inhalte per Hashvergleich erhalten. [Prüfumfang](osh-planspiel-ideensammlung-2026-11-19.md#native-bbb-prüfung-am-19-november-2026). |
| Ideensammlung pilot.15, am 19. November | Typprüfung, 59 TypeScript-, 31 Python- und sechs Ruby-Tests (26 Assertions), Build/Paket und fünf Paketprüfsummen erfolgreich. Mehrere Browserclients: gespeicherte Änderungen, späterer Beitritt, unabhängige Auswahl, Löschen, leere Sammlung, Neuladen, getrennte Räume, Rollenwechsel, Fehlerfälle, Spielstart und 390-Pixel-Ansicht geprüft. [Details und Grenzen](osh-planspiel-ideensammlung-2026-11-19.md). |
| Aktivierung pilot.14, am 19. November | Beide Raumverweise bestätigt, alle zwölf HTTPS-Dateien identisch mit dem Release; pilot.14 in beiden echten Konferenzen geladen. Ideen unverändert, kein Dienstneustart. |
| Native Teilnehmerprüfung pilot.14 | Offene Frage beim Austritt, vollständige Pause, spätere Aufnahme, Rückkehr mit neuer BBB-Kennung, eigener Zug und Phasenwechsel trotz pausierter Figur erfolgreich. Teamübernahme und regulärer Zug eines neuen Teammitglieds geprüft. Exporte nach Neuladen und aus drei 2D-/3D-Clients identisch. [Prüfumfang und Grenzen](osh-planspiel-teilnehmerwechsel-2026-11-19.md#native-bbb-prüfung-am-19-november-2026). |
| Teilnehmerwechsel, am 19. November | 59 TypeScript-, 18 Python- und 5 Ruby-Tests, Typprüfung, Build/Paket sowie Browserprüfung mit mehreren Clients, Einzel-/Teammodus, Rückkehr, Neuladen und mobiler Ansicht bestanden; [Details](osh-planspiel-teilnehmerwechsel-2026-11-19.md) |
| Lokal, am 10. November | Typprüfung, 44 TypeScript-Tests, Build/Paket, zwölf Python-Installations-/Updateprüfungen, vier Ruby-Tests erfolgreich |
| Kartensets pilot.13 | Sechs Vorauswahlen, 87er-Spielstart, passende Frage, später Beitritt, Neuladen und schmale Ansicht im Browser; vollständiger Verbrauch aller sechs Sets im Modelltest |
| Ideenverwaltung pilot.11 | Anlegen, Bearbeiten, Löschdialog, Wiederladen, getrennte Räume, Warteansicht und gemeinsame Beschreibung im Browser geprüft; Dateikopie und Neustart im Speichertest |
| Grafik-/Bezeichnungstest pilot.10 | Drei korrigierte Bitmap-Spielpläne, Figuren auf Frage- und Weißfeld, Beschriftung in 2D/3D/Export sowie neue PDFs geprüft |
| Lokaler Zweipersonentest pilot.9 | Konturen 7–9 und alle Würfelwerte unabhängig visuell geprüft; 620-Pixel-Inhaltsbereich geprüft; zwei Teilnehmer mit unterschiedlicher Auswahl, identischen Positionen, Würfelwerten und Kartenanzahlen; keine Ereignisse durch Ansichtswechsel |
| How-to | Ausführbares Ereignisbeispiel: Anna würfelt eine 3, schließt ihren Zug ab, Ben ist aktiv |
| Installation | Sechs öffentlich ausgelieferte pilot.5-Dateien stimmen mit dem freigegebenen Release überein |
| Native BBB-Vorbereitung | Aktuelle Namen, später Beitritt, Leitungsansicht, Startfreigabe und Warteansicht geprüft |
| Native BBB-Partie | pilot.5 geladen; gestartete Partie und bestätigter Wurf 3 beim späteren Beitritt sichtbar |
| Nutzerrückmeldung | Startfehler tritt nicht mehr auf |

Die historische pilot.5-Partie wurde von den vorhandenen Teilnehmenden bedient und lesend nachvollzogen. Die pilot.14-Prüfung verwendete eigene gekennzeichnete Testteilnehmer in zuvor unbesetzten Räumen. Alle Testclients sind danach regulär ausgetreten.

## Noch live abzunehmen

Die [Abschlussprüfung mit pilot.17](osh-planspiel-abnahme-2026-11-19.md) bestätigt auch Wiederaufnahme im zweiten Raum, Rollenwechsel während des Spiels und Dateiimport 3/4. Eine gezielt blockierte Speicheranfrage wurde im eigenen Browser abgefangen und erfolgreich wiederholt. Produktiver Dienst-/Serverneustart und konkurrierende Fortsetzung bleiben nativ ungeprüft; Dauerhaftigkeit über getrennte Prozesse und konkurrierende Zugriffe sind lokal geprüft.

Mit pilot.15 wurde die Leseansicht in beiden Räumen nativ geprüft. Späterer Beitritt, gespeicherte Änderungen, Raumtrennung und Neuladen sind bestätigt. Kontrollierter Präsentatorwechsel mit geöffneter Bibliothek, absichtlich verweigerter Zugriff, Dienstfehler und leere Sammlung bleiben für diese Funktion nativ offen; diese Fälle sind lokal geprüft. [Ablauf und Rückweg](osh-planspiel-ideensammlung-2026-11-19.md#aktivierung-und-rückweg).

Die Raumverweise für pilot.20 und die HTTPS-Auslieferung wurden in beiden Piloträumen geprüft. Der Speicherdienst bleibt bei pilot.16. Die früheren nativen Prüfungen gelten für die in der Tabelle genannten Stände. Bei der Abnahme einer neuen Konferenz zusätzlich auf einem iPhone und einem Android-Gerät mit Kamera, Tastatur und nach einem Verbindungswechsel testen. Weitere offene Fälle sind unten aufgeführt.

1. Zeitgleiche Verwaltungsaktionen nativ prüfen; Präsentatorwechsel während des Spiels ist bestätigt.
2. Weitere Teamaufteilungen und Teamrotation über die Phasengrenze durchspielen; geprüft wurde 2+2 mit Erweiterung auf 3+2 einschließlich eines pausierten Platzes.
3. Alle sechs Phasen mit Überschießen, Warten, Fazitpflicht und Abschluss durchlaufen.
4. Vollständigen BBB-Netzwerkverlust und Wiederaufnahme eines pausierten Platzes mit unveränderter Kennung nativ prüfen. Regulärer Austritt, offene Frage, vollständig abwesendes Team, Aufnahme während des Fazits, vollständige Pause im Einzelmodus, neue Kennung und Aufnahme während eines Zuges sind geprüft.
5. Export und Darstellung auf kleinen Fenstern sowie zusammen mit Audio, Video und Präsentation abnehmen.

Für die Kartensets sind die Auswahl aller sechs Ideen, dieselbe Frage bei mehreren Teilnehmenden, Wiederbeitritt und der Wechsel zur nächsten Phase noch nativ in BBB abzunehmen.

Anlegen, Speichern, Wiederladen, Löschen und Raumtrennung der Ideenverwaltung sind mit pilot.15 nativ geprüft. Die vorhandenen Ideen blieben beim Dienstupdate erhalten. Ein zusätzlicher vollständiger Konferenzneubeginn mit einer neu angelegten Idee und ein weiterer kontrollierter Dienstneustart sind noch nicht eigens abgenommen.

## Grenzen und fachlich offene Punkte

Seit pilot.16 sind dauerhafte Speicherung, Fortsetzen per Nummer im selben Raum und Dateiimport als Kopie aktiviert. Die Nummer ersetzt keine Datensicherung; für eine Wiederaufnahme ist eine neue Konferenz desselben Raums nötig. Die separat gespeicherten Ideenvorlagen bleiben dagegen in der JSON-Datei erhalten; ihre Sicherung gehört zur Serveradministration. Fazit-Entwürfe sind bis zum Speichern lokal. Münzwertung, automatisches Neumischen und automatische Abschlussfragen sind nicht implementiert. In neuen Partien stehen die Figuren vor dem ersten Feld. Die redaktionelle Auswahl des Originalstapels bleibt offen. Bei Originalkarten wird die Verwendung aller 87 Kartenpositionen ausdrücklich gewählt. Alternativ stehen zwei unveränderte individuelle Sets mit je 47 Fragen und vier zusätzliche Sets mit je 87 Fragen zur Verfügung.

Die [Würfelanimation](wuerfelanimation.md) liegt als Entwurf vor. Ihre Integration ist keine bereits ausgelieferte Funktion.

Aktuelle technische Anleitung: [Implementierungs-How-to](osh-planspiel-implementierung-howto.md). Änderungen: [Changelog](../CHANGELOG.md).

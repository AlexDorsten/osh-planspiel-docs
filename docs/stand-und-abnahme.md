# Aktueller Stand und Abnahme

Stand: **19. November 2026** · Quellstand **0.1.0-pilot.16**, lokal geprüft; Installationsstand beider Räume weiterhin **0.1.0-pilot.15**, Ideensammlung nativ geprüft; Teilnehmerfunktionen zuvor mit pilot.14 nativ geprüft · SDK **1.0.0-beta.3** · pilot.16: Ereignisprotokoll **5**, Historien mit Protokoll 2/3/4 lesbar; JSON-Exportformat 4. Dies ist eine gezielte Funktionsprüfung, keine vollständige Abnahme aller Spielformen und BBB-Medienfunktionen.

## Implementiert

- Neu in pilot.16, noch nicht aktiviert: sechsstellige Spielnummer, dauerhafter Spielspeicher, Fortsetzen im selben Raum mit neuer Teilnehmerzuordnung, Import 3/4 als neue Kopie. [Details und Grenzen](osh-planspiel-spielnummer-2026-11-19.md).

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

pilot.16 ist noch nicht aktiviert: Nummernvergabe, Speicherung, Konferenzneubeginn und Wiederaufnahme sowie Rollenwechsel und Fehlerfälle sind nach Aktivierung in beiden echten Räumen zu prüfen.

pilot.15 ist aktiviert und die Leseansicht in beiden Räumen nativ geprüft. Späterer Beitritt, gespeicherte Änderungen, Raumtrennung und Neuladen sind bestätigt. Kontrollierter Präsentatorwechsel mit geöffneter Bibliothek, absichtlich verweigerter Zugriff, Dienstfehler und leere Sammlung bleiben für diese Funktion nativ offen; diese Fälle sind lokal geprüft. [Ablauf und Rückweg](osh-planspiel-ideensammlung-2026-11-19.md#aktivierung-und-rückweg).

pilot.14 wurde zuvor für beide Räume aktiviert und dort geladen; der aktuelle Installationsstand ist pilot.15. Persönliche 2D-/3D-Ansichten, eigene Züge, Teamübernahme und die wichtigsten Teilnehmerwechsel sind nativ geprüft. [Gemeinsames Update und Rückweg zu pilot.12](osh-planspiel-update-vier-ideen-2026-11-10.md). Die folgenden erweiterten Abnahmefälle bleiben offen:

1. Präsentatorwechsel während des Spiels und zeitgleiche Verwaltungsaktionen prüfen.
2. Weitere Teamaufteilungen und Teamrotation über die Phasengrenze durchspielen; geprüft wurde 2+2 mit Erweiterung auf 3+2 einschließlich eines pausierten Platzes.
3. Alle sechs Phasen mit Überschießen, Warten, Fazitpflicht und Abschluss durchlaufen.
4. Erzwungenen Netzwerkverlust, vollständig abwesendes Team, Wiederaufnahme eines pausierten Platzes mit unveränderter Kennung und Aufnahme während des Fazits nativ prüfen. Regulärer Austritt, offene Frage, vollständige Pause im Einzelmodus, neue Kennung und Aufnahme während eines Zuges sind geprüft.
5. Export und Darstellung auf kleinen Fenstern sowie zusammen mit Audio, Video und Präsentation abnehmen.

Für die Kartensets sind die Auswahl aller sechs Ideen, dieselbe Frage bei mehreren Teilnehmenden, Wiederbeitritt und der Wechsel zur nächsten Phase noch nativ in BBB abzunehmen.

Anlegen, Speichern, Wiederladen, Löschen und Raumtrennung der Ideenverwaltung sind mit pilot.15 nativ geprüft. Die vorhandenen Ideen blieben beim Dienstupdate erhalten. Ein zusätzlicher vollständiger Konferenzneubeginn mit einer neu angelegten Idee und ein weiterer kontrollierter Dienstneustart sind noch nicht eigens abgenommen.

## Grenzen und fachlich offene Punkte

Im aktivierten pilot.15 bleibt ein laufendes Spiel auf die Konferenz beschränkt. pilot.16 ergänzt dauerhafte Speicherung, Fortsetzen per Nummer im selben Raum und Dateiimport als Kopie; diese Funktionen sind noch nicht live verfügbar. Die separat gespeicherten Ideenvorlagen bleiben dagegen in der JSON-Datei erhalten; ihre Sicherung gehört zur Serveradministration. Fazit-Entwürfe sind bis zum Speichern lokal. Münzwertung, automatisches Neumischen und automatische Abschlussfragen sind nicht implementiert. Die Startposition und die endgültige redaktionelle Auswahl des Kartenstapels sind offen; bei Originalkarten wird die Verwendung aller 87 Kartenpositionen ausdrücklich gewählt. Alternativ stehen zwei unveränderte individuelle Sets mit je 47 Fragen und vier zusätzliche Sets mit je 87 Fragen zur Verfügung.

Die [Würfelanimation](wuerfelanimation.md) liegt als Entwurf vor. Ihre Integration ist keine bereits ausgelieferte Funktion.

Aktuelle technische Anleitung: [Implementierungs-How-to](osh-planspiel-implementierung-howto.md). Änderungen: [Changelog](../CHANGELOG.md).

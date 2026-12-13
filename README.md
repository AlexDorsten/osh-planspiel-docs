# OSH-Planspiel – Dokumentation

Das OSH-Planspiel basiert auf **„How To: Open Source Hardware“ Board Game** von **Dorothea Schneider, Natalie Früholz, Florian Rabis und Katarzyna Wiesenhütter** (2025), veröffentlicht auf [Zenodo, DOI: 10.5281/zenodo.17811561](https://doi.org/10.5281/zenodo.17811561). Das Spiel entstand im Rahmen von **OSHOP – Open Source Hardware Innovation Plattform**; die [HTW Dresden beschreibt die Entwicklung und den Einsatz des Planspiels](https://www.htw-dresden.de/news/spielerisch-open-source-hardware-entdecken-oshop-planspiel-bringt-komplexe-themen-in-die-anwendung).

**Lizenz: [Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de)**, wie im Zenodo-Eintrag ausgewiesen. Die [fünf Originaldateien](originalmaterial/zenodo-17811561/README.md) sind unverändert enthalten. Für unsere eigenen Dokumentations- und Spielmaterial-Bearbeitungen übernehmen wir ebenfalls CC BY 4.0. Die BBB-Fassung ergänzt unter anderem Online-Spielabläufe, Spielansichten und individuelle Fragen. [Lizenztext](LICENSE) · [Namensnennung, Änderungen und Geltungsbereich](LIZENZ.md). Eigenständige Drittmaterialien behalten ihre jeweiligen Lizenzen; die Softwarelizenz des separat verwalteten App-Codes wird damit nicht festgelegt.

Das Repository wird unter **AlexDorsten/osh-planspiel-docs** geführt. **Florian Rabis ist ebenfalls Maintainer des Projekts.**

**Betriebsbeispiele:** Adressen, Serverpfade und Raumbezeichnungen sind anonymisierte Beispiele. Das öffentliche Repository wurde am 14. November 2026 unter demselben Namen mit einem einzigen neuen Start-Commit neu angelegt. Die bisherige Git-Historie wurde nicht übernommen; bestehende Klone bitte frisch klonen. [Platzhalter, Datenschutz und Umgang mit alten Klonen](docs/datenschutz-und-betriebsbeispiele.md).

Die maschinenlesbare Zuordnung von Dateien, Urhebern und Lizenzen steht in [`REUSE.toml`](REUSE.toml); die zugehörigen Lizenztexte liegen unter [`LICENSES/`](LICENSES/). [Prüfung und Pflege](CONTRIBUTING.md#lizenzzuordnung-mit-reuse-prüfen).

Die [Bedienungsanleitung](docs/osh-planspiel-bedienungsanleitung-online.md) beschreibt **0.1.0-pilot.20** für BigBlueButton 4.0, Stand 13. Dezember 2026. Neue Partien starten vor dem ersten Feld. Auch bei besetzten Feldern bleibt die Perspektive erkennbar. Auf dem Smartphone öffnet ein Tipp auf die Phasenleiste den Spielplan mit Zoom und Legende. [Änderungen und Prüfergebnisse](docs/osh-planspiel-pilot20.md) · [Anleitung als PDF](pdf/OSH-Planspiel_Bedienungsanleitung_Online_v0.1.0-pilot.20.pdf).

Das Zahnrad in der Mitte der sechs Spielpläne stammt von Macklin Chaffee. Die [Open Source Hardware Association](https://oshwa.org/resources/open-source-hardware-logo/) stellt das Symbol unter CC-SA bereit. Die Spielansicht verwendet die Form ohne Schriftzug.

Die [Ideensammlung](docs/osh-planspiel-ideensammlung-2026-11-19.md) ist vor dem Start für alle im Raum lesbar. Die [Teilnehmerverwaltung](docs/osh-planspiel-teilnehmerwechsel-2026-11-19.md) unterstützt Pausen, Rückkehr und Nachrücken. Eine [Spielnummer](docs/osh-planspiel-spielnummer-2026-11-19.md) ermöglicht das Fortsetzen in einer neuen Konferenz desselben Raums.

Die [Abschlussprüfung von Teilnehmerwechsel und Spielspeicher](docs/osh-planspiel-abnahme-2026-11-19.md) vom 19. November bestätigt Wiederaufnahme im zweiten Raum, Leitungswechsel und Dateiimport 3/4. Der App-Code wurde dafür nicht verändert.

## Einstieg

| Ziel | Dokument |
| --- | --- |
| Originalmaterialien, Herkunft und Lizenz nachlesen | [Zenodo-Dateien](originalmaterial/zenodo-17811561/README.md) · [Lizenzzuordnung](LIZENZ.md) |
| App verstehen und weiterentwickeln | [Implementierungs-How-to](docs/osh-planspiel-implementierung-howto.md) |
| Mitspieler während des Spiels verwalten | [Teilnehmerwechsel pilot.14: Bedienung, Regeln und Prüfung](docs/osh-planspiel-teilnehmerwechsel-2026-11-19.md) |
| Aktuellen Funktions- und Prüfstand kennen | [Stand und Abnahme](docs/stand-und-abnahme.md) |
| Online-Spiel vorbereiten und spielen | [Bedienung und Spielregeln](docs/osh-planspiel-bedienungsanleitung-online.md) · [PDF, Stand pilot.20](pdf/OSH-Planspiel_Bedienungsanleitung_Online_v0.1.0-pilot.20.pdf) |
| Installation und Updates durchführen | [Aktueller Ablauf im How-to](docs/osh-planspiel-implementierung-howto.md#11-in-bbb-einbinden-und-aktualisieren) |
| Individuelle Kartensets nutzen und aktivieren | [Vier neue 87er-Sets und gemeinsames Raumupdate](docs/osh-planspiel-update-vier-ideen-2026-11-10.md) |
| Spielnummer und spätere Fortsetzung | [Speichern, Fortsetzen und Import](docs/osh-planspiel-spielnummer-2026-11-19.md) |
| Ideen vor dem Spiel gemeinsam ansehen | [Ideensammlung pilot.15: Umsetzung und Prüfungen](docs/osh-planspiel-ideensammlung-2026-11-19.md) |
| Ideen anlegen, dauerhaft speichern und aktualisieren | [Update pilot.11](docs/osh-planspiel-update-ideen-2026-11-07.md) |
| Aktualisierte Spielpläne drucken | [Drei Spielpläne als A3-PDF v0.2](pdf/OSH-Planspiel_Spielplaene_v0.2.pdf) |
| Änderungen nachverfolgen | [Changelog](CHANGELOG.md) |
| Mögliche KI-Unterstützung auswählen | [KI-Funktionen: Nutzen, Beispiele und Betriebswege](docs/ki-funktionen-konzept.md) |
| Bisher verwendete Agents und Skills nachvollziehen | [Rollenprofile und Skill-Archiv](agents-und-skills/README.md) |
| Würfelentwurf beurteilen | [Animation: Stand und geplante Anbindung](docs/wuerfelanimation.md) |
| Dokumentation pflegen | [Pflegehinweise](CONTRIBUTING.md) |

## Technischer Überblick

Die App verwendet TypeScript, React und das BBB-Plugin-SDK 1.0.0-beta.3. Statische Dateien werden auf dem vorhandenen BBB-Server ausgeliefert; native BBB-Datenkanäle synchronisieren die Spielereignisse. Der lokale Speicherdienst auf demselben BBB-Server hält die Ideenvorlagen je Raum in einer JSON-Datei und Spielstände mit sechsstelliger Nummer in SQLite. Ein zusätzlicher Rechner wird nicht benötigt.

Es gibt 1–6 Spielplätze einschließlich pausierter Personen. Ab vier Personen sind die vereinbarten Teamaufteilungen möglich. Die aktive Person bedient ihren Zug; die BBB-Präsentatorrolle bleibt bei der Spielleitung. Alle mitspielenden Figuren warten am Phasenende aufeinander; vollständig pausierte Figuren blockieren das gemeinsame Fazit und den Phasenwechsel nicht.

Für beide Piloträume sind die Raumverweise von **pilot.20** und die über HTTPS gelieferten Dateien geprüft. Die Version gilt ab der nächsten neuen Konferenz. Die Browserprüfung mit simulierten BBB-Ereignissen und die bisherigen Prüfungen in echten Konferenzen sind im [Prüfstand](docs/stand-und-abnahme.md) getrennt aufgeführt.

## Umfang und Quellstand

Dieses Repository enthält Anleitungen, Versionsnotizen, eine Bedienungs-PDF, Abbildungen, die fünf unveränderten Zenodo-Originaldateien sowie ein Archiv der Agent-Rollen und konsultierten Skill-Anleitungen. Die App-Quellen, SDK-Abhängigkeiten, Installationspakete, weitere Arbeitsmaterialien und Serverkonfigurationen werden separat verwaltet. Codeblöcke im How-to dienen als dokumentierte Beispiele.

Für ausführbare Entwicklungsbefehle wird die Anwendungsarbeitskopie mit `apps/osh-planspiel/` benötigt. Pfade dieses Namens in den Dokumenten beziehen sich auf jene Arbeitskopie. [Quellstand und Prüfungen](docs/quellstand-und-pruefungen.md) halten die zugehörigen Dateiprüfsummen fest.

Die sechs persönlichen Ansichten (1–3 und 7–9) zeigen je sechs gleich große Sektoren mit jeweils acht Feldern. Die dritte Phase heißt „Verteilung“. Frühere PDFs und Abbildungen bleiben als historische Stände erhalten. Die Würfelanimation ist ein Entwurf.

Das [KI-Konzept](docs/ki-funktionen-konzept.md) beschreibt unter anderem Fazit-Assistent, Perspektiven-Coach, Solospiel-Begleitung und mögliche Transkriptunterstützung. Das sind Vorschläge für spätere Erweiterungen.

## Historische Änderungsblätter

- [Erstinstallation und Updates, Betreiberanleitung v0.2](docs/osh-planspiel-installation-und-updates.md)
- [pilot.2: Teilnehmerauswahl](docs/osh-planspiel-update-teilnehmerauswahl-2026-11-05.md)
- [pilot.3: Warteansicht, als eigenständige Version nicht aktiviert](docs/osh-planspiel-update-warteansicht-2026-11-05.md)
- [pilot.4: Eigene Spielzüge, Teamwechsel und Rechte](docs/osh-planspiel-update-eigene-spielzuege-2026-11-05.md)
- [pilot.5: Startkorrektur und Live-Nachweis](docs/osh-planspiel-startfehler-2026-11-05.md)
- [pilot.6: Erste sechs persönliche 2D-/3D-Ansichten](docs/osh-planspiel-update-ansichten-2026-11-06.md)
- [pilot.7: Erste Bitmap-Ansichten 7–9](docs/osh-planspiel-update-bitmap-2026-11-06.md)

- [pilot.8: Erste zusammenhängende Tischszenen](docs/osh-planspiel-update-tischszenen-2026-11-06.md)

- [pilot.9: Glatte Brettkonturen, räumlicher Würfel und entfernte Ansichten 4–6](docs/osh-planspiel-update-grafik-2026-11-06.md)

Diese Blätter bewahren den jeweiligen damaligen Stand. Für aktuelle Implementierungs- und Betriebsfragen mit dem How-to und „Stand und Abnahme“ beginnen.

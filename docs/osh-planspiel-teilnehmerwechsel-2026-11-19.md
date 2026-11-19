# Teilnehmerwechsel im laufenden Spiel – pilot.14

Stand: **19. November 2026** · Quellstand **0.1.0-pilot.14** · [Issue #17](https://github.com/AlexDorsten/osh-planspiel-docs/issues/17).

Die drei Teile sind lokal implementiert und geprüft: Abwesenheit überbrücken, bestehende Spielplätze wieder aufnehmen und neue Personen hinzufügen. Das Release-Paket ist gebaut. **Auf dem BBB-Server noch nicht aktiviert und dort noch nicht abgenommen.**

## Abwesenheit überbrücken

Der neue Reiter **Mitspielende** zeigt alle belegten Spielplätze und deren Status. Nur die Person mit BBB-Präsentationsrecht kann die Besetzung ändern. Zuschauer können den Status lesen.

Ein Verbindungsabbruch ändert den Spielstand nicht automatisch. Eine kurze Unterbrechung kann abgewartet werden. Verlässt eine Person die Konferenz dauerhaft, wählt die Spielleitung **[Name] pausieren**. Die aktuelle BBB-Liste wird unmittelbar vor dem Senden erneut geprüft.

Pausierte Personen werden bei der Zugfolge übersprungen. Im Team übernimmt das nächste nicht pausierte Mitglied auch einen bereits gewürfelten Zug samt offener Frage. Ist die ganze Figur pausiert, bleibt eine offene Besprechung zunächst bestehen. Mit **Besprechung abschließen und weiter** bestätigt die Spielleitung deren Abschluss; eine offene Karte wird genau einmal abgelegt. Eine Rückkehr vor diesem Abschluss kann den offenen Zug wieder übernehmen.

Vollständig pausierte Figuren blockieren weder reguläre Zielfelder noch den Phasenabschluss. Sie bleiben sichtbar und werden abgeschwächt dargestellt. Sind alle Personen pausiert und keine Besprechung mehr offen, wartet das Spiel ohne aktive Figur. Positionen, Karten und Fazits bleiben erhalten; Rückkehr oder Aufnahme einer neuen Person setzen das Spiel fort. Ein Phasenwechsel benötigt mindestens eine nicht pausierte Person.

## Rückkehr

- Bei gleicher BBB-Kennung und noch nicht pausiertem Platz kann die Person unmittelbar weiterspielen.
- Einen pausierten Platz aktiviert die Spielleitung mit **[Name] wieder aufnehmen**.
- Bei neuer BBB-Kennung wählt die Spielleitung die zurückgekehrte Person beim bestehenden Platz aus und bestätigt **Spielplatz von [Name] wieder zuordnen**. Der bisherige Name, die Figur und die Teamzuordnung bleiben erhalten; die alte Kennung verliert ihre Zugrechte.
- Eine Rückkehr unterbricht keinen bereits laufenden Zug eines anderen Teammitglieds oder einer anderen Figur.
- Innerhalb derselben laufenden Phase bleibt die Position erhalten. Nach einem Phasenwechsel gilt die Startposition der neuen Phase. Läuft bereits das gemeinsame Fazit, wartet eine zurückkehrende Figur am Phasenende, damit die abgeschlossene Phase nicht erneut geöffnet wird.

## Neue Personen aufnehmen

Unter **Neue Person aufnehmen** wählt die Spielleitung eine anwesende, noch nicht zugeordnete BBB-Person.

| Situation | Einstieg |
| --- | --- |
| Einzelmodus | Eigene Figur am gewählten Startpunkt der aktuellen Phase; hinten an die Figurenreihenfolge angefügt. Der aktuelle Zug bleibt bestehen. |
| Teammodus | Bestehendes Team mit höchstens drei Personen; dessen Figur behält ihre Position. Die bestehenden Teams werden nicht umgebaut. Sind alle bisherigen Mitglieder pausiert, kann die neue Person einen offenen Teamzug übernehmen. |
| Phasenfazit | Figur wartet auf Feld 8 und spielt ab der nächsten Phase. Beim letzten Fazit nimmt die Person am gemeinsamen Abschluss teil; es folgt kein weiterer Würfelzug. |

Es bleiben **höchstens sechs belegte Spielplätze einschließlich pausierter Plätze**. Pausieren gibt keinen Platz frei; es reserviert ihn für die Rückkehr. Eine endgültige Löschung von Spielplätzen ist nicht Bestandteil dieser Änderung. Zurückkehrende werden ihrem vorhandenen Platz zugeordnet. Es gibt keine automatische Identitätszuordnung anhand gleicher Namen. Neue gleichnamige Spieler erhalten einen unterscheidbaren Anzeigenamen.

## Modell und Synchronisierung

`Game.pausedParticipants` hält die pausierten Spielerindizes. `stage: 'paused'` und `turn: -1` kennzeichnen ein vollständig pausiertes Spiel ohne offene Besprechung. Eine offene Besprechung bleibt in `discussion`, auch wenn gerade kein Mitglied der aktiven Figur mitspielt. Während eines bereits erreichten Fazits bleibt `reflection` erhalten.

Vier neue Leitungsaktionen laufen ausschließlich über `game-events` mit BBB-Schreibrecht `presenter`:

| Aktion | Wirkung |
| --- | --- |
| `pause-participant` | Spielplatz pausieren; gegebenenfalls Teammitglied oder Figur weiterschalten |
| `resume-participant` | Bestehenden Spielplatz mit gleicher oder neuer BBB-Kennung wieder aufnehmen |
| `add-participant` | Zusätzlichen Spielplatz und gegebenenfalls eine eigene Figur anlegen |
| `finish-paused-discussion` | Offene Besprechung ohne aktives Teammitglied durch die Spielleitung abschließen |

Die aktuelle Konferenzanwesenheit wird vor dem Senden geprüft. Der Replay verwendet ausschließlich gespeicherte Aktionen und BBB-Absenderdaten, niemals eine aktuelle Teilnehmerliste. Unterschiedliche Empfangszeitpunkte der Teilnehmerliste verändern daher nicht die rekonstruierte Partie. Revisionskonflikte werden wie bisher abgewiesen und nicht automatisch erneut gesendet.

Neue Ereignisse verwenden **Protokoll 4**. Historien mit Protokoll 2 und 3 bleiben lesbar; die vier neuen Aktionen werden in diesen alten Formaten abgewiesen. `rebind` bleibt für vorhandene Historien unterstützt. Der JSON-Export verwendet **Formatversion 3** und enthält die Pausen; der Markdown-Export nennt pausierte Personen. Ein Import in eine neue Konferenz wird dadurch nicht eingeführt.

## Prüfung

- Typprüfung und **59 TypeScript-Tests** bestanden, darunter 15 neue Tests zu Teilnehmerwechseln. Alle erlaubten Startaufteilungen werden mit jeweils einer pausierten Person durch alle sechs Phasen gespielt.
- Abgedeckt: offene Karten, Teamübernahme, vollständig pausierte Teams und Spiele, gleichbleibende/neue BBB-Kennung, Aufnahme während eines Zuges oder Fazits, letzte Phase, Sechs-Personen-Grenze, Namenskollisionen, Zugrechte, Replay, doppelte Ereignisse und konkurrierende Aktionen.
- **18 Python-Tests** und **5 Ruby-Tests / 23 Assertions** bestanden. Ein HTTP-Test benötigte Loopback-Zugriff außerhalb der Sandbox; er bestand nach Wiederholung mit diesem Zugriff. Build und Release-Paket erfolgreich.
- Lokaler Browserprüfstand mit echtem Plugin und SDK, simuliertem BBB-Transport: Einzelspieler während offener Frage pausiert, Besprechung abgeschlossen, neue Person aufgenommen und Rückkehr mit neuer Kennung zugeordnet. Zwei Clients zeigen denselben Zustand, auch nach Neuladen; Zuschauer erhalten keine Verwaltungsrechte.
- Teamprüfung im Browser: vier Personen pausiert, neue Person in bestehendes Team aufgenommen, Mitglied mit gleicher Kennung wieder aufgenommen, Zug der neuen Person ausgeführt und an das zurückgekehrte Mitglied weitergegeben. Zustände in 2D und 3D stimmen überein; Export enthält die erwarteten Mitgliedschaften und Pausen.
- Desktopansicht und 390-Pixel-Ansicht visuell geprüft; keine horizontale Überbreite durch die Teilnehmerverwaltung.

Diese Prüfungen ersetzen die native BBB-Abnahme nicht. Dort insbesondere echte Verbindungsabbrüche, neue BBB-Kennungen, Präsentatorwechsel und zeitgleiche Eingaben prüfen.

## Bereitstellung

Das Anwendungsprojekt enthält das Paket unter `apps/osh-planspiel/output/releases/0.1.0-pilot.14/`. Für die beiden bereits eingerichteten Räume ist der paketierte **`update-rooms.py`** vorgesehen. Er akzeptiert die Vorgänger pilot.12 und pilot.13, bewahrt den Ideen-Dienst und andere Plugins und wirkt erst bei neu gestarteten Konferenzen. Der vorhandene Rückweg bleibt pilot.12. Der ältere Einraum-Installer ist nicht der Updatepfad für diese beiden Räume.

Laufende Konferenzen werden für dieses Update nicht beendet. Pro Konferenz müssen alle Clients dieselbe Plugin-Version verwenden. Eine Rückkehr zu einem alten Plugin stellt keine Lesbarkeit einer bereits mit Protokoll 4 gespielten Partie her; vor einem Versionswechsel die Ergebnisse exportieren.

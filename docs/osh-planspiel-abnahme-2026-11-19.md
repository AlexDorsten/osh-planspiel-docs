# Abschlussprüfung: Teilnehmerwechsel und Spielspeicher

Stand: **19. November 2026** · Plugin **pilot.17**, Speicherdienst **pilot.16** · [Issue #17](https://github.com/AlexDorsten/osh-planspiel-docs/issues/17), [Issue #20](https://github.com/AlexDorsten/osh-planspiel-docs/issues/20).

Die Prüfung ergänzt die bereits dokumentierten Tests für [Teilnehmerwechsel](osh-planspiel-teilnehmerwechsel-2026-11-19.md) und [Spielnummern](osh-planspiel-spielnummer-2026-11-19.md). Sie verwendet getrennte, klar gekennzeichnete Testteilnehmer in zuvor unbesetzten Räumen und ausschließlich die normale Spieloberfläche. Vorhandene Ideenvorlagen wurden nicht bearbeitet. Eine vorhandene Format-3-Testdatei erhielt für die neue Testpartie einen kenntlichen Titel; ihr Spielfortschritt blieb unverändert.

## Native Ergebnisse

| Fall | Ergebnis |
| --- | --- |
| Format-3-Import in Beispielraum B | Neue sechsstellige Nummer; Idee, Beschreibung, Teams, Positionen, offener Zug, Würfelwert, offene Frage, Kartenreihenfolge und Fazits übernommen. Nicht zugeordnete Plätze pausiert. Beide Clients exportieren exakt denselben Zustand. |
| Wechsel der Spielleitung | BBB-Präsentationsrecht zwischen den beiden Testclients übertragen. Die bisherige Leitung hat anschließend keine Verwaltungsaktionen mehr, die neue erhält sie. Spielstand und Revision bleiben unverändert. Nachfolgende Änderungen werden durch die neue Leitung gespeichert. |
| Unterbrochene Speicherung | Nur die Speicheranfrage des eigenen Browserclients kurz blockiert. Verständlicher Fehler, letzte Bestätigung weiterhin erkennbar, Export möglich. Nach Freigabe und „Speicherung erneut prüfen“ wird der aktuelle Stand bestätigt. Der Dienst wurde nicht angehalten. |
| Vollständig abwesendes Team mit offener Frage | Letzte aktive Person tritt regulär aus; neue Leitung pausiert deren Platz. Frage, Würfelwert und Position bleiben erhalten. Ausdrücklicher Besprechungsabschluss legt die Karte genau einmal ab und gibt den Zug des verbleibenden Teams frei. |
| Phasenabschluss bei pausiertem Team | Die verbleibende Figur erreicht das Ende und erhält das Fazit, obwohl die pausierte Figur noch nicht am Ziel steht. |
| Aufnahme während des Fazits | Eine neu beigetretene Person wird als sechster Spielplatz in ein bestehendes Team aufgenommen. Sie wartet mit dem Team am Phasenende; das Fazit bleibt offen. Die Oberfläche zeigt danach die erreichte Grenze von sechs Plätzen. |
| Fazit speichern und nächste Phase | Ein gekennzeichnetes Testfazit wird gespeichert; die nächste Phase beginnt. Neuer Teilnehmer und Spielleitung haben exakt identische Exporte einschließlich Fazit und Pausen. |
| Ungültige Nummer | Dreistellige Eingabe lässt „Spielstand laden“ gesperrt. |
| Raumtrennung | Die Nummer der eigenen Testpartie aus Beispielraum B wird in Beispielraum A als dort nicht vorhandener Spielstand abgewiesen. Dadurch beginnt keine Partie. |
| Format-4-Import in Beispielraum A | Der zuvor erzeugte Export wird als Kopie mit anderer Nummer und neuer Fortsetzungsgeneration importiert. Fortschritt, Teamaufteilung und gespeichertes Fazit bleiben erhalten; fehlende Personen pausieren. |
| Fortsetzen in neuer Konferenz von Beispielraum B | Nach regulärem Austritt und tatsächlichem Konferenzende vor Spielbeginn per Nummer geladen. Gleiche Nummer, Fortsetzungsgeneration 1 → 2; zwei neue BBB-Kennungen zugeordnet. Alle Spielfelder, Teams, Pausen, Karten und gespeicherten Fazits unverändert. Beide Exporte identisch; anschließender regulärer Zug samt Teamrotation erfolgreich. |

Die Exportvergleiche und ergänzenden Kontrollen ergeben **27 bestandene Zustandsprüfungen**. Auch „Spielnummer kopieren“ meldet in einem Teilnehmerclient die erfolgreiche Übernahme. Nach dem fortgesetzten Zug erhält die später hinzugekommene Person ihren regulären Würfelknopf; der bisher aktive Client verliert ihn.

**Konferenzneubeginn:** Ein kurzer Austritt genügt nicht, solange BBB dieselbe Konferenz noch offen hält. Beim ersten Wiederbeitritt war der alte Stand noch aktiv; nach längerem Leerlauf erschien der leere Vorbereitungsbereich. Erst dann wurde der Nummernablauf geprüft. Es wurde kein Ende für alle erzwungen.

## Nachweis der Dauerhaftigkeit

Zusätzlich zur nativen Prüfung schreibt ein lokaler Test mit dem unveränderten Speichercode eine Partie und ein Fazit. Dieser Python-Prozess endet vollständig. Ein zweiter Prozess öffnet dieselbe SQLite-Datei und liest exakt denselben Spielstand, dieselbe Nummer und Revision. Der produktive Speicherdienst ist für automatischen Start aktiviert (`enabled`). Ein vollständiger Neustart des produktiven BBB-Servers wurde nicht durchgeführt.

Die vorhandenen automatisierten Prüfungen decken außerdem gleichzeitige Nummernvergabe mit erzwungenen Kollisionen, konkurrierende Wiederaufnahme, Sperrung älterer Konferenzen, unveränderliche Startstände, alte Revisionen, Importvalidierung und Teilnehmerwechsel in allen sechs Phasen ab. Der zuletzt geprüfte unveränderte Quellstand umfasst 66 TypeScript-, 40 Python- und sechs Ruby-Tests mit 26 Assertions.

## Grenzen und Rücksicht auf laufende Konferenzen

Die Unterbrechung wurde gezielt im eigenen Browser simuliert. Ein Ausfall oder Neustart des produktiven Speicherdienstes, ein Serverneustart, konkurrierende Fortsetzungen in echten Konferenzen und umfassende Audio-/Video-/Aufzeichnungsprüfungen waren nicht Teil dieses Ablaufs. Gleichzeitige Verwaltungsaktionen, andere Teamaufteilungen und eine Rückkehr mit unveränderter BBB-Kennung sind weiterhin durch lokale Tests statt einer vollständigen nativen Fallmatrix abgedeckt.

Die Testpartien bleiben als gekennzeichnete Prüfstände gespeichert. Rohe Exporte, Teilnehmerkennungen, Spielnummern und Screenshots gehören zur lokalen Betriebsdokumentation und werden nicht im öffentlichen Repository abgelegt. Es wurde keine Konferenz für andere beendet.

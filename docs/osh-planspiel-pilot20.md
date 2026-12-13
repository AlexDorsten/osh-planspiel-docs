# OSH-Planspiel in BigBlueButton · pilot.20

**13. Dezember 2026** · [Bedienung und Regeln](osh-planspiel-bedienungsanleitung-online.md) · [PDF](../pdf/OSH-Planspiel_Bedienungsanleitung_Online_v0.1.0-pilot.20.pdf) · [Prüfsummen](quellstand-und-pruefungen.md)

Für beide Piloträume ist **0.1.0-pilot.20** konfiguriert. Eine laufende Konferenz behält ihre Version. Erst eine neu gestartete Konferenz lädt das neue Plugin. Das gilt auch dann, wenn jemand den Browser neu lädt oder derselben laufenden Sitzung erneut beitritt.

## Am Smartphone spielen

![Vier Ansichten der Testpartie mit Phasenleiste, Gesamtplan mit Legende, Phasenzoom und Lesemodus](../assets/pilot20/mobil.png)

*Die Aufnahmen zeigen eine Testpartie mit fiktiven Namen. Das OSH-Zahnrad von Macklin Chaffee wird ohne Schriftzug verwendet. [Quelle und Nutzungsbedingungen bei OSHWA](https://oshwa.org/resources/open-source-hardware-logo/) (CC-SA).*

1. **Phasenleiste** zeigt die acht Felder der laufenden Phase. Wer am Zug ist, würfelt unter der Frage.
2. **Spielplan** öffnet sich beim Antippen der Leiste oder des Brettsymbols. **Gesamt** zeigt alle sechs Sektoren. Über **Legende** lassen sich die Feldbedeutungen einblenden.
3. **Phase** vergrößert den aktuellen Abschnitt. **Gesamt** holt das ganze Brett zurück. Die Auswahl gilt für die eigene Ansicht.
4. **Lesemodus** zeigt die Frage oder Perspektive groß. **Zurück** führt zum Zug.

## Was sich am Spieltisch prüfen lässt

| Thema | So lässt es sich nachvollziehen |
| --- | --- |
| [Startposition](https://github.com/AlexDorsten/osh-planspiel-docs/issues/5) | Eine neue Partie beginnen. Alle Figuren stehen außerhalb des Rings. Mit einer Eins erreicht die erste Figur das erste Feld. Ist das Zielfeld belegt, geht die Figur zum nächsten freien Feld, spätestens zum Sammelfeld. Dort warten alle auf das gespeicherte Fazit. Die nächste Phase startet wieder vor dem Ring. Alte Spielstände behalten ihre Startregel. |
| [Perspektiven](https://github.com/AlexDorsten/osh-planspiel-docs/issues/6) | Auf einem farbigen Feld bleibt innen ein farbiger Punkt sichtbar. Die Liste der Mitspielenden nennt die Perspektive auch in Worten. Weiß steht für analytisch, Rot für emotional, Gelb für optimistisch, Blau für prozessorientiert, Grün für kreativ und Schwarz für pessimistisch. |
| [Feldgrenzen](https://github.com/AlexDorsten/osh-planspiel-docs/issues/9) | In den Ansichten 7–9 jedes Segment mit acht Feldern prüfen. Das dunkle Sammelfeld beendet den jeweiligen 60°-Abschnitt. Danach beginnt die nächste Phase. Die Informationen zum Zug haben einen ruhigen Hintergrund. |
| [OSH-Symbol](https://github.com/AlexDorsten/osh-planspiel-docs/issues/10) | In der Gesamtansicht zwischen 1–3 und 7–9 wechseln. Das Zahnrad sitzt jeweils in der Mitte. |
| [Phasenzoom](https://github.com/AlexDorsten/osh-planspiel-docs/issues/12) | Am Smartphone zwischen **Gesamt** und **Phase** wechseln. Auf großen Flächen **Phase vergrößern** und **Alle Phasen zeigen** verwenden. |
| [Kartenauswahl](https://github.com/AlexDorsten/osh-planspiel-docs/issues/3) | Der Originalstapel mischt alle 87 Positionen mitsamt Wiederholungen phasenübergreifend. Bei individuellen Sets kommen nur Fragen der aktiven Phase zum Zug. Die zwei Sets mit je 47 und die vier Sets mit je 87 Fragen bleiben unverändert. |
| [Herkunft](https://github.com/AlexDorsten/osh-planspiel-docs/issues/16) | Die Spielhinweise verlinken die [README](../README.md) mit OSHOP, den vier Urhebenden, der [Vorlage auf Zenodo](https://zenodo.org/records/17811561) und deren Lizenz CC BY 4.0. |

## Prüfumfang

- Die Typprüfung, der Build und die Paketprüfung waren erfolgreich. 78 TypeScript-, 41 Python- und 6 Ruby-Tests bestanden.
- Der Chromium-Prüfstand verwendete das gebaute Plugin mit simulierten BBB-Rollen und Ereignissen. Geprüft wurden alle sechs Ansichten auf großer Fläche und mit Touch-Eingabe bei 390 × 785 CSS-Pixeln, der Wechsel der aktiven Person, Legende, Kartenlesen und Phasenzoom. Zusätzliche Stichproben erfolgten bei 320 × 498 und 844 × 390.
- Die Raumkonfiguration wurde nach der Umschaltung erneut ausgelesen. Manifest, Releaseangaben, JavaScript und Integritätswert wurden über HTTPS geprüft. Der Speicherdienst bleibt bei pilot.16.
- Diese Prüfung deckt keine vollständige Partie in einer neu gestarteten BBB-Konferenz auf echten iOS- und Android-Geräten ab. Für die Abnahme dort auch Kamera, Bildschirmtastatur und Wiederverbindung prüfen.

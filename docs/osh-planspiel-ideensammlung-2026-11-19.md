# Ideensammlung für alle – pilot.15

Stand: **19. November 2026** · Umsetzung von [Issue #19](https://github.com/AlexDorsten/osh-planspiel-docs/issues/19) · **in beiden BBB-Räumen aktiviert; neue Leseansicht nativ geprüft**. Beide echten Konferenzen haben pilot.15 geladen. Die erweiterten lokalen Prüfungen und die Grenzen der Live-Prüfung stehen unten.

## Bedienung und Rechte

Vor dem Spielstart sehen Konferenzmitglieder ohne Präsentationsrecht unter „Eure Ideensammlung“ alle gespeicherten Titel ihres Raums. Ein Klick öffnet die vollständige Beschreibung. So können alle Ideen lesen und gemeinsam besprechen, bevor die Spielleitung eine Idee auswählt und das Spiel startet.

| Aktion | Konferenzmitglied | Spielleitung mit BBB-Präsentationsrecht |
| --- | --- | --- |
| Gespeicherte Titel und Beschreibungen lesen | Ja, im eigenen Raum | Ja |
| Unabhängig durch die Sammlung blättern | Ja; Auswahl bleibt lokal | Ja, im Vorbereitungsformular |
| Ideen anlegen, speichern oder löschen | Nein | Ja |
| Spielidee festlegen und Spiel starten | Nein | Ja |

Die Auswahl eines Titels verändert weder die Auswahl der Spielleitung noch den gemeinsamen Spielstand. Es gibt keine Abstimmung oder synchronisierte Vorschau. Ungespeicherte Entwürfe bleiben im Bearbeitungsformular der Spielleitung. Beim Spielstart werden Titel und Beschreibung wie bisher als Kopie in die Partie übernommen.

Gespeicherte Änderungen werden bei sichtbarem Dokument alle fünf Sekunden abgefragt. „Ideen aktualisieren“ lädt sofort neu; beim Zurückkehren in ein verborgenes Browserfenster wird ebenfalls aktualisiert. Später Beigetretene laden den aktuellen Bestand. Gelöschte Auswahlen fallen auf die erste verbliebene Idee zurück; eine leere Sammlung erhält einen verständlichen Hinweis. Die letzte gelöschte Beispielidee wird nicht erneut angelegt.

Vorübergehende Ladefehler lassen den letzten Stand sichtbar und kennzeichnen ihn ausdrücklich. Bei verweigertem Zugriff (401/403) wird die Sammlung entfernt. Nach dem Spielstart wechselt die Oberfläche automatisch zum Spielfeld. Ein Rollenwechsel tauscht Leseansicht und Bearbeitungsformular entsprechend dem aktuellen Präsentationsrecht.

## Technische Umsetzung

- `src/idea-browser.tsx` ergänzt die Leseansicht mit eigener Auswahl, Ladezustand, Fehleranzeige und Aktualisierung. Aufräumen beim Entfernen der Ansicht verhindert spätere Zustandsänderungen durch alte Antworten. Gleichzeitige Abrufe derselben Ansicht werden unterbunden.
- `src/app.tsx` verwendet diese Ansicht vor dem Spielstart für Personen ohne Präsentationsrecht. Die Darstellung funktioniert in einem breiten Bereich und untereinander auf schmalen Bildschirmen.
- `server/ideas.py` erlaubt `list` für aktuell angemeldete Mitglieder des authentifizierten BBB-Raums. `save` und `delete` verlangen weiterhin Präsentatorrechte. Sitzungstoken, Cookie, Herkunft, Online-Status, Meetingkennung und Raumzuordnung bleiben erforderlich. Vom Browser mitgesendete Raumkennungen können diese Zuordnung nicht überschreiben.
- `src/ideas.ts` unterscheidet Fehlermeldungen für Lesen und Schreiben. Es gibt keinen öffentlichen oder anonymen Katalogendpunkt.
- Datendatei und Schema bleiben unverändert. Ereignisprotokoll 4, Unterstützung für Historien 2/3 und JSON-Exportformat 3 bleiben erhalten. Bibliotheksabfragen und die Auswahl einer Vorschau erzeugen keine BBB-Spielereignisse.

## Ausgeführte Prüfungen

| Prüfung | Ergebnis |
| --- | --- |
| Typprüfung und TypeScript | Erfolgreich; 59 Tests bestanden |
| Python | 31 Tests bestanden: neun Speicher-/HTTP-Tests, sieben Installer-, sieben Dienstupdate- und acht Zwei-Raum-Updatetests |
| Ruby | Sechs Tests, 26 Assertions, keine Fehler |
| Build und Paket | Erfolgreich; zwölf statische Dateien und fünf Paketprüfsummen bestätigt |
| Serverkompatibilität, nur lesend | Installierter Dienstcode, Erstvorlage und systemd-Unit stimmen mit dem erwarteten Vorgänger überein; keine zusätzlichen systemd-Overrides |

Der lokale Browserprüfstand verwendet den echten Ideen-HTTP-Dienst mit simulierter BBB-Authentifizierung und simuliertem SDK-Transport. Mit mehreren Clients und zwei getrennten Testräumen wurden geprüft:

1. Titel und mehrzeilige Beschreibung ohne Bearbeitungs- oder Startrechte lesen; gespeicherte neue Ideen und Änderungen automatisch erhalten.
2. Später beitreten, unabhängig auswählen, ungespeicherte Leitungsentwürfe ausgeblendet lassen und keine Spielereignisse durch Lesen erzeugen.
3. Ausgewählte Idee löschen, letzte Idee löschen, leeren Bestand nach Neuladen erhalten und den Bestand des anderen Raums unverändert sehen.
4. Vorübergehenden Serverfehler mit gekennzeichnetem altem Stand anzeigen; bei verweigertem Zugriff leeren und nach erfolgreichem Abruf wieder anzeigen.
5. Präsentationsrecht wechseln, mit der neuen Spielleitung eine Idee speichern und starten; andere Clients wechseln automatisch zum Spielfeld mit der richtigen Titel-/Beschreibungskopie.
6. Darstellung bei 1200 und 390 Pixeln ansehen; die schmale Ansicht hat keine horizontale Überbreite.

Die Dienstupdatetests prüfen unter anderem den unveränderten Ideenbestand samt Raumzuordnungen, wiederholtes Anwenden ohne weiteren Neustart, Rückweg, Wiederherstellung nach fehlgeschlagenem Neustart und Ablehnung unerwarteter Dateien oder Unit-Overrides. Der gemeinsame Updater aktiviert keine Raumänderung, wenn das Dienstupdate scheitert.

Diese lokalen Prüfungen wurden anschließend um die folgende gezielte native BBB-Prüfung ergänzt. Die native Teilnehmerprüfung von pilot.14 bleibt im [zugehörigen Prüfblatt](osh-planspiel-teilnehmerwechsel-2026-11-19.md) dokumentiert.

## Native BBB-Prüfung am 19. November 2026

Die erste Nutzerrückmeldung nach der lokalen Umsetzung betraf noch den alten Serverstand: pilot.14 wurde ausgeliefert, der pilot.15-Pfad lieferte HTTP 404, und der Ideen-Dienst besaß noch ausschließlich Präsentator-Leserechte. Nach ausdrücklicher Freigabe wurden Plugin und Ideen-Dienst gemeinsam aktualisiert. Der Aktivierungsbericht bestätigt beide Raumverweise, unveränderte Ideen durch den Updater und ausschließlich den Neustart des Ideen-Dienstes. Alle zwölf Dateien stimmen über HTTPS mit dem freigegebenen Release überein.

Mit getrennten, gekennzeichneten Testclients und echter BBB-Authentifizierung wurde anschließend geprüft:

- In beiden Räumen lädt pilot.15; Teilnehmer ohne Präsentationsrecht sehen vor dem Start sechs gespeicherte Titel und die zugehörigen Beschreibungen, ohne Bearbeitungsfelder.
- Im zweiten Raum wurden alle sechs Beschreibungen durch unabhängige Auswahl aufgerufen. Der später beigetretene Leseclient erhielt den aktuellen Bestand.
- Zwei automatische Ideenabrufe im ersten Teilnehmerclient lieferten HTTP 200. Im zweiten Raum erschien eine ausdrücklich temporäre Testidee nach dem Speichern automatisch samt mehrzeiliger Beschreibung. Gespeicherte Textänderungen erschienen ebenfalls automatisch; ein noch ungespeicherter Entwurf wurde nicht angezeigt.
- Der erste Raum enthielt die Testidee auch nach einem frischen Abruf nicht. Die Testclients der beiden Räume verwenden getrennte Sitzungen.
- Nach Neuladen und Schließen des BBB-Audiodialogs waren alle sechs ursprünglichen Ideen wieder auswählbar. Der Client ohne Präsentationsrecht blieb ohne Bearbeitungsfelder; manuelles Aktualisieren lieferte HTTP 200.
- Die temporäre Testidee wurde wieder gelöscht und verschwand auch beim Teilnehmer. Der SHA-256-Vergleich über die ursprünglichen Ideenobjekte vor und nach dem Test war identisch. Die Raumrevision erhöhte sich durch die Test-Schreibvorgänge; eine bytegleiche gesamte Speicherdatei wird nicht behauptet.
- Alle drei Testclients verließen die Konferenzen regulär. Es wurde keine Konferenz für andere beendet und kein Spiel gestartet.

Damit ist der gemeldete fehlende Lesezugriff behoben. Die Prüfung deckt keine vollständige BBB-Abnahme ab: Medien und Präsentationsauslieferung wurden nicht abgenommen; in den BBB-Logs waren 406-/CORS- und Clientfehler vorhanden. Die Ideenabrufe und die geprüften Planspielfunktionen waren erfolgreich. Kontrollierter Rollenwechsel, absichtlich verweigerter Zugriff, Dienstfehler und leere Sammlung bleiben für pilot.15 lokal geprüft, aber nicht Teil dieser nativen Prüfung. Screenshots, Rohlogs und konkrete Serverangaben bleiben in der privaten Arbeitskopie.

## Aktivierung und Rückweg

Ein reines Plugin-Update reicht nicht: Der bisherige Ideen-Dienst erlaubt Lesen nur mit Präsentationsrecht. Das vorbereitete Paket enthält deshalb den Dienstupdater `update-ideas.py`; der gemeinsame `update-rooms.py` bindet ihn bereits ein. `install-ideas.py` bleibt für die Erstinstallation vorgesehen und darf nicht die vorhandene Zwei-Raum-Konfiguration ersetzen.

Die folgenden Pfade und Raumbezeichnungen sind anonymisierte Beispiele. Die Anwendungsarbeitskopie liefert das Paket unter `apps/osh-planspiel/output/releases/0.1.0-pilot.15/`. Das Paket wurde übertragen; alle fünf Prüfsummen stimmten auch auf dem Server. Der Betreiber führte anschließend den Aufruf `apply` mit interaktiver sudo-Anmeldung aus.

Ausgeführter Aktivierungsweg (für die bestehende, freigegebene Installation):

```sh
cd /srv/osh-planspiel-example/osh-planspiel-ideensammlung-20261119
sha256sum -c SHA256SUMS
sudo python3 -I update-rooms.py check
sudo python3 -I update-rooms.py apply
```

`check` prüft beide Raumidentitäten und Ideen-Zuordnungen, SDK, bekannten Dienstcode, systemd-Unit ohne zusätzliche Overrides, Proxy und Health-Endpunkt. Es aktiviert keine Änderungen. Der Updater ist an die bekannte Installation gebunden; eine andere Instanz benötigt einen eigenen geprüften Adapter.

`apply` stellt die statischen Dateien unter dem neuen Versionspfad bereit und prüft sie über HTTPS. Danach installiert es den neuen Ideen-Code in einem eigenen Versionsverzeichnis, wechselt die systemd-Unit und startet ausschließlich `osh-planspiel-ideas.service` neu. Die Health-Antwort bestätigt `readAccess: meeting-members` und `writeAccess: presenter`. Konfiguration, Raumzuordnungen, Nginx-Datei und gespeicherte Ideen bleiben erhalten. Während des kurzen Dienstneustarts können Ideenabrufe vorübergehend fehlschlagen.

Erst nach erfolgreichem Dienstupdate werden beide Raumverweise gemeinsam in einer Datenbanktransaktion auf pilot.15 gesetzt und zurückgelesen. Andere Plugins bleiben erhalten. BBB, Greenlight und Nginx werden nicht neu gestartet; laufende Konferenzen werden nicht beendet. Die neue Plugin-Version wird beim nächsten Konferenzbeginn geladen.

Der bestehende Bericht `osh-planspiel-card-update.json` nennt Dienstwechsel und Raumresultate. Das Journal enthält vorherige Raumwerte, die gesicherte Unit und getrennte Ergebnisse für Dienst- und Raumänderung. Diese Schritte bilden **keine gemeinsame Transaktion**: Scheitert die Raumänderung nach erfolgreichem Dienstwechsel, kann der mit pilot.14 kompatible neue Dienst bereits laufen. Eine erneute Ausführung erkennt ihn und benötigt keinen weiteren Dienstneustart. Bei fehlgeschlagenem Dienstneustart versucht der Updater, die vorherige Unit samt Dienst wiederherzustellen; scheitert auch das, verweist er auf das Journal.

Der Rückweg lautet:

```sh
sudo python3 -I update-rooms.py rollback
```

Er prüft die archivierten Hashes und HTTPS-Dateien von pilot.14, stellt zuerst beide Raumverweise zurück und anschließend den vorherigen Ideen-Dienst wieder her. Neu gespeicherte Ideen bleiben erhalten. Bereits laufende pilot.15-Konferenzen behalten ihr Plugin; nach dem Dienstrückweg kann dort die Leseansicht ohne Präsentationsrecht nicht mehr laden. Den Rückweg deshalb mit einem regulären Konferenzneubeginn abstimmen.

[Bedienung](osh-planspiel-bedienungsanleitung-online.md) · [Implementierungs-How-to](osh-planspiel-implementierung-howto.md) · [Quellstand und Prüfsummen](quellstand-und-pruefungen.md)

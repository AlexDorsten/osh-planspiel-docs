# Quellstand und Prüfungen

**13. Dezember 2026 · 0.1.0-pilot.20** · SDK **1.0.0-beta.3**, Ereignisprotokoll **5**, Export **4**, Import **3/4**. [Prüfprotokoll und mobile Ansichten](osh-planspiel-pilot20.md).

## Geprüfte Dateien von pilot.20

| Datei | SHA-256 |
| --- | --- |
| `manifest.json` | `0bd870cdd503aaa8eb9101ae972c4f6fbd9a36a32cfde0d82149ca915fb4cebc` |
| `OshPlanspielPlugin.js` | `6f165b6ba1b436cdeb86e52c2372dde7a7b62b1b4f1edda611e4f9c5a4359bd4` |
| `release.json` | `b9805bd9695f1b1aaa3794de8bf55337629562c4fa10145ac75cd759bc6ffe8f` |
| `osh-planspiel-0.1.0-pilot.20.tar.gz` | `1531cadcb4d8fa4fe6c22fbfc5675f897a52b1ec5324280a1de698322477b9ef` |
| `update-rooms.py` | `11c861fe543b0bae1c3e42399346aeb901868769efb732899654a22fbf6faf41` |

Diese Prüfsummen identifizieren den gebauten Stand. Die Aktivierung in einem Raum muss getrennt über Manifest und geladene Version geprüft werden.

## Archiv der Prüfungen vom 19. November 2026 · pilot.17

Die Anwendungsarbeitskopie hat keine eigene Git-Revision. Die SHA-256-Werte bezeichnen die geprüften Quellen relativ zu `apps/osh-planspiel/`; ausführbare Quellen und Installationspakete liegen außerhalb dieses Dokumentationsrepos. Die Umsetzung von #20 ist lokal als Quellsicherung und verifizierter Patch gegen pilot.15 festgehalten; die Oberflächenkorrektur erhält eine eigene Sicherung gegen pilot.16.

| Datei | SHA-256 |
| --- | --- |
| `package.json` | `8a96bee9e96b9bc13f1524b7edacda13dfd7a405f9c54d62fe6b9e1bdfdd6fce` |
| `package-lock.json` | `bd1f39d32b8a5f72c69bafdeb0d6c86425483040a4b9fdc729a575bfe75e86f3` |
| `src/plugin.tsx` | `33d4ec8de638b5b350e67eedd642600294dc4c08c1b7dd689bccac2d75d088b7` |
| `src/model.ts` | `aee5ef161788bfc05797acebeaa4b5f49bc5992d4f18058d176208d8ce8c21c0` |
| `src/store.ts` | `12f6c5f0d8ec68fb36099ee8d0dc0723dfb750540105d87e03ef877bd310cb52` |
| `src/participants.ts` | `f8034f8085a9ed95d88ba25930568d11b5ad498e2416475e7204994afe61fa00` |
| `src/random.ts` | `b6cee0a1db69749c07fb033e83b13ad9a1205912474ea3c5570eb2e6f47b8217` |
| `src/app.tsx` | `550eb853867abb6691f2a527753e6f360ac22a89eb44028f72f4b5bf2ad1dc62` |
| `src/board.tsx` | `b9550fadd8e64654c101260ae819a3de7f64d4638e24ed317a10f989452750c4` |
| `src/board-geometry.ts` | `1bf04de137d581bf171db737caf1a185d34a45217d351c8ad6e7f44e399ad4ef` |
| `src/bitmap-geometry.ts` | `411e1f0d4e1ed04a54e8063cfa37d603cec65e6b8ce7316196d1d7348c7d56df` |
| `src/views.ts` | `84396e70603c9acce35855b0ce893802c1471503277ab6c005299e0f5c7b7b95` |
| `src/table-accessories.tsx` | `0affd5bd0eb9e3bd292660f1f4be6f641a575b7a620286661c2019b9278e6121` |
| `src/styles.css` | `32893d069aaf93124bdcf882a48e2b5b4ed5ea953e706027543fc5e35b6dac24` |
| `tests/views.test.ts` | `b233391e7a81bb78322c0e86e63475ed867cd1eedbe0d61411e8a8c6482fd318` |
| `scripts/build.mjs` | `d8f0cb2351452c80eec65894ee163f76aa80c5cc5537d7f997845fb3cbc51560` |
| `scripts/package.mjs` | `a06e831d8dccd6442fbfff5f073abe3697739065fdbef81bddd256c67e99f12c` |
| `scripts/fixture.mjs` | `3203efb46824a7a8504e1a9355df202e7b0a883d952c2c894365533d9d1e15b1` |
| `deploy/install.py` | `c05a675f98b98f33c3f06c6bb8c71dd367320c9037d42657f36cfdf34e99f78c` |
| `deploy/room.rb` | `b2c7d8079c6872ae17c5e44631d9ba7cc0910271b6226a6b6861c4dde75ad0af` |
| `src/board-contour.ts` | `daf6af43c95acce811fc9307ff2aba17e91643d12379c56a0cc21e090b71dcf0` |
| `src/die.tsx` | `9cccd4848b339dc69405dfb063a2f618287ed713544fb648d28928e56259483e` |
| `tests/die.test.ts` | `eb6f2ae4b6714650cc9ef9273212747c88e9b794b5225ac24598139078f9baf2` |
| `scripts/graphics-review.tsx` | `80ea5c192fc8f713474d4972d538e62df3195325ed76fcf1ab5e87010d6eda84` |
| `content/board.de.json` | `20cd7970429687a9dbd28960dee4d5e403a023cbc7774d3d162bf03b14cc0180` |
| `tests/board-content.test.ts` | `4786bc0783f07a0b126c4e81e1567334bee55cf1c584dfdda957f8bfa39f25f8` |
| `tools/prepare_materials.py` | `e8b3066225bbe308c2225534ab4fadd886d9cf7ce509079ffb760394dbad7c84` |
| `tools/build_board_designs.py` | `8c7b35f684859ba48896681b63ed3e8bc6869c388b451671ae8d78cc339d23e8` |
| `tools/build_player_guide.py` | `a807ee2b6f1df9809c2da2798ec8e0688879a665c67b1797d375c50620a35dfd` |
| `designs/boards-3d/3d-tischmodell.png` | `dece99a78f769044d8f2de5abf9074641462b1b1973c3a38e0a566f2f7585cfb` |
| `designs/boards-3d/3d-werkstatt.png` | `d69c8605624929d46a293b23fecc9dff9d39eb084ce444caa7dbab40c6e74a99` |
| `designs/boards-3d/3d-spiellandschaft.png` | `57d74e3d35f321ad2c1c31591a03d013be915280fe91e8ce5bc9b7690472db35` |
| `designs/boards-v1/spielplan-klar.svg` | `5b24eaae531f897ede85c98f19a6fa7c33eb7dc3dc55f2628c8c201767c517ac` |
| `designs/boards-v1/spielplan-werkstatt.svg` | `544ad5e55e4f627b30a5f96c4accf2f3fff66b3550f1501167876be56b7551da` |
| `designs/boards-v1/spielplan-dialog.svg` | `8e2d5677f9c3e4d1578ee6c6cc702c1d7a52654620c786b49ce3bd9ae768cc5d` |
| `designs/boards-3d/verteilung-imagegen-prompts.json` | `6f04849684b2f036ca0a822ed25e5cbbf352eaef8edf1ac08a3952d3b1cc8594` |
| `designs/boards-3d/bitmap-verteilung-qa-pilot10.md` | `29f3cd103c41741c46ac2e1dbcaf055c258c773d0388bf808e895ec121253f97` |
| `designs/boards-3d/bitmap-verteilung-qa-pilot10.json` | `75e3123d5672a9a239fabb552911bb9eaec02b6728ae7fb3623dad4ca01ae713` |
| `src/ideas.ts` | `b5f809adce677e5ec2392ba5f3f5a9e33690fc76dc9e27465316598667ebfb68` |
| `src/idea-editor.tsx` | `5840da52c4d1b66d640c35fef06cf60e4f81fa2ffc9f7ba6784dfc2fde2e4e7a` |
| `content/default-idea.de.json` | `b8a01abed3c25b5b68584ba0a4bad78d69faffd6d8e72f6f02a4ddfd93d43c15` |
| `server/ideas.py` | `4f526269d644068df1ae207f0618e5dee48559260d0af64bbccf73775e7bd005` |
| `deploy/install-ideas.py` | `f4feec9239dd83ff3a036b59e93ddf82a1cf6c06c4fdb903ca8f91047542661e` |
| `deploy/ideas-config.json` | `e3ee1d74a691542b734aa7f1a0e6c81461d36f5b7bc770ec6355ba2eb6d39ff0` |
| `deploy/osh-planspiel-ideas.service` | `bc8a37363d57da45e140cf82e1d7d70c79c2b11fa19b07314cb5e7b8d067f800` |
| `deploy/osh-planspiel-ideas.nginx` | `97b2d05549d337833fbc04026ecd7d72fb5b4e8eae2cc723e9265757821b4f3e` |
| `tests/ideas.test.ts` | `258e715693693035b75cf8b60c88563adf1039f3d747821030e6ed9c1db34060` |
| `tests/ideas_test.py` | `4b1428c779cf3b6f8c2708a6bdc153d834a457327165fc0936f54b39a565a769` |
| `tests/install_test.py` | `2658d44f691e6778bd6f9ba0fc25ed77306def181ab36c03901b2ace31dd45ed` |
| `src/card-sets.ts` | `7e7e93fd72c69ff1bab431a38f9075dd087f5551aa7526464499eb85ef94c015` |
| `content/personalized/modular-openshelf-v1.de.json` | `7a80d04cc16cb7d227190f7d9b78bfdea28a1cec33d2f2bfaee78c15c551124f` |
| `content/personalized/uniprokit-maxi-v1.de.json` | `652a60024ebc3263a1279401760ba3795a8421f043a861539b68de82e9294058` |
| `tests/card-sets.test.ts` | `1fcbb3c31e155c9e028e20cc161aaa0b0b533cd124db480be42fb43f518cd71a` |
| `deploy/update-rooms.py` | `2b5c2fd4d12851f44452bf81c779a7df2679bd34eac38fe65e4c0571523c3c8d` |
| `deploy/update-rooms.rb` | `fe4bc2c033b0ffa3b4b3186e7b44e9b1b0a598f67387b99760080a8e554b4e44` |
| `deploy/read-ideas-for-cards.py` | `fa74c0fa3a718a762a0bb6d6a77cdd469569edf363bb28e042d034c03c46bac2` |
| `tests/update_rooms_test.py` | `031f1ee8d65ade709b5d8e8418ebef9995dd453b527eb528d0835d2c553dd6bb` |
| `tests/update_rooms_test.rb` | `8dea444b4f8d7e95c5ae293c32b59a214764b5e2f948b458c4bc01b15fd65da2` |
| `content/personalized/usb-c-werkzeug-akku-v1.de.json` | `c8f5fc5fe8e2c0afa19225c184169b18c0656ee29945709d56117288d456b1e5` |
| `content/personalized/kindergarten-laubkompost-v1.de.json` | `b767f9a4323f708c3ca6a8333c285a176533a204189c9d5f0ed349130f6f2405` |
| `content/personalized/oseg-ideenplattform-v1.de.json` | `d096f75643e73a8b6e77ca3d7fafa9ce1216a0dab0f925a1b23c8d022f155dde` |
| `content/personalized/unidockit-v1.de.json` | `aceb15c7743e345d2b557210a2ca6dffd6c8bbce2dcaa86bd1bd8c58b1a89836` |
| `src/idea-browser.tsx` | `8cf179053df08eaf9c953631c3cd52cabeecb20b6275675791f1d387c2a85ed3` |
| `src/player-manager.tsx` | `5de6b99fd0be682f3f32747271b9fdb42418aea037149b57a138f8c6abe71f7e` |
| `deploy/update-ideas.py` | `69d783f7a4018f420806fdf766ae33902e23a7aa969f065a935754a35191a2d4` |
| `tests/update_ideas_test.py` | `97ebd0e0dfc3b1c755ba6d8c7eda1faa09a9f8909f67485b8a1af6a1770f5dfa` |
| `src/game-storage.ts` | `9373bcf69d6218e23a21cc26f8f7a2910f3deb85eb6b0d707fa68cf5eb22d653` |
| `src/game-resume.tsx` | `23c730d4ba27647557a0db18c7b29f34ccae3da6eebb642a06c8ee07a409151d` |
| `tests/game-storage.test.ts` | `af2ae1a7c8d54cc15751791c92071cdaa564b716265b488fb96f0ab0db24e3d9` |
| `tests/games_test.py` | `e41d5bc8d5888587a75eefd492be32e90dbc014f3b037aeb97962810012d1095` |

## Ausgeführte Prüfungen

| Prüfung | Ergebnis |
| --- | --- |
| `npm run typecheck` | erfolgreich |
| TypeScript | 66 Tests bestanden, einschließlich Wiederaufnahme, Kartenintegrität, Import und Speicherung |
| Python | 40 Tests bestanden: neun Ideen-, sieben Spielspeicher-/HTTP-, sieben Installer-, acht Dienstupdate- und neun Raumupdateprüfungen |
| Ruby | sechs Tests, 26 Assertions, keine Fehler |
| Build / Paket | erfolgreich; zwölf statische Dateien, fünf Paketprüfsummen bestätigt; Archiv pilot.16 unverändert; Speicherinstaller identisch zu pilot.16 |
| Browser | Spielstart und Nummer, späterer Teilnehmer, Wiederaufnahme in neuer Konferenz mit neuen Kennungen, pausierte Plätze, offene Frage, exakt erhaltener Spielzustand, Sperrung alter Konferenz, Neuladen, unbekannte Nummer und Import 3/4 geprüft |
| Darstellung | Neun Layoutfälle: drei Farbschemata × 390/800/1600 Pixel, gleiche Kanten und Breiten, Pfeil und Beschriftung sichtbar, Enter/Leertaste erfolgreich |
| Abschlussprüfung pilot.17 | 27 Zustandsprüfungen bestanden: Wiederaufnahme im zweiten Raum, neue Kennungen, Leitungswechsel, Import 3/4, abwesendes Team, Fazitaufnahme, Speicherfehler/Wiederholung und Raumtrennung. [Prüfnachweis](osh-planspiel-abnahme-2026-11-19.md). Speicherstand zusätzlich über zwei getrennte Python-Prozesse exakt erhalten. |
| Native BBB-Prüfung pilot.16 | beide Versionen geladen; Nummer, Speicherung, späterer Client und Wiederaufnahme in neuem Meeting in Beispielraum A geprüft |

## Paketprüfsummen

Paketverzeichnis: `apps/osh-planspiel/output/releases/0.1.0-pilot.17/`.

```text
5e50685e6d1cb49359c113bd32180b73dc15c3d1c5a42bef20df40eb62bf5f23  install-pilot.py
6f254860a90e233e80a5bf225dd52e885a4118615d65ff379a4590194e1f9ae3  install-ideas.py
c438986c92ec322cd5f0579eabd1cc0d0129d99c15d7e8022927fb48459b8bcc  update-ideas.py
12be8ea417f7087db5f30f71ae4fbb534da54227ab92c625f0210a08297898eb  update-rooms.py
145d8831a7a7da95406182aec7bcb4927a847d6e8d25705a9413097d73b2a71d  osh-planspiel-0.1.0-pilot.17.tar.gz
```

Der Browserprüfstand verwendet den echten lokalen Speicherdienst mit simulierter BBB-Authentifizierung und simuliertem SDK-Transport. Er ersetzt keine native BBB-Abnahme. Die öffentliche Dokumentation enthält keine rohen Konferenzprotokolle.

[Spielnummer: Funktion, Prüfungen und Updatepfad](osh-planspiel-spielnummer-2026-11-19.md) · [Native Ideenprüfung pilot.15](osh-planspiel-ideensammlung-2026-11-19.md#native-bbb-prüfung-am-19-november-2026) · [Stand und Abnahme](stand-und-abnahme.md).

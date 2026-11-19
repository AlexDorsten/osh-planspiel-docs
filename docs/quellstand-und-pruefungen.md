# Quellstand und Prüfungen

Stand: **19. November 2026** · lokal und gezielt nativ geprüfte App **0.1.0-pilot.15**, SDK **1.0.0-beta.3**, Ereignisprotokoll **4** (Historien 2/3 lesbar), JSON-Exportformat **3**. pilot.15 ist in beiden Räumen aktiviert und in echten BBB-Clients geladen; der Ideen-Dienst unterstützt Lesen für angemeldete Raumteilnehmende.

Die Anwendungsarbeitskopie hat keine eigene Git-Revision. Die SHA-256-Werte bezeichnen die geprüften Quellen relativ zu `apps/osh-planspiel/`; ausführbare Quellen und Installationspakete liegen außerhalb dieses Dokumentationsrepos. Die Umsetzung von #19 ist zusätzlich lokal als Quellsicherung und Patch gegen pilot.14 festgehalten.

| Datei | SHA-256 |
| --- | --- |
| `package.json` | `0263205e38f1cf0fd8a1f3514c82629c6a690ac0882b0f50fb398d80a64f4456` |
| `package-lock.json` | `e822e67d349df55913e01ac507b53e2822e98038fd3fcfe3332d612397d3e43b` |
| `src/plugin.tsx` | `bcb01c68318e157ab8ed80af1fa11590ade8cc6d8f533ca54bdae017b8b36d1b` |
| `src/model.ts` | `894c1f43908a9f2090e757e4e9483fefc12b92adadefd47b84639b56a1c10094` |
| `src/store.ts` | `4203fe0b85d459deb0145519e54bb8b179ff01109ec6029471cf2d9baa06fa97` |
| `src/participants.ts` | `f8034f8085a9ed95d88ba25930568d11b5ad498e2416475e7204994afe61fa00` |
| `src/random.ts` | `b6cee0a1db69749c07fb033e83b13ad9a1205912474ea3c5570eb2e6f47b8217` |
| `src/app.tsx` | `b2c6955c0fa0f215f997cd2b192536bded81bfb0d40b84c568096da69ba14281` |
| `src/board.tsx` | `b9550fadd8e64654c101260ae819a3de7f64d4638e24ed317a10f989452750c4` |
| `src/board-geometry.ts` | `1bf04de137d581bf171db737caf1a185d34a45217d351c8ad6e7f44e399ad4ef` |
| `src/bitmap-geometry.ts` | `411e1f0d4e1ed04a54e8063cfa37d603cec65e6b8ce7316196d1d7348c7d56df` |
| `src/views.ts` | `84396e70603c9acce35855b0ce893802c1471503277ab6c005299e0f5c7b7b95` |
| `src/table-accessories.tsx` | `0affd5bd0eb9e3bd292660f1f4be6f641a575b7a620286661c2019b9278e6121` |
| `src/styles.css` | `e7a282e7d966b47af959755eccb29e0957098617e346eaa5a62bc154924a2bf1` |
| `tests/views.test.ts` | `b233391e7a81bb78322c0e86e63475ed867cd1eedbe0d61411e8a8c6482fd318` |
| `scripts/build.mjs` | `f8ac9266bae892c6203152874f20d72bf570c963fb7cbde4c58f5404ccade2d9` |
| `scripts/package.mjs` | `248d71f941df5bb643b26e753ac686c9ade254a64193df1dd8c8d0f53a4039bf` |
| `scripts/fixture.mjs` | `fba9da3da01126eaeea91240e00bc16aa24c5187e0191ac245a64ae197d7e348` |
| `deploy/install.py` | `212616015e816fd12bfc135ad2e5aaaa0ec3f05007993d3d53fbcc11c6224e2c` |
| `deploy/room.rb` | `6600833f659caa044fbc9c4deabdadd69921ba3698c34a9afdde4297e7a00069` |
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
| `server/ideas.py` | `89e429318a4e58c86b3ed26751b7f650ff44430aaf116a122ef004fc247cccd8` |
| `deploy/install-ideas.py` | `ae3609647b3a6179ae598aa467c7235f3e8cfb665976ae4e9605898b8b6abb9c` |
| `deploy/ideas-config.json` | `e3ee1d74a691542b734aa7f1a0e6c81461d36f5b7bc770ec6355ba2eb6d39ff0` |
| `deploy/osh-planspiel-ideas.service` | `d6e299943a9bca81519c40e44a45317e8125813a8cd650401c4b37ede8285f7a` |
| `deploy/osh-planspiel-ideas.nginx` | `37208deee609bdc444d7304a0d5ecf212c7439e0ea7255ebaab43f4b2151c31a` |
| `tests/ideas.test.ts` | `258e715693693035b75cf8b60c88563adf1039f3d747821030e6ed9c1db34060` |
| `tests/ideas_test.py` | `4b1428c779cf3b6f8c2708a6bdc153d834a457327165fc0936f54b39a565a769` |
| `tests/install_test.py` | `2e66dcf06f728b8c7f9313ceae6438904e4a635bfcdad4dd9fdcc893154e408a` |
| `src/card-sets.ts` | `7e7e93fd72c69ff1bab431a38f9075dd087f5551aa7526464499eb85ef94c015` |
| `content/personalized/modular-openshelf-v1.de.json` | `7a80d04cc16cb7d227190f7d9b78bfdea28a1cec33d2f2bfaee78c15c551124f` |
| `content/personalized/uniprokit-maxi-v1.de.json` | `652a60024ebc3263a1279401760ba3795a8421f043a861539b68de82e9294058` |
| `tests/card-sets.test.ts` | `1fcbb3c31e155c9e028e20cc161aaa0b0b533cd124db480be42fb43f518cd71a` |
| `deploy/update-rooms.py` | `81a890864858be93d6b30cbe464d60b80667e183c16bd28e71743c2e47625e05` |
| `deploy/update-rooms.rb` | `0d1549e2333ded18a8f1a56327952b8bff45cd175f26f5ea9c92ed2338e0ccb7` |
| `deploy/read-ideas-for-cards.py` | `fa74c0fa3a718a762a0bb6d6a77cdd469569edf363bb28e042d034c03c46bac2` |
| `tests/update_rooms_test.py` | `ba7231a0e064ec2452488be530a46d5ac6b13d9ff3081681cb510909bbf2c483` |
| `tests/update_rooms_test.rb` | `d20038cf5bfe63487fbdfed089cb7ab3012acabb23048511bf0fe356500d9844` |
| `content/personalized/usb-c-werkzeug-akku-v1.de.json` | `c8f5fc5fe8e2c0afa19225c184169b18c0656ee29945709d56117288d456b1e5` |
| `content/personalized/kindergarten-laubkompost-v1.de.json` | `b767f9a4323f708c3ca6a8333c285a176533a204189c9d5f0ed349130f6f2405` |
| `content/personalized/oseg-ideenplattform-v1.de.json` | `d096f75643e73a8b6e77ca3d7fafa9ce1216a0dab0f925a1b23c8d022f155dde` |
| `content/personalized/unidockit-v1.de.json` | `aceb15c7743e345d2b557210a2ca6dffd6c8bbce2dcaa86bd1bd8c58b1a89836` |
| `src/idea-browser.tsx` | `8cf179053df08eaf9c953631c3cd52cabeecb20b6275675791f1d387c2a85ed3` |
| `src/player-manager.tsx` | `5de6b99fd0be682f3f32747271b9fdb42418aea037149b57a138f8c6abe71f7e` |
| `deploy/update-ideas.py` | `787526767417d76581f13443a1875299034b031645dc8b9ff43b3c2d53f82c57` |
| `tests/update_ideas_test.py` | `0a5f37020bca4bb35d1fc7a4df4fd6a19bf0d53bbe1a8e2cec158eec47612acc` |

## Ausgeführte Prüfungen

| Prüfung | Ergebnis |
| --- | --- |
| `npm run typecheck` | erfolgreich |
| TypeScript-Tests | 59 bestanden |
| Ideen-Dienst Python | neun Tests bestanden, einschließlich Leserechten, Schreibschutz und Raumtrennung |
| Installer Python | sieben Tests bestanden |
| Dienstupdate Python | sieben Tests bestanden, einschließlich Wiederherstellung und Rückweg ohne Zurücksetzen von Ideen |
| Zwei-Raum-Update Python | acht Tests bestanden |
| Zwei-Raum-Plan Ruby | sechs Tests, 26 Assertions, keine Fehler |
| Build / Paket | erfolgreich; zwölf statische Dateien, fünf Paketprüfsummen bestätigt |
| Browser | Leseansicht, gespeicherte Änderungen, unabhängige Auswahl, späterer Beitritt, Neuladen, Löschen, leere Sammlung, getrennte Räume, Rollenwechsel, Fehlerfälle und Spielstart geprüft |
| Darstellung | Desktop und 390-Pixel-Ansicht visuell geprüft; keine horizontale Überbreite |
| Aktivierung und native Prüfung | Beide Raumverweise, zwölf HTTPS-Dateien, Dienstzustand und Leserechte bestätigt. Leseansicht in beiden Räumen, gespeicherte Änderungen, Raumtrennung, Neuladen und Aufräumen geprüft; [Prüfumfang](osh-planspiel-ideensammlung-2026-11-19.md#native-bbb-prüfung-am-19-november-2026) |
| Serverkompatibilität vor dem Update, nur lesend | Installierter Ideen-Code, Erstvorlage und Unit stimmen mit dem erwarteten Vorgänger überein; keine systemd-Overrides |

## Paketprüfsummen

Paketverzeichnis: `apps/osh-planspiel/output/releases/0.1.0-pilot.15/`.

```text
64a2d806fc629476899a8f9d83ed8fdb3bafeff074dbb7bf30d49cb4895578fb  install-pilot.py
7b0f72f0b0deda3af8e994777c586fcc1c637a565001dc20e337b2d25f0b79fb  install-ideas.py
72c4c7a093a0fb7a374c6df0e554895d017e531cd5eeb8f3ee590a2661667708  update-ideas.py
41b261f707c75f1aa8d4cc6a36b423051dd12258a15a43fd007acf36e6d7d4a2  update-rooms.py
98ee2616226585fae8d1e4d0b5cd92558ab76120a239509276c2fcdbf1b43a98  osh-planspiel-0.1.0-pilot.15.tar.gz
```

Der Browserprüfstand verwendet den echten lokalen Ideen-Dienst mit simulierter BBB-Authentifizierung und simuliertem SDK-Transport. Er ersetzt keine native BBB-Abnahme. Die öffentliche Dokumentation enthält keine rohen Konferenzprotokolle.

[Funktion, Prüfungen und Updatepfad](osh-planspiel-ideensammlung-2026-11-19.md) · [Native Teilnehmerprüfung pilot.14](osh-planspiel-teilnehmerwechsel-2026-11-19.md#native-bbb-prüfung-am-19-november-2026) · [Stand und Abnahme](stand-und-abnahme.md).

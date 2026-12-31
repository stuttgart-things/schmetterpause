# Changelog

## [0.26.1](https://github.com/stuttgart-things/schmetterpause/compare/v0.26.0...v0.26.1) (2026-12-31)


### Bug Fixes

* **dagger:** pin module dependencies to fix otel import cycle ([#400](https://github.com/stuttgart-things/schmetterpause/issues/400)) ([e181616](https://github.com/stuttgart-things/schmetterpause/commit/e1816163b6051254a51dcde162eea012fd2d3b27))
* **deps:** update x/net to v0.64.0 and the kcl module to v1.0.1 ([#406](https://github.com/stuttgart-things/schmetterpause/issues/406)) ([a35bc87](https://github.com/stuttgart-things/schmetterpause/commit/a35bc870bbfaae1edda2438a49b6e4881a1b5b05))

## [0.26.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.25.0...v0.26.0) (2026-11-21)


### Features

* **kiosk:** count a match point by point at the kiosk ([#396](https://github.com/stuttgart-things/schmetterpause/issues/396)) ([e51fe64](https://github.com/stuttgart-things/schmetterpause/commit/e51fe64babf98ebfbd774723b5532ea9c3ee8c21))
* **tournament:** allow sixteen players in an unrated tournament ([#394](https://github.com/stuttgart-things/schmetterpause/issues/394)) ([fd779e6](https://github.com/stuttgart-things/schmetterpause/commit/fd779e6da66f08a78f990ea08456ef6b9d6b8e74))

## [0.25.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.24.0...v0.25.0) (2026-11-18)


### Features

* **api:** serve GET /api/statistics behind SP_STATISTICS_TOKEN ([100a29a](https://github.com/stuttgart-things/schmetterpause/commit/100a29a90cc60d950424ef309bc60b6ae4f0bc95))
* **kcl:** add statisticsEnabled for SP_STATISTICS_TOKEN ([5449c14](https://github.com/stuttgart-things/schmetterpause/commit/5449c14b2ba9cbfc492aa390e86f566f569f0684))
* **stats:** add Since and MostWins for a window of matches ([2fef228](https://github.com/stuttgart-things/schmetterpause/commit/2fef2288bd132cf80643d7ae79311d645e85ffda))

## [0.24.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.23.0...v0.24.0) (2026-11-16)


### Features

* **avatar:** add Hank avatar with sthings-style racket grip ([#388](https://github.com/stuttgart-things/schmetterpause/issues/388)) ([73594b0](https://github.com/stuttgart-things/schmetterpause/commit/73594b0b5612a4e23aa282bae6866eb957d59143))

## [0.23.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.22.0...v0.23.0) (2026-11-11)


### Features

* **avatar:** offer lowercase blecki with a selectable ball colour ([#383](https://github.com/stuttgart-things/schmetterpause/issues/383)) ([8a7c1c1](https://github.com/stuttgart-things/schmetterpause/commit/8a7c1c18233994151ae6747ea9035a7669159530))

## [0.22.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.21.0...v0.22.0) (2026-11-11)


### Features

* **avatar:** offer Blecki with jewellery alongside sthings ([#381](https://github.com/stuttgart-things/schmetterpause/issues/381)) ([784dc44](https://github.com/stuttgart-things/schmetterpause/commit/784dc44c498e796bffb44c2fca33b5edc50741fa))


### Bug Fixes

* **deps:** update module github.com/jackc/pgx/v5 to v5.12.0 ([#372](https://github.com/stuttgart-things/schmetterpause/issues/372)) ([eea8053](https://github.com/stuttgart-things/schmetterpause/commit/eea8053ccb4e37c7b38ea1bf200ce52a3086ccff))

## [0.21.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.20.0...v0.21.0) (2026-10-28)


### Features

* **avatar:** serve the figures as GIF for the LED panel ([#368](https://github.com/stuttgart-things/schmetterpause/issues/368)) ([4840e0e](https://github.com/stuttgart-things/schmetterpause/commit/4840e0e0da3e575a2209b5a0bbfee0811f1a1c22))
* **seed:** dress the players who have no figure ([#365](https://github.com/stuttgart-things/schmetterpause/issues/365)) ([95e15ba](https://github.com/stuttgart-things/schmetterpause/commit/95e15ba8e1cd6ae6e81dce74a4241f96231859a4))

## [0.20.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.19.0...v0.20.0) (2026-10-27)


### Features

* **avatar:** assemble a player's figure from palettes and parts ([#357](https://github.com/stuttgart-things/schmetterpause/issues/357)) ([937323e](https://github.com/stuttgart-things/schmetterpause/commit/937323e7f36d6a88d5d4c53da31d11399db8dc56))
* **repository:** store player figures and dress the seeded players ([#358](https://github.com/stuttgart-things/schmetterpause/issues/358)) ([930384a](https://github.com/stuttgart-things/schmetterpause/commit/930384a0025b6bf60df50c81efd2b4fa7ef5f258))
* **web:** let players edit their figure on their own profile ([#360](https://github.com/stuttgart-things/schmetterpause/issues/360)) ([71203b0](https://github.com/stuttgart-things/schmetterpause/commit/71203b065bbe0ad590b11c3d4863c7363d4b61c2))
* **web:** show a player's figure beside the heading and serve it as SVG ([#359](https://github.com/stuttgart-things/schmetterpause/issues/359)) ([7524188](https://github.com/stuttgart-things/schmetterpause/commit/752418840a88bccc1c5f330299ce003ce9fe84dc))
* **web:** show the players' figures beside the live score ([#361](https://github.com/stuttgart-things/schmetterpause/issues/361)) ([d1b12ab](https://github.com/stuttgart-things/schmetterpause/commit/d1b12ab7d8aa37d44cc027c342366540484d72c9))


### Refactoring

* **web:** split the mascot into recolourable parts ([#355](https://github.com/stuttgart-things/schmetterpause/issues/355)) ([729a031](https://github.com/stuttgart-things/schmetterpause/commit/729a0318b525c22b9ebffe2a4851be7a5789cb5b))

## [0.19.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.18.0...v0.19.0) (2026-10-25)


### Features

* **api:** take tournament results from the Zählwerk ([#349](https://github.com/stuttgart-things/schmetterpause/issues/349)) ([e7a9a4b](https://github.com/stuttgart-things/schmetterpause/commit/e7a9a4b7e83b3bb98d2775a05a1da81f1c8858a6))

## [0.18.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.17.0...v0.18.0) (2026-10-24)


### Features

* **api:** choose pending or immediate scoring with SP_SCOREBOARD_SETTLE ([#344](https://github.com/stuttgart-things/schmetterpause/issues/344)) ([2b6040d](https://github.com/stuttgart-things/schmetterpause/commit/2b6040d35a8e76e9572e2ac32a172d451b6b0b55))
* **seed:** add a pong fixture with bot players and a Pong observer ([#342](https://github.com/stuttgart-things/schmetterpause/issues/342)) ([1fe980c](https://github.com/stuttgart-things/schmetterpause/commit/1fe980c9b079fa2d142571db8394e176aebb86df))

## [0.17.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.16.0...v0.17.0) (2026-10-14)


### Features

* **api:** accept a result proven by two check-ins instead of an operator ([#328](https://github.com/stuttgart-things/schmetterpause/issues/328)) ([56304ca](https://github.com/stuttgart-things/schmetterpause/commit/56304ca9f9de0e08d466f7dfccd81010ad820e6f))
* **checkin:** check in at a table half with the phone, from a QR code ([#331](https://github.com/stuttgart-things/schmetterpause/issues/331)) ([dfe4bf4](https://github.com/stuttgart-things/schmetterpause/commit/dfe4bf4c6949d13c6d7f3dfaaa7911a38078fc10))
* **fobs:** link a key fob in a window and resolve it for the Zählwerk ([#326](https://github.com/stuttgart-things/schmetterpause/issues/326)) ([ffb4372](https://github.com/stuttgart-things/schmetterpause/commit/ffb437250f38d0d6d0312f1e0d9806506454392a))


### Bug Fixes

* **deps:** update module github.com/pressly/goose/v3 to v3.29.0 ([#319](https://github.com/stuttgart-things/schmetterpause/issues/319)) ([8947d4a](https://github.com/stuttgart-things/schmetterpause/commit/8947d4aea3ea30b72d636bd174c9df40635a0b18))
* **deps:** update module github.com/prometheus/client_golang to v1.25.0 ([#317](https://github.com/stuttgart-things/schmetterpause/issues/317)) ([08cfe2c](https://github.com/stuttgart-things/schmetterpause/commit/08cfe2c45bd8dcf702398f5db88d08f9bc0843ad))

## [0.16.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.15.0...v0.16.0) (2026-10-06)


### ⚠ BREAKING CHANGES

* **policy:** a schmetterpause pod whose image is not signed by this repository's CI workflow is refused in schmetterpause and schmetterpause-pr-* instead of reported.

### Features

* **policy:** refuse unsigned images at admission ([#305](https://github.com/stuttgart-things/schmetterpause/issues/305)) ([33ed5b1](https://github.com/stuttgart-things/schmetterpause/commit/33ed5b16c7cef1b7abaec041026d68daacc85f03)), closes [#262](https://github.com/stuttgart-things/schmetterpause/issues/262)

## [0.15.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.14.0...v0.15.0) (2026-10-05)


### Features

* **start:** show the running score from the Zählwerk on the start page ([#303](https://github.com/stuttgart-things/schmetterpause/issues/303)) ([62f210a](https://github.com/stuttgart-things/schmetterpause/commit/62f210a0f9bf89259ae5afaf22ef0035b4f61a13))


### Bug Fixes

* **deps:** update module github.com/a-h/templ to v0.3.1070 ([#300](https://github.com/stuttgart-things/schmetterpause/issues/300)) ([6e742ed](https://github.com/stuttgart-things/schmetterpause/commit/6e742edce0198e0771616cd7395c99e024de0102))

## [0.14.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.13.0...v0.14.0) (2026-09-25)


### Features

* **api:** list who may keep score in GET /api/operators ([#295](https://github.com/stuttgart-things/schmetterpause/issues/295)) ([a75956a](https://github.com/stuttgart-things/schmetterpause/commit/a75956a2d68add0d70d3cfc961cebf08032fce89))

## [0.13.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.12.0...v0.13.0) (2026-09-21)


### Features

* **admin:** show which switches this instance started with ([#288](https://github.com/stuttgart-things/schmetterpause/issues/288)) ([e7c7b3b](https://github.com/stuttgart-things/schmetterpause/commit/e7c7b3bd530833bff551f1bf856157008348215e))

## [0.12.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.11.0...v0.12.0) (2026-09-20)


### Features

* **admin:** show which results are still waiting, and on whom ([#281](https://github.com/stuttgart-things/schmetterpause/issues/281)) ([c37ce59](https://github.com/stuttgart-things/schmetterpause/commit/c37ce590740aa6e4290756f9666480bf3bd08eda))
* **metrics:** export how many results wait, and for how long ([#283](https://github.com/stuttgart-things/schmetterpause/issues/283)) ([50d9fb5](https://github.com/stuttgart-things/schmetterpause/commit/50d9fb5cd8b805dd08d0958de2e27be5b41a4ec3))

## [0.11.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.10.0...v0.11.0) (2026-09-16)


### Features

* observers — an account that administers and never plays ([#271](https://github.com/stuttgart-things/schmetterpause/issues/271)) ([#274](https://github.com/stuttgart-things/schmetterpause/issues/274)) ([bc8bc5d](https://github.com/stuttgart-things/schmetterpause/commit/bc8bc5d0da35feabfe13c6152e03434b2536f292))

## [0.10.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.9.0...v0.10.0) (2026-09-16)


### Features

* **api:** the Zählwerk enters results through GET /api/players and POST /api/results ([#266](https://github.com/stuttgart-things/schmetterpause/issues/266)) ([4c694ec](https://github.com/stuttgart-things/schmetterpause/commit/4c694ecb2b227f0edcc6faf52b13bedf66daa7cf)), closes [#263](https://github.com/stuttgart-things/schmetterpause/issues/263)


### Bug Fixes

* **statistics:** keep both name bands in view while the matrix scrolls ([#260](https://github.com/stuttgart-things/schmetterpause/issues/260)) ([5001299](https://github.com/stuttgart-things/schmetterpause/commit/500129995744b9aae8b46c4f3fdf89f5cc0d54d8))

## [0.9.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.8.0...v0.9.0) (2026-09-15)


### Features

* **sign:** sign both artefacts, attach an SBOM, verify at admission ([#252](https://github.com/stuttgart-things/schmetterpause/issues/252)) ([3c7f3c7](https://github.com/stuttgart-things/schmetterpause/commit/3c7f3c7b2ad6dc12357a4d1c2ca857b4939432f4))

## [0.8.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.7.0...v0.8.0) (2026-09-13)


### Features

* **server:** serve /metrics on a port of its own ([#238](https://github.com/stuttgart-things/schmetterpause/issues/238)) ([0f23b26](https://github.com/stuttgart-things/schmetterpause/commit/0f23b26170c01381c6eed8242c737f647d5de2ee))


### Bug Fixes

* **ui:** give every page exactly one h1, and write down how to see the app ([#246](https://github.com/stuttgart-things/schmetterpause/issues/246)) ([9cf7656](https://github.com/stuttgart-things/schmetterpause/commit/9cf7656ca32615dab92159e3f04c23648d61e8e0))
* **ui:** give the state messages a colour ([#242](https://github.com/stuttgart-things/schmetterpause/issues/242)) ([66f3154](https://github.com/stuttgart-things/schmetterpause/commit/66f3154f4c425ffabd4c0a51d2491292f27a7806))
* **ui:** put field labels over their fields, give /statistics its cards, and set the heading scale ([#244](https://github.com/stuttgart-things/schmetterpause/issues/244)) ([5b66803](https://github.com/stuttgart-things/schmetterpause/commit/5b6680352ebc86621d9ad2e51553db953225d01a))

## [0.7.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.6.0...v0.7.0) (2026-09-13)


### Features

* **admin:** remove a player who never played ([#234](https://github.com/stuttgart-things/schmetterpause/issues/234)) ([5e3ead3](https://github.com/stuttgart-things/schmetterpause/commit/5e3ead3c192407f55a7f7bceb505248460619678))
* **admin:** take a wrong result back without psql ([#231](https://github.com/stuttgart-things/schmetterpause/issues/231)) ([fb24943](https://github.com/stuttgart-things/schmetterpause/commit/fb24943294b17dce8bf1fd1613e3028f083e9b96))
* **auth:** ask for a PIN at joining and simplify signing in ([#237](https://github.com/stuttgart-things/schmetterpause/issues/237)) ([91c00fe](https://github.com/stuttgart-things/schmetterpause/commit/91c00fee003ea1b93dba5e2bc7103d8084f09e26))
* **db:** dump and restore the game database across Compose, Kubernetes and Azure ([#226](https://github.com/stuttgart-things/schmetterpause/issues/226)) ([17f31d7](https://github.com/stuttgart-things/schmetterpause/commit/17f31d70cf506be6630e6c0e389b420716a6dc89))
* **server:** answer the running version in one line of plain text ([#233](https://github.com/stuttgart-things/schmetterpause/issues/233)) ([f50c993](https://github.com/stuttgart-things/schmetterpause/commit/f50c993afd7e3ac1d7788786246da3a43b1bab25))
* **ui:** announce running tournaments and clear up the way in ([#228](https://github.com/stuttgart-things/schmetterpause/issues/228)) ([f9eabd0](https://github.com/stuttgart-things/schmetterpause/commit/f9eabd0b7eed52c456c3c67b428e88c944f0e07d))


### Bug Fixes

* **deps:** update module golang.org/x/crypto to v0.57.0 ([#204](https://github.com/stuttgart-things/schmetterpause/issues/204)) ([9097518](https://github.com/stuttgart-things/schmetterpause/commit/90975181213859af0221ea2b2e1b6a8828ece7a7))
* **kcl:** render PostgreSQL 18 by default, the major the app is tested on ([#221](https://github.com/stuttgart-things/schmetterpause/issues/221)) ([0208a21](https://github.com/stuttgart-things/schmetterpause/commit/0208a21674fa214be3e09d3428ba92930728d88a))


### Refactoring

* **deploy:** keep every Terraform value in a vars file, none in the code ([#216](https://github.com/stuttgart-things/schmetterpause/issues/216)) ([3c75a8c](https://github.com/stuttgart-things/schmetterpause/commit/3c75a8c47b62b7b04830e422e271f14db1e6d29a)), closes [#206](https://github.com/stuttgart-things/schmetterpause/issues/206)

## [0.6.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.5.0...v0.6.0) (2026-09-10)


### Features

* **deploy:** run on Azure Container Apps with Terraform ([#207](https://github.com/stuttgart-things/schmetterpause/issues/207)) ([e2ecc29](https://github.com/stuttgart-things/schmetterpause/commit/e2ecc29ae07bb21ba66f4099e3f0bcbdc7b4c460))

## [0.5.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.4.0...v0.5.0) (2026-09-08)


### Features

* **ui:** give the score boxes a thumb to aim at ([#196](https://github.com/stuttgart-things/schmetterpause/issues/196)) ([ba4622d](https://github.com/stuttgart-things/schmetterpause/commit/ba4622d1273cded552dcfc0a55efc109f5fd2864))


### Bug Fixes

* **deps:** update module github.com/jackc/pgx/v5 to v5.11.0 ([#199](https://github.com/stuttgart-things/schmetterpause/issues/199)) ([6637e6d](https://github.com/stuttgart-things/schmetterpause/commit/6637e6dee2f4bf811fbcd8d0b348496e13b0c6ef))
* **ui:** keep the match list's row lines in one piece ([#198](https://github.com/stuttgart-things/schmetterpause/issues/198)) ([2037c58](https://github.com/stuttgart-things/schmetterpause/commit/2037c58f7e11aa4e1bfe23865bef407465a272cc))


### Refactoring

* **ci:** publish the kustomize base through the shared workflow ([#201](https://github.com/stuttgart-things/schmetterpause/issues/201)) ([30adbd2](https://github.com/stuttgart-things/schmetterpause/commit/30adbd216cf1b8687a70bdf23843070398864753))

## [0.4.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.3.0...v0.4.0) (2026-09-06)


### Features

* preview environments — per-PR artefacts, a demo field, and the cleanup that pays for them ([#190](https://github.com/stuttgart-things/schmetterpause/issues/190)) ([c47a6de](https://github.com/stuttgart-things/schmetterpause/commit/c47a6de9b4a9cb25e673532e164eb518ebd64f4a))


### Bug Fixes

* **ci:** make the Trivy gate actually gate ([#186](https://github.com/stuttgart-things/schmetterpause/issues/186)) ([c29e187](https://github.com/stuttgart-things/schmetterpause/commit/c29e187674991b13284f081094e8a5e1a1f80907))


### Refactoring

* guard the database, publish the docs, lint the repo, ship one image ([#189](https://github.com/stuttgart-things/schmetterpause/issues/189)) ([9dcaed5](https://github.com/stuttgart-things/schmetterpause/commit/9dcaed5cbf9fb2a3df5c7bdc1d7f5472e9f33f7b))

## [0.3.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.2.1...v0.3.0) (2026-09-05)


### Features

* **ci:** gate pull requests on govulncheck against the source ([#181](https://github.com/stuttgart-things/schmetterpause/issues/181)) ([513a08d](https://github.com/stuttgart-things/schmetterpause/commit/513a08d7fc7d728fcf8beec2cfa5a90cf72768c8))
* **ci:** run govulncheck from Ci, and gate on the Trivy scan ([#183](https://github.com/stuttgart-things/schmetterpause/issues/183)) ([d67795e](https://github.com/stuttgart-things/schmetterpause/commit/d67795ecb9172765e3db307daf71bc7ca7eb56a5))

## [0.2.1](https://github.com/stuttgart-things/schmetterpause/compare/v0.2.0...v0.2.1) (2026-09-04)


### Bug Fixes

* **ci:** name snapshots by commit so they cannot claim a release tag ([#177](https://github.com/stuttgart-things/schmetterpause/issues/177)) ([4e851fb](https://github.com/stuttgart-things/schmetterpause/commit/4e851fbe842f4ece8e7d8e2cd6cf633cc226b223)), closes [#172](https://github.com/stuttgart-things/schmetterpause/issues/172)
* **ci:** tag the pushed artefact instead of rendering it twice ([#179](https://github.com/stuttgart-things/schmetterpause/issues/179)) ([7cca1ef](https://github.com/stuttgart-things/schmetterpause/commit/7cca1ef0ad7bd455f21d41a33424b436f115dd65)), closes [#172](https://github.com/stuttgart-things/schmetterpause/issues/172)

## [0.2.0](https://github.com/stuttgart-things/schmetterpause/compare/v0.1.0...v0.2.0) (2026-09-04)


### Features

* **pending:** show the reporter what is still waiting ([#174](https://github.com/stuttgart-things/schmetterpause/issues/174)) ([706a55d](https://github.com/stuttgart-things/schmetterpause/commit/706a55df94393db2c2983e4ae86de40188cd8bc7))

## 0.1.0 (2026-09-04)


### Features

* **ap1:** Gerüst — Go-Modul, templ/HTMX, Postgres, Docker, Task, Dagger ([c471031](https://github.com/stuttgart-things/schmetterpause/commit/c47103100746a8c9988c665bb0bf9f7cc2d54d08))
* **auth:** a way back into your own player ([e2ace29](https://github.com/stuttgart-things/schmetterpause/commit/e2ace29aef4980d494f5b37022b43c12663d1812))
* **auth:** forget a session, not only its cookie ([2d65ce7](https://github.com/stuttgart-things/schmetterpause/commit/2d65ce725501e213d6da9c578ab41344fbb7a55c))
* **auth:** recognise returning players by a signed cookie ([c60ff71](https://github.com/stuttgart-things/schmetterpause/commit/c60ff71387fa57c7f202923af7bf0ee180ebfb70))
* **auth:** sign out on this device ([e243aae](https://github.com/stuttgart-things/schmetterpause/commit/e243aae5416c6deb801694365f7b8c419f6667ad))
* **auth:** slow down guessing at a credential ([dfe2f04](https://github.com/stuttgart-things/schmetterpause/commit/dfe2f04fa55a5f0bb373aba92a2ea34e34e8cde9)), closes [#70](https://github.com/stuttgart-things/schmetterpause/issues/70)
* **auth:** who may act for somebody else ([51cac90](https://github.com/stuttgart-things/schmetterpause/commit/51cac902d704d27a85d3612a025cfda291454e02))
* best-of-three by default, the service rule in the hint, and the mascot at the top ([fb5194c](https://github.com/stuttgart-things/schmetterpause/commit/fb5194cce5f2f37245c87f8be79987da2c63f9c2))
* **build:** say which commit is running, and how old it is ([81f19d6](https://github.com/stuttgart-things/schmetterpause/commit/81f19d6897933b9f2018c730a35d9ff75fecbaaf))
* **build:** say which commit is running, and how old it is ([3f310d0](https://github.com/stuttgart-things/schmetterpause/commit/3f310d0d54af6754bece822a68a57a0a228c9c90))
* **compose:** a stack for an evening at the table ([d2a33d6](https://github.com/stuttgart-things/schmetterpause/commit/d2a33d643eaaffe919bf29353eacd6b09085c247))
* **config:** grant the first admin from the environment ([9ec5d28](https://github.com/stuttgart-things/schmetterpause/commit/9ec5d28a7911bc08987f30ba2883493b4a808b78)), closes [#73](https://github.com/stuttgart-things/schmetterpause/issues/73)
* **config:** SP_KIOSK_TOKEN ([4186bc9](https://github.com/stuttgart-things/schmetterpause/commit/4186bc9a0a9e0fb0365fcaa4a5c567500b41e0b1))
* **credential:** generate recovery codes and hash them with argon2id ([b58a92b](https://github.com/stuttgart-things/schmetterpause/commit/b58a92bf6e96e2c311e5a5e34a71dfd6859d97c8))
* **db:** a row per unlocked kiosk machine ([afe6a9d](https://github.com/stuttgart-things/schmetterpause/commit/afe6a9d3b2df3927de57ab397f5f7233e19f3123)), closes [#77](https://github.com/stuttgart-things/schmetterpause/issues/77)
* **db:** mark who may act for somebody else ([e4c0cd3](https://github.com/stuttgart-things/schmetterpause/commit/e4c0cd3f213f03be6a2a90222b629c5d0370cb89)), closes [#73](https://github.com/stuttgart-things/schmetterpause/issues/73)
* **db:** record how a result was entered ([ce8e818](https://github.com/stuttgart-things/schmetterpause/commit/ce8e81865a1e6caaa3e60e5e5c2cf8b947a1f8c0)), closes [#71](https://github.com/stuttgart-things/schmetterpause/issues/71)
* **db:** store player credentials in their own table ([119937c](https://github.com/stuttgart-things/schmetterpause/commit/119937cc0636e57e605ff9180de7d542ac804f79))
* **deploy:** environment profiles from outside the repo, and a worked patch example ([faa3889](https://github.com/stuttgart-things/schmetterpause/commit/faa3889cfd68a2d252891862c60c40ddf1df2577))
* **deploy:** make External Secrets optional, not a requirement ([58e8a7b](https://github.com/stuttgart-things/schmetterpause/commit/58e8a7bacf9d841d4fa33151a0854ee37ce65554))
* **deploy:** publish the manifests as a kustomize OCI artefact ([4de363b](https://github.com/stuttgart-things/schmetterpause/commit/4de363bd6b94b3377bd2747e6a74f0094c555bed)), closes [#80](https://github.com/stuttgart-things/schmetterpause/issues/80)
* **deploy:** render the database, and bring an environment up in one command ([0313728](https://github.com/stuttgart-things/schmetterpause/commit/031372877c0ea7a8003b39813d3df289773977dd))
* **deploy:** render the database, and bring an environment up in one command ([dc5e304](https://github.com/stuttgart-things/schmetterpause/commit/dc5e304b17ff3c2f341decc83c1019806010780d))
* **deploy:** render the Kubernetes manifests from KCL ([29a83a3](https://github.com/stuttgart-things/schmetterpause/commit/29a83a397b389d9ef5194c9442ba0430bdb6975e))
* **deploy:** render the Kubernetes manifests from KCL ([32132c1](https://github.com/stuttgart-things/schmetterpause/commit/32132c1da3992968d8aea427a437ce7bd0b42884))
* **deploy:** take an environment profile from outside the repo ([9e7ec20](https://github.com/stuttgart-things/schmetterpause/commit/9e7ec2052bec8e105d16905496bafd21717b3b8a))
* **dod:** exclude tournament matches by tournament_id ([a1df198](https://github.com/stuttgart-things/schmetterpause/commit/a1df198ac444a21db346186fe0dfa060b7828834))
* **kiosk:** give a grant an operator ([6231244](https://github.com/stuttgart-things/schmetterpause/commit/623124444d12c74a7b86e5345ff1601e25485f0c)), closes [#90](https://github.com/stuttgart-things/schmetterpause/issues/90)
* **kiosk:** give each machine its own grant ([0c26ef5](https://github.com/stuttgart-things/schmetterpause/commit/0c26ef52148f541d6364c6f2289fa654e947701b)), closes [#77](https://github.com/stuttgart-things/schmetterpause/issues/77)
* **kiosk:** issue a recovery code for somebody standing at the table ([ee74b9c](https://github.com/stuttgart-things/schmetterpause/commit/ee74b9cde626b7016027405564ffcd4069f5fd15))
* **kiosk:** list the tournaments a result can still go into ([369410c](https://github.com/stuttgart-things/schmetterpause/commit/369410cc74410b58c7a5d937be7006403a6101c7))
* **kiosk:** list the tournaments a result can still go into ([77739d4](https://github.com/stuttgart-things/schmetterpause/commit/77739d4e230b742e1c460947c7474a37082a9790)), closes [#124](https://github.com/stuttgart-things/schmetterpause/issues/124)
* **kiosk:** make kiosk access revocable and traceable ([cb837e1](https://github.com/stuttgart-things/schmetterpause/commit/cb837e18a9cb697f00c7978efafa9b0c3c6925db))
* **kiosk:** offer a way back from the result that was just entered ([4ae04c5](https://github.com/stuttgart-things/schmetterpause/commit/4ae04c5c6fa69a670cffc126e684abef8dcd64da))
* **kiosk:** put the code in a form, and brake guessing at it ([278dc40](https://github.com/stuttgart-things/schmetterpause/commit/278dc4005dfad40e020175beca0d91c55629c8e6))
* **kiosk:** put the code in a form, and brake guessing at it ([2efe180](https://github.com/stuttgart-things/schmetterpause/commit/2efe18087bc6b0861861f482826e474c2cb7a8e0))
* **match:** accept a match played over a single set ([089be4c](https://github.com/stuttgart-things/schmetterpause/commit/089be4c02cbf0275df1f20aaf696b3ac373ef427)), closes [#114](https://github.com/stuttgart-things/schmetterpause/issues/114)
* **match:** allow a match played over a single set ([d790cc2](https://github.com/stuttgart-things/schmetterpause/commit/d790cc2d093ba897d7eb2d37a3586a5f1f364229))
* **matches:** filter the list by player, starting with your own ([0fc4bb2](https://github.com/stuttgart-things/schmetterpause/commit/0fc4bb21efbff32291767e377686cf60f6de10af))
* **matches:** filter the list by player, starting with your own ([7f1ac1b](https://github.com/stuttgart-things/schmetterpause/commit/7f1ac1b7dc39feb070ef4550e5bf71a827fc76c2))
* **matches:** read the list from the side of whoever it is about ([546a8a4](https://github.com/stuttgart-things/schmetterpause/commit/546a8a4cf698b9a6425eb62d90253e1be86f9972))
* **match:** let a caller ask whether a mode exists ([076dd26](https://github.com/stuttgart-things/schmetterpause/commit/076dd260ba65c1a3c1da90512d8fd0e20f891c3c))
* **match:** make best-of-three the default, and name the mode in one place ([6377795](https://github.com/stuttgart-things/schmetterpause/commit/63777957ed34ba3b9bb44267fed98cd9367ae66d))
* **match:** offer the one-set mode in the picker ([87ef7b2](https://github.com/stuttgart-things/schmetterpause/commit/87ef7b266626fb7bae30f165a235867ee37497f0)), closes [#114](https://github.com/stuttgart-things/schmetterpause/issues/114)
* **match:** validate proposed match results ([4a63a5a](https://github.com/stuttgart-things/schmetterpause/commit/4a63a5ac6d616575b5182327e59c84bffa082c95))
* **ops:** read the Definition of Done out of the database ([ca5a0b7](https://github.com/stuttgart-things/schmetterpause/commit/ca5a0b7a0389bc91976831ccdce5aead7770c4cf))
* **ops:** read the Definition of Done out of the database ([ba13015](https://github.com/stuttgart-things/schmetterpause/commit/ba13015f5a83cc220a0bfcd1f6ebb3d3353a5329))
* **qr:** render QR codes as SVG geometry ([3ca83b4](https://github.com/stuttgart-things/schmetterpause/commit/3ca83b487a3f446173d42b53361755727792a35d))
* **repository:** count what waits on a player ([341d81b](https://github.com/stuttgart-things/schmetterpause/commit/341d81b7cea65cefc262345da95cfa116fa2c117))
* **repository:** read everybody's matches, and what each one was worth ([ee1b838](https://github.com/stuttgart-things/schmetterpause/commit/ee1b838467949d55f31a1da2c5e542ce443098da))
* **repository:** replace the result of a contested match ([334a548](https://github.com/stuttgart-things/schmetterpause/commit/334a548c45eb786cc5871c30184ebd466dab0f02))
* **rules:** say what the diagonal serve costs and who begins ([a325552](https://github.com/stuttgart-things/schmetterpause/commit/a325552c7580114b62aadf613a3d6a602e5c25a1))
* **rules:** say what the diagonal serve costs and who begins ([dd99ac8](https://github.com/stuttgart-things/schmetterpause/commit/dd99ac8a0431943cfec3e356506d8dae1c39c552))
* run a tournament on one laptop, and let a rejected form say why ([03e72d4](https://github.com/stuttgart-things/schmetterpause/commit/03e72d48792a611b8ade2e916ee7963f979457db))
* **scoring:** correct a contested result back into pending ([d92c31b](https://github.com/stuttgart-things/schmetterpause/commit/d92c31bc96eb67537161d3dd1613d7faf54c0ab3))
* **scoring:** put both ratings back when a result is taken back ([98fa4a5](https://github.com/stuttgart-things/schmetterpause/commit/98fa4a5474dd44f28bf8dff8168ccbacd542668d))
* **scoring:** record a result that needs no confirmation ([e3179c2](https://github.com/stuttgart-things/schmetterpause/commit/e3179c2d9ebf2d090c058d031776ddcdb17a10ce))
* **scoring:** settle a confirmed match ([90c9e88](https://github.com/stuttgart-things/schmetterpause/commit/90c9e88df2ca03ce693bf5a5e1af02e26d01395e))
* **server:** a kiosk for one machine at the table ([d584598](https://github.com/stuttgart-things/schmetterpause/commit/d5845980bfa8ec7400582a0628f5f9513f03934b))
* **server:** a kiosk for one machine at the table ([7ea7896](https://github.com/stuttgart-things/schmetterpause/commit/7ea7896a61deca136eeb5dafe8c758a89c22dd4b))
* **server:** confirm or dispute a reported result ([146235d](https://github.com/stuttgart-things/schmetterpause/commit/146235d81a7edf92b44f8211ecb54c8cc22ba1db))
* **server:** correct a contested result instead of a dead end ([282bf14](https://github.com/stuttgart-things/schmetterpause/commit/282bf1487530e5864b92cd76227871f0ac2f4223))
* **server:** offer a correction instead of a dead end ([1277e20](https://github.com/stuttgart-things/schmetterpause/commit/1277e20315ccd0a0596a063ab762e25c3fa2c7fd))
* **server:** put a printable QR sheet next to the table ([d318ad8](https://github.com/stuttgart-things/schmetterpause/commit/d318ad882147ccd9fba2e21a32e9adcc6993b62f))
* **server:** QR entry at the table ([9771bd5](https://github.com/stuttgart-things/schmetterpause/commit/9771bd566f550e64f082fa0724cbd6cc7ce4adbf))
* **server:** record match results ([a845dde](https://github.com/stuttgart-things/schmetterpause/commit/a845dde0b67c5935993924b18ada90201b59076e))
* **server:** show the ranking and a player profile ([fdb484a](https://github.com/stuttgart-things/schmetterpause/commit/fdb484a84017320b9630c3b7c2288cef569cf541))
* **signin:** open the start page on the name picker ([266b4dd](https://github.com/stuttgart-things/schmetterpause/commit/266b4dd206dfccfcd5b64eb4dc059b3f50c35a7d))
* **signin:** open the start page on the name picker ([552c444](https://github.com/stuttgart-things/schmetterpause/commit/552c444fd915af969c9355f9714558fc2deb97df))
* **skills:** add branch-naming ([fba6abf](https://github.com/stuttgart-things/schmetterpause/commit/fba6abf946f68c5488cb5ea5d4abfe28a14111cd))
* **standings:** count records in SQL and rank them in Go ([f39924e](https://github.com/stuttgart-things/schmetterpause/commit/f39924e2ea7d02b270df708050e1496e6a76494a))
* **stats:** a Statistik tab — head-to-head and the office totals ([5677d9c](https://github.com/stuttgart-things/schmetterpause/commit/5677d9cc44c7287eb6f64f359501e97f8f414c5d))
* **stats:** make the head-to-head matrix say what it counts ([a0d304c](https://github.com/stuttgart-things/schmetterpause/commit/a0d304c56a0e7339e120fc1c151f8c0a3c340822))
* **stats:** who beat whom, and how much has actually been played ([5400547](https://github.com/stuttgart-things/schmetterpause/commit/5400547413406da9e13a694b405b626088c01f1e)), closes [#121](https://github.com/stuttgart-things/schmetterpause/issues/121)
* **task:** pick the address instead of typing it ([55132e6](https://github.com/stuttgart-things/schmetterpause/commit/55132e61bc3bf67a06238307d3fae9b615c30012))
* **task:** pick the address instead of typing it, and write the kiosk down ([bc7eea1](https://github.com/stuttgart-things/schmetterpause/commit/bc7eea17d2cdcc1a657c17963c8131bcacdec2ab))
* **tournament:** a point for losing in the deciding set ([97fcf07](https://github.com/stuttgart-things/schmetterpause/commit/97fcf07360f959b951076db23c7bb183078d1ead))
* **tournament:** a point for losing in the deciding set ([bb1ae83](https://github.com/stuttgart-things/schmetterpause/commit/bb1ae831fee5d8ab4de0f44044e0d0ca5e2fdc09))
* **tournament:** a quick tournament — draw, table, and entry at the table ([57123f9](https://github.com/stuttgart-things/schmetterpause/commit/57123f90e24abc339fbc2c2ad2cb0df9855ed546))
* **tournament:** ask for the mode at the draw ([fcb5a0f](https://github.com/stuttgart-things/schmetterpause/commit/fcb5a0f848642ebf58e6567d671c170f8c0f1595))
* **tournament:** ask for the mode at the draw and enter under it ([fca7256](https://github.com/stuttgart-things/schmetterpause/commit/fca725605ca35972981d2902ac491cc483b04afa))
* **tournament:** confirm a result without leaving the tournament ([1dfea08](https://github.com/stuttgart-things/schmetterpause/commit/1dfea0876b8c67eda788ff2fe382d3a471effa1d))
* **tournament:** create a quick tournament, and run it from the table ([36919a4](https://github.com/stuttgart-things/schmetterpause/commit/36919a49f76073cb4b99e273957860c5b13ffa7e)), closes [#41](https://github.com/stuttgart-things/schmetterpause/issues/41)
* **tournament:** draw return legs and name the final ([65c0f8c](https://github.com/stuttgart-things/schmetterpause/commit/65c0f8c8117a9744846eba06b726f7bb7c458938))
* **tournament:** end one at any time, and clear away the ones nobody played ([cd0659a](https://github.com/stuttgart-things/schmetterpause/commit/cd0659ae11a66acdfa6c7e35507049e5bcc9f576))
* **tournament:** end one at any time, and clear away the ones nobody played ([c3daf91](https://github.com/stuttgart-things/schmetterpause/commit/c3daf9184d99269f9837089d4f0b9ce289da158d))
* **tournament:** let an evening be played without a rating ([a15531a](https://github.com/stuttgart-things/schmetterpause/commit/a15531af79f80e874d6f080fe67eaed858859f49))
* **tournament:** let an evening be played without a rating ([8a99bd8](https://github.com/stuttgart-things/schmetterpause/commit/8a99bd85a8f02c52e2d58eb2f5396afde1bd8243))
* **tournament:** let players enter their own results ([e7e5089](https://github.com/stuttgart-things/schmetterpause/commit/e7e5089ddc393a5137c43e9cd8c8e499ffac0131))
* **tournament:** let players enter their own results ([3b41055](https://github.com/stuttgart-things/schmetterpause/commit/3b410551e1e21b8fd6a218e1637fbde8543f8dfe))
* **tournament:** name the two ends of the table, and give the first serve ([5a1bcfa](https://github.com/stuttgart-things/schmetterpause/commit/5a1bcfa3bb1b8bb1df2e6d668b226aeec33f552d))
* **tournament:** name the two ends of the table, and give the first serve ([b3d1adf](https://github.com/stuttgart-things/schmetterpause/commit/b3d1adf9d5eb6e9c4af695c05132d633dbc74841))
* **tournament:** offer return legs and a final when starting one ([0cbfcfb](https://github.com/stuttgart-things/schmetterpause/commit/0cbfcfbb903cf9ff9245410517f3ad2c83804866))
* **tournament:** offer to play the same field again ([6f3b76f](https://github.com/stuttgart-things/schmetterpause/commit/6f3b76f5298881317006cd00ba99d5a2a19e464b))
* **tournament:** offer to play the same field again ([aab53d2](https://github.com/stuttgart-things/schmetterpause/commit/aab53d218a7303b4be96c32a478e4c444600d76e))
* **tournament:** return legs and a final ([9df2443](https://github.com/stuttgart-things/schmetterpause/commit/9df244342fea81a31c7647456c7721cf0551ebe4))
* **tournament:** say the field is fixed, and offer a table in points ([bbd4930](https://github.com/stuttgart-things/schmetterpause/commit/bbd49308c666a154daf92deaa7e7571b9a3bc246))
* **tournament:** say the field is fixed, and offer a table in points ([cb14779](https://github.com/stuttgart-things/schmetterpause/commit/cb147790bf61136ed121d176dcb17214252c706c))
* **tournament:** store a tournament and the matches booked to it ([44dc947](https://github.com/stuttgart-things/schmetterpause/commit/44dc947a08663dfb35dba810c1237ee61334dbea)), closes [#41](https://github.com/stuttgart-things/schmetterpause/issues/41)
* **tournament:** store the mode on the tournament ([a8485d6](https://github.com/stuttgart-things/schmetterpause/commit/a8485d645d574826229b30684a948c5ffd8d0b55))
* **tournament:** store which slot of the draw a match fills ([7942c1f](https://github.com/stuttgart-things/schmetterpause/commit/7942c1f5ba9e1f0cced8cfa95bfef30d4f818560))
* **tournament:** the round robin draw and the table, as pure logic ([1573c3b](https://github.com/stuttgart-things/schmetterpause/commit/1573c3bc5a99004029dc7d01864d7f4b6c6c55b2)), closes [#41](https://github.com/stuttgart-things/schmetterpause/issues/41)
* **ttr:** add the rating package ([6e99836](https://github.com/stuttgart-things/schmetterpause/commit/6e9983643c87bcdae17899cc0f0107e33c40322f))
* **web:** a button that catches the page up ([a41d73c](https://github.com/stuttgart-things/schmetterpause/commit/a41d73c189b8171878d5f51fc5e96cc447e39d0d))
* **web:** a button that catches the page up ([b5c05b6](https://github.com/stuttgart-things/schmetterpause/commit/b5c05b64b4d5cb9e8763f3315735bc416a484e24))
* **web:** a list of every match, with every set ([a99a58e](https://github.com/stuttgart-things/schmetterpause/commit/a99a58ed1e299e73a1b2a9bcf125892e1d3f5504))
* **web:** a list of every match, with every set ([b640b7d](https://github.com/stuttgart-things/schmetterpause/commit/b640b7ddda30c4a17ee624eaeff6d1086ff0b1b1))
* **web:** a page saying who may act for somebody else ([9fd654e](https://github.com/stuttgart-things/schmetterpause/commit/9fd654e3fc0ba7b895e0a2a9f9c7e68928fc1d85))
* **web:** a Statistik tab, with the two figures that hold up today ([93337ff](https://github.com/stuttgart-things/schmetterpause/commit/93337ffc7e1728a1140af78ecdbe62581ee4150c)), closes [#121](https://github.com/stuttgart-things/schmetterpause/issues/121)
* **web:** dark interface with mono labels and rank chips ([8cd9c80](https://github.com/stuttgart-things/schmetterpause/commit/8cd9c80365991ebca0e095840f778824903cec43))
* **web:** dark interface with mono labels and rank chips ([3913afb](https://github.com/stuttgart-things/schmetterpause/commit/3913afb4ddd6afd22174cd50f63af47ed4fb5e48))
* **web:** give every player their own blade colour ([1366949](https://github.com/stuttgart-things/schmetterpause/commit/13669493a03d163537a6a89af698a6f431866ea8))
* **web:** give every player their own blade colour ([27aebcf](https://github.com/stuttgart-things/schmetterpause/commit/27aebcfde653ec3b5f0be38bfa07a878a5b35eb4))
* **web:** give the app its own mark ([672d696](https://github.com/stuttgart-things/schmetterpause/commit/672d69633d82d0e4b6c7d696b1e57963063c6d2b))
* **web:** give the app its own mark, and stop a long name from taking the page sideways ([5f7d8cd](https://github.com/stuttgart-things/schmetterpause/commit/5f7d8cd8b28205b52120ddddfb9dee31a42c6cb6))
* **web:** give the pages that belong to nobody a colour of their own ([5e98baf](https://github.com/stuttgart-things/schmetterpause/commit/5e98bafe6bdffb4e99b04697df420d81b00940a1))
* **web:** give the pages that belong to nobody a colour of their own ([62c5ae0](https://github.com/stuttgart-things/schmetterpause/commit/62c5ae003d04195d8c52222aa6ea74acf32926d8))
* **web:** give the ranking a page, and the fields a border you can see ([5dea70d](https://github.com/stuttgart-things/schmetterpause/commit/5dea70d451bf6a8ffaa09b0277e6efc73a59f1f4))
* **web:** give the ranking a page, and the fields a border you can see ([75ff30c](https://github.com/stuttgart-things/schmetterpause/commit/75ff30c46e426871b5bc724d52cf57a0cc3b6fea))
* **web:** greet the player by name, and keep the mascot on the right ([786bd01](https://github.com/stuttgart-things/schmetterpause/commit/786bd014387889fd96c2aebdc4ac37b2fb42f10c))
* **web:** greet the player by name, and keep the mascot on the right ([c129440](https://github.com/stuttgart-things/schmetterpause/commit/c1294402eeda1b72f7f9feb247e9cb0c817b6305))
* **web:** issue a recovery code at join and show it once ([b4bee90](https://github.com/stuttgart-things/schmetterpause/commit/b4bee902fa451fb42a315969a66a11eb316c5d0a)), closes [#70](https://github.com/stuttgart-things/schmetterpause/issues/70)
* **web:** link the two printed sheets to each other ([8a6ffcb](https://github.com/stuttgart-things/schmetterpause/commit/8a6ffcbe5803af82c12902f6c30ba792fb7e735a))
* **web:** move the navigation above the content, and the status onto a page ([d900718](https://github.com/stuttgart-things/schmetterpause/commit/d9007185f55ad178a92d51f3b0571db37db69b69))
* **web:** move the navigation above the content, and the status onto a page ([ee8554d](https://github.com/stuttgart-things/schmetterpause/commit/ee8554da41f0aa13548d17ed86f62b3545a105f7))
* **web:** print the house rules on a sheet of their own ([f5f0549](https://github.com/stuttgart-things/schmetterpause/commit/f5f0549714320f16edee17a5c758e772048d0469))
* **web:** print the house rules on a sheet of their own ([618b242](https://github.com/stuttgart-things/schmetterpause/commit/618b2423d8220d31d9ff8cc3090479a18afedee3))
* **web:** put the session in the top bar, and switch to violet ([0222134](https://github.com/stuttgart-things/schmetterpause/commit/02221345aeb723bb30e0100b4bf817f93570bbfd))
* **web:** put the session in the top bar, and switch to violet ([e4c3370](https://github.com/stuttgart-things/schmetterpause/commit/e4c3370d13159d4acdb8e68dba75a1b4ec35d876))
* **web:** read results from the side of whoever is reading them ([718ee49](https://github.com/stuttgart-things/schmetterpause/commit/718ee49317597059ee5cfe7f576cbc247bdf4f12))
* **web:** say how a tie is decided, and make the form usable with a thumb ([e611e75](https://github.com/stuttgart-things/schmetterpause/commit/e611e75d38f3b6192a658bc7d2cab579dc60df8c))
* **web:** say how a tie is decided, and make the tournament form usable with a thumb ([6613ff5](https://github.com/stuttgart-things/schmetterpause/commit/6613ff5910b1f0eccc8bd206aaf236bb678e4704))
* **web:** say whose points go in which box, and lead the kiosk with the frequent thing ([485c5f2](https://github.com/stuttgart-things/schmetterpause/commit/485c5f2d696a884cb94ea5cde74c7b8adf8a1c55))
* **web:** say whose points go in which box, and lead with the frequent thing ([1661e4a](https://github.com/stuttgart-things/schmetterpause/commit/1661e4aa57df08e219cd21804fe79589c1c4b7d5))
* **web:** set a PIN, and issue yourself a new recovery code ([e79d012](https://github.com/stuttgart-things/schmetterpause/commit/e79d01274ed7be47244fc96d22913b5a1d699d61)), closes [#70](https://github.com/stuttgart-things/schmetterpause/issues/70)
* **web:** set the mascot beside the heading instead of above it ([22726a9](https://github.com/stuttgart-things/schmetterpause/commit/22726a9238d3c7132e7b22c3b52655d736e28c26))
* **web:** set the tools apart at the end of the navigation ([162b89c](https://github.com/stuttgart-things/schmetterpause/commit/162b89cd52c8ab85365881dd6ed14b852094f31e))
* **web:** set the tools apart at the end of the navigation ([9d694cf](https://github.com/stuttgart-things/schmetterpause/commit/9d694cf7a5fff4a4c09c6a3bb76335f38f4591e4))
* **web:** show only the sets a mode can have ([b0ae9ff](https://github.com/stuttgart-things/schmetterpause/commit/b0ae9fff0856dcc0136c23dd4f30c34bc853cb69))
* **web:** sign in with a name and a secret ([4b1c5c0](https://github.com/stuttgart-things/schmetterpause/commit/4b1c5c0d12b7efdc8091fe18fb9147bacbbffc85)), closes [#70](https://github.com/stuttgart-things/schmetterpause/issues/70)
* **web:** sign out on this device ([cb5daf5](https://github.com/stuttgart-things/schmetterpause/commit/cb5daf5553868439c147285e8e066a308f3a52c7))
* **web:** start every score box at zero ([9b8f9c1](https://github.com/stuttgart-things/schmetterpause/commit/9b8f9c1175b225435e8dfd726eeddc83a92f588b))
* **web:** state the probes instead of linking to them ([0c27ca2](https://github.com/stuttgart-things/schmetterpause/commit/0c27ca22f1624b2c56bd1cf0d2b02016949edcad))
* **web:** state who serves, and greet from the top of the page ([077566e](https://github.com/stuttgart-things/schmetterpause/commit/077566e94241707bb35390af898a38e650fc6fa6))
* **web:** take a kiosk machine back ([d28a5b9](https://github.com/stuttgart-things/schmetterpause/commit/d28a5b98e7fe460280f63901ccf65d9835eda729)), closes [#77](https://github.com/stuttgart-things/schmetterpause/issues/77)
* **web:** the mascot as a vector, inlined so the blade can be recoloured ([bea3768](https://github.com/stuttgart-things/schmetterpause/commit/bea376805f9a537a1f78fdee594f3aafec979f80))
* **web:** the mascot as a vector, inlined so the blade can be recoloured ([40a5f29](https://github.com/stuttgart-things/schmetterpause/commit/40a5f293324135c4245c68301914f24edd54cc88))


### Bug Fixes

* **ci:** give the measurement check a psql, and make an empty database fail ([d18c36b](https://github.com/stuttgart-things/schmetterpause/commit/d18c36bb01fea789a8a1619d709033d109877cd9))
* **config:** stop requiring a session key to run migrations ([0b9bb5f](https://github.com/stuttgart-things/schmetterpause/commit/0b9bb5f96449616d888cbfe4552b555d2e46a030))
* **dagger:** align the Go builder image and drop a dead constant ([f251d7a](https://github.com/stuttgart-things/schmetterpause/commit/f251d7a71438eacc68620d5b544900a0a7ad28e7))
* **deploy:** gateway namespace, optional ESO, and the manual path written down ([06ff5e0](https://github.com/stuttgart-things/schmetterpause/commit/06ff5e0924e7d92ff8f2c5cd2ac244a912c6a00a))
* **deploy:** pin the image to the tag the artefact carries ([6998b75](https://github.com/stuttgart-things/schmetterpause/commit/6998b757b8965c637175971290f1097ae21fe01b))
* **deploy:** refuse an HTTPRoute with no gateway namespace ([7da1724](https://github.com/stuttgart-things/schmetterpause/commit/7da1724176259c2ee2c43260bc98f39d5fa00c12))
* **deploy:** render the shape the kustomize chain expects ([82cf5b0](https://github.com/stuttgart-things/schmetterpause/commit/82cf5b04dd742112ced8b18c6fc3d123776f37ef))
* **deploy:** write profiles in the format the publish chain reads ([6da0b2b](https://github.com/stuttgart-things/schmetterpause/commit/6da0b2bec4386fa8308bfa73d99899e58118779d))
* **deploy:** write profiles in the format the publish chain reads ([41c56e7](https://github.com/stuttgart-things/schmetterpause/commit/41c56e7a5688f55b18bb61ef895970e6d2393f6f))
* **deps:** update github.com/pressly/goose/v3 to v3.28.0 ([69e2508](https://github.com/stuttgart-things/schmetterpause/commit/69e2508bbc46ab56c76c8816241fcb4fa478af8e))
* **deps:** update golang.org/x/crypto to v0.56.0 ([ddf5f75](https://github.com/stuttgart-things/schmetterpause/commit/ddf5f75ea90963a75a36ea5c3601d501be8e724f))
* **deps:** update goose to v3.28.0 and x/crypto to v0.56.0 ([badd592](https://github.com/stuttgart-things/schmetterpause/commit/badd592f8a5a3d2409b2228dfd2967fc061c9cda))
* **kcl:** write the redirect route's default matches ([#168](https://github.com/stuttgart-things/schmetterpause/issues/168)) ([bf2a87e](https://github.com/stuttgart-things/schmetterpause/commit/bf2a87e1bb2162e65306697377b35035e1009db8))
* **kiosk:** call the section what it is ([79566bc](https://github.com/stuttgart-things/schmetterpause/commit/79566bcc587d9f0b40fb3b28e3c6f3cd4217ffc6))
* **kiosk:** let a result that counts at once be taken back ([585e287](https://github.com/stuttgart-things/schmetterpause/commit/585e2872b970ab228c83068fa25422a276585032))
* **kiosk:** name who is typing, and refuse to write until it is named ([38cf822](https://github.com/stuttgart-things/schmetterpause/commit/38cf82238a0108aaa20c859cc0c612fdf59259e0))
* **kiosk:** refuse a match the browser is signed in as a player of ([ba4b67b](https://github.com/stuttgart-things/schmetterpause/commit/ba4b67be4186c516dab41248768792497cfc0990))
* **kiosk:** refuse a match the browser is signed in as a player of ([ac81139](https://github.com/stuttgart-things/schmetterpause/commit/ac811391b400adedd6d55a1f488bbeed1f7d2fdd)), closes [#90](https://github.com/stuttgart-things/schmetterpause/issues/90)
* **kiosk:** refuse to write until the machine says who is typing ([285af41](https://github.com/stuttgart-things/schmetterpause/commit/285af4146900b9a5dd14deec260762d637577350)), closes [#90](https://github.com/stuttgart-things/schmetterpause/issues/90)
* make a failed `task up` explain itself, and two bugs found on the way ([8af6f87](https://github.com/stuttgart-things/schmetterpause/commit/8af6f87086033b340900917bd2267c5e628ef1dc))
* **matches:** a tagged switch on the picker value ([854e5d0](https://github.com/stuttgart-things/schmetterpause/commit/854e5d0465e0bd7d7711865a6aee75425da9413d))
* **ops:** office:setup dies on a Mac, and offers the wrong address when it does not ([1dfbf1e](https://github.com/stuttgart-things/schmetterpause/commit/1dfbf1efca71b28cf20e1904ee915414d1afe81b))
* **ops:** stop offering addresses no phone can reach ([a6d1a60](https://github.com/stuttgart-things/schmetterpause/commit/a6d1a603f0a54fcc46dae69d56feea671ff8013c))
* **ops:** stop the address list dying on the last interface ([2c453b4](https://github.com/stuttgart-things/schmetterpause/commit/2c453b4cd84a5defef33f097009254af1025aeb1))
* **server:** keep New's comment attached to New ([0c0c48f](https://github.com/stuttgart-things/schmetterpause/commit/0c0c48fd3392e2d226d51b5337536a328a940a83))
* **server:** log a stack trace with a recovered panic ([105a5d6](https://github.com/stuttgart-things/schmetterpause/commit/105a5d6ad9daa929b27c346c034637774fd0acdc))
* **server:** stop serving the script and stylesheet from an hour-old cache ([a03ce52](https://github.com/stuttgart-things/schmetterpause/commit/a03ce5267c4b19909f21ff15c08dc4d3ecb12e1a))
* **signin:** give the PIN the number pad ADR-0007 promised ([9338f70](https://github.com/stuttgart-things/schmetterpause/commit/9338f703a38db10e0b2a6ae5ee343346c99e4220))
* **signin:** give the PIN the number pad ADR-0007 promised ([168b960](https://github.com/stuttgart-things/schmetterpause/commit/168b96045d86cde6680b60a48076a61687597f6e)), closes [#117](https://github.com/stuttgart-things/schmetterpause/issues/117)
* **signin:** keep the secret label off the name picker's line ([140d469](https://github.com/stuttgart-things/schmetterpause/commit/140d469f9c5a13623382523e2d34ff1b18cd64e2))
* **standings:** rank nobody before anybody has played ([862835f](https://github.com/stuttgart-things/schmetterpause/commit/862835fe2bb1a5632790bb2bb97b1bd29b9fa30f))
* start every score box at zero, and stop serving the script from an hour-old cache ([be5230e](https://github.com/stuttgart-things/schmetterpause/commit/be5230eed3aa553c7cefdb0b6c7e9b596d6a36cd))
* **stats:** stop counting single-set wins as whitewashes ([d111297](https://github.com/stuttgart-things/schmetterpause/commit/d111297cb0e8314b6b6e555e466bf73b43b7f7e8))
* **task:** say why a service did not come up ([b538df0](https://github.com/stuttgart-things/schmetterpause/commit/b538df06419c37b75b7562b708180bf961a4c7a0))
* **templates:** generate the way the repo does, not from the root ([b563f85](https://github.com/stuttgart-things/schmetterpause/commit/b563f855b133bc91cb2902ef0af4fe76d52173dd))
* **templates:** give Behind its own doc comment ([8539072](https://github.com/stuttgart-things/schmetterpause/commit/8539072b7e161d52720258789a600c416f225bc6))
* **templates:** keep MatchListView's comment attached to it ([58b1c3d](https://github.com/stuttgart-things/schmetterpause/commit/58b1c3d5bf9bc01e3f3fda31b7cde678392e4ac6))
* **test:** give the integration tests a database of their own ([16c7516](https://github.com/stuttgart-things/schmetterpause/commit/16c7516324ad7e86a7a264ae3d4e185ce737341d)), closes [#163](https://github.com/stuttgart-things/schmetterpause/issues/163)
* **test:** give the integration tests their own database, and refuse any other ([ceb0256](https://github.com/stuttgart-things/schmetterpause/commit/ceb02567ee42c6c9df9460bc7099761aa76af495))
* **test:** refuse to empty a database that is not named for tests ([faf301c](https://github.com/stuttgart-things/schmetterpause/commit/faf301c7b5ada512aaca5955f3bb49e0e8610442)), closes [#163](https://github.com/stuttgart-things/schmetterpause/issues/163)
* **test:** run the database suites one package at a time ([77d6b39](https://github.com/stuttgart-things/schmetterpause/commit/77d6b39345d2b53ad94aa06c1ef50ddd28f28f6f))
* **tournament:** break a three-way tie by the sub-table, not pairwise ([085c275](https://github.com/stuttgart-things/schmetterpause/commit/085c27538505a9ee2edac99d9c3d6cff1f8b0a22))
* **tournament:** enter a result the way the rest of the app does ([c495298](https://github.com/stuttgart-things/schmetterpause/commit/c495298dddb64121a5ecf52770ffe82fd0d372c2))
* **tournament:** enter a result the way the rest of the app does ([ea93eac](https://github.com/stuttgart-things/schmetterpause/commit/ea93eac69cf4ac07d9a9d98d9ba96fd54c42ed9d))
* **tournament:** keep the rating answer when a draw is edited ([127d44f](https://github.com/stuttgart-things/schmetterpause/commit/127d44f758864c9a838e2d1eb1d7b8fd70f42e66))
* **tournament:** link to result entry instead of describing its address ([13e8b0f](https://github.com/stuttgart-things/schmetterpause/commit/13e8b0f20aeab748130bd3bc97806f36a8893de8))
* **tournament:** link to result entry instead of describing its address ([7eea3d4](https://github.com/stuttgart-things/schmetterpause/commit/7eea3d4d43684d559a57d48c50c762b9295f9107))
* **tournament:** remove the pairwise helpers the sub-table replaced ([0dde449](https://github.com/stuttgart-things/schmetterpause/commit/0dde4490f6cbcdf5b9d648740ac5034be824a967))
* **web:** deliver result entry with the join, not on the next reload ([bba8a1a](https://github.com/stuttgart-things/schmetterpause/commit/bba8a1ac28de907e25905eabeee319a2cd6d079e))
* **web:** deliver result entry with the join, not on the next reload ([5f52b17](https://github.com/stuttgart-things/schmetterpause/commit/5f52b17ae8ae26586a182e6f63dd7ea43ada03ed)), closes [#75](https://github.com/stuttgart-things/schmetterpause/issues/75)
* **web:** give the tappable names a class of their own ([3548b97](https://github.com/stuttgart-things/schmetterpause/commit/3548b97ea9608baf4532c8dbd7281321dc01d84c))
* **web:** keep a long name from taking the page sideways ([a1dc69f](https://github.com/stuttgart-things/schmetterpause/commit/a1dc69f298131ee053f95deb52958fb17947c6a4))
* **web:** keep a refresh next to the list that must not go stale ([82cab61](https://github.com/stuttgart-things/schmetterpause/commit/82cab61cd22c9e4851508b2ede55bcd7756d06c3))
* **web:** keep the tables inside their scroll box on a phone ([e812e6c](https://github.com/stuttgart-things/schmetterpause/commit/e812e6c4b10efba2e3bd01059f62005219a5a26e))
* **web:** let a rejected form say why ([02b0e0b](https://github.com/stuttgart-things/schmetterpause/commit/02b0e0b2eea4a5c567d1c782e49f7fcef5ebf1f6))
* **web:** make the accent pass AA, and give first place the logo colour ([3dffc1e](https://github.com/stuttgart-things/schmetterpause/commit/3dffc1e4feafddec696439497cd941de8986bf15))
* **web:** rank nobody before anybody has played, and make the accent pass AA ([a9ea99d](https://github.com/stuttgart-things/schmetterpause/commit/a9ea99d2e64972587cd5f9874c7aba7a8db1a0d8))
* **web:** say what /info answers instead of naming the probes ([752abee](https://github.com/stuttgart-things/schmetterpause/commit/752abee2d20fdbaf2c467f1695209ac52ea1f7b2))
* **web:** show a match's state beside the score, not inside the TTR column ([ab832fd](https://github.com/stuttgart-things/schmetterpause/commit/ab832fd9260b7ac02d2ef5469eb1636e8b435a36)), closes [#76](https://github.com/stuttgart-things/schmetterpause/issues/76)
* **web:** stop the kiosk offering a player against themselves, and add a slider ([46dc634](https://github.com/stuttgart-things/schmetterpause/commit/46dc634780836c38ca9deddb0cb25407071c3ede))
* **web:** stop the kiosk offering a player against themselves, and add a slider under every score ([b04466f](https://github.com/stuttgart-things/schmetterpause/commit/b04466f3425d2397748d1eaebe1ff1f3c099bef7))
* **web:** stop the statistics page scrolling sideways on a phone ([d817ab5](https://github.com/stuttgart-things/schmetterpause/commit/d817ab5788174cbcb46e29a421110b7568d81056))


### Refactoring

* **deploy:** publish a base no cluster is named in ([3382ad1](https://github.com/stuttgart-things/schmetterpause/commit/3382ad191002e25ba8a402b4726b09d7c465292c))
* **deploy:** publish a base no cluster is named in ([2439635](https://github.com/stuttgart-things/schmetterpause/commit/243963558a5aec544e664d543dd3e3fd5d3d9c9e))
* switch code, comments and tooling to English ([a4ee52f](https://github.com/stuttgart-things/schmetterpause/commit/a4ee52fae7ecd9c81fcb4af0351a7520c98c1f12))
* switch code, comments and tooling to English ([1a11b9e](https://github.com/stuttgart-things/schmetterpause/commit/1a11b9e65a90c6905a15bfa10b5bccc733687525))
* **tournament:** fill the view only after the load succeeded ([fec666f](https://github.com/stuttgart-things/schmetterpause/commit/fec666fa7e73a8c94a1706c0a4a9f7467401d33a))
* **web:** drop the name from the join confirmation ([163fac8](https://github.com/stuttgart-things/schmetterpause/commit/163fac812ea69de44db12f8be440e3a3e38a96f6))
* **web:** drop the name from the join confirmation ([e082c83](https://github.com/stuttgart-things/schmetterpause/commit/e082c831ba3ae6e099828ccc8ba882d58435ce42))

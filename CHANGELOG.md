## [7.0.21](https://github.com/rvagg/bl/compare/v7.0.20...v7.0.21) (2026-12-12)

### Bug Fixes

* preserve zero in buffer list constructors ([#198](https://github.com/rvagg/bl/issues/198)) ([cb7d3a3](https://github.com/rvagg/bl/commit/cb7d3a347d5288361069192314e7c40922b6190e))

### Trivial Changes

* **deps:** bump actions/setup-node from 7.1.0 to 7.2.0 ([#197](https://github.com/rvagg/bl/issues/197)) ([0a076dd](https://github.com/rvagg/bl/commit/0a076dd1be8aad550faa6cf0a04428325cd4d0d3))

## [7.0.20](https://github.com/rvagg/bl/compare/v7.0.19...v7.0.20) (2026-12-09)

### Performance Improvements

* compare chunk bytes directly in indexOf ([#196](https://github.com/rvagg/bl/issues/196)) ([263f07c](https://github.com/rvagg/bl/commit/263f07cd18c943c93ae42b9f7719ad8b09cacd42))

### Trivial Changes

* **no-release:** don't release for devDep and Actions bumps ([#195](https://github.com/rvagg/bl/issues/195)) ([fb6c4cd](https://github.com/rvagg/bl/commit/fb6c4cd467f22633946ce7a451bd9d876314bed5))

## [7.0.19](https://github.com/rvagg/bl/compare/v7.0.18...v7.0.19) (2026-11-25)

### Bug Fixes

* snapshot self-referential append and prepend inputs ([#194](https://github.com/rvagg/bl/issues/194)) ([1ee55ab](https://github.com/rvagg/bl/commit/1ee55abfd48a1cc8c5814c8d43da959efb05bcc1))

## [7.0.18](https://github.com/rvagg/bl/compare/v7.0.17...v7.0.18) (2026-11-23)

### Trivial Changes

* **deps-dev:** bump semantic-release from 25.0.9 to 26.0.1 ([#193](https://github.com/rvagg/bl/issues/193)) ([ed4b542](https://github.com/rvagg/bl/commit/ed4b5422ff24f09724ed7e3b6cf6faae62c94655))

## [7.0.17](https://github.com/rvagg/bl/compare/v7.0.16...v7.0.17) (2026-11-21)

### Bug Fixes

* clamp out of range shallowSlice offsets ([#192](https://github.com/rvagg/bl/issues/192)) ([1063f22](https://github.com/rvagg/bl/commit/1063f22d6f2e5899404ac99503a2d678a781b279))

## [7.0.16](https://github.com/rvagg/bl/compare/v7.0.15...v7.0.16) (2026-11-21)

### Bug Fixes

* handle reversed buffer ranges consistently ([#191](https://github.com/rvagg/bl/issues/191)) ([33296e7](https://github.com/rvagg/bl/commit/33296e76a67cc835e79258704cd78a5672c70ff7))

## [7.0.15](https://github.com/rvagg/bl/compare/v7.0.14...v7.0.15) (2026-11-13)

### Bug Fixes

* handle get on empty lists ([#190](https://github.com/rvagg/bl/issues/190)) ([39b2047](https://github.com/rvagg/bl/commit/39b204765312de24043106baf484a116a018c3df))

## [7.0.14](https://github.com/rvagg/bl/compare/v7.0.13...v7.0.14) (2026-10-30)

### Bug Fixes

* do not restrict to `import` in exports map ([#189](https://github.com/rvagg/bl/issues/189)) ([ad43adb](https://github.com/rvagg/bl/commit/ad43adbea2b4320f690ddd4cfa90e5d7db01116a))

## [7.0.13](https://github.com/rvagg/bl/compare/v7.0.12...v7.0.13) (2026-10-19)

### Trivial Changes

* **deps:** bump actions/setup-node from 7.0.0 to 7.1.0 ([#188](https://github.com/rvagg/bl/issues/188)) ([e3a55ae](https://github.com/rvagg/bl/commit/e3a55ae7a3b0f64a63a8f699723c2a826f531df8))

## [7.0.12](https://github.com/rvagg/bl/compare/v7.0.11...v7.0.12) (2026-07-30)

### Trivial Changes

* downgrade changelog maker, backfill missing entries ([#182](https://github.com/rvagg/bl/issues/182)) ([df8eef4](https://github.com/rvagg/bl/commit/df8eef45cfd2740a4816fdacdadabbfb17a447a7))

## [7.0.11](https://github.com/rvagg/bl/compare/v7.0.10...v7.0.11) (2026-07-29)

### Trivial Changes

* **deps-dev:** bump typescript from 6.0.3 to 7.0.2 ([9fe6336](https://github.com/rvagg/bl/commit/9fe63363dfa7f324b0ecef8a3fb4c7b13e554a15))
* fixes for ts@7 ([9907b3e](https://github.com/rvagg/bl/commit/9907b3ed22d3f7a3db0cbe884cc4b0b505366127))

## [7.0.10](https://github.com/rvagg/bl/compare/v7.0.9...v7.0.10) (2026-07-27)

### Trivial Changes

* **deps-dev:** bump @semantic-release/git from 10.0.1 to 11.0.0 ([#180](https://github.com/rvagg/bl/issues/180)) ([2911c49](https://github.com/rvagg/bl/commit/2911c4992a6247042b35510759d5b14b0e7ce03a))

## [7.0.9](https://github.com/rvagg/bl/compare/v7.0.8...v7.0.9) (2026-07-27)

### Trivial Changes

* **deps-dev:** bump @semantic-release/changelog from 6.0.3 to 7.0.0 ([#181](https://github.com/rvagg/bl/issues/181)) ([c67bc01](https://github.com/rvagg/bl/commit/c67bc01b3d0e27c5ff0480762cb458f269594429))

## [7.0.8](https://github.com/rvagg/bl/compare/v7.0.7...v7.0.8) (2026-07-23)

### Trivial Changes

* **ci:** switch to hashes for versioning ([56b2e70](https://github.com/rvagg/bl/commit/56b2e709c4b83aa5fce40c4da393ed4179266ff9))
* **deps:** bump actions/checkout from 7.0.0 to 7.0.1 ([d8dab1b](https://github.com/rvagg/bl/commit/d8dab1b1472455dbf39c3b4bfed56998f4c13948))

## [7.0.7](https://github.com/rvagg/bl/compare/v7.0.6...v7.0.7) (2026-07-20)

### Trivial Changes

* **deps:** bump actions/setup-node from 6.4.0 to 7.0.0 ([#178](https://github.com/rvagg/bl/issues/178)) ([41701a0](https://github.com/rvagg/bl/commit/41701a07177f23547e23b097f1fed37aecbe147c))

## [7.0.6](https://github.com/rvagg/bl/compare/v7.0.5...v7.0.6) (2026-07-02)

### Trivial Changes

* **deps-dev:** bump conventional-changelog-conventionalcommits ([#176](https://github.com/rvagg/bl/issues/176)) ([29f331f](https://github.com/rvagg/bl/commit/29f331f6039275ee87181ed166a237db2f57e3d0))

## [7.0.5](https://github.com/rvagg/bl/compare/v7.0.4...v7.0.5) (2026-06-29)

### Trivial Changes

* **deps-dev:** bump @types/node from 25.9.4 to 26.0.0 ([#175](https://github.com/rvagg/bl/issues/175)) ([8aac253](https://github.com/rvagg/bl/commit/8aac2539e03e0fae8b38e6bab3c3f9dfa7af433f))

## [7.0.4](https://github.com/rvagg/bl/compare/v7.0.3...v7.0.4) (2026-06-22)

### Trivial Changes

* **deps:** bump actions/checkout from 6.0.2 to 7.0.0 ([#174](https://github.com/rvagg/bl/issues/174)) ([3e7e8d9](https://github.com/rvagg/bl/commit/3e7e8d9c5ca38e13e9aeb3fb75d970dd610710da))

## [7.0.3](https://github.com/rvagg/bl/compare/v7.0.2...v7.0.3) (2026-06-04)

### Trivial Changes

* **deps:** bump actions/checkout from 6 to 6.0.2 ([#172](https://github.com/rvagg/bl/issues/172)) ([1639563](https://github.com/rvagg/bl/commit/163956378033db9e4cb46722351d7b6ec4126261))

## [7.0.2](https://github.com/rvagg/bl/compare/v7.0.1...v7.0.2) (2026-04-30)

### Bug Fixes

* **ts:** type definitions are not resolvable without proper types fields in package.json ([#170](https://github.com/rvagg/bl/issues/170)) ([22c02e6](https://github.com/rvagg/bl/commit/22c02e61dd9a4968e56ae23084687a8d0dc70a64))

## [7.0.1](https://github.com/rvagg/bl/compare/v7.0.0...v7.0.1) (2026-04-28)

### Bug Fixes

* properly exclude tsconfig.tsbuildinfo ([34a382b](https://github.com/rvagg/bl/commit/34a382bd94e8f2a697351b294b0146b6dafe5cc6))

### Trivial Changes

* **deps:** bump actions/setup-node from 6.3.0 to 6.4.0 ([d06d140](https://github.com/rvagg/bl/commit/d06d140ffdf577ee5c2bee284f84fcf798517c09))

## [7.0.0](https://github.com/rvagg/bl/compare/v6.1.6...v7.0.0) (2026-04-14)

### ⚠ BREAKING CHANGES

* CJS require() no longer supported, use ESM import.
BufferList and BufferListStream must be called with new.
Switches from readable-stream to node:stream and buffer to node:buffer,
removing all runtime dependencies. Node.js >= 20 required.

### Features

* modernise to ESM, drop all runtime dependencies ([#169](https://github.com/rvagg/bl/issues/169)) ([fbd6e13](https://github.com/rvagg/bl/commit/fbd6e1367f0d56012ad22ac4cbc6e1737011bffc))

### Trivial Changes

* **deps:** bump actions/setup-node from 6.1.0 to 6.2.0 ([#164](https://github.com/rvagg/bl/issues/164)) ([ee438e6](https://github.com/rvagg/bl/commit/ee438e62aba6941d1b99a98d5cc29dcda709915f))
* **deps:** bump actions/setup-node from 6.2.0 to 6.3.0 ([#166](https://github.com/rvagg/bl/issues/166)) ([265c92a](https://github.com/rvagg/bl/commit/265c92a11cf4e04845f6c739e652374c2c10dc5a))

## [6.1.6](https://github.com/rvagg/bl/compare/v6.1.5...v6.1.6) (2025-12-04)

### Trivial Changes

* **deps:** bump actions/setup-node from 6.0.0 to 6.1.0 ([#163](https://github.com/rvagg/bl/issues/163)) ([c51e63d](https://github.com/rvagg/bl/commit/c51e63d1ad01426135f79b09c5a355c4c4fd9df0))

## [6.1.5](https://github.com/rvagg/bl/compare/v6.1.4...v6.1.5) (2025-11-24)

### Trivial Changes

* **deps:** bump actions/checkout from 5 to 6 ([#162](https://github.com/rvagg/bl/issues/162)) ([823100e](https://github.com/rvagg/bl/commit/823100e600b477b58e425b2fa714f66725d32b2a))

## [6.1.4](https://github.com/rvagg/bl/compare/v6.1.3...v6.1.4) (2025-10-15)

### Trivial Changes

* **deps:** bump actions/setup-node from 5.0.0 to 6.0.0 ([#161](https://github.com/rvagg/bl/issues/161)) ([4f23fa9](https://github.com/rvagg/bl/commit/4f23fa9e1ef6053fe30d37a4f5b7c1a73156cfb9))

## [6.1.3](https://github.com/rvagg/bl/compare/v6.1.2...v6.1.3) (2025-09-05)

### Trivial Changes

* **deps:** bump actions/setup-node from 4.2.0 to 5.0.0 ([#159](https://github.com/rvagg/bl/issues/159)) ([530e36f](https://github.com/rvagg/bl/commit/530e36f1b894dde916b5d453a7b276e4b7fb0223))

## [6.1.2](https://github.com/rvagg/bl/compare/v6.1.1...v6.1.2) (2025-08-12)

### Trivial Changes

* **deps:** bump actions/checkout from 4 to 5 ([#158](https://github.com/rvagg/bl/issues/158)) ([28a3852](https://github.com/rvagg/bl/commit/28a385240073abe68517d56d18b442d55b16ebe9))

## [6.1.1](https://github.com/rvagg/bl/compare/v6.1.0...v6.1.1) (2025-08-01)

### Trivial Changes

* **deps-dev:** bump typescript from 5.8.3 to 5.9.2 ([#157](https://github.com/rvagg/bl/issues/157)) ([70f4e16](https://github.com/rvagg/bl/commit/70f4e160c3146748ed71217b842bab27c04c70ca))

## [6.1.0](https://github.com/rvagg/bl/compare/v6.0.20...v6.1.0) (2025-03-11)

### Features

* Added prepend and getBuffers methods. ([#154](https://github.com/rvagg/bl/issues/154)) ([e9eda95](https://github.com/rvagg/bl/commit/e9eda9549b1235af16afbe0c721f92e705109663))

## [6.0.20](https://github.com/rvagg/bl/compare/v6.0.19...v6.0.20) (2025-03-03)

### Trivial Changes

* **deps-dev:** bump typescript from 5.7.3 to 5.8.2 ([#153](https://github.com/rvagg/bl/issues/153)) ([9291cf9](https://github.com/rvagg/bl/commit/9291cf9ec4b3cdef8c5779c73247844f48943c02))

## [6.0.19](https://github.com/rvagg/bl/compare/v6.0.18...v6.0.19) (2025-01-28)

### Trivial Changes

* **deps:** bump actions/setup-node from 4.1.0 to 4.2.0 ([#151](https://github.com/rvagg/bl/issues/151)) ([2e72553](https://github.com/rvagg/bl/commit/2e7255395260941d199ffe644feecbe6ed2647e4))

## [6.0.18](https://github.com/rvagg/bl/compare/v6.0.17...v6.0.18) (2024-12-30)

### Trivial Changes

* **deps-dev:** bump typescript from 5.6.3 to 5.7.2 ([d28178a](https://github.com/rvagg/bl/commit/d28178ae2e5c740de0e3d891beae77b26f801b0f))
* **deps:** bump actions/setup-node from 4.0.4 to 4.1.0 ([#146](https://github.com/rvagg/bl/issues/146)) ([45c312b](https://github.com/rvagg/bl/commit/45c312b48b150d53336fecce69cb6895c8daaaeb))

## [6.0.17](https://github.com/rvagg/bl/compare/v6.0.16...v6.0.17) (2024-12-30)

### Tests

* ignore TS errors from dependencies ([17e7a10](https://github.com/rvagg/bl/commit/17e7a10c82b07f3ef63a4235a842159d6c08a7d0))

## [6.0.16](https://github.com/rvagg/bl/compare/v6.0.15...v6.0.16) (2024-09-25)

### Trivial Changes

* **deps:** bump actions/setup-node from 4.0.3 to 4.0.4 ([19d67ab](https://github.com/rvagg/bl/commit/19d67ab90e1e49a9b5ebc250969c2c5bde508db9))

## [6.0.15](https://github.com/rvagg/bl/compare/v6.0.14...v6.0.15) (2024-09-10)

### Trivial Changes

* **deps-dev:** bump typescript from 5.5.4 to 5.6.2 ([edfc739](https://github.com/rvagg/bl/commit/edfc73964665530cfcc046319b446c6b6efeebff))

## [6.0.14](https://github.com/rvagg/bl/compare/v6.0.13...v6.0.14) (2024-07-10)

### Trivial Changes

* **deps:** bump actions/setup-node from 4.0.2 to 4.0.3 ([09aa80d](https://github.com/rvagg/bl/commit/09aa80de083f045f0fd92414e97f2c241f8f15bf))

## [6.0.13](https://github.com/rvagg/bl/compare/v6.0.12...v6.0.13) (2024-06-21)

### Trivial Changes

* **deps-dev:** bump typescript from 5.4.5 to 5.5.2 ([41eff82](https://github.com/rvagg/bl/commit/41eff826534912051ab60fe7c36baad7a3c09492))

## [6.0.12](https://github.com/rvagg/bl/compare/v6.0.11...v6.0.12) (2024-03-07)


### Trivial Changes

* **deps-dev:** bump typescript from 5.3.3 to 5.4.2 ([18e99a2](https://github.com/rvagg/bl/commit/18e99a233d82c0ff5f3b00b04aab5a4ce6d37452))

## [6.0.11](https://github.com/rvagg/bl/compare/v6.0.10...v6.0.11) (2024-02-08)


### Trivial Changes

* **deps:** bump actions/setup-node from 4.0.1 to 4.0.2 ([d8ac460](https://github.com/rvagg/bl/commit/d8ac460597a24b0e783da2acd6ab37eacbbb0af5))
* update Node.js versions in CI ([863a5e0](https://github.com/rvagg/bl/commit/863a5e02f2c144c54be88ff962b0a902684c6527))

## [6.0.10](https://github.com/rvagg/bl/compare/v6.0.9...v6.0.10) (2024-01-01)


### Trivial Changes

* **deps:** bump actions/setup-node from 4.0.0 to 4.0.1 ([a018907](https://github.com/rvagg/bl/commit/a0189073aee3e906b135a37595f8b4007e6dd3e7))

## [6.0.9](https://github.com/rvagg/bl/compare/v6.0.8...v6.0.9) (2023-11-27)


### Trivial Changes

* **deps-dev:** bump typescript from 5.2.2 to 5.3.2 ([bb294bd](https://github.com/rvagg/bl/commit/bb294bd7baa5c5e1e062bd23b5d714692e04d414))

## [6.0.8](https://github.com/rvagg/bl/compare/v6.0.7...v6.0.8) (2023-10-25)


### Trivial Changes

* **deps:** bump actions/checkout from 3 to 4 ([a9ad973](https://github.com/rvagg/bl/commit/a9ad973d1fe4e5f673fe3b9b72b4484136e1655d))
* **deps:** bump actions/setup-node from 3.8.1 to 4.0.0 ([5921489](https://github.com/rvagg/bl/commit/59214897520fd6ba6d20a7cf370373275d4cfe1d))

## [6.0.7](https://github.com/rvagg/bl/compare/v6.0.6...v6.0.7) (2023-08-25)


### Trivial Changes

* **deps-dev:** bump typescript from 5.1.6 to 5.2.2 ([7e539ad](https://github.com/rvagg/bl/commit/7e539ad2e9cf959f431e82eaafe137cf33cf22ef))

## [6.0.6](https://github.com/rvagg/bl/compare/v6.0.5...v6.0.6) (2023-08-18)


### Trivial Changes

* **deps:** bump actions/setup-node from 3.8.0 to 3.8.1 ([39d3e17](https://github.com/rvagg/bl/commit/39d3e1729f0a7ddeac21e02b7983b0255ea212a2))

## [6.0.5](https://github.com/rvagg/bl/compare/v6.0.4...v6.0.5) (2023-08-15)


### Trivial Changes

* **deps:** bump actions/setup-node from 3.7.0 to 3.8.0 ([183d80a](https://github.com/rvagg/bl/commit/183d80a616a32e5473ac47e46cecd19ca0dfcf9f))

## [6.0.4](https://github.com/rvagg/bl/compare/v6.0.3...v6.0.4) (2023-08-07)


### Trivial Changes

* **deps-dev:** bump @types/readable-stream from 2.3.15 to 4.0.0 ([dd8cdb0](https://github.com/rvagg/bl/commit/dd8cdb0c64e1272c21d3bb251971afaaabbb0a1b))

## [6.0.3](https://github.com/rvagg/bl/compare/v6.0.2...v6.0.3) (2023-07-07)


### Trivial Changes

* **deps:** bump actions/setup-node from 3.6.0 to 3.7.0 ([40ac0a5](https://github.com/rvagg/bl/commit/40ac0a52e3c1ef83ae95d9433aebe4135f79b761))

## [6.0.2](https://github.com/rvagg/bl/compare/v6.0.1...v6.0.2) (2023-06-05)


### Trivial Changes

* **deps-dev:** bump typescript from 5.0.4 to 5.1.3 ([bea30ad](https://github.com/rvagg/bl/commit/bea30addef635d30f6e97769afacf5049615cdfe))

## [6.0.1](https://github.com/rvagg/bl/compare/v6.0.0...v6.0.1) (2023-03-17)


### Bug Fixes

* release with Node.js 18 ([6965a1d](https://github.com/rvagg/bl/commit/6965a1dee6b2af5bca304c8c9b747b796a652ffd))


### Trivial Changes

* **deps-dev:** bump typescript from 4.9.5 to 5.0.2 ([0885658](https://github.com/rvagg/bl/commit/0885658f7c1696220ac846e5bbc19f8b6ae8d3c0))
* **no-release:** bump actions/setup-node from 3.5.1 to 3.6.0 ([#120](https://github.com/rvagg/bl/issues/120)) ([60bee1b](https://github.com/rvagg/bl/commit/60bee1bd37a9f1a2a128f506f7da008c094db5c4))
* **no-release:** bump typescript from 4.8.4 to 4.9.3 ([#118](https://github.com/rvagg/bl/issues/118)) ([8be6dd6](https://github.com/rvagg/bl/commit/8be6dd62f639fd6c2c2f7d5d6ac4db988adb1886))

## [6.0.0](https://github.com/rvagg/bl/compare/v5.1.0...v6.0.0) (2022-10-19)


### ⚠ BREAKING CHANGES

* **deps:** bump readable-stream from 3.6.0 to 4.2.0
* added bigint (Int64) support

### Features

* added bigint (Int64) support ([131ad32](https://github.com/rvagg/bl/commit/131ad3217b91090323513a8ea3ef179e8427cf47))


### Trivial Changes

* add TypeScript definitions for BigInt ([78c5ff4](https://github.com/rvagg/bl/commit/78c5ff489235a4e4233086c364133123c71acef4))
* **deps-dev:** bump typescript from 4.7.4 to 4.8.4 ([dba13e1](https://github.com/rvagg/bl/commit/dba13e1cadc5857dde6a9425e975faf2abbb270f))
* **deps:** bump readable-stream from 3.6.0 to 4.2.0 ([fa03eda](https://github.com/rvagg/bl/commit/fa03eda54b4412c0fdfc9053bd0b0bebaf80bfd9))
* **docs:** BigInt in API docs ([c68af50](https://github.com/rvagg/bl/commit/c68af500a04b2c3a14132ae6946412d2e39402d0))

## [5.1.0](https://github.com/rvagg/bl/compare/v5.0.0...v5.1.0) (2022-10-18)


### Features

* added integrated TypeScript typings ([#108](https://github.com/rvagg/bl/issues/108)) ([433ff89](https://github.com/rvagg/bl/commit/433ff8942f47fab8a5c9d13b2c00989ccf8d0710))


### Bug Fixes

* windows support in tests ([387dfaf](https://github.com/rvagg/bl/commit/387dfaf9b2bca7849f12785436ceb01e42adac2c))


### Trivial Changes

* GH Actions, Dependabot, auto-release, remove Travis ([997f058](https://github.com/rvagg/bl/commit/997f058357de8f2a7f66998e80a72b491835573f))
* **no-release:** bump standard from 16.0.4 to 17.0.0 ([#112](https://github.com/rvagg/bl/issues/112)) ([078bfe3](https://github.com/rvagg/bl/commit/078bfe33390d125297b1c946e5989c4aa9228961))

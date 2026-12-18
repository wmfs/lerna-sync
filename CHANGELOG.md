## [1.45.0](https://github.com/wmfs/lerna-sync/compare/v1.44.0...v1.45.0) (2026-12-18)

### Build system dependencies :hammer:

* **deps-dev:** update dependency cz-conventional-changelog to v6 ([#237](https://github.com/wmfs/lerna-sync/issues/237)) ([c176273](https://github.com/wmfs/lerna-sync/commit/c17627370e8ef7217381fe9cb37abf7303a23122))
* **deps-dev:** update dependency semantic-release to v26 ([#238](https://github.com/wmfs/lerna-sync/issues/238)) ([ec148bc](https://github.com/wmfs/lerna-sync/commit/ec148bc8f7a34b6e3dd39c9479da4106aa801375))
* **deps-dev:** update devdependencies (non-major) ([#240](https://github.com/wmfs/lerna-sync/issues/240)) ([6cf0013](https://github.com/wmfs/lerna-sync/commit/6cf001336ac6eb54e327d498170c54bec12517a7))
* **deps:** update dependency glob to v14.0.9 ([#236](https://github.com/wmfs/lerna-sync/issues/236)) ([dd1c4d3](https://github.com/wmfs/lerna-sync/commit/dd1c4d38fc524afa4bacb56aac2822c973dbf5ea))

### CICD Configuration Changes :construction_worker:

* add tymly-ci commit check [sc-34622] ([9e602b2](https://github.com/wmfs/lerna-sync/commit/9e602b2054fe9f440291c1d1da14ddf48b2bebe8))
* use wmfs/tymly-ci@1 [sc-34622] ([#235](https://github.com/wmfs/lerna-sync/issues/235)) ([67fb42c](https://github.com/wmfs/lerna-sync/commit/67fb42c4aa23664febf23f47db75dfab898ccfdf))

## [1.44.0](https://github.com/wmfs/lerna-sync/compare/v1.43.0...v1.44.0) (2026-11-18)

### Build system dependencies :hammer:

* **deps:** update dependency glob to v14.0.6 ([#233](https://github.com/wmfs/lerna-sync/issues/233)) ([e01ff09](https://github.com/wmfs/lerna-sync/commit/e01ff097ae0a6118623e6ad12e2dffad2ada152c))

## [1.43.0](https://github.com/wmfs/lerna-sync/compare/v1.42.0...v1.43.0) (2026-11-09)

### Build system dependencies :hammer:

* **deps:** update dependency glob to v14.0.4 ([#230](https://github.com/wmfs/lerna-sync/issues/230)) ([092565f](https://github.com/wmfs/lerna-sync/commit/092565f10f59854ea847f3ab49439ee72b420a3b))

## [1.42.0](https://github.com/wmfs/lerna-sync/compare/v1.41.1...v1.42.0) (2026-11-06)

### Bug Fix(es) :bug:

* replace chalk with Node's built-in util.styleText ([#229](https://github.com/wmfs/lerna-sync/issues/229)) ([0b7f3d7](https://github.com/wmfs/lerna-sync/commit/0b7f3d7a1d000031dde9134218dea69e3673c19a))

### Build system dependencies :hammer:

* **deps:** update dependency glob to v14 [security] ([#228](https://github.com/wmfs/lerna-sync/issues/228)) ([1b4294d](https://github.com/wmfs/lerna-sync/commit/1b4294d4cf9b707717a13d18039a09b623872652))

## [1.41.1](https://github.com/wmfs/lerna-sync/compare/v1.41.0...v1.41.1) (2026-11-04)

### Bug Fix(es) :bug:

* retry GitHub GraphQL timeouts with smaller pages ([5914e57](https://github.com/wmfs/lerna-sync/commit/5914e57639d21c6ad26722badbc5640a4dee3385))

## [1.41.0](https://github.com/wmfs/lerna-sync/compare/v1.40.0...v1.41.0) (2026-11-02)

### Build system dependencies :hammer:

* **deps:** update dependency jsonfile to v6.2.1 ([#166](https://github.com/wmfs/lerna-sync/issues/166)) ([3b9eeae](https://github.com/wmfs/lerna-sync/commit/3b9eeae454e45f09e9a28a349526d250704bfcba))

## [1.40.0](https://github.com/wmfs/lerna-sync/compare/v1.39.0...v1.40.0) (2026-11-02)

### Build system dependencies :hammer:

* **deps:** update dependency humanize-duration to v3.35.0 ([#173](https://github.com/wmfs/lerna-sync/issues/173)) ([9194232](https://github.com/wmfs/lerna-sync/commit/919423212349b7022acaa688ac13fd4a1558b58b))

### CICD Configuration Changes :construction_worker:

* pin github-app-token orb to 1.0.0 ([56d197c](https://github.com/wmfs/lerna-sync/commit/56d197c751b3ce0ac2e09844194aec314c4e5b1a))
* update release context for new github-app orb prep ([76e4efd](https://github.com/wmfs/lerna-sync/commit/76e4efd3d55760daf9541acdfd71e22cd5677b91))
* use github-app-token orb for release token ([abd9c7c](https://github.com/wmfs/lerna-sync/commit/abd9c7cbf4b635c58b1cc89c76807dc5687a7a58))
* use shared renovate preset [sc-34117] ([d2a2dd6](https://github.com/wmfs/lerna-sync/commit/d2a2dd642840d58a19cb890fb6bc3dd0291d69c1))
* use shared renovate preset [sc-34117] ([#227](https://github.com/wmfs/lerna-sync/issues/227)) ([943a56e](https://github.com/wmfs/lerna-sync/commit/943a56e3f2545a6d18cf5ee3bd9a3c0cdd10948a))

## [1.39.0](https://github.com/wmfs/lerna-sync/compare/v1.38.0...v1.39.0) (2026-10-22)

### New Feature(s) :rocket:

* [sc-33783] Improve Lerna Sync scalability ([#222](https://github.com/wmfs/lerna-sync/issues/222)) ([74ee189](https://github.com/wmfs/lerna-sync/commit/74ee189080c367190ae28c7c405158c310c94b14))
* try new token approach ([#225](https://github.com/wmfs/lerna-sync/issues/225)) ([bff962d](https://github.com/wmfs/lerna-sync/commit/bff962d8ebdced954dd10833dc2e89edb63c7326))

### Build system dependencies :hammer:

* **deps-dev:** update dependency mocha to v12.0.3 ([#224](https://github.com/wmfs/lerna-sync/issues/224)) ([c4ab8d3](https://github.com/wmfs/lerna-sync/commit/c4ab8d3f7adffd28be01616edc71422687a232f8))

### CICD Configuration Changes :construction_worker:

* new step in config.yml ([76154e6](https://github.com/wmfs/lerna-sync/commit/76154e6c6962dcd938d7d3c2e94019849251fe3a))

## [1.38.0](https://github.com/wmfs/lerna-sync/compare/v1.37.1...v1.38.0) (2026-09-30)

### Bug Fix(es) :bug:

* Improve Lerna Sync for token rotation [sc-33781] ([#223](https://github.com/wmfs/lerna-sync/issues/223)) ([d2b4620](https://github.com/wmfs/lerna-sync/commit/d2b462065e3aafec41cdd6b68a00dd1f5cc87147))

### Build system dependencies :hammer:

* **deps-dev:** update dependency conventional-changelog-conventionalcommits to v10.4.0 ([#218](https://github.com/wmfs/lerna-sync/issues/218)) ([44c8bf5](https://github.com/wmfs/lerna-sync/commit/44c8bf5e7fed17dc164e3a92dc72d6bea3da5cd1))
* **deps-dev:** update dependency mocha to v12 ([#219](https://github.com/wmfs/lerna-sync/issues/219)) ([b9d2024](https://github.com/wmfs/lerna-sync/commit/b9d2024150c3d362de492fa1f1c55c2602ef5e64))
* **deps-dev:** update dependency mocha to v12.0.1 ([#220](https://github.com/wmfs/lerna-sync/issues/220)) ([fb48530](https://github.com/wmfs/lerna-sync/commit/fb48530368707f474306bff9461d43fc57d5d3c8))
* **deps-dev:** update dependency mocha to v12.0.2 ([#221](https://github.com/wmfs/lerna-sync/issues/221)) ([34d2b48](https://github.com/wmfs/lerna-sync/commit/34d2b4821e57d620d43d9af1147171d477dbfe38))
* **deps:** pin conventional-changelog-conventionalcommits below v10 ([836a4cf](https://github.com/wmfs/lerna-sync/commit/836a4cf86e254ae60875666d1ed724d4343796d6))

## [1.37.1](https://github.com/wmfs/lerna-sync/compare/v1.37.0...v1.37.1) (2026-08-13)

## [1.37.0](https://github.com/wmfs/lerna-sync/compare/v1.36.0...v1.37.0) (2025-11-24)

### Build system dependencies :hammer:

* **deps-dev:** update dependency mocha to v11.7.5 ([#181](https://github.com/wmfs/lerna-sync/issues/181)) ([55fca94](https://github.com/wmfs/lerna-sync/commit/55fca9416cd2847e0c1fd832f1e6ce596abff0c5))
* **deps-dev:** update dependency semantic-release to v25.0.2 ([#182](https://github.com/wmfs/lerna-sync/issues/182)) ([735ac96](https://github.com/wmfs/lerna-sync/commit/735ac9603439f1a7d5188741469e6c376566de48))
* **deps:** update dependency glob to v11.1.0 [security] ([#186](https://github.com/wmfs/lerna-sync/issues/186)) ([2ec96ca](https://github.com/wmfs/lerna-sync/commit/2ec96ca8b82e722214adb0217148fa2c398f2733))

## [1.36.0](https://github.com/wmfs/lerna-sync/compare/v1.35.0...v1.36.0) (2025-10-21)

### Build system dependencies :hammer:

* **deps-dev:** update dependency @semantic-release/release-notes-generator to v14.1.0 ([#171](https://github.com/wmfs/lerna-sync/issues/171)) ([4ac5958](https://github.com/wmfs/lerna-sync/commit/4ac59586dd2d9af5e02f96f666c784f103217228))
* **deps-dev:** update dependency chai to v5.2.1 ([#163](https://github.com/wmfs/lerna-sync/issues/163)) ([f412e4d](https://github.com/wmfs/lerna-sync/commit/f412e4d0da38c22c11c163816acfdafb615e605f))
* **deps-dev:** update dependency chai to v5.3.1 ([#167](https://github.com/wmfs/lerna-sync/issues/167)) ([11f608a](https://github.com/wmfs/lerna-sync/commit/11f608a1be72a6da44ec574edfe411f286e5101b))
* **deps-dev:** update dependency chai to v5.3.3 ([#168](https://github.com/wmfs/lerna-sync/issues/168)) ([c8418f0](https://github.com/wmfs/lerna-sync/commit/c8418f080f854e124a3349173d0ff635b7e2c612))
* **deps-dev:** update dependency chai to v6 ([#169](https://github.com/wmfs/lerna-sync/issues/169)) ([c2d7e5d](https://github.com/wmfs/lerna-sync/commit/c2d7e5d6be74460acb8e8caa82c4150c2c339116))
* **deps-dev:** update dependency chai to v6.2.0 ([#175](https://github.com/wmfs/lerna-sync/issues/175)) ([78cccfe](https://github.com/wmfs/lerna-sync/commit/78cccfe3f844d155cca8a14e16099e0b245e4bcb))
* **deps-dev:** update dependency conventional-changelog-conventionalcommits to v9.1.0 ([#164](https://github.com/wmfs/lerna-sync/issues/164)) ([c484a5d](https://github.com/wmfs/lerna-sync/commit/c484a5daaee460e6553b587e0e2bc2548146cdcc))
* **deps-dev:** update dependency mocha to v11.7.0 ([#160](https://github.com/wmfs/lerna-sync/issues/160)) ([3fdc35f](https://github.com/wmfs/lerna-sync/commit/3fdc35f5e06fcad8474ab531b8dd9256c12e57d5))
* **deps-dev:** update dependency mocha to v11.7.1 ([#161](https://github.com/wmfs/lerna-sync/issues/161)) ([2b1ecd0](https://github.com/wmfs/lerna-sync/commit/2b1ecd0d23c4a1994bfb7729781bed19e715d066))
* **deps-dev:** update dependency mocha to v11.7.2 ([#170](https://github.com/wmfs/lerna-sync/issues/170)) ([8395f13](https://github.com/wmfs/lerna-sync/commit/8395f138a5f49e01eac7e54925ca55f2db84dfc6))
* **deps-dev:** update dependency mocha to v11.7.3 ([#176](https://github.com/wmfs/lerna-sync/issues/176)) ([96668b9](https://github.com/wmfs/lerna-sync/commit/96668b91bc7c712e06dc1df686c98270a04908d1))
* **deps-dev:** update dependency mocha to v11.7.4 ([#177](https://github.com/wmfs/lerna-sync/issues/177)) ([e924b85](https://github.com/wmfs/lerna-sync/commit/e924b85339b882d1edb9280e77f1561dbfd970b1))
* **deps-dev:** update dependency semantic-release to v24.2.6 ([#162](https://github.com/wmfs/lerna-sync/issues/162)) ([1161c8e](https://github.com/wmfs/lerna-sync/commit/1161c8e33c2a86e5ccd012cc9ea82dfa3e9e8233))
* **deps-dev:** update dependency semantic-release to v24.2.7 ([#165](https://github.com/wmfs/lerna-sync/issues/165)) ([aa47ea1](https://github.com/wmfs/lerna-sync/commit/aa47ea1a22608db0d9a5b9eaaefa3d868fd71401))
* **deps-dev:** update dependency semantic-release to v24.2.8 ([#172](https://github.com/wmfs/lerna-sync/issues/172)) ([81610a2](https://github.com/wmfs/lerna-sync/commit/81610a2f59f60e808cd8cc6ae62c2827495739a8))
* **deps-dev:** update dependency semantic-release to v24.2.9 ([#174](https://github.com/wmfs/lerna-sync/issues/174)) ([7a5953a](https://github.com/wmfs/lerna-sync/commit/7a5953a5d783656ec012ee079b5bb1edba04e9b9))
* **deps-dev:** update dependency semantic-release to v25 ([#178](https://github.com/wmfs/lerna-sync/issues/178)) ([d66c22d](https://github.com/wmfs/lerna-sync/commit/d66c22d14ce30ba0d41c107fbb9ae8dd36ada1d2))
* **deps-dev:** update dependency semantic-release to v25.0.1 ([#179](https://github.com/wmfs/lerna-sync/issues/179)) ([f889988](https://github.com/wmfs/lerna-sync/commit/f88998809a6f6a9f95c41b37ad109995ed0e541a))
* **deps:** revert chai to non-esm ([588f41a](https://github.com/wmfs/lerna-sync/commit/588f41a21205208897ca4909826dd95a22b7af5c))

## [1.35.0](https://github.com/wmfs/lerna-sync/compare/v1.34.0...v1.35.0) (2025-06-16)

### Build system dependencies :hammer:

* **deps:** update dependency humanize-duration to v3.33.0 ([#157](https://github.com/wmfs/lerna-sync/issues/157)) ([d3ab979](https://github.com/wmfs/lerna-sync/commit/d3ab9797e421a5a133684e3150e16e4e11db597b))

## [1.34.0](https://github.com/wmfs/lerna-sync/compare/v1.33.0...v1.34.0) (2025-06-13)

### Build system dependencies :hammer:

* **deps-dev:** update dependency conventional-changelog-conventionalcommits to v9 ([#153](https://github.com/wmfs/lerna-sync/issues/153)) ([c2138c5](https://github.com/wmfs/lerna-sync/commit/c2138c52dd06681b9850aa300292073bf68a3277))
* **deps-dev:** update dependency mocha to v11.3.0 ([#150](https://github.com/wmfs/lerna-sync/issues/150)) ([9f3d706](https://github.com/wmfs/lerna-sync/commit/9f3d7067a7aa45faa7533cc94a25ad3065d21c64))
* **deps-dev:** update dependency mocha to v11.4.0 ([#152](https://github.com/wmfs/lerna-sync/issues/152)) ([3aa5c96](https://github.com/wmfs/lerna-sync/commit/3aa5c9601b7ad7d3550da351274553d76e822d67))
* **deps-dev:** update dependency mocha to v11.5.0 ([#156](https://github.com/wmfs/lerna-sync/issues/156)) ([866cdc1](https://github.com/wmfs/lerna-sync/commit/866cdc1ca8798d38854ef4b92f5874771985142d))
* **deps-dev:** update dependency mocha to v11.6.0 ([#158](https://github.com/wmfs/lerna-sync/issues/158)) ([42a8395](https://github.com/wmfs/lerna-sync/commit/42a8395bfc55c4b9a4ccd1fbecf779ce52a7cf90))
* **deps-dev:** update dependency semantic-release to v24.2.4 ([#151](https://github.com/wmfs/lerna-sync/issues/151)) ([13cf467](https://github.com/wmfs/lerna-sync/commit/13cf4679b00619834af77e06e81f1a9160600922))
* **deps-dev:** update dependency semantic-release to v24.2.5 ([#155](https://github.com/wmfs/lerna-sync/issues/155)) ([64ca0b7](https://github.com/wmfs/lerna-sync/commit/64ca0b77240420f099a9a0e33b38255b01a20de3))
* **deps:** update dependency glob to v11.0.3 ([#159](https://github.com/wmfs/lerna-sync/issues/159)) ([9d53b69](https://github.com/wmfs/lerna-sync/commit/9d53b69a26bad70a793c48b965d6f5e984b14f02))

## [1.33.0](https://github.com/wmfs/lerna-sync/compare/v1.32.0...v1.33.0) (2025-05-13)

### Build system dependencies :hammer:

* **deps-dev:** update dependency mocha to v11.2.2 ([#148](https://github.com/wmfs/lerna-sync/issues/148)) ([66e4338](https://github.com/wmfs/lerna-sync/commit/66e4338b339fede44e9e54d5fd6bc2b467467a9f))
* **deps:** update dependency humanize-duration to v3.32.2 ([#149](https://github.com/wmfs/lerna-sync/issues/149)) ([e9a7ad4](https://github.com/wmfs/lerna-sync/commit/e9a7ad478e2be5a1407ef1d1c72f5d708c449675))

## [1.32.0](https://github.com/wmfs/lerna-sync/compare/v1.31.0...v1.32.0) (2025-04-25)

### Build system dependencies :hammer:

* **deps-dev:** update dependency chai to v5.2.0 ([#145](https://github.com/wmfs/lerna-sync/issues/145)) ([444c408](https://github.com/wmfs/lerna-sync/commit/444c4081eebd06fcea71ead5d608c86ee00c0a11))
* **deps-dev:** update dependency mocha to v11.1.0 ([#143](https://github.com/wmfs/lerna-sync/issues/143)) ([06cafda](https://github.com/wmfs/lerna-sync/commit/06cafdae3b0b410d3e07a5bcf7edfca92cee8be1))
* **deps-dev:** update dependency semantic-release to v24.2.2 ([#144](https://github.com/wmfs/lerna-sync/issues/144)) ([ed2efd3](https://github.com/wmfs/lerna-sync/commit/ed2efd3f6986e5557594553642380f2c4f2989b7))
* **deps-dev:** update dependency semantic-release to v24.2.3 ([#146](https://github.com/wmfs/lerna-sync/issues/146)) ([e213184](https://github.com/wmfs/lerna-sync/commit/e213184ab383945c01f9f67281dd04058dec0dfe))
* **deps:** update dependency glob to v11.0.2 ([#147](https://github.com/wmfs/lerna-sync/issues/147)) ([06e4490](https://github.com/wmfs/lerna-sync/commit/06e4490d601c8aa1cba34a268eea307436fc6beb))

## [1.31.0](https://github.com/wmfs/lerna-sync/compare/v1.30.0...v1.31.0) (2025-01-10)

### Build system dependencies :hammer:

* **deps-dev:** [sc-29160] Resolve issue with semantic-release changelog notes ([#141](https://github.com/wmfs/lerna-sync/issues/141)) ([8b908c4](https://github.com/wmfs/lerna-sync/commit/8b908c43305ad72ee9b1dd3e0b8f6ffcba78ed06))
* **deps-dev:** update dependency mocha to v11 ([#139](https://github.com/wmfs/lerna-sync/issues/139)) ([23004e0](https://github.com/wmfs/lerna-sync/commit/23004e0319360041d919828f487ac1831b62070a))
* **deps-dev:** update dependency semantic-release to v24.2.1 ([#140](https://github.com/wmfs/lerna-sync/issues/140)) ([a2a0c20](https://github.com/wmfs/lerna-sync/commit/a2a0c20771ac910b6780f27109d3a10c32b9652b))
* **deps:** update dependency glob to v11.0.1 ([#142](https://github.com/wmfs/lerna-sync/issues/142)) ([d11dd94](https://github.com/wmfs/lerna-sync/commit/d11dd942e9812846bf63459e0001fb41a0d67e6b))

# [1.30.0](https://github.com/wmfs/lerna-sync/compare/v1.29.0...v1.30.0) (2024-11-06)

# [1.29.0](https://github.com/wmfs/lerna-sync/compare/v1.28.0...v1.29.0) (2024-11-06)

# [1.28.0](https://github.com/wmfs/lerna-sync/compare/v1.27.0...v1.28.0) (2024-11-06)

# [1.27.0](https://github.com/wmfs/lerna-sync/compare/v1.26.0...v1.27.0) (2024-11-04)

# [1.26.0](https://github.com/wmfs/lerna-sync/compare/v1.25.0...v1.26.0) (2024-11-04)

# [1.25.0](https://github.com/wmfs/lerna-sync/compare/v1.24.0...v1.25.0) (2024-11-04)

# [1.24.0](https://github.com/wmfs/lerna-sync/compare/v1.23.0...v1.24.0) (2024-11-04)

# [1.23.0](https://github.com/wmfs/lerna-sync/compare/v1.22.0...v1.23.0) (2023-06-29)


### 🛠 Builds

* **deps-dev:** update dependency semantic-release to v21.0.6 ([5ad719c](https://github.com/wmfs/lerna-sync/commit/5ad719c3dd35c9d01a647feeda35703ff645f7d1))
* **deps:** update dependency dottie to v2.0.6 ([4d1e096](https://github.com/wmfs/lerna-sync/commit/4d1e09636a76caca568b623deac502ce5e1c84cf))

# [1.22.0](https://github.com/wmfs/lerna-sync/compare/v1.21.0...v1.22.0) (2023-06-20)


### 🛠 Builds

* **deps-dev:** update dependency semantic-release to v21.0.5 ([7e344f3](https://github.com/wmfs/lerna-sync/commit/7e344f3142212529b782d5210a1c60d5185a6540))
* **deps:** update dependency dottie to v2.0.4 [security] ([39c4bf2](https://github.com/wmfs/lerna-sync/commit/39c4bf2226cefc72b4f3fb819a8b74d228d0cd84))

# [1.21.0](https://github.com/wmfs/lerna-sync/compare/v1.20.1...v1.21.0) (2023-06-07)


### 🛠 Builds

* **deps-dev:** update dependency semantic-release to v21.0.3 ([34ee4f4](https://github.com/wmfs/lerna-sync/commit/34ee4f4842546fa5bf2da797dbdff74bd70d0fce))
* **deps-dev:** update dependency standard to v17.1.0 ([e5017f1](https://github.com/wmfs/lerna-sync/commit/e5017f1482725f636a3d45a6f30d2a578945738b))
* **deps:** update dependency dottie to v2.0.3 ([1af4623](https://github.com/wmfs/lerna-sync/commit/1af46237baebbc070e7b246b6a23cedeeedea99b))

## [1.20.1](https://github.com/wmfs/lerna-sync/compare/v1.20.0...v1.20.1) (2023-05-10)


### 🐛 Bug Fixes

* downgrade chalk, apply windows path fix [sc-19703] ([09c1863](https://github.com/wmfs/lerna-sync/commit/09c186367984caea445775ca5a325bff5bc58f24))


### 🛠 Builds

* **deps-dev:** update dependency [@semantic-release](https://github.com/semantic-release)/changelog to v6.0.2 ([701bc99](https://github.com/wmfs/lerna-sync/commit/701bc997b0704dc0ecbd7ffa6d689a8a6e5a5d32))
* **deps-dev:** update dependency [@semantic-release](https://github.com/semantic-release)/changelog to v6.0.3 ([69f856a](https://github.com/wmfs/lerna-sync/commit/69f856aa853fd7989e4d147aea894a1b35beecab))
* **deps-dev:** update dependency chai to v4.3.7 ([a153597](https://github.com/wmfs/lerna-sync/commit/a15359725b91e7c37097aead08847dff7eb6c5df))
* **deps-dev:** update dependency mocha to v10.2.0 ([4403d67](https://github.com/wmfs/lerna-sync/commit/4403d674ef11a4a24d36025ffaf30536ab6ce43e))
* **deps-dev:** update dependency semantic-release to v20 ([687823c](https://github.com/wmfs/lerna-sync/commit/687823cc9c990fafcff3803deb11fccbf8306156))
* **deps-dev:** update dependency semantic-release to v20.0.1 ([c843f0c](https://github.com/wmfs/lerna-sync/commit/c843f0cb7e50f7c0f4d3a3f1d3436e8df6c2e823))
* **deps-dev:** update dependency semantic-release to v20.0.2 ([89ebf21](https://github.com/wmfs/lerna-sync/commit/89ebf21674a306147acbc9b9b37631bbe48c40a4))
* **deps-dev:** update dependency semantic-release to v20.0.3 ([1dc975d](https://github.com/wmfs/lerna-sync/commit/1dc975dff8bb8468dbe1d428001f3d2482c307fc))
* **deps-dev:** update dependency semantic-release to v20.0.4 ([1430a9b](https://github.com/wmfs/lerna-sync/commit/1430a9ba61f8af14a08efe00ac556cb6fc6411e4))
* **deps-dev:** update dependency semantic-release to v20.1.0 ([e11bc23](https://github.com/wmfs/lerna-sync/commit/e11bc2334f77d455ee17cfba55de1ad0e78e12fc))
* **deps-dev:** update dependency semantic-release to v20.1.1 ([500e1fa](https://github.com/wmfs/lerna-sync/commit/500e1fa97480e3ed3b8f515a5531e887f476bfbf))
* **deps-dev:** update dependency semantic-release to v20.1.3 ([68511a3](https://github.com/wmfs/lerna-sync/commit/68511a3b67d8f694a44a46cd9c775b168ea0f7dc))
* **deps-dev:** update dependency semantic-release to v21 ([b094001](https://github.com/wmfs/lerna-sync/commit/b0940012b45cc3dcd71512b043b0a0f54bbd0b3c))
* **deps-dev:** update dependency semantic-release to v21.0.1 ([038787e](https://github.com/wmfs/lerna-sync/commit/038787e69b8763197056a3139d88de1bd9123122))
* **deps-dev:** update dependency semantic-release to v21.0.2 ([745b63f](https://github.com/wmfs/lerna-sync/commit/745b63f9ff18e4c5a1358147788d0e2d148a5a80))

# [1.20.0](https://github.com/wmfs/lerna-sync/compare/v1.19.0...v1.20.0) (2022-11-02)


### 🛠 Builds

* **deps:** revert dependency chalk to v4 ([52df0e0](https://github.com/wmfs/lerna-sync/commit/52df0e09a7d38402e937cc26cf8bf4ae15b3408e))

# [1.19.0](https://github.com/wmfs/lerna-sync/compare/v1.18.0...v1.19.0) (2022-11-02)


### 🛠 Builds

* **deps:** update dependency chalk to v5 ([6e4fd30](https://github.com/wmfs/lerna-sync/commit/6e4fd30328534786edca7eea8a83df729a0cf052))

# [1.18.0](https://github.com/wmfs/lerna-sync/compare/v1.17.0...v1.18.0) (2022-11-02)


### 🛠 Builds

* **deps:** update dependency glob to v8 ([a5c3cb6](https://github.com/wmfs/lerna-sync/commit/a5c3cb6442dc836b4c5c11dc52012d016f6a7058))

# [1.17.0](https://github.com/wmfs/lerna-sync/compare/v1.16.0...v1.17.0) (2022-11-02)


### 🛠 Builds

* **deps:** update dependency glob to v7.2.3 ([a2a2bb3](https://github.com/wmfs/lerna-sync/commit/a2a2bb3c47b361144e1be42ddb78f262c992e4fb))

# [1.16.0](https://github.com/wmfs/lerna-sync/compare/v1.15.0...v1.16.0) (2022-11-02)


### 🛠 Builds

* **deps:** update dependency humanize-duration to v3.27.3 ([afd369f](https://github.com/wmfs/lerna-sync/commit/afd369fc982de89ef2278d21b50ecd7adf7df57c))

# [1.15.0](https://github.com/wmfs/lerna-sync/compare/v1.14.0...v1.15.0) (2022-11-02)


### 🛠 Builds

* **deps-dev:** update dependency chai to v4.3.5 ([d18bbf0](https://github.com/wmfs/lerna-sync/commit/d18bbf01192c6c2dd3ad38ba77ac0fac948f4671))
* **deps-dev:** update dependency chai to v4.3.6 ([3ac172c](https://github.com/wmfs/lerna-sync/commit/3ac172c9ec4a69c09667e661cd95d6f80a5cbaef))
* **deps-dev:** update dependency mocha to v10 ([8f07f68](https://github.com/wmfs/lerna-sync/commit/8f07f685397d8d6ad83b2bcf7da9924d91fcbbb4))
* **deps-dev:** update dependency mocha to v10.1.0 ([ab2f08a](https://github.com/wmfs/lerna-sync/commit/ab2f08a9891b1dcb2119d456ea93fe3fd0c5a7e6))
* **deps-dev:** update dependency mocha to v9.2.1 ([47d99e2](https://github.com/wmfs/lerna-sync/commit/47d99e2cf3d47de46f3abfb1e2617b7187c31de4))
* **deps-dev:** update dependency mocha to v9.2.2 ([a26b2bd](https://github.com/wmfs/lerna-sync/commit/a26b2bd13c52a2c2266b7965ddd30237b9513f92))
* **deps-dev:** update dependency semantic-release to v19.0.3 ([ce9c027](https://github.com/wmfs/lerna-sync/commit/ce9c027f5165bc4135850872f16abdea4c7e75aa))
* **deps-dev:** update dependency semantic-release to v19.0.5 ([99d8bee](https://github.com/wmfs/lerna-sync/commit/99d8bee31fc69913317d1e386244ce62e0cdeab7))
* **deps-dev:** update dependency standard to v17 ([6714d36](https://github.com/wmfs/lerna-sync/commit/6714d366f06754a25139f37733a98762647bb411))
* **deps:** update dependency [@octokit](https://github.com/octokit)/graphql to v5 ([2b67de2](https://github.com/wmfs/lerna-sync/commit/2b67de25a1afa64fe8fc4ef29e8e09e524e63e74))


### 💎 Styles

* standard --fix ([e5cd021](https://github.com/wmfs/lerna-sync/commit/e5cd021087d56c31fcb8b357386f833af88d4cb2))
* standard --fix ([1a5841f](https://github.com/wmfs/lerna-sync/commit/1a5841fd606a7d41c47a9bbcbcecdffa4a98c6b3))

# [1.14.0](https://github.com/wmfs/lerna-sync/compare/v1.13.0...v1.14.0) (2022-01-25)


### 🛠 Builds

* **deps:** update dependency jsonfile to v6.1.0 ([256e70a](https://github.com/wmfs/lerna-sync/commit/256e70a792fc13f74ce334c76fe40fabeff73675))

# [1.13.0](https://github.com/wmfs/lerna-sync/compare/v1.12.0...v1.13.0) (2022-01-25)


### 🛠 Builds

* **deps:** update dependency chalk to v4.1.2 ([0507e4a](https://github.com/wmfs/lerna-sync/commit/0507e4a67fc3b57f8b7db1178c7a3fe6b418d632))

# [1.12.0](https://github.com/wmfs/lerna-sync/compare/v1.11.0...v1.12.0) (2022-01-25)


### 🛠 Builds

* **deps:** update dependency glob to v7.2.0 ([2bdbe29](https://github.com/wmfs/lerna-sync/commit/2bdbe298e915aca46c31e42dfa8ae4ba0ffa28d6))
* **deps:** update dependency humanize-duration to v3.27.1 ([c275c59](https://github.com/wmfs/lerna-sync/commit/c275c59b44148b52151ebfd56432cc1a69c148f9))

# [1.11.0](https://github.com/wmfs/lerna-sync/compare/v1.10.0...v1.11.0) (2022-01-25)


### 🛠 Builds

* **deps-dev:** update dependency [@semantic-release](https://github.com/semantic-release)/changelog to v6 ([4257b58](https://github.com/wmfs/lerna-sync/commit/4257b585eee492963446faeb9ca3859374e44090))
* **deps-dev:** update dependency [@semantic-release](https://github.com/semantic-release)/git to v10 ([e8cf998](https://github.com/wmfs/lerna-sync/commit/e8cf9985cf1535aac7eae3ce685b372132728fb1))
* **deps-dev:** update dependency [@semantic-release](https://github.com/semantic-release)/git to v9.0.1 ([2d3b883](https://github.com/wmfs/lerna-sync/commit/2d3b883b6e0e0a9ea19efde8c61270f5c1cc2ef6))
* **deps-dev:** update dependency mocha to v9.1.1 ([911907a](https://github.com/wmfs/lerna-sync/commit/911907a616304c3fd9e63c59b54530f385f96c60))
* **deps-dev:** update dependency mocha to v9.1.2 ([7d0774d](https://github.com/wmfs/lerna-sync/commit/7d0774d4de73caa04f3a95db558e5b6acf5e888b))
* **deps-dev:** update dependency mocha to v9.1.3 ([683c555](https://github.com/wmfs/lerna-sync/commit/683c555745e762bbc1156ffa2ae3d352e1257b45))
* **deps-dev:** update dependency mocha to v9.1.4 ([b7cfaef](https://github.com/wmfs/lerna-sync/commit/b7cfaefdc28ef0002e31e7222d11675bc3cfc021))
* **deps-dev:** update dependency mocha to v9.2.0 ([01cbef9](https://github.com/wmfs/lerna-sync/commit/01cbef9331fec13d87f68000b3acf81f6fa5ab31))
* **deps-dev:** update dependency semantic-release to v17.4.7 ([694a7c0](https://github.com/wmfs/lerna-sync/commit/694a7c02c927372848b951a82674253dcfab203a))
* **deps-dev:** update dependency semantic-release to v18 ([deee5b9](https://github.com/wmfs/lerna-sync/commit/deee5b976d7531e013353ecf77335bad96b9514e))
* **deps-dev:** update dependency semantic-release to v18.0.1 ([130cd76](https://github.com/wmfs/lerna-sync/commit/130cd7679333b0fe060f22ebae55348c2d44bbfe))
* **deps-dev:** update dependency semantic-release to v19 ([d9f94f0](https://github.com/wmfs/lerna-sync/commit/d9f94f07c4db4c1eee0279a3c13b2dbf13038c8c))
* **deps-dev:** update semantic-release monorepo ([e749bba](https://github.com/wmfs/lerna-sync/commit/e749bba832017fc63e0c61e042edf1a2a73ce6c5))
* **deps:** update dependency [@octokit](https://github.com/octokit)/graphql to v4.8.0 ([b16cdbb](https://github.com/wmfs/lerna-sync/commit/b16cdbb6e724852c1293b0fb5a5cfaa68372d12e))

# [1.10.0](https://github.com/wmfs/lerna-sync/compare/v1.9.1...v1.10.0) (2021-08-24)


### 🛠 Builds

* **deps:** update dependency lodash to v4.17.21 [security] ([18e25a2](https://github.com/wmfs/lerna-sync/commit/18e25a23f625db65777bec706fa8eec5500736eb))
* **deps-dev:** update dependency chai to v4.3.4 ([4d409c3](https://github.com/wmfs/lerna-sync/commit/4d409c3940d96adc73eacc895fa9190cf428e5b9))
* **deps-dev:** update dependency codecov to v3.8.3 ([25d952a](https://github.com/wmfs/lerna-sync/commit/25d952a30bc25938477036d2590c4e60df899c43))
* **deps-dev:** update dependency mocha to v8.4.0 ([6b0b6a4](https://github.com/wmfs/lerna-sync/commit/6b0b6a4b88e6d2dcfc39255842652aa68d9b47d8))
* **deps-dev:** update dependency mocha to v9 ([e41c289](https://github.com/wmfs/lerna-sync/commit/e41c289b8c93f900386c55f2fe726102d6e6f2b8))
* **deps-dev:** update dependency mocha to v9.1.0 ([f9d53c6](https://github.com/wmfs/lerna-sync/commit/f9d53c6e44c5c8a1ab78ce08d3da590ca252d0e3))
* **deps-dev:** update dependency semantic-release to v17.2.3 [security] ([af1fa4b](https://github.com/wmfs/lerna-sync/commit/af1fa4be92bef793ebe1ecb3b2cf9c84ecc98fbd))
* **deps-dev:** update dependency semantic-release to v17.4.4 ([302515f](https://github.com/wmfs/lerna-sync/commit/302515fe14dbc4eb8501a635d4f8e8fc16291bb0))
* **deps-dev:** update dependency semantic-release to v17.4.5 ([8fbd018](https://github.com/wmfs/lerna-sync/commit/8fbd018ffd30cd41fe139fa5a30a61d708f4afe5))
* **deps-dev:** update dependency semantic-release to v17.4.6 ([59911e5](https://github.com/wmfs/lerna-sync/commit/59911e59dfe648f80e3e06c1afe61716a8a2bc27))


### ♻️ Chores

* add renovate config [ch6600] ([5f5ba4f](https://github.com/wmfs/lerna-sync/commit/5f5ba4fe1e74da2f9f591da1926371e55166a056))

## [1.9.1](https://github.com/wmfs/lerna-sync/compare/v1.9.0...v1.9.1) (2020-10-28)


### 🐛 Bug Fixes

* this.messages is not a function ([9b9ccee](https://github.com/wmfs/lerna-sync/commit/9b9ccee9c3bfbe29ca0c0814cd74a53ca784edfd))


### ⚙️ Continuous Integrations

* **circle:** authenticate Docker image pull [ch2767] ([03e961b](https://github.com/wmfs/lerna-sync/commit/03e961bd4bf0668b613be934ff7e08109edc9f0a))
* **circle:** cache dependencies [ch2770] ([8642825](https://github.com/wmfs/lerna-sync/commit/8642825ed775b67aa1f8d4f06026b3b29a0debe4))
* **circle:** separate linting job [ch1009] ([2592063](https://github.com/wmfs/lerna-sync/commit/25920636485833f09df5e2414608af6ecf1c5c20))
* **circle:** update build environment variable context name [ch2771] ([a64fd63](https://github.com/wmfs/lerna-sync/commit/a64fd637f55ae2269bed5993821f43556627f97b))

# [1.9.0](https://github.com/wmfs/lerna-sync/compare/v1.8.0...v1.9.0) (2020-10-21)


### 🐛 Bug Fixes

* breaking change in [@octokit](https://github.com/octokit)/graphql ([90bb6fa](https://github.com/wmfs/lerna-sync/commit/90bb6faa341400a44ed72b9de5f972e4909f44f6))


### 🛠 Builds

* **deps:** update all dependencies ([a4eff5b](https://github.com/wmfs/lerna-sync/commit/a4eff5b7bdb984ca16e443739f8f0820d45b16c4))
* **deps-dev:** bump codecov from 3.6.5 to 3.7.1 ([b9483f4](https://github.com/wmfs/lerna-sync/commit/b9483f4d2ea535c7078736d3d1d1e0e30823d763))


### 📦 Code Refactoring

* standard linting ([fb1bfc1](https://github.com/wmfs/lerna-sync/commit/fb1bfc1a4dce77fac335b055945d61447d1a6f8e))


### ⚙️ Continuous Integrations

* **circle:** separate lint job [ch1009] ([3657fb8](https://github.com/wmfs/lerna-sync/commit/3657fb8a016b96b755a3b5dc97fd55acf46b7459))

# [1.8.0](https://github.com/wmfs/lerna-sync/compare/v1.7.0...v1.8.0) (2020-07-20)


### 🛠 Builds

* **deps:** bump lodash from 4.17.15 to 4.17.19 ([feac419](https://github.com/wmfs/lerna-sync/commit/feac419348805fc7e670a59a5bb37363ad4fcfe6))
* **deps-dev:** update semantic-release dev dependencies ([021239e](https://github.com/wmfs/lerna-sync/commit/021239ee4e903e1c63aae652a42aeecb5806ea63))


### ⚙️ Continuous Integrations

* **circle:** add context env var config to config.yml ([ec28eb7](https://github.com/wmfs/lerna-sync/commit/ec28eb7b775457444ed878d4246c0e88b175f4e2))
* **circle:** use updated circle node image [skip ci] ([6740b0b](https://github.com/wmfs/lerna-sync/commit/6740b0b1c06fb6c9c6fcbba8954aed04fb29bb3f))

# [1.7.0](https://github.com/wmfs/lerna-sync/compare/v1.6.0...v1.7.0) (2020-02-26)


### ✨ Features

* **lerna-sync:** standard fixes and clarify branches not on master when syncing ([ab4218d](https://github.com/wmfs/lerna-sync/commit/ab4218d9b0f3c6fd6e3f1e0b80e7e28131628d68))


### 🛠 Builds

* **deps-dev:** bump codecov from 3.6.1 to 3.6.5 ([fd00331](https://github.com/wmfs/lerna-sync/commit/fd0033164cc0a913eaa39aa365b4f80a7b8ae982))
* **deps-dev:** bump packages ([5899da1](https://github.com/wmfs/lerna-sync/commit/5899da12f452c4f841c8d8b27c2ac94db1e49129))

# [1.6.0](https://github.com/wmfs/lerna-sync/compare/v1.5.0...v1.6.0) (2019-09-27)


### 🛠 Builds

* **deps:** Update lodash version to 4.17.15 ([8a43c57](https://github.com/wmfs/lerna-sync/commit/8a43c57))


### 📚 Documentation

* Add CircleCI badge ([76785e2](https://github.com/wmfs/lerna-sync/commit/76785e2))


### ⚙️ Continuous Integrations

* **circle:** Add CircleCI config ([ab4ac03](https://github.com/wmfs/lerna-sync/commit/ab4ac03))
* **travis:** Remove Travis config ([c1b3ee6](https://github.com/wmfs/lerna-sync/commit/c1b3ee6))

# [1.5.0](https://github.com/wmfs/lerna-sync/compare/v1.4.0...v1.5.0) (2019-01-28)


### ✨ Features

* Tagged to show-up inside of the tymly monorepo itself. ([5dd2357](https://github.com/wmfs/lerna-sync/commit/5dd2357))

# [1.4.0](https://github.com/wmfs/lerna-sync/compare/v1.3.0...v1.4.0) (2019-01-28)


### ✨ Features

* Remove traces of Tymly (moved to https://github.comi/wmfs/tymly). ([eead846](https://github.com/wmfs/lerna-sync/commit/eead846))


### 📚 Documentation

* Beginnings of some documentation. ([4e7492b](https://github.com/wmfs/lerna-sync/commit/4e7492b))
* Fixes some documentation typos. ([07d302f](https://github.com/wmfs/lerna-sync/commit/07d302f))
* Fixes some more documentation typos. ([c017798](https://github.com/wmfs/lerna-sync/commit/c017798))

# [1.3.0](https://github.com/wmfs/lerna-sync/compare/v1.2.0...v1.3.0) (2019-01-27)


### ✨ Features

* Remove output of clone command. ([8ac4090](https://github.com/wmfs/lerna-sync/commit/8ac4090))

# [1.2.0](https://github.com/wmfs/lerna-sync/compare/v1.1.0...v1.2.0) (2019-01-26)


### ✨ Features

* Analyze dev-dependencies as well, when offering next-step advice. ([1a2dda2](https://github.com/wmfs/lerna-sync/commit/1a2dda2))


### 📚 Documentation

* add travis badge ([2a5fad2](https://github.com/wmfs/lerna-sync/commit/2a5fad2))

# [1.1.0](https://github.com/wmfs/lerna-sync/compare/v1.0.0...v1.1.0) (2019-01-25)


### ✨ Features

* Fix linting. ([60acc7d](https://github.com/wmfs/lerna-sync/commit/60acc7d))
* Handle a few more loose ends. ([0ebc96a](https://github.com/wmfs/lerna-sync/commit/0ebc96a))

# 1.0.0 (2019-01-24)


### ✨ Features

* Add better messaging. ([57498b3](https://github.com/wmfs/lerna-sync/commit/57498b3))
* Add processing of dependencies. ([9145e26](https://github.com/wmfs/lerna-sync/commit/9145e26))
* Add pull/clone actions. ([9cffd56](https://github.com/wmfs/lerna-sync/commit/9cffd56))
* Beginnings of Standard-test passing. ([5a24561](https://github.com/wmfs/lerna-sync/commit/5a24561))
* Initial commit. ([91ed679](https://github.com/wmfs/lerna-sync/commit/91ed679))
* Initial commit. ([671fbd8](https://github.com/wmfs/lerna-sync/commit/671fbd8))


### 🛠 Builds

* add semantic-release config ([7e6da0c](https://github.com/wmfs/lerna-sync/commit/7e6da0c))
* update package.json with required config ([718f555](https://github.com/wmfs/lerna-sync/commit/718f555))


### ⚙️ Continuous Integrations

* add travis config ([9518f27](https://github.com/wmfs/lerna-sync/commit/9518f27))


### ♻️ Chores

* update .gitignore ([35b5f13](https://github.com/wmfs/lerna-sync/commit/35b5f13))

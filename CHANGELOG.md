# Changelog

## [0.6.1](https://github.com/bocan/bocan-music-android/compare/v0.6.0...v0.6.1) (2026-12-31)


### Fixed

* **deps:** update dependency androidx.activity:activity-compose to v1.13.1 ([5bf6090](https://github.com/bocan/bocan-music-android/commit/5bf6090e95b72208fb2586a60a9229708ea10844))
* **deps:** update dependency androidx.compose:compose-bom to v2026.12.00 ([af5bb6e](https://github.com/bocan/bocan-music-android/commit/af5bb6e19d0d7ca879fc17e1da641dc8fbf5b108))
* **deps:** update dependency androidx.core:core-ktx to v1.20.0 ([05eb638](https://github.com/bocan/bocan-music-android/commit/05eb638d49581e22d668b00bf0103e8be5067092))
* **deps:** update dependency io.coil-kt.coil3:coil-compose to v3.7.0 ([776d314](https://github.com/bocan/bocan-music-android/commit/776d314218255456754e6a98f378fb6d45690334))
* **deps:** update detekt to v2.0.0-alpha.7 ([883dbc8](https://github.com/bocan/bocan-music-android/commit/883dbc8a05af0bcf39a656503617cc3f2ef38365))
* **deps:** update media3 to v1.11.2 ([7eb89e1](https://github.com/bocan/bocan-music-android/commit/7eb89e14a7e7cb666c6a51ed4533ae3216df3bb3))

## [0.6.0](https://github.com/bocan/bocan-music-android/compare/v0.5.0...v0.6.0) (2026-11-26)


### Added

* **app:** an A to Z rail on the Artists and Genres tabs ([c130527](https://github.com/bocan/bocan-music-android/commit/c1305276920a01a21b801416e8c9e341242814a9))
* **playback:** a song tapped in the car queues its whole list ([ff9a27b](https://github.com/bocan/bocan-music-android/commit/ff9a27b61122c70e56124384a3f4619fee963bb6))


### Fixed

* **deps:** update dependency androidx.compose:compose-bom to v2026.11.01 ([a30a7aa](https://github.com/bocan/bocan-music-android/commit/a30a7aab693bf7a2942aad6f517078deeccef810))

## [0.5.0](https://github.com/bocan/bocan-music-android/compare/v0.4.0...v0.5.0) (2026-11-20)


### Added

* **persistence:** add the car browse and one-shot search queries ([a94bd6b](https://github.com/bocan/bocan-music-android/commit/a94bd6bfe148907ba540b5ee2cb608e2a371f6c8))
* **playback:** add letter buckets for the car's long lists ([0758bcb](https://github.com/bocan/bocan-music-android/commit/0758bcb7fe81cb8a3bc913679a23eb16660ded7a))
* **playback:** build car browse items and style hints in one place ([00973ca](https://github.com/bocan/bocan-music-android/commit/00973ca1f9039e5f7917e20923a407ffcb4a038e))
* **playback:** reshape the car tree into tabs, letters, and no silent cap ([19894a9](https://github.com/bocan/bocan-music-android/commit/19894a99f3a2629be93824667f1a638c29538f93))
* **playback:** search and voice for the car ([15777b3](https://github.com/bocan/bocan-music-android/commit/15777b36290411827e62117f9e8d120a8814d868))


### Fixed

* **app:** bottom sheets open far enough to show their contents in landscape ([ef05e68](https://github.com/bocan/bocan-music-android/commit/ef05e68154d6ab3b68a411f8e11108a889c5d598))
* **app:** Cancel stops a sync still waiting for discovery ([5729504](https://github.com/bocan/bocan-music-android/commit/572950444580b6da1a722aa8aa6c9586bf99b00c))
* **app:** connect to the playback session at launch so the saved queue comes back ([760a62a](https://github.com/bocan/bocan-music-android/commit/760a62a39b63f132cdb2558ad114be0b20de54eb))
* **app:** one swipe removes one queue row ([57e6bdc](https://github.com/bocan/bocan-music-android/commit/57e6bdc20f517de1bc2b049de395380280f5de10))
* **app:** one sync engine per paired Mac, even when callers race ([c987c0f](https://github.com/bocan/bocan-music-android/commit/c987c0fe44ac82840aa54b8c2be0ffe727e4402f))
* **app:** register the tag audit module before loading it so Python 3.14 imports it ([ad9c04f](https://github.com/bocan/bocan-music-android/commit/ad9c04fefb2167ed5a0f76e8ea1537baed65a711))
* **app:** the A to Z rail follows the sort and reaches every letter ([c2b64f0](https://github.com/bocan/bocan-music-android/commit/c2b64f04b6a168e21e85202bc64a0b82263a7202))
* **app:** the album header puts its cover beside the buttons in landscape ([62accfb](https://github.com/bocan/bocan-music-android/commit/62accfb57885e533266b89067c72eb35234719e5))
* **app:** the e2e runner never reports an earlier run's results ([8272283](https://github.com/bocan/bocan-music-android/commit/8272283edbdaf53cab47e5993d647e3587bb28f8))
* **app:** under repeat all the Now Playing swipes wrap like the buttons ([d90b172](https://github.com/bocan/bocan-music-android/commit/d90b172b072e855cd73f32ac422c9336a92bda32))
* **build:** open jdk.internal.access to test JVMs for Robolectric 4.17 ([1e74ea6](https://github.com/bocan/bocan-music-android/commit/1e74ea6f1a79923a9517077831488d8611cd3fa3))
* **deps:** update dependency androidx.compose:compose-bom to v2026.09.00 ([0cf41fb](https://github.com/bocan/bocan-music-android/commit/0cf41fb44e59b67063db0fbfb14212a746c2e5c1))
* **deps:** update dependency androidx.core:core-ktx to v1.19.1 ([ae8865a](https://github.com/bocan/bocan-music-android/commit/ae8865a36b917f9bb7a19dc5a8f4d11198a9eff3))
* **deps:** update dependency androidx.navigation:navigation-compose to v2.10.2 ([c867222](https://github.com/bocan/bocan-music-android/commit/c867222b932ec47ce16a058f062d0bd534b2d921))
* **deps:** update dependency androidx.palette:palette-ktx to v1.1.0 ([613c4a0](https://github.com/bocan/bocan-music-android/commit/613c4a0959501b662be0d490499201879f66af62))
* **deps:** update dependency com.github.triplet.gradle:play-publisher to v3.13.0 ([ebeac5f](https://github.com/bocan/bocan-music-android/commit/ebeac5fd73589c0e5398838555332b5bb1f5cf27))
* **deps:** update dependency com.github.triplet.gradle:play-publisher to v4 ([c76540c](https://github.com/bocan/bocan-music-android/commit/c76540c557e1d60cd6db67ae9682b6aae5451a17))
* **deps:** update dependency com.github.triplet.gradle:play-publisher to v4.1.2 ([08a875b](https://github.com/bocan/bocan-music-android/commit/08a875b627ab84aa0ade85046759a8b6270f287a))
* **deps:** update dependency org.jetbrains.kotlinx:kotlinx-serialization-json to v1.13.0 ([2191e61](https://github.com/bocan/bocan-music-android/commit/2191e61011129c33ce77d88b0334c9824869dc41))
* **deps:** update dependency org.robolectric:robolectric to v4.18 ([aed8986](https://github.com/bocan/bocan-music-android/commit/aed8986f2474bb29bfef3550965b9ae3c68c4d1d))
* **deps:** update dependency org.robolectric:robolectric to v4.18.1 ([1ca053f](https://github.com/bocan/bocan-music-android/commit/1ca053f3384a1a686e9b2b0ac32bbd7b48141b87))
* **deps:** update glance to v1.2.0 ([c8a6328](https://github.com/bocan/bocan-music-android/commit/c8a63285d86857d02dbc58e25b15970f6b861015))
* **deps:** update sqlite to v2.7.1 ([e2319be](https://github.com/bocan/bocan-music-android/commit/e2319be2bf2a6a20568e4c1814074e197928a1f3))
* **playback:** log an expected PlaybackError from a browse future as a warning ([c9fc568](https://github.com/bocan/bocan-music-android/commit/c9fc568131d2463c5c1d2fb406da6262e73c1824))
* **sync:** a cancelled sync is not restarted when discovery sees the Mac ([04ab0d1](https://github.com/bocan/bocan-music-android/commit/04ab0d10aab8aa3d2530724b07bd393fb93c1c54))
* **sync:** a part renamed away by another writer no longer crashes the sync ([0329fc6](https://github.com/bocan/bocan-music-android/commit/0329fc644b9f732c72fc125a28ba056001ea16cf))
* **sync:** cancelling a sync stops its run, not only the wait on it ([6b6efda](https://github.com/bocan/bocan-music-android/commit/6b6efdaa4ada83809d75494ea6652c1e2f055669))
* **sync:** every wrong pairing code clears the field and is announced ([1e6f550](https://github.com/bocan/bocan-music-android/commit/1e6f550398472be289937fec0d0645fd88d58811))
* **sync:** the sync service lives until the runs it launched end ([89618bd](https://github.com/bocan/bocan-music-android/commit/89618bdf72e7c7e6572ca6991d22a80413404d8b))


### Changed

* **app:** drop the pairing screen's Done button, which no host shows ([107d796](https://github.com/bocan/bocan-music-android/commit/107d7969706da9d26f3621341c5c8c3112dfdcb5))
* **app:** one shared top-bar back button ([ef70fe4](https://github.com/bocan/bocan-music-android/commit/ef70fe41a3222d005874a5d2c1dd4803a0e69101))

## [0.4.0](https://github.com/bocan/bocan-music-android/compare/v0.3.2...v0.4.0) (2026-09-07)


### Added

* **app:** seed the bundled demo album on a fresh unpaired install ([f6ac7ba](https://github.com/bocan/bocan-music-android/commit/f6ac7ba7a33f4ef47383477c20f2f06e83b117f5))
* **app:** seed the demo podcast and serve its chapters from the assets ([a419731](https://github.com/bocan/bocan-music-android/commit/a419731e03a409fc35830866b78d30f0c03053aa))
* **persistence:** delete one lyrics cache row ([1f8daa2](https://github.com/bocan/bocan-music-android/commit/1f8daa2637ad9e91cf08f349d7cde7b26ea934fc))


### Fixed

* **app:** read the Now Playing ambient colour through the content resolver ([6b57383](https://github.com/bocan/bocan-music-android/commit/6b5738399154ef9a7367569d4a7313c44d62faaf))
* **app:** show the playing track's cover in the mini player ([0829cda](https://github.com/bocan/bocan-music-android/commit/0829cda216b726c2ef7e06f740ce1bd6a585db98))
* **playback:** connect the transport on demand so a cold-start play is never dropped ([210e4d7](https://github.com/bocan/bocan-music-android/commit/210e4d717339178dad43cd70cfe22dc051dee980))
* **playback:** grant System UI read on artwork so lock screen art loads ([9b00192](https://github.com/bocan/bocan-music-android/commit/9b00192900169fc2c19361b980624f073c71c55f))
* **sync:** wait out a 503 busy on a file download instead of failing the item ([a8ef8b7](https://github.com/bocan/bocan-music-android/commit/a8ef8b791aa4a062ab09835d745ce3cf7443f982))

## [0.3.2](https://github.com/bocan/bocan-music-android/compare/v0.3.1...v0.3.2) (2026-08-19)


### Fixed

* **app:** hold discovery until the local network grant lands ([708f94c](https://github.com/bocan/bocan-music-android/commit/708f94c087df0882789d1b847dee22e09d118f93))
* **app:** stop password managers offering to save the pairing code ([6e791ab](https://github.com/bocan/bocan-music-android/commit/6e791ab5bcb6e200871fe3944b6e50b17b358674))
* **playback:** keep one playback order by intercepting external shuffle toggles ([5b88be0](https://github.com/bocan/bocan-music-android/commit/5b88be07021e9a28324264a297c0eba22244fe92))
* **sync:** adopt the Android 17 local network permission ([4c18799](https://github.com/bocan/bocan-music-android/commit/4c187990865fefccc0ba6bd26b7db24576efacf0))

## [0.3.1](https://github.com/bocan/bocan-music-android/compare/v0.3.0...v0.3.1) (2026-07-28)


### Fixed

* **app:** keep the search field cursor steady while typing ([1339a8e](https://github.com/bocan/bocan-music-android/commit/1339a8ec31c713648e96ae5f75076b4a4508c374))
* **playback:** grant controllers read on artwork so Android Auto shows covers ([6b23ee8](https://github.com/bocan/bocan-music-android/commit/6b23ee8697695054168d1189880ad3ead73839ff))
* **sync:** restart mDNS discovery instead of ending it on failure ([90f5b2f](https://github.com/bocan/bocan-music-android/commit/90f5b2f2de37dcd437df0b2794f7cc700ec49902))

## [0.3.0](https://github.com/bocan/bocan-music-android/compare/v0.2.0...v0.3.0) (2026-07-14)


### Added

* **app:** cap list content to a readable width on wide screens ([d62856a](https://github.com/bocan/bocan-music-android/commit/d62856a329530ecb71b66c403fd4a7c49804c0eb))
* **app:** side-by-side Now Playing layout in landscape ([73d31a2](https://github.com/bocan/bocan-music-android/commit/73d31a2408f67ee03bf27541aebe663ca9f3c5f4))
* **app:** use a navigation rail in landscape ([edf3240](https://github.com/bocan/bocan-music-android/commit/edf324024e6b38dcc870c5848cdeba2fb777e5ae))


### Fixed

* **app:** show the track title in landscape Now Playing ([a6fd5b1](https://github.com/bocan/bocan-music-android/commit/a6fd5b16ed512d099c73bc70155f9f9c8038b75e))
* **playback:** make shuffle-all set the queue once instead of reordering ([2200c8f](https://github.com/bocan/bocan-music-android/commit/2200c8fafc550227e60df8be240e56a07ca3f673))
* **playback:** start the tapped track before filling the whole queue ([c126efb](https://github.com/bocan/bocan-music-android/commit/c126efbfb63b7aa7c507e7be4e9845c9271d9245))


### Changed

* **app:** library Shuffle All reads ids on demand, not the whole track list ([b20e1ab](https://github.com/bocan/bocan-music-android/commit/b20e1ab71ddc3f5c9dbcd52c251eb06aeae5d7d8))
* **persistence:** count artist tracks in SQL, not by loading every track ([0a2bbd3](https://github.com/bocan/bocan-music-android/commit/0a2bbd3ca0b3a145e3be16245e447498297c1bf1))

## [0.2.0](https://github.com/bocan/bocan-music-android/compare/v0.1.0...v0.2.0) (2026-07-13)


### Added

* **app:** About shows the license line and both project repos ([f83c3dc](https://github.com/bocan/bocan-music-android/commit/f83c3dcadca4f50d2557224b4be88bed5144470c))
* **app:** accessibility audit fixes across every screen ([cbdee72](https://github.com/bocan/bocan-music-android/commit/cbdee72c5175e4f0cdb247e2c58baff78a9f4960))
* **app:** add a quick-actions row to Now Playing ([9b72978](https://github.com/bocan/bocan-music-android/commit/9b72978339ce54dffd13f29ac02c055630eaa017))
* **app:** add pairing UI and wire the sync graph ([3a8638d](https://github.com/bocan/bocan-music-android/commit/3a8638d9c54e48aff6511928a3966cf0b314ca01))
* **app:** add Shuffle All to the library, artist, and genre screens ([9efdb37](https://github.com/bocan/bocan-music-android/commit/9efdb379d3aefea8e589cea078b7b13869121315))
* **app:** add the equalizer screen and effect settings ([dd08ab0](https://github.com/bocan/bocan-music-android/commit/dd08ab0205c171baea425f0be3d33684aa53b2c7))
* **app:** add the home-screen widget, app shortcuts, and Auto manifest wiring ([f274507](https://github.com/bocan/bocan-music-android/commit/f2745076e154f1bb889122d4102bae407dafbf9b))
* **app:** add the podcasts tab, show detail, and podcast now playing ([24b33b8](https://github.com/bocan/bocan-music-android/commit/24b33b819d3fb00add937da44953c94e5da2cc6f))
* **app:** add the scrobble settings screen and wiring ([8bdca72](https://github.com/bocan/bocan-music-android/commit/8bdca724e174b83752d92e39e31a9bda2baf161c))
* **app:** add the sync status UI and wire the sync graph ([0cde74f](https://github.com/bocan/bocan-music-android/commit/0cde74f20b39d7566980d790b311298861113070))
* **app:** appearance settings with theme mode, dynamic color, and pure black ([09dd62c](https://github.com/bocan/bocan-music-android/commit/09dd62c4703c685d16b8c46d43ded1016e6be73c))
* **app:** build Now Playing, the queue sheet, lyrics, and the sleep timer ([ed9c867](https://github.com/bocan/bocan-music-android/commit/ed9c86736b52f2253ecb2a9f6b1718c6cc6812a2))
* **app:** build the adaptive launcher icon from the brand assets ([944f39d](https://github.com/bocan/bocan-music-android/commit/944f39d62037f88e7a5c21a251bcac11cfb2ca73))
* **app:** build the library UI, navigation shell, and mini player ([b90e309](https://github.com/bocan/bocan-music-android/commit/b90e3095bb3d467d41c54c312ff134256fe60819))
* **app:** expose the database and sync applier from AppGraph ([f2e87ce](https://github.com/bocan/bocan-music-android/commit/f2e87ce373d8757a68791b2a4be23c455dddc8f7))
* **app:** launch a themed empty Compose shell ([1714afa](https://github.com/bocan/bocan-music-android/commit/1714afa3a92c9fba19c930414b56f4b062f2f90d))
* **app:** map every user-reachable error to a human string ([05cd55b](https://github.com/bocan/bocan-music-android/commit/05cd55bb34b86728aa68dbaa1e366d1753a7fab8))
* **app:** Now Playing gestures and read-only song details sheet ([13f8682](https://github.com/bocan/bocan-music-android/commit/13f8682b651270a35b8569c04f6dc07f293b5a29))
* **app:** rainbow oscilloscope on Now Playing, replacing the docked mini player ([8c4a7c4](https://github.com/bocan/bocan-music-android/commit/8c4a7c457994ca3613399d7b80d728fec87a2557))
* **app:** reorder library tabs to Songs, Albums, Artists ([bcc9817](https://github.com/bocan/bocan-music-android/commit/bcc9817819678e67799964eddb6234e7ce983110))
* **app:** route launcher shortcuts and deep links, add resume-on-reconnect ([4213687](https://github.com/bocan/bocan-music-android/commit/42136873cc2c94f303319554d93279af029da3e9))
* **app:** settings hub with sections, about screen, and first-run onboarding ([fd15ae4](https://github.com/bocan/bocan-music-android/commit/fd15ae46e78bad81a6435f9485d39472b026c828))
* **app:** show song counts on artist rows and album cells ([42c31cb](https://github.com/bocan/bocan-music-android/commit/42c31cbf2eec4ca8e8488605de34ad17e00c14e3))
* **app:** sync settings surface with unpair and remove-all-media ([82fd74c](https://github.com/bocan/bocan-music-android/commit/82fd74c79afca89e4e5903dd830eff96027c5e3a))
* **observability:** add the AppLog facade over Timber ([492c5f2](https://github.com/bocan/bocan-music-android/commit/492c5f2a38c27ea95e7027d1b050c2413ef06082))
* **persistence:** add a downloaded-track-ids query for the shuffle shortcut ([cfb0e36](https://github.com/bocan/bocan-music-android/commit/cfb0e36f48fdc10f36af69d4495dd7110b831ca8))
* **persistence:** add podcast progress and unplayed-count reads ([8f72e57](https://github.com/bocan/bocan-music-android/commit/8f72e577850036edf8b5c9708f1b94bb3ddfd8df))
* **persistence:** add scrobble queue read queries ([26bcdfb](https://github.com/bocan/bocan-music-android/commit/26bcdfbb73babdd5dcb28945b462ac82d9ac252e))
* **persistence:** add SyncApplier, the one write path for manifests ([22b9a99](https://github.com/bocan/bocan-music-android/commit/22b9a998b302658ee93f95dc9a09deb94feb4238))
* **persistence:** add the browse DAO for the Auto media tree ([9940cd1](https://github.com/bocan/bocan-music-android/commit/9940cd14c87578161bfa78c63f9b862558487ff5))
* **persistence:** add the DAOs and the Room database ([6297d62](https://github.com/bocan/bocan-music-android/commit/6297d6246a57840d6d2e9578f4aafb2a439cb642))
* **persistence:** add the entities and column converters ([8ff5089](https://github.com/bocan/bocan-music-android/commit/8ff50895c18d9e0429b7b842a24c572873c96fb9))
* **persistence:** add the lyrics cache DAO ([d2eedcd](https://github.com/bocan/bocan-music-android/commit/d2eedcdaacd53d563d78e0926e12501988c85f7f))
* **persistence:** add the manifest DTOs and the shared golden fixture ([443a0c7](https://github.com/bocan/bocan-music-android/commit/443a0c7027608d7577999ab05be0314b6bb6c395))
* **persistence:** bulk download-state resets for remove-all-synced-media ([9390894](https://github.com/bocan/bocan-music-android/commit/9390894c3d0575f552264f0f7a09514b4fb39e93))
* **persistence:** wire Room 3, KSP, and kotlinx.serialization into the module ([1627abc](https://github.com/bocan/bocan-music-android/commit/1627abccf33d30b14f34e0bf3f9dd486f508a770))
* **playback:** add episode resume, chapters, and podcast media rules ([e9e21f2](https://github.com/bocan/bocan-music-android/commit/e9e21f29a582d6de31ec4c1d9e77a6fede802697))
* **playback:** add the Auto browse tree, session commands, and notification actions ([217eb27](https://github.com/bocan/bocan-music-android/commit/217eb270375606e7ca6af7b5dea1cc84b6af590d))
* **playback:** add the EQ, bass boost, limiter, and fade effects chain ([6717508](https://github.com/bocan/bocan-music-android/commit/6717508766fcd2862e5e947b69512a820b6827f5))
* **playback:** add the LRC parser, lyrics repository, sleep timer, and transport interface ([ccce98a](https://github.com/bocan/bocan-music-android/commit/ccce98a9ffa1b0f049a259f4d5dd7fa89d3b8bde))
* **playback:** GET_AUDIO_FORMAT session command for the live decoder pipeline ([78c1dc5](https://github.com/bocan/bocan-music-android/commit/78c1dc505357c0dcc5cb4a4c1897444d83f4bf9a))
* **playback:** implement the Media3 playback engine ([aa4ee2d](https://github.com/bocan/bocan-music-android/commit/aa4ee2d0e1144c19e23c345a69c3cf2a11754aa7))
* **playback:** show episode skip buttons in the notification and Auto layout ([a17ed61](https://github.com/bocan/bocan-music-android/commit/a17ed61c7698cdd53a92a1e78689fd264dd5e5d6))
* **playback:** tap the output waveform for the visualizer ([ee07098](https://github.com/bocan/bocan-music-android/commit/ee07098127301c72c29a9e4d27f21137d91c5c79))
* **scrobble:** implement the providers, offline queue, and service ([dc24ebd](https://github.com/bocan/bocan-music-android/commit/dc24ebd39a6ae73a45a98c127950a7d88b645126))
* **sync:** add the lyrics endpoint client call ([5f8144f](https://github.com/bocan/bocan-music-android/commit/5f8144f72e47cce27d8926f19c7c7f00f9725121))
* **sync:** add the paired chapters endpoint ([213b43c](https://github.com/bocan/bocan-music-android/commit/213b43cf36a7b648ecc777bd4fe54bcfcfb25526))
* **sync:** implement discovery, identity, trust, and pairing ([6ce24c0](https://github.com/bocan/bocan-music-android/commit/6ce24c0bc372d0e5699189a07713f45b36c1bf8b))
* **sync:** implement the one-way sync engine ([48970d8](https://github.com/bocan/bocan-music-android/commit/48970d87fb385623a88e1f0265dc14beb5659d1b))


### Fixed

* **app:** apply system bar insets to the onboarding flow ([dde95cc](https://github.com/bocan/bocan-music-android/commit/dde95cc660a742cef543da8600c18b875fd6005c))
* **app:** calm the oscilloscope, drive halfway back toward the flat trace ([9fe961a](https://github.com/bocan/bocan-music-android/commit/9fe961a7479b6285293e1f26eb8e2a7caa69e5dc))
* **app:** clearer, live pairing instructions with the real Mac path ([15887a5](https://github.com/bocan/bocan-music-android/commit/15887a57964dbf72d235b1980411e89a2a5e7e33))
* **app:** default wallpaper colors off ([8dd5423](https://github.com/bocan/bocan-music-android/commit/8dd54231c62cf8b5ba426e5741fe238befa4b802))
* **app:** dismiss Now Playing reliably on a fast downward flick ([17e5e0a](https://github.com/bocan/bocan-music-android/commit/17e5e0a83064230b60dd24856fab04d026e44910))
* **app:** drive the oscilloscope amplitude for a bolder trace ([25d1b9f](https://github.com/bocan/bocan-music-android/commit/25d1b9f2588a9f1975ac677f78aecec8a1760209))
* **app:** flip Now Playing swipe direction and make swipe-up reachable ([d9e0ad3](https://github.com/bocan/bocan-music-android/commit/d9e0ad3f8e7a45a5b06469bee8b95ef894b54d1f))
* **app:** hand off to the library and start syncing when pairing completes ([58f2bba](https://github.com/bocan/bocan-music-android/commit/58f2bba34fd840e8dc51b6714c72448446a34e3a))
* **app:** keep Room database constructors so the R8 build launches ([7acb6d9](https://github.com/bocan/bocan-music-android/commit/7acb6d9183cd51bc2c2cd204aec59d1a89e3903d))
* **app:** localization audit fixes: plurals, signs, and preset names ([7b4d6a4](https://github.com/bocan/bocan-music-android/commit/7b4d6a408723ff5737a5c2a7afa60b4a427b33d0))
* **app:** make Now Playing a full-screen overlay ([eef26fa](https://github.com/bocan/bocan-music-android/commit/eef26fa1d4961f07d564685b36996ca8f315b139))
* **app:** make the oscilloscope background truly transparent ([6d527c6](https://github.com/bocan/bocan-music-android/commit/6d527c65d857203088b695d0f1def8502f29af50))
* **app:** open the song details sheet fully expanded ([0dc5cea](https://github.com/bocan/bocan-music-android/commit/0dc5cea185b32ba353b6a9d8ad924a04293ed9fe))
* **app:** serve album art as a content URI so Android Auto shows it ([b017b72](https://github.com/bocan/bocan-music-android/commit/b017b7209ba774d591eb6e6f1a83cc736ccdefab))
* **app:** show live transfer progress in the sync counts line ([b09f140](https://github.com/bocan/bocan-music-android/commit/b09f140d5ffbfadfce63b5b5a7ae9a36fd995834))
* **app:** stop the doubled top inset on every screen ([edfd8a8](https://github.com/bocan/bocan-music-android/commit/edfd8a8f2ed558de9a8259b12c18b9eb472d3464))
* **app:** stop the songs list duration overlapping the alphabet rail ([cfbfcb5](https://github.com/bocan/bocan-music-android/commit/cfbfcb53fc219e5a919af54de426bc778d03f630))
* **app:** theming audit fixes for the widget, show notes, and data-driven color ([278d8af](https://github.com/bocan/bocan-music-android/commit/278d8aff1d3a9599c0675821e4ff599751573793))
* **persistence:** tolerate contract-optional manifest fields ([451e711](https://github.com/bocan/bocan-music-android/commit/451e711ea4095f06b802baeb029b030d495cb373))
* **playback:** peak-pick each waveform window so transients survive ([6c07ea1](https://github.com/bocan/bocan-music-android/commit/6c07ea123ad1cacde82ff7c7c639d68035d6656e))
* **playback:** show the podcast cover on episode now playing and mini player ([9837b81](https://github.com/bocan/bocan-music-android/commit/9837b812ca374a44877304d83127d463fe6127eb))
* **playback:** tolerate a failed session connection in QueueController ([71f7bf1](https://github.com/bocan/bocan-music-android/commit/71f7bf1e4bf987b1221eecfe488fa5a9d19b2854))
* **podcasts:** show artwork on continue-listening cards ([edf200c](https://github.com/bocan/bocan-music-android/commit/edf200cc39815072e942c0404c656af5b726f31d))
* **sync:** allow raw ECDSA signing so mutual-TLS pairing completes ([b61c294](https://github.com/bocan/bocan-music-android/commit/b61c294c83895faa3549c848006c5031691d92a2))
* **sync:** give a manual sync the same discovery window as the scheduled one ([fc0cc90](https://github.com/bocan/bocan-music-android/commit/fc0cc905ea948867a7b6d376dfdf20719e1cbd56))
* **sync:** hold wifi and wake locks for the duration of a sync ([50bfe84](https://github.com/bocan/bocan-music-android/commit/50bfe84c47cc00a6c0f003bbb0553e63000e2086))
* **sync:** let the pairing confirm wait out the Trust click ([d30dbd0](https://github.com/bocan/bocan-music-android/commit/d30dbd00b9c5f611b2777cbcffac47343ce035c8))
* **sync:** re-resolve discovered Macs so a pairing-mode flip is seen ([9358234](https://github.com/bocan/bocan-music-android/commit/9358234f45c0435fdd871eaa443e908124d01ffe))
* **sync:** recover a .part the server can no longer resume ([9f2e5d4](https://github.com/bocan/bocan-music-android/commit/9f2e5d49ecaa9a76d4ff071efc7bef2415fdf6d9))
* **sync:** retry pending downloads and re-fetch artwork missing from disk ([66437bd](https://github.com/bocan/bocan-music-android/commit/66437bdda22ff24b49617e88d71101ebae5eff93))

## Changelog

All notable changes to Bòcan Music for Android are recorded here. This file is
maintained by release-please from Conventional Commit messages; do not edit it by hand.

The versioning baseline is 0.1.0. The first merged release PR after release engineering
landed will be the first published release, with its version derived from the commits
since this baseline.

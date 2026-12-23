# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [5.0.0-rc.0](https://github.com/NickDJM/accessible-menu/compare/v4.5.1...v5.0.0-rc.0) (2026-12-23)

### ⚠ BREAKING CHANGES

* **options:** all customized selector options will need to be updated to reflect new plural naming convension

### Features

* add ability to auto open and close menus based on screen size ([407a479](https://github.com/NickDJM/accessible-menu/commit/407a479d53a502e81461fc3d4ae7c411047ac568)), references [#482](https://github.com/NickDJM/accessible-menu/issues/482)
* add dispose method ([d1a2cb7](https://github.com/NickDJM/accessible-menu/commit/d1a2cb7e7750db1ede6b7eabd3e8c56162d774f0)), references [#479](https://github.com/NickDJM/accessible-menu/issues/479)
* add flag to close menus after link activation ([6cf4bc6](https://github.com/NickDJM/accessible-menu/commit/6cf4bc624178f5abd4c87e3b6ac8720c2fd698d5)), references [#554](https://github.com/NickDJM/accessible-menu/issues/554)
* add the ability to customize where expand/collapse classes get put ([a5f6a83](https://github.com/NickDJM/accessible-menu/commit/a5f6a83fc1a2cdf298f27ba9327542416cf686ea)), references [#483](https://github.com/NickDJM/accessible-menu/issues/483)
* add the ability to track multiple timeouts throughout menus ([68b37ef](https://github.com/NickDJM/accessible-menu/commit/68b37efb724bb56387e170506f8e3a1b128a6083)), references [#476](https://github.com/NickDJM/accessible-menu/issues/476)
* **ai:** add explicit instructions for AI agents to follow ([d1fdac1](https://github.com/NickDJM/accessible-menu/commit/d1fdac159d1438b20e2526ba0f61b3760670545b))
* convert base menu classes to be subclasses of Accessible Ecosystem Core ([54d28ce](https://github.com/NickDJM/accessible-menu/commit/54d28ce90bd049fcd439cf476ca073fb149f1caa))
* **fields:** merge classes into single object ([d61ba55](https://github.com/NickDJM/accessible-menu/commit/d61ba551e9632cdfbbd6208d031e5285e98ffe04)), references [#472](https://github.com/NickDJM/accessible-menu/issues/472)
* **fields:** merge classes into single object ([17b0275](https://github.com/NickDJM/accessible-menu/commit/17b0275fe8bf2dd7ee01b50f46e3278a9fd654e4)), references [#472](https://github.com/NickDJM/accessible-menu/issues/472)
* **fields:** merge durations and delays into single object ([16b46d0](https://github.com/NickDJM/accessible-menu/commit/16b46d0b1e47d5729459611cf9d1f3ee784c4d1e)), references [#473](https://github.com/NickDJM/accessible-menu/issues/473)
* **fields:** merge durations and delays into single object ([f17d8d5](https://github.com/NickDJM/accessible-menu/commit/f17d8d5f098031c029c3e37d4cbce49aafe7a99d)), references [#473](https://github.com/NickDJM/accessible-menu/issues/473)
* **fields:** merge menu toggle custom events into single field ([87fb388](https://github.com/NickDJM/accessible-menu/commit/87fb388dcc795f3dbb3358648fcf761429797b70)), references [#477](https://github.com/NickDJM/accessible-menu/issues/477)
* imlement updated validation methods and functionality ([50dd8ac](https://github.com/NickDJM/accessible-menu/commit/50dd8acc5305cef1c35efed27f4055b51ccd256a)), references [#481](https://github.com/NickDJM/accessible-menu/issues/481)
* implement core's internal event system ([bb819f0](https://github.com/NickDJM/accessible-menu/commit/bb819f0c6644c09e252b242cd457583052bd6dbe))
* implement new bootstrapping and expand features from core ([459250a](https://github.com/NickDJM/accessible-menu/commit/459250a59d84ba3ff068f1a63c21f2506f7bb8fb))
* implement storage system overhaul ([0afc38f](https://github.com/NickDJM/accessible-menu/commit/0afc38ffd931b774f162ad97cb5f52ef1227d934)), references [#478](https://github.com/NickDJM/accessible-menu/issues/478)
* move TopLinkDisclosureMenu link/toggle logic into BaseMenu ([20d9ab9](https://github.com/NickDJM/accessible-menu/commit/20d9ab9cc0aff5f1fd0141651d8f3181c8d04a19)), references [#484](https://github.com/NickDJM/accessible-menu/issues/484)
* **responsiveness:** automatically regenerate media queries when updated ([226a7ac](https://github.com/NickDJM/accessible-menu/commit/226a7acbcf5427aad6930d4c061db3be4c99fbf8))
* track all event listeners within the menu ([7af1cec](https://github.com/NickDJM/accessible-menu/commit/7af1cecf09e46e72d728a6bc669dfd6a1b66d0c3)), references [#475](https://github.com/NickDJM/accessible-menu/issues/475)
* **treeview:** add ability to have nested trigger toggles ([2f80dc1](https://github.com/NickDJM/accessible-menu/commit/2f80dc195ba7c4b48d8e73c41117bd9157af2903)), references [#341](https://github.com/NickDJM/accessible-menu/issues/341)
* update dom setup methods ([88a33a2](https://github.com/NickDJM/accessible-menu/commit/88a33a2ff7c420368e7dcb7472e00343086b7a74)), references [#480](https://github.com/NickDJM/accessible-menu/issues/480)

### Bug Fixes

* correct currentEvent and shouldFocus inheritance ([37c5da9](https://github.com/NickDJM/accessible-menu/commit/37c5da98ef909187c499ad36eeaa9f770d0bcf5e))
* **demo:** correct styling of toggle ([f5c5137](https://github.com/NickDJM/accessible-menu/commit/f5c5137632326b4b2f0f822983b4061b90e1411b))
* **disclosures:** ensure proper focus is kept when tabbing backward through menus ([22d49d9](https://github.com/NickDJM/accessible-menu/commit/22d49d976f554d89b877977e76cc0b519c99533e)), references [#564](https://github.com/NickDJM/accessible-menu/issues/564)
* **focus:** do not focus on dynamic hover state ([506eecc](https://github.com/NickDJM/accessible-menu/commit/506eecc757ac8d5c1854bc1918114c4cafdd8518))
* **hover:** do not trigger hasExpanded through mediaMatch ([dd9100e](https://github.com/NickDJM/accessible-menu/commit/dd9100e11fa8a7e5bdb4db29b39a4f5723a6573b))
* **hover:** lock out pointerenter events until pointermove on keyup ([de14836](https://github.com/NickDJM/accessible-menu/commit/de148361928126e4e15652023dbf3f12620326c8)), references [#569](https://github.com/NickDJM/accessible-menu/issues/569)
* **hover:** rename hasExpanded to dynamicHoverEnabled and clean up activation requirements ([dc99c55](https://github.com/NickDJM/accessible-menu/commit/dc99c55208e64df4aa3e5a143ee9c8b0fe0ba1e4)), references [#567](https://github.com/NickDJM/accessible-menu/issues/567)
* **keybinding:** ignore ctrl alt and meta keys globally ([6527602](https://github.com/NickDJM/accessible-menu/commit/6527602293a898c7da1e193e014bbdd7b96900eb))
* **menubar:** check for empty menus before setting tab indexes ([1ea47ad](https://github.com/NickDJM/accessible-menu/commit/1ea47ad13136e471899c9b8ecfac54b1afd8ffa7))
* **menubar:** only close current level of menubar on escape ([66ae6a3](https://github.com/NickDJM/accessible-menu/commit/66ae6a3c7e227db0e7fd64ae7f1b374040d18356)), references [#533](https://github.com/NickDJM/accessible-menu/issues/533)
* **menu:** handle requesting and cancelling animation frames ([564afdc](https://github.com/NickDJM/accessible-menu/commit/564afdc1d951c2f42a7af87e63d943cbf3861574))
* **menu:** properly check to make sure currentChild is always an int ([fb0e75b](https://github.com/NickDJM/accessible-menu/commit/fb0e75bee938de27e03a17a62f4301be3240f5ef))
* **treeview:** allow enter and space to activate links when dropdown trigger is not the link ([30a11ae](https://github.com/NickDJM/accessible-menu/commit/30a11aed8a3de041e506cc11eca10ab24fef7784)), references [#562](https://github.com/NickDJM/accessible-menu/issues/562)
* **treeview:** check for empty menus before setting tab indexes ([9971419](https://github.com/NickDJM/accessible-menu/commit/997141914885228f85dbdd85a90f114a2748fb5c))
* **treeview:** properly keep children open and tabbing out and do not lose focus state on arrow down ([3529977](https://github.com/NickDJM/accessible-menu/commit/35299775b5afaf6dace9bb88ec6a34d6ee9a848e)), references [#549](https://github.com/NickDJM/accessible-menu/issues/549)
* use logo that appears on dark screens as well as light ([93fbace](https://github.com/NickDJM/accessible-menu/commit/93fbace205b8296d30b8cf471b04d301af284ad8))

### Performance Improvements

* simplify click handling and add test coverage ([8383f41](https://github.com/NickDJM/accessible-menu/commit/8383f41b9fa590d320aeca9dc83909650b32b68d))

### Documentation

* ad drupal support section and link outs ([8cc1e38](https://github.com/NickDJM/accessible-menu/commit/8cc1e384418b504aa01d8235fe321fb3e5a27ff9))
* add clarification on storage manager ([6d2c1e1](https://github.com/NickDJM/accessible-menu/commit/6d2c1e1da36d1e46c2d9111bdd2fd680e1a43bd1))
* add community section ([3ac6e11](https://github.com/NickDJM/accessible-menu/commit/3ac6e115aa58c222f07f0b1f770c468c6daeff34))
* add demo to documentation site ([b25254c](https://github.com/NickDJM/accessible-menu/commit/b25254cb8923179de6ce76edae816c907a8616b4))
* add instructions on how to handle separators ([f3917fa](https://github.com/NickDJM/accessible-menu/commit/f3917fa784f6fb794b2d89ffc1d3c32f6798121f)), references [#437](https://github.com/NickDJM/accessible-menu/issues/437)
* add instructions on updating submenuSubtoggleSelectors ([e9ddd6e](https://github.com/NickDJM/accessible-menu/commit/e9ddd6ec68dcdac2e464b5f917dab591f85026e7)), references [#301](https://github.com/NickDJM/accessible-menu/issues/301)
* add missing getter docs for classes and durations ([2f50560](https://github.com/NickDJM/accessible-menu/commit/2f50560c37c090bc662bcd92225915d56292afff))
* add testimonials ([5036862](https://github.com/NickDJM/accessible-menu/commit/503686244211d9877443a614435b879c8ba67fa7))
* add upgrade guide info about timeouts ([424e4b2](https://github.com/NickDJM/accessible-menu/commit/424e4b29d91e94b17ffa391410b396ea5536a4da))
* **api:** clean up focus documentation ([dd304c2](https://github.com/NickDJM/accessible-menu/commit/dd304c2e5871128b0f4b224f6558d1e66c8802e8))
* clarifications and corrections ([b497c37](https://github.com/NickDJM/accessible-menu/commit/b497c374170bfc7327a14fd68657d0d771d4d47b))
* clarify hover features ([7ee4c3d](https://github.com/NickDJM/accessible-menu/commit/7ee4c3d5c104811c0c6d409c4ba8978518f47d9d))
* cleanup collapse and expand wording, fix spacing, and correct typos ([c6b0391](https://github.com/NickDJM/accessible-menu/commit/c6b03914b942c8bbe19674db9a929a298e76c20b))
* **community:** update all documentation to be easier to read and provide better guidelines ([df6d2f7](https://github.com/NickDJM/accessible-menu/commit/df6d2f7c156dc3fb2ac4464d20678589cb1ac2d6))
* correct information about two-level menus in quickstart ([c46d971](https://github.com/NickDJM/accessible-menu/commit/c46d971008f338987d36873b7f56f3e446775eff)), references [#498](https://github.com/NickDJM/accessible-menu/issues/498)
* correct type of _errors ([e3538ca](https://github.com/NickDJM/accessible-menu/commit/e3538caeb775995aeb7eb28aabd7f50324143180))
* correct validation information ([4d704e0](https://github.com/NickDJM/accessible-menu/commit/4d704e0f66c9c17656009205c076fdc635642fbb))
* correct wording around expanding and collapsing ([974c799](https://github.com/NickDJM/accessible-menu/commit/974c799a6706c8cca56187bd6d07d392ad16b7ea))
* **demo:** update demo to show new options ([d89ee66](https://github.com/NickDJM/accessible-menu/commit/d89ee664a69ed687d68110b879795205cced40e5))
* document new id and add storage changes to upgrade guide ([9655c0e](https://github.com/NickDJM/accessible-menu/commit/9655c0ea569fceff03634d2ba9b5e79fd20d47d1))
* fix documentation for global storage to reflect new StorageManager ([2a568c3](https://github.com/NickDJM/accessible-menu/commit/2a568c32ecff34b1e34b7d39fb536b2972f7d611))
* fix example accessibility ([5903983](https://github.com/NickDJM/accessible-menu/commit/590398385ba9537212b7e6e8110c759a09089ead))
* **inheritance:** flag fields, getters, setters, and methods as inherited where applicable ([21057b9](https://github.com/NickDJM/accessible-menu/commit/21057b9518e88ef8fad95ffa92d209edc37fbc05))
* **lisence:** update year ([d195d7a](https://github.com/NickDJM/accessible-menu/commit/d195d7af0ea6e50401612ec83e8b0ba93a405eaa))
* **menu:** explain how subclassing works ([175c4af](https://github.com/NickDJM/accessible-menu/commit/175c4af145e729212d6c26db663709286b28105f))
* minor link fixes ([b08126a](https://github.com/NickDJM/accessible-menu/commit/b08126a6a93ee42eac93e0b9764fbc5e92030e88))
* **release:** update to reflect automatic releases ([df5fdb0](https://github.com/NickDJM/accessible-menu/commit/df5fdb090ee8fe30eacbc44f41a0dc1f2476444d))
* **security:** update dependecies to reflect core ([a311479](https://github.com/NickDJM/accessible-menu/commit/a311479e51542cedd81c0602766797670ef0d20a))
* specifiy accessible menu's lack of aria-current control ([7e59ca4](https://github.com/NickDJM/accessible-menu/commit/7e59ca40a33f6e32914cc5532bb82690addcedef))
* update changelog and contrib links ([676158f](https://github.com/NickDJM/accessible-menu/commit/676158fcaa65758b4b5eeff4f112ee3d85896f51))
* update contribution information ([5c694e9](https://github.com/NickDJM/accessible-menu/commit/5c694e92c8929b9fbe90eee551aa89f5c680d734))
* update focus/blur behavior in upgrade guide ([20389a3](https://github.com/NickDJM/accessible-menu/commit/20389a3d0bdb8e560116cdf25a06a86adeb912b7))
* update information about option and validation changes ([7323567](https://github.com/NickDJM/accessible-menu/commit/7323567933f3f042ab5d7b930650e8276824353e))
* update versions to point to 5.x ([6275fc4](https://github.com/NickDJM/accessible-menu/commit/6275fc4c196794549beb404b0b504b4da6f42362))
* update with notes ([97d10ee](https://github.com/NickDJM/accessible-menu/commit/97d10ee81b824c5a78074372b56da0785dd43cbe))
* **upgrade guide:** update guide to account for v5 ([73523b8](https://github.com/NickDJM/accessible-menu/commit/73523b8eb2240b2a623d17136431a57337f9313f))
* **upgrade guide:** update guide to account for v5 ([f2e260d](https://github.com/NickDJM/accessible-menu/commit/f2e260dc2e0789d7ce13b4d9eaff33126ebfc6ce))

### Code Refactoring

* **options:** change all selector option names to be plural ([6ca2185](https://github.com/NickDJM/accessible-menu/commit/6ca2185e58c2eac1e0f7371eca789af42ab1d1e6)), references [#481](https://github.com/NickDJM/accessible-menu/issues/481)
* rename accessible menu storage to avoid import conflicts ([149feb8](https://github.com/NickDJM/accessible-menu/commit/149feb8ff2b94302597302a66cd430a48fb100b4))

### Build System

* add lockfile for more consistent testing ([9e3e66d](https://github.com/NickDJM/accessible-menu/commit/9e3e66d534c03f3aa11beb41423ddaa82afcd0cc))
* bump commit-and-tag-version from 13.6.0 to 13.6.1 ([#595](https://github.com/NickDJM/accessible-menu/issues/595)) ([d4ece40](https://github.com/NickDJM/accessible-menu/commit/d4ece40fae3aa93d4b8accd526c8c56977645bc4))
* bump commitizen from 6.0.1 to 6.1.0 ([#593](https://github.com/NickDJM/accessible-menu/issues/593)) ([eb23a18](https://github.com/NickDJM/accessible-menu/commit/eb23a183ef273f6c015a78488383fce320ad6940))
* bump eslint from 10.16.0 to 10.17.0 ([#598](https://github.com/NickDJM/accessible-menu/issues/598)) ([44db575](https://github.com/NickDJM/accessible-menu/commit/44db575b8d28de91c58a81a7680689a2fe689eea))
* bump jsdom from 31.2.0 to 31.3.0 ([#596](https://github.com/NickDJM/accessible-menu/issues/596)) ([63dbe83](https://github.com/NickDJM/accessible-menu/commit/63dbe83b5bc216214978075aa90e5d56633f5674))
* bump prettier from 3.10.2 to 3.10.3 ([#597](https://github.com/NickDJM/accessible-menu/issues/597)) ([73c7fa4](https://github.com/NickDJM/accessible-menu/commit/73c7fa4bd2b82b07d7a949596effcecb980ba6cc))
* **docker:** update node version to match workflows ([82cddad](https://github.com/NickDJM/accessible-menu/commit/82cddada9e91a9fe47f4d250791039828fbedc1f))
* **github:** update dependabot settings ([d87af97](https://github.com/NickDJM/accessible-menu/commit/d87af9758c423249e6d8ede7d914eb7ccef96c3b))
* **github:** use ci scope for ci changes in dependabot ([c657995](https://github.com/NickDJM/accessible-menu/commit/c657995ec31cef559ceeaf5d591d9b6311a5f927))
* **npm:** simplify exports ([f94620a](https://github.com/NickDJM/accessible-menu/commit/f94620ae6965cc53e9b5e9b8c5082efbb0cc2c9b))
* **npm:** update accessible ecosystem ([44d987f](https://github.com/NickDJM/accessible-menu/commit/44d987f819b6e259a378b08b5f3822a6df63820e))
* **npm:** update accessible ecosystem ([635a675](https://github.com/NickDJM/accessible-menu/commit/635a675d2f29143b0e7ead15c7bc75d414ff8cf0))
* **npm:** update dependencies ([fb7ce94](https://github.com/NickDJM/accessible-menu/commit/fb7ce943e3ad2dc3a0d4c11319c1d73b4c0ab2b1))
* **npm:** update dependencies ([3d587ca](https://github.com/NickDJM/accessible-menu/commit/3d587ca17b03f8989dc3ffea940f460f8c81577e))
* **npm:** update dependencies ([14433f3](https://github.com/NickDJM/accessible-menu/commit/14433f317a4f4965d172893c4161d3023a387727))
* **npm:** update dependencies to latest ([123de90](https://github.com/NickDJM/accessible-menu/commit/123de90aa2b156cade8f97160da924bb368da40e))
* **npm:** upgrade accessible ecosystem ([4011434](https://github.com/NickDJM/accessible-menu/commit/4011434c43c3574cfd40cb2881f974f0339b3f9c))
* replace pure vite build with rolldown ([7d57ca7](https://github.com/NickDJM/accessible-menu/commit/7d57ca74a587b0ed2187c59358d3fb8c5a0d965e))
* update current release script ([5525245](https://github.com/NickDJM/accessible-menu/commit/55252453011d457221094b446d4c3235d8aea394))
* **vite:** clear out dist on build ([e66ceb9](https://github.com/NickDJM/accessible-menu/commit/e66ceb9d7799ca1d39006912f69de097e23d4984))

### Continuous Integration

* add dispatch and call triggers to test action ([c228db2](https://github.com/NickDJM/accessible-menu/commit/c228db2699d8deb9ceba9b8076af2b8bd288fe6a))
* **pages:** only build on default branch ([1aa78bb](https://github.com/NickDJM/accessible-menu/commit/1aa78bba920ced332148bac07a4a67d160937b78))
* remove github publishing ([46c9fb4](https://github.com/NickDJM/accessible-menu/commit/46c9fb4c7da7170e0ec1312f9bb30bc714e5fc52))
* **test:** add build to test workflow ([3e4d2dd](https://github.com/NickDJM/accessible-menu/commit/3e4d2ddd78a8c58855568bcb9259d373ec7e0cc1))
* **test:** correct npm call ([ed8746c](https://github.com/NickDJM/accessible-menu/commit/ed8746c41dd42dc081dcb53f55cfa32e45978359))
* update all jobs ([f117c3c](https://github.com/NickDJM/accessible-menu/commit/f117c3c2c27943bc259726538c9045dc00c19002))
* update workflows to use latest actions ([98b484e](https://github.com/NickDJM/accessible-menu/commit/98b484eb75b7490138614e394173d93ac329dff2))
* upgrade workflows to latest action versions ([89c426b](https://github.com/NickDJM/accessible-menu/commit/89c426b93eb342c2170fe49f5fa73e05715304eb))

## [4.5.1](https://github.com/NickDJM/accessible-menu/compare/v4.5.0...v4.5.1) (2026-12-23)

### Build System

* bump cross-spawn from 7.0.6 to 7.1.2 ([#587](https://github.com/NickDJM/accessible-menu/issues/587)) ([edfa18e](https://github.com/NickDJM/accessible-menu/commit/edfa18ebc498ca4721ee7d52104a5185b435d502))
* bump es-toolkit from 1.52.0 to 1.54.0 ([#591](https://github.com/NickDJM/accessible-menu/issues/591)) ([c133636](https://github.com/NickDJM/accessible-menu/commit/c133636e98590ae9d9bb947432ea778e4d78eac0))
* bump eslint from 10.13.0 to 10.14.0 ([#578](https://github.com/NickDJM/accessible-menu/issues/578)) ([ab9f8e6](https://github.com/NickDJM/accessible-menu/commit/ab9f8e691f84ab231ebe77c344e9e481de98f3c1))
* bump fast-xml-parser from 5.11.2 to 5.12.1 ([#586](https://github.com/NickDJM/accessible-menu/issues/586)) ([362bf16](https://github.com/NickDJM/accessible-menu/commit/362bf160559b64345fb78dd472cc269de5c2a2e8))
* bump globals from 17.13.0 to 17.15.0 ([#594](https://github.com/NickDJM/accessible-menu/issues/594)) ([6ed9a2f](https://github.com/NickDJM/accessible-menu/commit/6ed9a2f01d3dbbc598856fb82c2cdb5965aeb4ec))
* bump jsdom from 30.1.3 to 31.3.0 ([#600](https://github.com/NickDJM/accessible-menu/issues/600)) ([26820a6](https://github.com/NickDJM/accessible-menu/commit/26820a6c8b16fe2fa944380bdc0ce0906375160a))
* bump lint-staged from 17.6.0 to 17.7.1 ([#602](https://github.com/NickDJM/accessible-menu/issues/602)) ([9fb5c24](https://github.com/NickDJM/accessible-menu/commit/9fb5c242b4bd8ceeb3d35fc9b831a9b01860738f))
* bump minimatch, eslint and @typescript-eslint/utils ([#589](https://github.com/NickDJM/accessible-menu/issues/589)) ([a479298](https://github.com/NickDJM/accessible-menu/commit/a47929849741af4970f2d8fb22dd59ca4b96ed22))
* bump rolldown from 1.2.15 to 1.2.16 ([#577](https://github.com/NickDJM/accessible-menu/issues/577)) ([9abab93](https://github.com/NickDJM/accessible-menu/commit/9abab93409c7dd93da6dc6e5bcd8b583e954f596))
* bump vite from 8.3.5 to 8.3.7 ([#590](https://github.com/NickDJM/accessible-menu/issues/590)) ([bbc3dd0](https://github.com/NickDJM/accessible-menu/commit/bbc3dd034a6e5f1242c021ceb14ae42a25c06586))
* bump vite from 8.3.7 to 8.4.4 ([#601](https://github.com/NickDJM/accessible-menu/issues/601)) ([bd9bdd7](https://github.com/NickDJM/accessible-menu/commit/bd9bdd7c3c114d8155735ed1d456eb6016371fb2))
* bump vitest from 5.0.5 to 5.1.2 ([#599](https://github.com/NickDJM/accessible-menu/issues/599)) ([fbc4688](https://github.com/NickDJM/accessible-menu/commit/fbc468867a5088474021adc390caf8e2e0d1c978))
* **github:** update dependabot settings ([7f71c69](https://github.com/NickDJM/accessible-menu/commit/7f71c6943f49d76522c8ccffc6ed1e0ae25f8246))
* **github:** use ci scope for ci changes in dependabot ([138769c](https://github.com/NickDJM/accessible-menu/commit/138769cefc139e85fe5df7984387927a916a3bf0))

## [5.0.0-beta.8](https://github.com/NickDJM/accessible-menu/compare/v5.0.0-beta.7...v5.0.0-beta.8) (2026-12-11)

### Features

* implement core's internal event system ([bb819f0](https://github.com/NickDJM/accessible-menu/commit/bb819f0c6644c09e252b242cd457583052bd6dbe))
* implement new bootstrapping and expand features from core ([459250a](https://github.com/NickDJM/accessible-menu/commit/459250a59d84ba3ff068f1a63c21f2506f7bb8fb))

### Build System

* **npm:** update dependencies to latest ([123de90](https://github.com/NickDJM/accessible-menu/commit/123de90aa2b156cade8f97160da924bb368da40e))

## [5.0.0-beta.7](https://github.com/NickDJM/accessible-menu/compare/v5.0.0-beta.6...v5.0.0-beta.7) (2026-11-01)

### Features

* add flag to close menus after link activation ([6cf4bc6](https://github.com/NickDJM/accessible-menu/commit/6cf4bc624178f5abd4c87e3b6ac8720c2fd698d5)), references [#554](https://github.com/NickDJM/accessible-menu/issues/554)
* **ai:** add explicit instructions for AI agents to follow ([d1fdac1](https://github.com/NickDJM/accessible-menu/commit/d1fdac159d1438b20e2526ba0f61b3760670545b))

### Bug Fixes

* **disclosures:** ensure proper focus is kept when tabbing backward through menus ([22d49d9](https://github.com/NickDJM/accessible-menu/commit/22d49d976f554d89b877977e76cc0b519c99533e)), references [#564](https://github.com/NickDJM/accessible-menu/issues/564)
* **hover:** lock out pointerenter events until pointermove on keyup ([de14836](https://github.com/NickDJM/accessible-menu/commit/de148361928126e4e15652023dbf3f12620326c8)), references [#569](https://github.com/NickDJM/accessible-menu/issues/569)
* **hover:** rename hasExpanded to dynamicHoverEnabled and clean up activation requirements ([dc99c55](https://github.com/NickDJM/accessible-menu/commit/dc99c55208e64df4aa3e5a143ee9c8b0fe0ba1e4)), references [#567](https://github.com/NickDJM/accessible-menu/issues/567)
* **treeview:** allow enter and space to activate links when dropdown trigger is not the link ([30a11ae](https://github.com/NickDJM/accessible-menu/commit/30a11aed8a3de041e506cc11eca10ab24fef7784)), references [#562](https://github.com/NickDJM/accessible-menu/issues/562)
* **treeview:** properly keep children open and tabbing out and do not lose focus state on arrow down ([3529977](https://github.com/NickDJM/accessible-menu/commit/35299775b5afaf6dace9bb88ec6a34d6ee9a848e)), references [#549](https://github.com/NickDJM/accessible-menu/issues/549)

### Documentation

* ad drupal support section and link outs ([8cc1e38](https://github.com/NickDJM/accessible-menu/commit/8cc1e384418b504aa01d8235fe321fb3e5a27ff9))
* add community section ([3ac6e11](https://github.com/NickDJM/accessible-menu/commit/3ac6e115aa58c222f07f0b1f770c468c6daeff34))
* add testimonials ([5036862](https://github.com/NickDJM/accessible-menu/commit/503686244211d9877443a614435b879c8ba67fa7))
* **community:** update all documentation to be easier to read and provide better guidelines ([df6d2f7](https://github.com/NickDJM/accessible-menu/commit/df6d2f7c156dc3fb2ac4464d20678589cb1ac2d6))
* fix example accessibility ([5903983](https://github.com/NickDJM/accessible-menu/commit/590398385ba9537212b7e6e8110c759a09089ead))
* **lisence:** update year ([d195d7a](https://github.com/NickDJM/accessible-menu/commit/d195d7af0ea6e50401612ec83e8b0ba93a405eaa))

### Build System

* **npm:** update accessible ecosystem ([44d987f](https://github.com/NickDJM/accessible-menu/commit/44d987f819b6e259a378b08b5f3822a6df63820e))
* **npm:** upgrade accessible ecosystem ([4011434](https://github.com/NickDJM/accessible-menu/commit/4011434c43c3574cfd40cb2881f974f0339b3f9c))

## [4.5.0](https://github.com/NickDJM/accessible-menu/compare/v4.4.2...v4.5.0) (2026-11-01)

### Features

* add flag for collapsing children on link activation ([9b6ad28](https://github.com/NickDJM/accessible-menu/commit/9b6ad2831b2c48460042beaac1b06985266a4684)), references [#554](https://github.com/NickDJM/accessible-menu/issues/554)

### Bug Fixes

* back port focus child focus loss fix from 5.x ([7b3c0bb](https://github.com/NickDJM/accessible-menu/commit/7b3c0bbed6db6d94f195c6c083fbf79346727cc6)), references [#571](https://github.com/NickDJM/accessible-menu/issues/571)
* **disclosures:** ensure proper focus is kept when tabbing backward through menus ([5988870](https://github.com/NickDJM/accessible-menu/commit/598887002b1d6a586029efd614921a8467a2158e)), references [#564](https://github.com/NickDJM/accessible-menu/issues/564)
* **menus:** properly pass and inherit durations ([db36ce1](https://github.com/NickDJM/accessible-menu/commit/db36ce1574efcda2067b3f7cb9eb4b8c1cdccd8e)), references [#573](https://github.com/NickDJM/accessible-menu/issues/573)
* **treeview:** properly keep children open and tabbing out and do not lose focus state on arrow down ([65ec72a](https://github.com/NickDJM/accessible-menu/commit/65ec72a79f75464df5dd61f8de300ec2850936b9)), references [#549](https://github.com/NickDJM/accessible-menu/issues/549)

### Documentation

* add a testimonials section ([74a098d](https://github.com/NickDJM/accessible-menu/commit/74a098d883ab883503e0f4d5a7e0e9f706aef7de))
* add demo into doc site ([d0b892a](https://github.com/NickDJM/accessible-menu/commit/d0b892a3c6e86264544d7c596380266c73a06607)), references [#298](https://github.com/NickDJM/accessible-menu/issues/298)
* add references to official drupal project ([61206cb](https://github.com/NickDJM/accessible-menu/commit/61206cb2620c69158173ddfb5486d8154e25ecbf))
* **ai:** add explicit instructions for how to contribute to this project with AI ([5a9ecdc](https://github.com/NickDJM/accessible-menu/commit/5a9ecdca9b5f666d40a32871f34e3615acee5779))
* **committing:** update wording for commit convention ([96a358e](https://github.com/NickDJM/accessible-menu/commit/96a358e8e7627c02ba8e8682afbed46091fac14c))
* **community:** add new community guidelines and information to docs site ([1b4f6eb](https://github.com/NickDJM/accessible-menu/commit/1b4f6ebdc17a948eebf32572655a313fea4eb842))
* **conduct:** update code of conduct and make it easier to understand ([ac64ec8](https://github.com/NickDJM/accessible-menu/commit/ac64ec868fa9f0df990c4ce1b340f3acbe55bd1f))
* **contribution:** update contribution guidelines to explicitly require human involvement ([47dfa70](https://github.com/NickDJM/accessible-menu/commit/47dfa705a54f796e7b64fa0f9fd33f0fa8051018))
* fix example accessibility ([16c57f0](https://github.com/NickDJM/accessible-menu/commit/16c57f081084274924b2ac0dcc1832c3546c0dfa))
* **github:** update issue and pr templates ([f6e0dcc](https://github.com/NickDJM/accessible-menu/commit/f6e0dccd7e84be271aa1859fa92df8ee0217fedd))
* **lisence:** update year ([1b42821](https://github.com/NickDJM/accessible-menu/commit/1b42821bab6446e4260e5f4c40a8b5bbf3f98771))
* **security:** update what is covered in ssecurity updates and reference existance of 5.x ([83e4d6b](https://github.com/NickDJM/accessible-menu/commit/83e4d6bdeaa81e35058e55ba7b5c5eb58d29e478))
* update release docs to match 5.x ([a11b110](https://github.com/NickDJM/accessible-menu/commit/a11b11028e0298c8e6049cb7de0a12be4266968f))

### Build System

* bump eslint-plugin-jsdoc from 65.4.0 to 65.4.2 ([3319bc0](https://github.com/NickDJM/accessible-menu/commit/3319bc08499d9a19431ae401da8aff4abcb6a670))

## [5.0.0-beta.6](https://github.com/NickDJM/accessible-menu/compare/v5.0.0-beta.5...v5.0.0-beta.6) (2026-10-22)

### Features

* **responsiveness:** automatically regenerate media queries when updated ([226a7ac](https://github.com/NickDJM/accessible-menu/commit/226a7acbcf5427aad6930d4c061db3be4c99fbf8))
* **treeview:** add ability to have nested trigger toggles ([2f80dc1](https://github.com/NickDJM/accessible-menu/commit/2f80dc195ba7c4b48d8e73c41117bd9157af2903)), references [#341](https://github.com/NickDJM/accessible-menu/issues/341)

### Bug Fixes

* **demo:** correct styling of toggle ([f5c5137](https://github.com/NickDJM/accessible-menu/commit/f5c5137632326b4b2f0f822983b4061b90e1411b))
* **hover:** do not trigger hasExpanded through mediaMatch ([dd9100e](https://github.com/NickDJM/accessible-menu/commit/dd9100e11fa8a7e5bdb4db29b39a4f5723a6573b))

### Performance Improvements

* simplify click handling and add test coverage ([8383f41](https://github.com/NickDJM/accessible-menu/commit/8383f41b9fa590d320aeca9dc83909650b32b68d))

### Documentation

* add clarification on storage manager ([6d2c1e1](https://github.com/NickDJM/accessible-menu/commit/6d2c1e1da36d1e46c2d9111bdd2fd680e1a43bd1))
* add demo to documentation site ([b25254c](https://github.com/NickDJM/accessible-menu/commit/b25254cb8923179de6ce76edae816c907a8616b4))
* add instructions on how to handle separators ([f3917fa](https://github.com/NickDJM/accessible-menu/commit/f3917fa784f6fb794b2d89ffc1d3c32f6798121f)), references [#437](https://github.com/NickDJM/accessible-menu/issues/437)
* add instructions on updating submenuSubtoggleSelectors ([e9ddd6e](https://github.com/NickDJM/accessible-menu/commit/e9ddd6ec68dcdac2e464b5f917dab591f85026e7)), references [#301](https://github.com/NickDJM/accessible-menu/issues/301)
* **api:** clean up focus documentation ([dd304c2](https://github.com/NickDJM/accessible-menu/commit/dd304c2e5871128b0f4b224f6558d1e66c8802e8))
* clarifications and corrections ([b497c37](https://github.com/NickDJM/accessible-menu/commit/b497c374170bfc7327a14fd68657d0d771d4d47b))
* clarify hover features ([7ee4c3d](https://github.com/NickDJM/accessible-menu/commit/7ee4c3d5c104811c0c6d409c4ba8978518f47d9d))
* cleanup collapse and expand wording, fix spacing, and correct typos ([c6b0391](https://github.com/NickDJM/accessible-menu/commit/c6b03914b942c8bbe19674db9a929a298e76c20b))
* correct validation information ([4d704e0](https://github.com/NickDJM/accessible-menu/commit/4d704e0f66c9c17656009205c076fdc635642fbb))
* correct wording around expanding and collapsing ([974c799](https://github.com/NickDJM/accessible-menu/commit/974c799a6706c8cca56187bd6d07d392ad16b7ea))
* **demo:** update demo to show new options ([d89ee66](https://github.com/NickDJM/accessible-menu/commit/d89ee664a69ed687d68110b879795205cced40e5))
* **inheritance:** flag fields, getters, setters, and methods as inherited where applicable ([21057b9](https://github.com/NickDJM/accessible-menu/commit/21057b9518e88ef8fad95ffa92d209edc37fbc05))
* minor link fixes ([b08126a](https://github.com/NickDJM/accessible-menu/commit/b08126a6a93ee42eac93e0b9764fbc5e92030e88))
* **release:** update to reflect automatic releases ([df5fdb0](https://github.com/NickDJM/accessible-menu/commit/df5fdb090ee8fe30eacbc44f41a0dc1f2476444d))
* **security:** update dependecies to reflect core ([a311479](https://github.com/NickDJM/accessible-menu/commit/a311479e51542cedd81c0602766797670ef0d20a))
* specifiy accessible menu's lack of aria-current control ([7e59ca4](https://github.com/NickDJM/accessible-menu/commit/7e59ca40a33f6e32914cc5532bb82690addcedef))
* update changelog and contrib links ([676158f](https://github.com/NickDJM/accessible-menu/commit/676158fcaa65758b4b5eeff4f112ee3d85896f51))
* update contribution information ([5c694e9](https://github.com/NickDJM/accessible-menu/commit/5c694e92c8929b9fbe90eee551aa89f5c680d734))
* update focus/blur behavior in upgrade guide ([20389a3](https://github.com/NickDJM/accessible-menu/commit/20389a3d0bdb8e560116cdf25a06a86adeb912b7))
* update with notes ([97d10ee](https://github.com/NickDJM/accessible-menu/commit/97d10ee81b824c5a78074372b56da0785dd43cbe))

### Build System

* add lockfile for more consistent testing ([9e3e66d](https://github.com/NickDJM/accessible-menu/commit/9e3e66d534c03f3aa11beb41423ddaa82afcd0cc))
* **docker:** update node version to match workflows ([82cddad](https://github.com/NickDJM/accessible-menu/commit/82cddada9e91a9fe47f4d250791039828fbedc1f))
* **npm:** simplify exports ([f94620a](https://github.com/NickDJM/accessible-menu/commit/f94620ae6965cc53e9b5e9b8c5082efbb0cc2c9b))
* **npm:** update accessible ecosystem ([635a675](https://github.com/NickDJM/accessible-menu/commit/635a675d2f29143b0e7ead15c7bc75d414ff8cf0))
* **npm:** update dependencies ([fb7ce94](https://github.com/NickDJM/accessible-menu/commit/fb7ce943e3ad2dc3a0d4c11319c1d73b4c0ab2b1))
* **npm:** update dependencies ([3d587ca](https://github.com/NickDJM/accessible-menu/commit/3d587ca17b03f8989dc3ffea940f460f8c81577e))
* replace pure vite build with rolldown ([7d57ca7](https://github.com/NickDJM/accessible-menu/commit/7d57ca74a587b0ed2187c59358d3fb8c5a0d965e))
* **vite:** clear out dist on build ([e66ceb9](https://github.com/NickDJM/accessible-menu/commit/e66ceb9d7799ca1d39006912f69de097e23d4984))

### Continuous Integration

* **pages:** only build on default branch ([1aa78bb](https://github.com/NickDJM/accessible-menu/commit/1aa78bba920ced332148bac07a4a67d160937b78))
* update workflows to use latest actions ([98b484e](https://github.com/NickDJM/accessible-menu/commit/98b484eb75b7490138614e394173d93ac329dff2))

## [4.4.2](https://github.com/NickDJM/accessible-menu/compare/v4.4.1...v4.4.2) (2026-10-22)

### Bug Fixes

* use logo that appears on dark screens as well as light ([56aa5ce](https://github.com/NickDJM/accessible-menu/commit/56aa5cea032afec6817dfdc9435015e7be0d27a2))

### Build System

* simplify build and update workflows ([9829043](https://github.com/NickDJM/accessible-menu/commit/9829043e7d89cfa33fda85f0132120fd1131ced4))

## [5.0.0-beta.5](https://github.com/NickDJM/accessible-menu/compare/v5.0.0-beta.4...v5.0.0-beta.5) (2026-10-19)

### Bug Fixes

* **focus:** do not focus on dynamic hover state ([506eecc](https://github.com/NickDJM/accessible-menu/commit/506eecc757ac8d5c1854bc1918114c4cafdd8518))
* use logo that appears on dark screens as well as light ([93fbace](https://github.com/NickDJM/accessible-menu/commit/93fbace205b8296d30b8cf471b04d301af284ad8))

## [5.0.0-beta.4](https://github.com/NickDJM/accessible-menu/compare/v5.0.0-beta.3...v5.0.0-beta.4) (2026-10-19)

### Bug Fixes

* correct currentEvent and shouldFocus inheritance ([37c5da9](https://github.com/NickDJM/accessible-menu/commit/37c5da98ef909187c499ad36eeaa9f770d0bcf5e))

## [5.0.0-beta.3](https://github.com/NickDJM/accessible-menu/compare/v5.0.0-beta.2...v5.0.0-beta.3) (2026-10-19)

### Bug Fixes

* **keybinding:** ignore ctrl alt and meta keys globally ([6527602](https://github.com/NickDJM/accessible-menu/commit/6527602293a898c7da1e193e014bbdd7b96900eb))
* **menubar:** check for empty menus before setting tab indexes ([1ea47ad](https://github.com/NickDJM/accessible-menu/commit/1ea47ad13136e471899c9b8ecfac54b1afd8ffa7))
* **menubar:** only close current level of menubar on escape ([66ae6a3](https://github.com/NickDJM/accessible-menu/commit/66ae6a3c7e227db0e7fd64ae7f1b374040d18356)), references [#533](https://github.com/NickDJM/accessible-menu/issues/533)
* **menu:** handle requesting and cancelling animation frames ([564afdc](https://github.com/NickDJM/accessible-menu/commit/564afdc1d951c2f42a7af87e63d943cbf3861574))
* **menu:** properly check to make sure currentChild is always an int ([fb0e75b](https://github.com/NickDJM/accessible-menu/commit/fb0e75bee938de27e03a17a62f4301be3240f5ef))
* **treeview:** check for empty menus before setting tab indexes ([9971419](https://github.com/NickDJM/accessible-menu/commit/997141914885228f85dbdd85a90f114a2748fb5c))

### Documentation

* **menu:** explain how subclassing works ([175c4af](https://github.com/NickDJM/accessible-menu/commit/175c4af145e729212d6c26db663709286b28105f))

## [4.4.1](https://github.com/NickDJM/accessible-menu/compare/v4.4.0...v4.4.1) (2026-10-19)

### Bug Fixes

* **menubar:** only close current level of menubar on escape ([cfb4dc8](https://github.com/NickDJM/accessible-menu/commit/cfb4dc85f57e59c3e1ca3c8835618101a6e818b9)), references [#533](https://github.com/NickDJM/accessible-menu/issues/533)

### Build System

* bump eslint from 9.39.4 to 10.2.1 ([902063e](https://github.com/NickDJM/accessible-menu/commit/902063e0128a1ff48b5ecfd33e4afd9d11f947b5))
* **npm:** update babel to latest ([bb8885c](https://github.com/NickDJM/accessible-menu/commit/bb8885c2f9bda6233b44272137b0b03240a2fcd5))
* **npm:** update commit and tag version to latest ([cb7472e](https://github.com/NickDJM/accessible-menu/commit/cb7472e3c00ad6ad271982627c726b674c23846d))
* **npm:** update commitlint to latest ([a33ad3e](https://github.com/NickDJM/accessible-menu/commit/a33ad3eaa86494d54329304d741ea6dff8391a80))
* **npm:** update jsdom to latest ([1797575](https://github.com/NickDJM/accessible-menu/commit/17975753861cc6ec15c1fb7d923505f2b19786fc))
* **npm:** update linting tools to latest ([4fae69c](https://github.com/NickDJM/accessible-menu/commit/4fae69cfa6264b331aa4595986041d1576990785))
* **npm:** upgrade vite and vitest to latest ([667d772](https://github.com/NickDJM/accessible-menu/commit/667d772c54df7c93b828a76353107891fedee158))
* **release:** update current release script ([390facf](https://github.com/NickDJM/accessible-menu/commit/390facf77ebd32ee27700ee575ed8fcc294ca52a))

### Continuous Integration

* add dispatch and call triggers to test action ([e50c2ce](https://github.com/NickDJM/accessible-menu/commit/e50c2ce7c5bc1f21319a45e6a4aef3b8fdb29d7f))
* **test:** add build to test workflow ([bb884a5](https://github.com/NickDJM/accessible-menu/commit/bb884a52ec12c5dfef7f69fac6ef87e9a739fd2e))
* update workflows ([de93cc2](https://github.com/NickDJM/accessible-menu/commit/de93cc2c11dd4b6b2c19b79af2fdc803591818e5))
* upgrade workflows to latest action versions ([7133dd5](https://github.com/NickDJM/accessible-menu/commit/7133dd5a5dd6a758b5b0a88fa054c21b55caa94b))

## [5.0.0-beta.2](https://github.com/NickDJM/accessible-menu/compare/v5.0.0-beta.1...v5.0.0-beta.2) (2026-10-16)

### Features

* add the ability to customize where expand/collapse classes get put ([a5f6a83](https://github.com/NickDJM/accessible-menu/commit/a5f6a83fc1a2cdf298f27ba9327542416cf686ea)), references [#483](https://github.com/NickDJM/accessible-menu/issues/483)
* move TopLinkDisclosureMenu link/toggle logic into BaseMenu ([20d9ab9](https://github.com/NickDJM/accessible-menu/commit/20d9ab9cc0aff5f1fd0141651d8f3181c8d04a19)), references [#484](https://github.com/NickDJM/accessible-menu/issues/484)

### Build System

* **npm:** update dependencies ([14433f3](https://github.com/NickDJM/accessible-menu/commit/14433f317a4f4965d172893c4161d3023a387727))

### Continuous Integration

* remove github publishing ([46c9fb4](https://github.com/NickDJM/accessible-menu/commit/46c9fb4c7da7170e0ec1312f9bb30bc714e5fc52))
* **test:** add build to test workflow ([3e4d2dd](https://github.com/NickDJM/accessible-menu/commit/3e4d2ddd78a8c58855568bcb9259d373ec7e0cc1))
* upgrade workflows to latest action versions ([89c426b](https://github.com/NickDJM/accessible-menu/commit/89c426b93eb342c2170fe49f5fa73e05715304eb))

## [5.0.0-beta.1](https://github.com/NickDJM/accessible-menu/compare/v5.0.0-beta.0...v5.0.0-beta.1) (2026-10-15)


### Features

* convert base menu classes to be subclasses of Accessible Ecosystem Core ([54d28ce](https://github.com/NickDJM/accessible-menu/commit/54d28ce90bd049fcd439cf476ca073fb149f1caa))


### Documentation

* update versions to point to 5.x ([6275fc4](https://github.com/NickDJM/accessible-menu/commit/6275fc4c196794549beb404b0b504b4da6f42362))


### Build System

* update current release script ([5525245](https://github.com/NickDJM/accessible-menu/commit/55252453011d457221094b446d4c3235d8aea394))


### Continuous Integration

* **test:** correct npm call ([ed8746c](https://github.com/NickDJM/accessible-menu/commit/ed8746c41dd42dc081dcb53f55cfa32e45978359))
* update all jobs ([f117c3c](https://github.com/NickDJM/accessible-menu/commit/f117c3c2c27943bc259726538c9045dc00c19002))

## [5.0.0-beta.0](https://github.com/NickDJM/accessible-menu/compare/v4.4.0...v5.0.0-beta.0) (2026-01-13)


### ⚠ BREAKING CHANGES

* **options:** all customized selector options will need to be updated to reflect new plural naming convension

### Features

* add ability to auto open and close menus based on screen size ([407a479](https://github.com/NickDJM/accessible-menu/commit/407a479d53a502e81461fc3d4ae7c411047ac568)), closes [#482](https://github.com/NickDJM/accessible-menu/issues/482)
* add dispose method ([d1a2cb7](https://github.com/NickDJM/accessible-menu/commit/d1a2cb7e7750db1ede6b7eabd3e8c56162d774f0)), closes [#479](https://github.com/NickDJM/accessible-menu/issues/479)
* add the ability to track multiple timeouts throughout menus ([68b37ef](https://github.com/NickDJM/accessible-menu/commit/68b37efb724bb56387e170506f8e3a1b128a6083)), closes [#476](https://github.com/NickDJM/accessible-menu/issues/476)
* **fields:** merge classes into single object ([d61ba55](https://github.com/NickDJM/accessible-menu/commit/d61ba551e9632cdfbbd6208d031e5285e98ffe04)), closes [#472](https://github.com/NickDJM/accessible-menu/issues/472)
* **fields:** merge classes into single object ([17b0275](https://github.com/NickDJM/accessible-menu/commit/17b0275fe8bf2dd7ee01b50f46e3278a9fd654e4)), closes [#472](https://github.com/NickDJM/accessible-menu/issues/472)
* **fields:** merge durations and delays into single object ([16b46d0](https://github.com/NickDJM/accessible-menu/commit/16b46d0b1e47d5729459611cf9d1f3ee784c4d1e)), closes [#473](https://github.com/NickDJM/accessible-menu/issues/473)
* **fields:** merge durations and delays into single object ([f17d8d5](https://github.com/NickDJM/accessible-menu/commit/f17d8d5f098031c029c3e37d4cbce49aafe7a99d)), closes [#473](https://github.com/NickDJM/accessible-menu/issues/473)
* **fields:** merge menu toggle custom events into single field ([87fb388](https://github.com/NickDJM/accessible-menu/commit/87fb388dcc795f3dbb3358648fcf761429797b70)), closes [#477](https://github.com/NickDJM/accessible-menu/issues/477)
* imlement updated validation methods and functionality ([50dd8ac](https://github.com/NickDJM/accessible-menu/commit/50dd8acc5305cef1c35efed27f4055b51ccd256a)), closes [#481](https://github.com/NickDJM/accessible-menu/issues/481)
* implement storage system overhaul ([0afc38f](https://github.com/NickDJM/accessible-menu/commit/0afc38ffd931b774f162ad97cb5f52ef1227d934)), closes [#478](https://github.com/NickDJM/accessible-menu/issues/478)
* track all event listeners within the menu ([7af1cec](https://github.com/NickDJM/accessible-menu/commit/7af1cecf09e46e72d728a6bc669dfd6a1b66d0c3)), closes [#475](https://github.com/NickDJM/accessible-menu/issues/475)
* update dom setup methods ([88a33a2](https://github.com/NickDJM/accessible-menu/commit/88a33a2ff7c420368e7dcb7472e00343086b7a74)), closes [#480](https://github.com/NickDJM/accessible-menu/issues/480)


### Documentation

* add missing getter docs for classes and durations ([2f50560](https://github.com/NickDJM/accessible-menu/commit/2f50560c37c090bc662bcd92225915d56292afff))
* add upgrade guide info about timeouts ([424e4b2](https://github.com/NickDJM/accessible-menu/commit/424e4b29d91e94b17ffa391410b396ea5536a4da))
* correct information about two-level menus in quickstart ([c46d971](https://github.com/NickDJM/accessible-menu/commit/c46d971008f338987d36873b7f56f3e446775eff)), closes [#498](https://github.com/NickDJM/accessible-menu/issues/498)
* correct type of _errors ([e3538ca](https://github.com/NickDJM/accessible-menu/commit/e3538caeb775995aeb7eb28aabd7f50324143180))
* document new id and add storage changes to upgrade guide ([9655c0e](https://github.com/NickDJM/accessible-menu/commit/9655c0ea569fceff03634d2ba9b5e79fd20d47d1))
* fix documentation for global storage to reflect new StorageManager ([2a568c3](https://github.com/NickDJM/accessible-menu/commit/2a568c32ecff34b1e34b7d39fb536b2972f7d611))
* update information about option and validation changes ([7323567](https://github.com/NickDJM/accessible-menu/commit/7323567933f3f042ab5d7b930650e8276824353e))
* **upgrade guide:** update guide to account for v5 ([73523b8](https://github.com/NickDJM/accessible-menu/commit/73523b8eb2240b2a623d17136431a57337f9313f))
* **upgrade guide:** update guide to account for v5 ([f2e260d](https://github.com/NickDJM/accessible-menu/commit/f2e260dc2e0789d7ce13b4d9eaff33126ebfc6ce))


### Code Refactoring

* **options:** change all selector option names to be plural ([6ca2185](https://github.com/NickDJM/accessible-menu/commit/6ca2185e58c2eac1e0f7371eca789af42ab1d1e6)), closes [#481](https://github.com/NickDJM/accessible-menu/issues/481)
* rename accessible menu storage to avoid import conflicts ([149feb8](https://github.com/NickDJM/accessible-menu/commit/149feb8ff2b94302597302a66cd430a48fb100b4))


### Continuous Integration

* add dispatch and call triggers to test action ([c228db2](https://github.com/NickDJM/accessible-menu/commit/c228db2699d8deb9ceba9b8076af2b8bd288fe6a))

## [4.4.0](https://github.com/NickDJM/accessible-menu/compare/v4.3.0...v4.4.0) (2026-01-13)


### Features

* allow key to be set during instantiation ([7d07bec](https://github.com/NickDJM/accessible-menu/commit/7d07becd350fd54c4a68f83845e5d005b675b076)), closes [#474](https://github.com/NickDJM/accessible-menu/issues/474)


### Bug Fixes

* properly check for storage object before storing menu ([8d4bc56](https://github.com/NickDJM/accessible-menu/commit/8d4bc566c20f85240816e1208cfa61fc1dd37d7f)), closes [#501](https://github.com/NickDJM/accessible-menu/issues/501)


### Documentation

* correct information about two-level menus in quickstart ([ae36207](https://github.com/NickDJM/accessible-menu/commit/ae362070ee2bc786b85f4db227964c1e161b0b56)), closes [#498](https://github.com/NickDJM/accessible-menu/issues/498)


### Build System

* bump eslint-plugin-jsdoc from 61.7.1 to 62.0.0 ([fecd8d8](https://github.com/NickDJM/accessible-menu/commit/fecd8d82f33ebcef2cfc8b466910eceb876f29f1))
* bump globals from 16.5.0 to 17.0.0 ([4e9da72](https://github.com/NickDJM/accessible-menu/commit/4e9da72030d361470c0e6b4c67db54924fd22339))


### Continuous Integration

* fix release workflow ([e52a86e](https://github.com/NickDJM/accessible-menu/commit/e52a86ecbb10065c0d2cffbebae23a6c0ac92976))

## [4.3.0](https://github.com/NickDJM/accessible-menu/compare/v4.2.2...v4.3.0) (2025-12-30)


### Features

* unify generated key in throughout menu ([09d29c9](https://github.com/NickDJM/accessible-menu/commit/09d29c96f36eebbd2a93493de5dcfdea13447654))


### Bug Fixes

* **accessibility:** replace all pointerup and down events with click ([28c6e8c](https://github.com/NickDJM/accessible-menu/commit/28c6e8c9530429ccd705bd096a81211235769749)), closes [#469](https://github.com/NickDJM/accessible-menu/issues/469)


### Documentation

* add current release file ([1e4451c](https://github.com/NickDJM/accessible-menu/commit/1e4451cd9265910c23a95f717d1e87024692fa92))
* add logo ([f265ee8](https://github.com/NickDJM/accessible-menu/commit/f265ee86cd055677cbfed85d8856834228867498))
* **readme:** add logo ([1a2b824](https://github.com/NickDJM/accessible-menu/commit/1a2b8248e8a547bf2fc6c0674fd401ce34e2e247))
* **sp:** correct typo in demo site ([210eb34](https://github.com/NickDJM/accessible-menu/commit/210eb348b3461f900674fe3505fb78e01fdc918b))
* update to reflect key changes ([12ee919](https://github.com/NickDJM/accessible-menu/commit/12ee9199c7b35f111a5bebdfc92531475f4a1325))


### Build System

* bump eslint-plugin-jsdoc from 50.8.0 to 52.0.0 ([e6b38f3](https://github.com/NickDJM/accessible-menu/commit/e6b38f34ce1560cd93d97b0d0712316c16c5c984))
* bump eslint-plugin-jsdoc from 52.0.4 to 54.3.1 ([4780eca](https://github.com/NickDJM/accessible-menu/commit/4780ecae73efd1aa9ec5076f234d1652d7389b5a))
* bump eslint-plugin-jsdoc from 54.7.0 to 55.0.3 ([c68b54e](https://github.com/NickDJM/accessible-menu/commit/c68b54ec03542c08e12aa6665af8017fd1f4649f))
* bump jsdom from 26.1.0 to 27.0.0 ([e11a720](https://github.com/NickDJM/accessible-menu/commit/e11a7203b40fb7179cec5749bb5ddb3ef25e75e7))
* bump vite from 6.3.5 to 7.0.6 ([56cdaf6](https://github.com/NickDJM/accessible-menu/commit/56cdaf6f331f941370c710faef9eab41bfc34428))
* **docker:** add dev container ([a01ef5f](https://github.com/NickDJM/accessible-menu/commit/a01ef5faf34121f9ebd1bb27f313107f0faf872e))
* **npm:** update dependencies to latest ([dce22c2](https://github.com/NickDJM/accessible-menu/commit/dce22c277ff487936cdbc97c41f1449d7d84ec09))
* **release:** update release scripts to generate current release file ([d72ece5](https://github.com/NickDJM/accessible-menu/commit/d72ece579e766f0c33a149b3df882ea1d396668c))
* upgrade systems to node 24 ([2d77c26](https://github.com/NickDJM/accessible-menu/commit/2d77c26729bbe566515a180fd04ed3498d373489))


### Continuous Integration

* add release workflow ([32bf54c](https://github.com/NickDJM/accessible-menu/commit/32bf54c507e6584fe14c2b6ac75c56ef73266081))

### [4.2.2](https://github.com/NickDJM/accessible-menu/compare/v4.2.1...v4.2.2) (2025-05-27)


### Bug Fixes

* **keyup:** prevent all enter and space events ([5761cff](https://github.com/NickDJM/accessible-menu/commit/5761cffb782495a6aa98a5da0c19e5dab007a753)), closes [#392](https://github.com/NickDJM/accessible-menu/issues/392) [#386](https://github.com/NickDJM/accessible-menu/issues/386)


### Build System

* bump eslint-config-prettier from 9.1.0 to 10.1.1 ([c9708f7](https://github.com/NickDJM/accessible-menu/commit/c9708f7589cf4c50849f21672f8c22017a777c46))
* bump jsdom from 25.0.1 to 26.0.0 ([6ba1436](https://github.com/NickDJM/accessible-menu/commit/6ba14360dfa14a663c42ca52417c0511da33019c))
* bump lint-staged from 15.5.2 to 16.0.0 ([5504df7](https://github.com/NickDJM/accessible-menu/commit/5504df7a197a6d3eb4d7998a3ff707fdfcace14b))
* bump vite from 5.4.14 to 6.2.1 ([c9260c1](https://github.com/NickDJM/accessible-menu/commit/c9260c11ec215d55bb901d6bceb65dd481868001))
* **npm:** update globals to latest ([ab75123](https://github.com/NickDJM/accessible-menu/commit/ab751230f81f1fa5325686e85cc6a2ba44453e97))
* **npm:** update vitest and ui to latest ([f553780](https://github.com/NickDJM/accessible-menu/commit/f553780756aca3c7159b5e19222d233330b70ab5))


### Continuous Integration

* **docs:** update artifact and pages jobs ([7101616](https://github.com/NickDJM/accessible-menu/commit/71016161e6d5de950efdba89e47681b13a0b4384))

### [4.2.1](https://github.com/NickDJM/accessible-menu/compare/v4.2.0...v4.2.1) (2025-03-09)


### Bug Fixes

* **keydown:** correct logic for preventing events and stop double click issue ([7af91b2](https://github.com/NickDJM/accessible-menu/commit/7af91b25edf268b2b3736021d5089b7cb84fedd7)), closes [#377](https://github.com/NickDJM/accessible-menu/issues/377)

## [4.2.0](https://github.com/NickDJM/accessible-menu/compare/v4.1.2...v4.2.0) (2024-11-08)


### Features

* add initialized menus to window.AccessibleMenu.menus object ([c90e5aa](https://github.com/NickDJM/accessible-menu/commit/c90e5aac4c78a1ad6c0182cfb94ac7ba6a030b34))
* **options:** add transitionDuration option to allow for closing animations ([8729d85](https://github.com/NickDJM/accessible-menu/commit/8729d857333fa8fa9837de1759b12d460cae8cee)), closes [#319](https://github.com/NickDJM/accessible-menu/issues/319)


### Bug Fixes

* **accessibility:** close menu when it loses focus ([54a3a57](https://github.com/NickDJM/accessible-menu/commit/54a3a5753771edfffc0b2b656162f415f5a0c462)), closes [#354](https://github.com/NickDJM/accessible-menu/issues/354)
* prevent menu toggle on right-click ([#355](https://github.com/NickDJM/accessible-menu/issues/355)) ([8882158](https://github.com/NickDJM/accessible-menu/commit/8882158885cd9df91d6ef5d6be5ee9dc41d9c879))


### Build System

* bump eslint-plugin-jsdoc from 48.11.0 to 50.0.0 ([c7da84a](https://github.com/NickDJM/accessible-menu/commit/c7da84a17ca235a0b56c595d8d5184cc8c884be0))
* bump jsdom from 24.1.3 to 25.0.1 ([e299b85](https://github.com/NickDJM/accessible-menu/commit/e299b85dde83beef01d5353147334fe21eebf542))
* **npm:** upgrade eslint to latest ([3c8a595](https://github.com/NickDJM/accessible-menu/commit/3c8a595fea7257dba9c4264fa1a99d6131c6078d))
* **npm:** upgrade vitest to latest ([48da54c](https://github.com/NickDJM/accessible-menu/commit/48da54cd8044d7e3b5b2b56f718b1cfabaa43e7d))


### Documentation

* correct spelling throughout entire project ([f4726c2](https://github.com/NickDJM/accessible-menu/commit/f4726c28160e2be164505e9b86525e78eb7308f4))

### [4.1.2](https://github.com/NickDJM/accessible-menu/compare/v4.1.1...v4.1.2) (2024-08-01)


### Bug Fixes

* add requestAnimationFrame to focus and blur to make transitioning more consistent ([#338](https://github.com/NickDJM/accessible-menu/issues/338)) ([6add377](https://github.com/NickDJM/accessible-menu/commit/6add37733b08ac26018cbbfd1a40e04407751054)), closes [#337](https://github.com/NickDJM/accessible-menu/issues/337)

### [4.1.1](https://github.com/NickDJM/accessible-menu/compare/v4.1.0...v4.1.1) (2024-08-01)


### Bug Fixes

* **toggles:** use appropriate aria attributes based on spec ([d041b52](https://github.com/NickDJM/accessible-menu/commit/d041b52e318797eebac466c681d9a6c4c67f0cdf)), closes [#333](https://github.com/NickDJM/accessible-menu/issues/333)


### Build System

* **npm:** remove browser-sync plugin ([aa1f65a](https://github.com/NickDJM/accessible-menu/commit/aa1f65a80d05635d14f23c3d7ad8585dabe6df17))
* **npm:** update husky to latest and remove deprecations ([7c3e78d](https://github.com/NickDJM/accessible-menu/commit/7c3e78dce4adb9726f4fc97a3f945a052ee9b038))

## [4.1.0](https://github.com/NickDJM/accessible-menu/compare/v4.0.1...v4.1.0) (2024-06-25)


### Features

* **menus:** add default submenuItemSelector ([7eea6cf](https://github.com/NickDJM/accessible-menu/commit/7eea6cf5d0b658e7e00cfe6de67819d0124cab34)), closes [#310](https://github.com/NickDJM/accessible-menu/issues/310)
* **treeview:** handle aria-expanded true on load ([a01b53c](https://github.com/NickDJM/accessible-menu/commit/a01b53ca38fa1ea1a61f4af7a6fb3d83d6bf7a8d)), closes [#268](https://github.com/NickDJM/accessible-menu/issues/268)


### Bug Fixes

* **demo:** actually show active buttons ([a478d12](https://github.com/NickDJM/accessible-menu/commit/a478d12cf7d077896a6a442837771334b33d0c7a))
* **hover:** correct dynamic hover functionality to work like in apg ([818cd3b](https://github.com/NickDJM/accessible-menu/commit/818cd3b4da07678d22bb09dfad1f9b60dd4be1ab)), closes [#303](https://github.com/NickDJM/accessible-menu/issues/303)
* **hover:** handle cancelling hover events when re-entering menu items ([a999f22](https://github.com/NickDJM/accessible-menu/commit/a999f222e4a14d3c1c2407b19a65ddf10f77c756)), closes [#299](https://github.com/NickDJM/accessible-menu/issues/299)
* remove deprecated code ([80a7697](https://github.com/NickDJM/accessible-menu/commit/80a7697f22fb2a8639eee0bffcb6751b1fcfc666))
* **treeview:** move pointerleave event to proper spot ([53c9442](https://github.com/NickDJM/accessible-menu/commit/53c944246781a6e46ba60f46be20a7d9ac8a8669))
* **treeview:** only close submenus when menu recieves pointerleave event ([dfeddbd](https://github.com/NickDJM/accessible-menu/commit/dfeddbd7842634956d5ca63abd87704b4e9e9398)), closes [#315](https://github.com/NickDJM/accessible-menu/issues/315)


### Build System

* bump @eslint/js from 8.57.0 to 9.1.1 ([e7bbef6](https://github.com/NickDJM/accessible-menu/commit/e7bbef65686b9f88cbcbdad5e6555607383defdb))
* bump globals from 14.0.0 to 15.0.0 ([0bb5677](https://github.com/NickDJM/accessible-menu/commit/0bb5677528547751e8623dbeb1d08af073fc031b))
* **npm:** remove @babel/eslint-parser from dev dependencies ([210eba6](https://github.com/NickDJM/accessible-menu/commit/210eba6f6bc749a21c474ac95bb9f6355c69fa34))
* **release:** remove unused updater ([e720086](https://github.com/NickDJM/accessible-menu/commit/e7200865a85fbe20b66ddad9f01f304d12d1941d))


### Documentation

* **api:** correct information about how ids are generated ([cbc4b68](https://github.com/NickDJM/accessible-menu/commit/cbc4b683def34b848cafe4600469b1ef5be9a4a9))
* update copyright on license ([eab322f](https://github.com/NickDJM/accessible-menu/commit/eab322f5cc34a8fe5c4f87e682643d04316b0640))

### [4.0.1](https://github.com/NickDJM/accessible-menu/compare/v4.0.0...v4.0.1) (2024-03-05)


### Bug Fixes

* allow external projects to properly import src ([426e53a](https://github.com/NickDJM/accessible-menu/commit/426e53a8028aa845491c3d42af9e7ce76f69cad7))


### Build System

* **lint:** remove mjs from linted files ([e5ec4b3](https://github.com/NickDJM/accessible-menu/commit/e5ec4b318d47784d335af129c98b681b39955e0e))

## [4.0.0](https://github.com/NickDJM/accessible-menu/compare/v4.0.0-beta.5...v4.0.0) (2024-03-01)


### ⚠ BREAKING CHANGES

* **toggles:** any subclasses with custom initialize methods will need to add new setup methods
* **validate:** renamed isCSSSelector to isQuerySelector
* using new es module config will render any old versions incompatible

### Features

* **toggles:** split initialize method out into individual tasks ([#285](https://github.com/NickDJM/accessible-menu/issues/285)) ([77db110](https://github.com/NickDJM/accessible-menu/commit/77db1103cd6f3c847e6460e54e3e8f187e6a54f9))


### Bug Fixes

* **menu:** set default disclousre menu submenu toggle to button ([395ee8f](https://github.com/NickDJM/accessible-menu/commit/395ee8f75f86fe36fa13010a6d70e9316b1f4ec4)), closes [#276](https://github.com/NickDJM/accessible-menu/issues/276) [#273](https://github.com/NickDJM/accessible-menu/issues/273)


### Build System

* **eslint:** update ignores ([565e876](https://github.com/NickDJM/accessible-menu/commit/565e8768fd8f78e29503015545b87458f0353774))
* **github:** build docs for 4.x ([7804d48](https://github.com/NickDJM/accessible-menu/commit/7804d48a5d7652123a98fdb6063cd0d3922237c4))
* **npm:** update commitlint to latest ([c9ecd6d](https://github.com/NickDJM/accessible-menu/commit/c9ecd6d217e4d618f814ceb2096d1f548fc42fe3))
* **npm:** update dependencies to latest ([5525245](https://github.com/NickDJM/accessible-menu/commit/552524550e91209863d4f8f54a4264f4899efa32))
* **npm:** update lint-staged to latest ([6ea9967](https://github.com/NickDJM/accessible-menu/commit/6ea9967989e755962c4b404316b439925bdd0c4f))
* upgrade dependencies and config to support es modules ([74da841](https://github.com/NickDJM/accessible-menu/commit/74da84141bf9ff7164e69b849dce36a3a3a26577))


### Code Refactoring

* **demo:** update styles and swap to plain css ([887cf4c](https://github.com/NickDJM/accessible-menu/commit/887cf4c589db91e561fb487ab4eaad490b17bc11))
* **validate:** rename and rephrase css selectors to query selectors ([de11dcd](https://github.com/NickDJM/accessible-menu/commit/de11dcd95be0dbcfe41af993ed11e773f99474fa))


### Documentation

* add api index ([7951802](https://github.com/NickDJM/accessible-menu/commit/79518024b2eaad24f0e48b564609b3015c690345))
* add current release to menu ([4d3dd94](https://github.com/NickDJM/accessible-menu/commit/4d3dd94686d73a764d3f3a4f67d1c7ba51c9187a))
* add links to codepens ([52f36e1](https://github.com/NickDJM/accessible-menu/commit/52f36e1bdd5f5cb7413442a32b2b7d7e2ae3ccc7)), closes [#289](https://github.com/NickDJM/accessible-menu/issues/289)
* add upgrade guide for both v3 to v4 and v2 to v3 ([059e36c](https://github.com/NickDJM/accessible-menu/commit/059e36c1ee71e8a1b6b9dac65206efa17b33642b))
* correct capitalization ([9ca87e7](https://github.com/NickDJM/accessible-menu/commit/9ca87e77373d9de8b18be87018c3a33b56725c5f))
* replace auto generated docs with vitepress docs ([08b01c4](https://github.com/NickDJM/accessible-menu/commit/08b01c408b4dc923a376d711ca90516be640c227)), closes [#130](https://github.com/NickDJM/accessible-menu/issues/130)

## [4.0.0-beta.5](https://github.com/NickDJM/accessible-menu/compare/v4.0.0-beta.4...v4.0.0-beta.5) (2023-09-26)


### Features

* add cjs support and define exports ([2d9d33f](https://github.com/NickDJM/accessible-menu/commit/2d9d33f32b23a4b09634dc3558f0357f09a3bbcf))


### Build System

* **actions:** update checkout to v4 ([a481c5f](https://github.com/NickDJM/accessible-menu/commit/a481c5f47374d8d688981db960369880cdb99984))


### Documentation

* **readme:** correct test badge name ([f5cb292](https://github.com/NickDJM/accessible-menu/commit/f5cb292a6855ae293327d6725fe6670f2059976b))


### Continuous Integration

* update push and pr rules ([15cbe9f](https://github.com/NickDJM/accessible-menu/commit/15cbe9f72ea188d484ff338e9dad30ba22d1307c))

## [4.0.0-beta.4](https://github.com/NickDJM/accessible-menu/compare/v4.0.0-beta.3...v4.0.0-beta.4) (2023-06-29)


### Bug Fixes

* **accessibility:** set submenu menubar roles to menu ([c25652c](https://github.com/NickDJM/accessible-menu/commit/c25652c331ab48761feaa106a37a7fb9ca27ef61))

## [4.0.0-beta.3](https://github.com/NickDJM/accessible-menu/compare/v4.0.0-beta.2...v4.0.0-beta.3) (2023-06-22)


### Bug Fixes

* **controller:** use toggle for space and enter ([e5d7969](https://github.com/NickDJM/accessible-menu/commit/e5d79693e4d27ac554713f7a023244ab7a66c48d)), closes [#222](https://github.com/NickDJM/accessible-menu/issues/222)
* **focus:** do not reset child menus to correct focusing issues ([b92fa0f](https://github.com/NickDJM/accessible-menu/commit/b92fa0fb1164696bbcfa765521deb5224d1d7117)), closes [#209](https://github.com/NickDJM/accessible-menu/issues/209)
* **hover:** correct treeview focus and general hover delay bugs ([f613c84](https://github.com/NickDJM/accessible-menu/commit/f613c843b1488bc7c2e4ef2ca9e8bb28adb6e089))
* **menubar:** properly focus parent menu current child when closing  ([0e42d2b](https://github.com/NickDJM/accessible-menu/commit/0e42d2bc5fa766bd4b5b4cfe9ed9b58d88799d34))


### Build System

* **npm:** update all dependencies to latest ([92506d1](https://github.com/NickDJM/accessible-menu/commit/92506d1ce5752df0be812a441a529a2a0e30a446))

## [4.0.0-beta.2](https://github.com/NickDJM/accessible-menu/compare/v4.0.0-beta.1...v4.0.0-beta.2) (2023-06-21)

## [4.0.0-beta.1](https://github.com/NickDJM/accessible-menu/compare/v4.0.0-beta.0...v4.0.0-beta.1) (2023-06-20)


### Features

* add support for hoverDelay and transitions on pointerenter ([1a19215](https://github.com/NickDJM/accessible-menu/commit/1a19215b366cd73449d1579a80e6f2790588fb28)), closes [#211](https://github.com/NickDJM/accessible-menu/issues/211)


### Documentation

* update test docs to account for top-link disclosures ([de0a72b](https://github.com/NickDJM/accessible-menu/commit/de0a72b0720dad2590136e0fd2dff39aee330c3f))


### Continuous Integration

* **codeql:** upgrade to v2 ([6d14c98](https://github.com/NickDJM/accessible-menu/commit/6d14c986a5e298be90eb6e42521a594b15dc16bc)), closes [#214](https://github.com/NickDJM/accessible-menu/issues/214)


### Build System

* bump eslint-plugin-jsdoc from 39.9.1 to 40.0.0 ([056c0cd](https://github.com/NickDJM/accessible-menu/commit/056c0cdf14c697873ea4f2c1fd615d329dc3aa16))
* bump eslint-plugin-jsdoc from 40.3.0 to 43.0.0 ([95e2b48](https://github.com/NickDJM/accessible-menu/commit/95e2b48adc970be3e60add08e4667860bf5472d2))
* **eslint:** upgrade options for jsdoc plugin ([f3d96c5](https://github.com/NickDJM/accessible-menu/commit/f3d96c5b98dd96504f00917b1eef51cfc0e7915e))
* **npm:** ensure latest version of vitest to fix issues with githun action tests ([a4488e8](https://github.com/NickDJM/accessible-menu/commit/a4488e848ae74fc873b61a7618ab9ea0ca2d6e41))

## [4.0.0-beta.0](https://github.com/NickDJM/accessible-menu/compare/v3.0.5...v4.0.0-beta.0) (2023-02-09)


### ⚠ BREAKING CHANGES

* dist file names have changed to *.iife.js and *.es.js
* **validation:** changes the return type of validation functions from boolean to object
* isEventSupported will no longer be declared in validate
* dist file names have changed to *.iife.js and *.es.js
* **validation:** changes the return type of validation functions from boolean to object
* isEventSupported will no longer be declared in validate
* **validation:** changes the return type of validation functions from boolean to object
* isEventSupported will no longer be declared in validate
* isEventSupported will no longer be declared in validate
* **validation:** changes the return type of validation functions from boolean to object

### Features

* add demo environment using vite ([07fb0ba](https://github.com/NickDJM/accessible-menu/commit/07fb0baf0f27e6374155fbd074dfcb747494a861)), closes [#201](https://github.com/NickDJM/accessible-menu/issues/201)
* add demo environment using vite ([b9329bf](https://github.com/NickDJM/accessible-menu/commit/b9329bf8e6084f6a5c17ec7242ea65013d7c7472)), closes [#201](https://github.com/NickDJM/accessible-menu/issues/201)
* **menu:** add new TopLinkDisclosureMenu sub-class ([93dbca1](https://github.com/NickDJM/accessible-menu/commit/93dbca18b4184f3b40d551348881285360eaa0ec)), closes [#168](https://github.com/NickDJM/accessible-menu/issues/168)
* **menu:** add new TopLinkDisclosureMenu sub-class ([2481e91](https://github.com/NickDJM/accessible-menu/commit/2481e91d552c92e95cc5a7d8f36e1568c228008c)), closes [#168](https://github.com/NickDJM/accessible-menu/issues/168)


### Miscellaneous Chores

* remove deprecated validation function ([d710180](https://github.com/NickDJM/accessible-menu/commit/d7101809c2488f9b9d0956b791b40dfeb4660d04))
* remove deprecated validation function ([418d95b](https://github.com/NickDJM/accessible-menu/commit/418d95b8b1fdd49cc319b56ecbed19c191903205))
* remove deprecated validation function ([e746d54](https://github.com/NickDJM/accessible-menu/commit/e746d54f44f051f1a723aa2490c48a355893250b))
* remove deprecated validation function ([01739ca](https://github.com/NickDJM/accessible-menu/commit/01739caa7e44104e2c14cf6abd917a831e4e395c))


### Code Refactoring

* **validation:** return a status and message when validation fails ([ec16bc5](https://github.com/NickDJM/accessible-menu/commit/ec16bc52c2d8719403f7955ce6a88caa28403564))
* **validation:** return a status and message when validation fails ([4a490b3](https://github.com/NickDJM/accessible-menu/commit/4a490b3a761cb98373ec5e978edb1ad95aeb662f))
* **validation:** return a status and message when validation fails ([8933f44](https://github.com/NickDJM/accessible-menu/commit/8933f444372ffce740a98c2124ac6f169bb9281e))
* **validation:** return a status and message when validation fails ([4e2acb4](https://github.com/NickDJM/accessible-menu/commit/4e2acb4ffa7423cae2ef3b9dce10da63fc2f1fa6))
* **validation:** update validation functions to take advantage of new error system ([aba9997](https://github.com/NickDJM/accessible-menu/commit/aba9997575b329446888f72d47f540d84739a958))
* **validation:** update validation functions to take advantage of new error system ([81d048a](https://github.com/NickDJM/accessible-menu/commit/81d048a864ee4eb8f0dfab019085c65b5d841761))
* **validation:** update validation functions to take advantage of new error system ([d97d7ae](https://github.com/NickDJM/accessible-menu/commit/d97d7aecbbc5f404b108ee2804e344b434512845))
* **validation:** update validation functions to take advantage of new error system ([b1782b9](https://github.com/NickDJM/accessible-menu/commit/b1782b97c7d4cb96210c5fefb0760ac1c302d7e8))


### Documentation

* update references and security policy to reflext 4.x change ([f1c639d](https://github.com/NickDJM/accessible-menu/commit/f1c639d92fd3ea59b31f88b2540ddfba4eae11fd))
* update references and security policy to reflext 4.x change ([c849693](https://github.com/NickDJM/accessible-menu/commit/c849693ed6fea9a886377b87f99db2a531b19bbe))
* update references and security policy to reflext 4.x change ([78c2d68](https://github.com/NickDJM/accessible-menu/commit/78c2d684f011e2478232808e6adaab8eadf0dfbc))
* update references and security policy to reflext 4.x change ([9792aeb](https://github.com/NickDJM/accessible-menu/commit/9792aeb8eb7c09ad4166ede1c7081ef791719000))


### Build System

* **github:** enable all workflows for 4.x ([a08dda1](https://github.com/NickDJM/accessible-menu/commit/a08dda134243d11b0adefe230bf5bab7bc280903))
* **github:** enable all workflows for 4.x ([e8220fa](https://github.com/NickDJM/accessible-menu/commit/e8220fa6edc1fe5ec5e9e7fba80a9fad53d47206))
* **github:** enable all workflows for 4.x ([10b6a96](https://github.com/NickDJM/accessible-menu/commit/10b6a9603d19ac5e488dfd572890ed774284aca6))
* **github:** enable all workflows for 4.x ([f06a060](https://github.com/NickDJM/accessible-menu/commit/f06a060d1d493ec6f9027c704418aabd9ca5b2fc))
* replace rollup with vite and update dist to match ([d7b6785](https://github.com/NickDJM/accessible-menu/commit/d7b6785390de58257870ba9400f333fb01e3964f))
* replace rollup with vite and update dist to match ([304f0ac](https://github.com/NickDJM/accessible-menu/commit/304f0ac84ad3a2449b9ba89408a95293109d528e))
* use test run script for prerelease ([9b33d1a](https://github.com/NickDJM/accessible-menu/commit/9b33d1a62e40dfc3d25f4d8219d75021e94379cd))
* use test run script for prerelease ([6cc60a3](https://github.com/NickDJM/accessible-menu/commit/6cc60a34a45654c9166e136db95b98afdf060d23))

### [3.0.5](https://github.com/NickDJM/accessible-menu/compare/v3.0.4...v3.0.5) (2023-02-09)


### Bug Fixes

* enter/space should toggle submenu visibility ([6472c69](https://github.com/NickDJM/accessible-menu/commit/6472c6995cfa1f73a23d4c358b6d319f312d7ef1))
* **tests:** add jest-jsdom-environment to project ([3a2a13a](https://github.com/NickDJM/accessible-menu/commit/3a2a13a68ab9781b7261e252284fb998fb93e4db))


### Build System

* bump @commitlint/cli from 15.0.0 to 16.0.1 ([692a10b](https://github.com/NickDJM/accessible-menu/commit/692a10b60bdf7091615dd0cf7a2161ba9bff326b))
* bump @commitlint/cli from 16.3.0 to 17.0.0 ([f6aa717](https://github.com/NickDJM/accessible-menu/commit/f6aa717e1b261fb907d0c7f55c19f3ba466de033))
* bump @commitlint/config-conventional from 15.0.0 to 16.0.0 ([9aeca1f](https://github.com/NickDJM/accessible-menu/commit/9aeca1ff3b63eee65ba22d1d5bd721b30d083c90))
* bump @commitlint/config-conventional from 16.2.4 to 17.0.0 ([b8c93e2](https://github.com/NickDJM/accessible-menu/commit/b8c93e2edaa51b690835f2b30cadd01edd50c5ec))
* bump @rollup/plugin-babel from 5.3.1 to 6.0.0 ([447f1af](https://github.com/NickDJM/accessible-menu/commit/447f1af7bf9255dbb1279b75dea1618b56347e1b))
* bump docdash from 1.2.0 to 2.0.0 ([7346b0f](https://github.com/NickDJM/accessible-menu/commit/7346b0f50173dff2d7acb4ede1ca2fd30d5c168d))
* bump eslint-plugin-jsdoc from 37.9.7 to 38.0.3 ([3d7666c](https://github.com/NickDJM/accessible-menu/commit/3d7666c0435aed0f2e200a4204bcbc28159c3b22))
* bump eslint-plugin-jsdoc from 38.1.6 to 39.1.0 ([f5ef611](https://github.com/NickDJM/accessible-menu/commit/f5ef6113747f73638fe972525fd48ce995b674c6))
* bump husky from 7.0.4 to 8.0.1 ([40ac409](https://github.com/NickDJM/accessible-menu/commit/40ac40966641e6f1b3e5d8c1d5b6aa22dc225865))
* bump jest from 27.5.1 to 28.0.2 ([de25db8](https://github.com/NickDJM/accessible-menu/commit/de25db8885369a21945d0805ff21116e84828068))
* bump jest from 28.1.3 to 29.0.0 ([9fae69c](https://github.com/NickDJM/accessible-menu/commit/9fae69cc8178995484292232137d4fb42673c8fb))
* bump jest-environment-jsdom from 28.1.3 to 29.0.0 ([ad06a1f](https://github.com/NickDJM/accessible-menu/commit/ad06a1fce988b8907c87c0295fe2bea3e4341fa5))
* bump jest-extended from 1.2.1 to 2.0.0 ([66491a2](https://github.com/NickDJM/accessible-menu/commit/66491a2dd6761dfb42845e52167e304794a93282))
* bump jest-extended from 2.1.0 to 3.0.0 ([90eff49](https://github.com/NickDJM/accessible-menu/commit/90eff49ec6dd1e270ef88bcaf825d88eb5d66247))
* bump jsdoc from 3.6.11 to 4.0.0 ([83f807e](https://github.com/NickDJM/accessible-menu/commit/83f807e57858596dbdbb258f65fb81e4299ffeb7))
* bump lint-staged from 12.5.0 to 13.0.1 ([58058da](https://github.com/NickDJM/accessible-menu/commit/58058daf15543ebef2394dfcd262765a5bdd1b86))


### Documentation

* add Coldfront Labs Inc. as a sponsor ([a867085](https://github.com/NickDJM/accessible-menu/commit/a867085fe5dc935dcb21923062daf9a86b924bd7)), closes [#188](https://github.com/NickDJM/accessible-menu/issues/188)
* **badges:** update path to workflow badges ([fdf72ea](https://github.com/NickDJM/accessible-menu/commit/fdf72ea72024500414a9b0030a0c6f0bc24fd103)), closes [#190](https://github.com/NickDJM/accessible-menu/issues/190)
* correct incorrect default value for isTopLevel documentation ([a47662f](https://github.com/NickDJM/accessible-menu/commit/a47662fe227599bba29959767287a683a2038ff8))
* correct type in link to DisclosureMenu ([a20bed1](https://github.com/NickDJM/accessible-menu/commit/a20bed1ae6119b5edc87a209160c34322531594b))
* fix broken WAI ARIA example links ([853934e](https://github.com/NickDJM/accessible-menu/commit/853934e4990591754d5ec7e86436ae49f13b01fc))
* update examples links to working codepens ([6837573](https://github.com/NickDJM/accessible-menu/commit/6837573eb08c932596086c108e58fa5e99aee7f9)), closes [#191](https://github.com/NickDJM/accessible-menu/issues/191)
* update links to aria apg ([8f35759](https://github.com/NickDJM/accessible-menu/commit/8f357596066dd4b94c35d08919029af1c5dcd761))
* update readme to mention accessible-menu-bootstrap-5 ([8516528](https://github.com/NickDJM/accessible-menu/commit/8516528e80cef9d97264599b17b25fe860665f2e))

### [3.0.4](https://github.com/NickDJM/accessible-menu/compare/v3.0.3...v3.0.4) (2021-11-30)


### Bug Fixes

* **menu:** do not trigger hover events for pointer types pen or touch ([680abc5](https://github.com/NickDJM/accessible-menu/commit/680abc560052a2868b7fa14dbcf92c24f0821f29))


### Build System

* bump @commitlint/cli from 14.1.0 to 15.0.0 ([97c0335](https://github.com/NickDJM/accessible-menu/commit/97c033549cf4d826b022be4726920b31dd7e3e79))
* bump @commitlint/config-conventional from 14.1.0 to 15.0.0 ([e2db0da](https://github.com/NickDJM/accessible-menu/commit/e2db0daa5c0f81c37c8a8fd097ee8843dbb5e21d))
* bump lint-staged from 11.2.6 to 12.0.2 ([bf4f993](https://github.com/NickDJM/accessible-menu/commit/bf4f9937f211010eea4602a381b49b2acdf08edd))
* **versioning:** automatically update CDN version links in README on release ([556961b](https://github.com/NickDJM/accessible-menu/commit/556961bddec36a145037f4f1892fba7df750d35a)), closes [#145](https://github.com/NickDJM/accessible-menu/issues/145)

### [3.0.3](https://github.com/NickDJM/accessible-menu/compare/v3.0.2...v3.0.3) (2021-11-11)


### Bug Fixes

* **accessibility:** use pointer events for _handleHover() to ensure device support ([a137cb0](https://github.com/NickDJM/accessible-menu/commit/a137cb05cbb38980b4d508ad8a45cc7036f58feb))


### Build System

* bump @commitlint/cli from 13.2.1 to 14.1.0 ([4d423c0](https://github.com/NickDJM/accessible-menu/commit/4d423c0417f6d92a97e0ba3157484388d977064d))
* bump @commitlint/config-conventional from 13.2.0 to 14.1.0 ([ccf5e8e](https://github.com/NickDJM/accessible-menu/commit/ccf5e8e137229e41988f751047f6f518c8dd5880))

### [3.0.2](https://github.com/NickDJM/accessible-menu/compare/v3.0.1...v3.0.2) (2021-10-26)


### Bug Fixes

* **menubar:** ensure click events are fired on regular submenu items ([035a104](https://github.com/NickDJM/accessible-menu/commit/035a104ee9cde693138c2b55584f4ac5a6505776)), closes [#141](https://github.com/NickDJM/accessible-menu/issues/141)


### Build System

* bump eslint-plugin-jsdoc from 36.1.1 to 37.0.0 ([84f57d7](https://github.com/NickDJM/accessible-menu/commit/84f57d73aa40accb488195384de67666ef778876))


### Documentation

* **contributing:** update fork info and consistency ([2cc2c0d](https://github.com/NickDJM/accessible-menu/commit/2cc2c0d81f6e14eba1f2302282d7a2d441f3f1f0))


### Continuous Integration

* **workflow:** add build and lint workflows ([efbe3ca](https://github.com/NickDJM/accessible-menu/commit/efbe3cac03ee692ad4b6a3afd26a14fc53ec4ecf))

### [3.0.1](https://github.com/NickDJM/accessible-menu/compare/v3.0.0...v3.0.1) (2021-10-18)


### Bug Fixes

* **accessibilty:** replace click/touch events with pointer events ([e88ae5f](https://github.com/NickDJM/accessible-menu/commit/e88ae5feea540eb2c75c36a1af68ff582d53bef0))


### Documentation

* **badges:** add CodeQL badge ([fdcbfb7](https://github.com/NickDJM/accessible-menu/commit/fdcbfb76a7719fa81367a287c4a91ef538cea070))
* correct typo ([7adac86](https://github.com/NickDJM/accessible-menu/commit/7adac86b823ae8e142949ca5d7ef596f83a8a689))
* **examples:** use proper links to api in basic examples ([9c1f075](https://github.com/NickDJM/accessible-menu/commit/9c1f075098a38ca3e48296b2a35bd7d9e2892749))
* **github:** add documentation issue template ([f43cf42](https://github.com/NickDJM/accessible-menu/commit/f43cf42dee88668f71a77b1994d493826ba93352))
* **github:** add security policy ([30915b5](https://github.com/NickDJM/accessible-menu/commit/30915b5ebf3e9e93072a32f1a958803f2d5aaf92))
* **github:** update issue and pr templates ([8f7b322](https://github.com/NickDJM/accessible-menu/commit/8f7b322f805dc0ed4faa4ef61131c75e3bf59417))
* **menu:** correct documentation on handle click ([c0c9894](https://github.com/NickDJM/accessible-menu/commit/c0c98942e804fb87b881e90b3451fd49e426538b))
* **release:** update documentation to be accurate as to what happens on release ([a95f86c](https://github.com/NickDJM/accessible-menu/commit/a95f86c2eaa8871d6b79a66fdf9baff7677b8ee9))
* update contributing guidelines to reflect the current state of the project ([8fde6b8](https://github.com/NickDJM/accessible-menu/commit/8fde6b87c63c36ecf9356959344fcf1c21edf266))
* **validate:** add deprecation notice to isEventSupported() ([04c7cbd](https://github.com/NickDJM/accessible-menu/commit/04c7cbd4ce395d15f1411323a231e8c5615b59cd))


### Build System

* bump jest-extended from 0.11.5 to 1.0.0 ([85074a7](https://github.com/NickDJM/accessible-menu/commit/85074a728d578b4fcd584d67a33ba88464aa2ee0))
* **npm:** remove deprecated eslint-plugin-standard ([c50a001](https://github.com/NickDJM/accessible-menu/commit/c50a001fb439c444443a3406cc7c0be2e8dcafdb))

## [3.0.0](https://github.com/NickDJM/accessible-menu/compare/v3.0.0-alpha.3...v3.0.0) (2021-08-03)


### ⚠ BREAKING CHANGES

* **menus:** changed the name of all menu event handler methods and toggle expand/collapse
methods to begin with _
* **menu:** merging and changing the names of the DOM element generation methods will require
any code referencing the old methods to be updated

### Code Refactoring

* **menu:** clean up DOM element generating methods ([b242c9c](https://github.com/NickDJM/accessible-menu/commit/b242c9c5ac4ed02819bdfc956f5ea6daf85ef054)), closes [#127](https://github.com/NickDJM/accessible-menu/issues/127)
* **menus:** change methods to be protected where needed ([780c76b](https://github.com/NickDJM/accessible-menu/commit/780c76b5f5819e7d40a7b10ae31168551262e4a1))


### Documentation

* **examples:** link to new jsfiddles using 3.x ([4df02fe](https://github.com/NickDJM/accessible-menu/commit/4df02fea5a20bce047ee89ba14ec7e20bff2d6bc)), closes [#124](https://github.com/NickDJM/accessible-menu/issues/124)
* fix path to treeview ([92b0501](https://github.com/NickDJM/accessible-menu/commit/92b050179f757de35201d091ee111d0caf969f9f))
* properly mark fields as protected ([7d43b50](https://github.com/NickDJM/accessible-menu/commit/7d43b50eeef1bd52b2c5bac93556cf945015f63a))
* **treeview:** correct reference to treeview in toggle ([aaa4249](https://github.com/NickDJM/accessible-menu/commit/aaa42491f5ce3e73ac3f8099d24bf9f8179319bc))
* use docdash templates for api documentation ([9433ddf](https://github.com/NickDJM/accessible-menu/commit/9433ddfe9cc2f1c9f46c14c3eb60f5b87e8db649)), closes [#123](https://github.com/NickDJM/accessible-menu/issues/123)


### Build System

* **lint:** update eslint and prettier options ([c324a6a](https://github.com/NickDJM/accessible-menu/commit/c324a6ad12393ff0af921bec558a3f84be0d6560))
* **npm:** update dev dependencies to latest ([cebd3c4](https://github.com/NickDJM/accessible-menu/commit/cebd3c411edc182825440ef789d96480c043c66b))

## [3.0.0-alpha.3](https://github.com/NickDJM/accessible-menu/compare/v3.0.0-alpha.2...v3.0.0-alpha.3) (2021-07-23)


### ⚠ BREAKING CHANGES

* **fields:** renamed all class fields to start with _ to mark them as protected

### Bug Fixes

* correct typo in error message during initialization ([7190697](https://github.com/NickDJM/accessible-menu/commit/71906977db3e24c202858671f733fe1d1ecea690))


### Performance Improvements

* **validation:** add custom validation for DisclosureMenus to handle _optionalSupport field ([be4f370](https://github.com/NickDJM/accessible-menu/commit/be4f370496ba71a88546f487e1287668e06baf89))


### Code Refactoring

* **fields:** rename and declare class fields outside of constructors ([d725043](https://github.com/NickDJM/accessible-menu/commit/d725043c1239e44d2b608a488929288c2be9cfe5)), closes [#114](https://github.com/NickDJM/accessible-menu/issues/114)


### Build System

* **rollup:** add cleanup plugin to remove comments from bundled code ([8f15e77](https://github.com/NickDJM/accessible-menu/commit/8f15e77ca361ef3803050799d27701bb4282698c))

## [3.0.0-alpha.2](https://github.com/NickDJM/accessible-menu/compare/v3.0.0-alpha.1...v3.0.0-alpha.2) (2021-07-21)


### Bug Fixes

* **menubar:** only change the root menubar's tabIndex on init ([d993c13](https://github.com/NickDJM/accessible-menu/commit/d993c13286562999547b6a0cebc0492cca41fbe3))
* **menu:** only change focusState on click of non-root menus ([110e241](https://github.com/NickDJM/accessible-menu/commit/110e2410b1ee013f8ab81cda4741d16ceffded84))
* **menu:** only setTimout on mouseleave if hoverDelay is > 0 ([1158090](https://github.com/NickDJM/accessible-menu/commit/1158090b28baf4080f6c3056fa59f05f4b2cabad))
* **menus:** add textContent fallback to character functions ([d6224cb](https://github.com/NickDJM/accessible-menu/commit/d6224cbad3b628463569a34fbe6151e0dce8b959))
* **treeview:** fix up and down arrow navigation when going through multiple menu levels ([2caf071](https://github.com/NickDJM/accessible-menu/commit/2caf0710b18dbca7b6448755dd58cee9dc18aa7b))
* **treeview:** handle escape key if the root menu can collapse ([43d09bf](https://github.com/NickDJM/accessible-menu/commit/43d09bfedf95a8907edc9a87d8143c0771a5b6ae))
* **treeview:** only trigger character event if no modifier is pressed ([51b43a8](https://github.com/NickDJM/accessible-menu/commit/51b43a8dd142f57eaf259802a2e8efca07276631))


### Reverts

* click should still alter the focusState of menus ([c56de2f](https://github.com/NickDJM/accessible-menu/commit/c56de2fc13f3c6072cd88ae3643e3d40038dacc4))


### Code Refactoring

* **focus:** set parent/child menu focus when setting menu's own focus ([ae3b663](https://github.com/NickDJM/accessible-menu/commit/ae3b663f01a1301e2affadf4dd63a930649edc4f))


### Build System

* **github:** add action for running tests ([9cc2de3](https://github.com/NickDJM/accessible-menu/commit/9cc2de383a3935e43c9c28c6c6b18f5054458997))
* remove unused test directory and dependencies ([a5e2e4b](https://github.com/NickDJM/accessible-menu/commit/a5e2e4beaaaf723907b0149568e7606fbea8505d))


### Documentation

* add upgrade guide from v2 to v3 ([c3ae67a](https://github.com/NickDJM/accessible-menu/commit/c3ae67a038c991b876c68289ea1f806a24ec9f4f)), closes [#107](https://github.com/NickDJM/accessible-menu/issues/107)
* **menubar:** update docs to reflect tabIndex fix ([480406f](https://github.com/NickDJM/accessible-menu/commit/480406f3ee8e38fa92f560698c86817c15e6df34))
* **README:** add build status badge ([00fabf3](https://github.com/NickDJM/accessible-menu/commit/00fabf3d2a4c17c6877c36e6ffba12cb5188234a))
* use jsdoc to generate api documentation ([a524ef8](https://github.com/NickDJM/accessible-menu/commit/a524ef8358d1468a9cfd7f24f0ba5bb46e6590af))

## [3.0.0-alpha.1](https://github.com/NickDJM/accessible-menu/compare/v3.0.0-alpha.0...v3.0.0-alpha.1) (2021-06-23)


### Bug Fixes

* **toggle:** remove immediate initialization from _baseMenuToggle ([d3fae61](https://github.com/NickDJM/accessible-menu/commit/d3fae61cb68b9d47d6c27bde69133234548ce3b4))


### Performance Improvements

* **toggle:** simplify adding and removing of classes ([5d21677](https://github.com/NickDJM/accessible-menu/commit/5d2167706b6543fd8a97ebbd88a1bc0fe476e647)), closes [#113](https://github.com/NickDJM/accessible-menu/issues/113)

## [3.0.0-alpha.0](https://github.com/NickDJM/accessible-menu/compare/v2.2.0...v3.0.0-alpha.0) (2021-06-18)


### ⚠ BREAKING CHANGES

* **disclosuremenu:** Users expecting the default handling of the option keys will now need to set
optionalKeySupport to true
* **validation:** merge isHTMLELement, isEvent, isKeyboardEvent, isMenu, and isMenuToggle into
isValidInstance and merge isBoolean, isString, and isNumber into isValidType
* **focus:** custom menus extending BaseMenu and relying on the menubar's focus functionality
will need to extend Menubar.
* **dist:** Removing all polyfills and reference to IE in the compiler will break all menus
when displayed in IE
* **menus:** if any existing implementation relies on sub-menus and toggles to _not_ inherit the root's properties, this will cause major functionality issues.
* Changing both the file and class names for MenuItem and MenuToggle will break
anything relying on those classes.

* refactor(generation): set menu and children element classes during contruction

* feat(menus): add specific menu item and toggle classes for each menu type

* refactor(imports): add .js extention to ensure browser module support

* test(functional): add browser module testing for available menu types

* chore: add compiled code

* test: update tests for hovering and events

### Features

* **disclosure:** add getter/setter for optionalKeySupport ([f6ef2d4](https://github.com/NickDJM/accessible-menu/commit/f6ef2d4b58a11d319eeef3c54755d4f070b868d6))
* **disclosuremenu:** add the ability to toggle optional keyboard support ([18c0fa7](https://github.com/NickDJM/accessible-menu/commit/18c0fa7be7a4b2162e86e4bbb4ce6bd4cd53787d)), closes [#104](https://github.com/NickDJM/accessible-menu/issues/104)
* **dist:** add full esm support and kill IE support ([8610728](https://github.com/NickDJM/accessible-menu/commit/86107282e3d2c109c35dc93ba5e46d3a9768dc1a))
* **hover:** change isHoverable to hoverType to handle dynamic hovers ([2cf40aa](https://github.com/NickDJM/accessible-menu/commit/2cf40aae3acf15e31f0b91a7e9b13e3c1f920250)), closes [#100](https://github.com/NickDJM/accessible-menu/issues/100)
* **initialization:** add a flag to allow/disallow auto initialization for subclass menus ([0fc701f](https://github.com/NickDJM/accessible-menu/commit/0fc701ff950699037b0f555f9188484e19fa6b29))
* **menu:** add new method to focus a child of a given index ([cea3352](https://github.com/NickDJM/accessible-menu/commit/cea3352089b8372929d37a527eb723b44f883921))
* **menu:** add shoudlFocus getter to control moving focus in the DOM ([68ca8a6](https://github.com/NickDJM/accessible-menu/commit/68ca8a620cf62390ae462c6213e823b191831d41))
* **menu:** have focus follow hover when hover is set to dynamic ([a2e7e1a](https://github.com/NickDJM/accessible-menu/commit/a2e7e1aa7dd4735a67e16f9e56d24bcf1d1b7afa)), closes [#100](https://github.com/NickDJM/accessible-menu/issues/100)
* **subclass:** add Treeview subclass ([e25c93f](https://github.com/NickDJM/accessible-menu/commit/e25c93f5442bb514ebf7a46d281793f245c904c2)), closes [#105](https://github.com/NickDJM/accessible-menu/issues/105)
* **toggle:** allow expand and collapse methods to be silent ([8282e93](https://github.com/NickDJM/accessible-menu/commit/8282e93e914de811c336b770895cb58d45980ade))
* implement browser module support ([0bab26c](https://github.com/NickDJM/accessible-menu/commit/0bab26c8a24fb36c1228cacb547d58a95fd0643b))


### Bug Fixes

* **event:** make sure key is not a number before using .match() ([d8b0f02](https://github.com/NickDJM/accessible-menu/commit/d8b0f021d098796cd70a60f7327bbb9ae4cefef9))
* **menu:** add basic error prevention when setting the currentChild ([ce1b431](https://github.com/NickDJM/accessible-menu/commit/ce1b4315c4b5011c6e0d9f77a2f29a757810010c))
* **menu:** add blurSiblings method to menu items to fix click issues ([5b1f7f2](https://github.com/NickDJM/accessible-menu/commit/5b1f7f2f8d3b7a38285e5e0e787f15b18e356308))
* **menu:** ensure proper event type is set for menus ([a4f7505](https://github.com/NickDJM/accessible-menu/commit/a4f7505ac14cf80f01221343f89dc545ddd9232d))
* **menu:** manually trigger click action on space/enter ([559afc8](https://github.com/NickDJM/accessible-menu/commit/559afc8941bdfcbe600ef209dc516a3880eac8a2))
* **module:** resolve circular dependencies ([5278b1e](https://github.com/NickDJM/accessible-menu/commit/5278b1ed1d3432bb2833279c5104f57a7962bfc3)), closes [#95](https://github.com/NickDJM/accessible-menu/issues/95)
* **treeview:** correct toggle class name ([e96ffaa](https://github.com/NickDJM/accessible-menu/commit/e96ffaab3e1760eaf2311e73fe7b073cb1bcb19a))
* **validation:** ensure error message only use constructor's name ([80ccdcc](https://github.com/NickDJM/accessible-menu/commit/80ccdcce8f317b7b04298b64b95ec89d2add748f))
* **validation:** fail isCSSSelector is null is passed ([15c34a3](https://github.com/NickDJM/accessible-menu/commit/15c34a38c57dcb927bb4957f576f9cd5d2771cf0))
* **validation:** make isEventSupported return false if either checks fail ([ecd9f88](https://github.com/NickDJM/accessible-menu/commit/ecd9f884a847aa334faa0521ef6b330bd6b780f7))
* **validation:** make isValidClassList fail if array is passed instead of object ([c401b70](https://github.com/NickDJM/accessible-menu/commit/c401b704f1fa3975cbe67d3719ae07fe61302325))


### Performance Improvements

* **menu:** clean up handeClick for all menus ([6bdfdd0](https://github.com/NickDJM/accessible-menu/commit/6bdfdd0811ba37df0680f066133a85ccdda2a924))
* **validation:** reduce validation functions into instance or type validation ([42bf94e](https://github.com/NickDJM/accessible-menu/commit/42bf94ec8fe00732c31dbd164c8c28ce4d0125fc))


### Build System

* **lint:** pass ignore file to prettier during lint-staged ([1cdfbd8](https://github.com/NickDJM/accessible-menu/commit/1cdfbd8bcaab44ad7f1de400fd736b80d2f6e8a4))
* **npm:** package entire src directory ([02bca65](https://github.com/NickDJM/accessible-menu/commit/02bca656d55e5dcf159cb6524699f1808f6bb5b0))
* use specific rollup file to allow multiple exports on index ([82a3f48](https://github.com/NickDJM/accessible-menu/commit/82a3f4840a0e570afea169e700bd3f5ebd927df5))
* **editor:** add specific editor config ([fd44608](https://github.com/NickDJM/accessible-menu/commit/fd4460827bc5b5dfd0beb953f06dbfb0b9c8bbf7))
* **lint:** use prettier as a stand-alone formatter ([aedffb1](https://github.com/NickDJM/accessible-menu/commit/aedffb1ab6652c4916cebb5a4607fc84a6739662))
* **npm:** add lint-staged for faster commits ([1874fb3](https://github.com/NickDJM/accessible-menu/commit/1874fb306e6c3c36831e9bedf3c45d6132abdfa3))
* **npm:** add new files to packaged files ([135d7b2](https://github.com/NickDJM/accessible-menu/commit/135d7b2900909f5b644ee6260b2726ebccb905e9))
* **npm:** cleanup package and add files ([9ec6ca6](https://github.com/NickDJM/accessible-menu/commit/9ec6ca6157e1e2e46a4dd9ad0f53fc01263799e3))
* **npm:** rename test build command ([8bd9706](https://github.com/NickDJM/accessible-menu/commit/8bd9706b3cac11958462023c09ae22d073103320))
* **npm:** upgrade husky to 6.0 ([ab7579a](https://github.com/NickDJM/accessible-menu/commit/ab7579ab0416ef2366a823e011275ff66fefaf72))
* **prettier:** specifically set the prettier options that are cared about ([4f7c5af](https://github.com/NickDJM/accessible-menu/commit/4f7c5af5195daeac4ad6ee2bd778590df3c5622d))


### Documentation

* **classes:** correct error in focus state for closing toggles ([93cc9ca](https://github.com/NickDJM/accessible-menu/commit/93cc9caf99c9ce9d18c21bcf0c6c740a690d00a3))
* add information about dist directory and what is provided ([0865987](https://github.com/NickDJM/accessible-menu/commit/086598757fa3e87031e8f987cfc62b795569be26))
* minor corrections to comments ([9964af8](https://github.com/NickDJM/accessible-menu/commit/9964af8a9c7e942c5965f7cbbe6ce72368a22157))
* remove reference to open/close classes for menu toggles ([247dff2](https://github.com/NickDJM/accessible-menu/commit/247dff2a3de007cbd8698a3d84b46e53828e0744))
* **basics:** update basic exmaples to reflect changes ([3a01856](https://github.com/NickDJM/accessible-menu/commit/3a018561506df22976e8e889015559ac690b027b))
* **classes:** update all class documentation to reflect changes made ([b5f06d4](https://github.com/NickDJM/accessible-menu/commit/b5f06d4b0bf9cb4dcc79ed8fbd4eed1fcdf7c584))
* **readme:** update general information ([ef079f1](https://github.com/NickDJM/accessible-menu/commit/ef079f13901fbfeb189c5a9ed440104b8913eee8))


### Code Refactoring

* **focus:** move focus methods for menubar into the menubar subclass ([38230a8](https://github.com/NickDJM/accessible-menu/commit/38230a8f14f52d01b8e321c1d8cf85960d36b058))
* **menu:** make sure all parameters are valid before initialization ([ae694c7](https://github.com/NickDJM/accessible-menu/commit/ae694c7604fca9bd5c8cc6fe9bd92ab7c2af867e))
* **menus:** use root props for sub-menus and toggles ([4aea368](https://github.com/NickDJM/accessible-menu/commit/4aea3687d38cd549a3a32aab2037e675a86ffe43)), closes [#86](https://github.com/NickDJM/accessible-menu/issues/86)
* **toggle:** rearrange actions in open, preview, and close to make more sense ([f26e120](https://github.com/NickDJM/accessible-menu/commit/f26e120df0b51088da8f60c332209381875d28f1))
* **validation:** make classlist validation more useful ([f8edd77](https://github.com/NickDJM/accessible-menu/commit/f8edd7778273ac24cd98f3c82f155bc7a9b2dfdd))
* **validation:** rework validation to be more descriptive and helpful ([7456490](https://github.com/NickDJM/accessible-menu/commit/7456490057009ab15fef6dd94fa89fd127a6fd16))
* **validation:** use proper name for open/close class validation ([6d5073c](https://github.com/NickDJM/accessible-menu/commit/6d5073c8a52e08358fdac4f804432d3c248e71d2))

## [2.2.0](https://github.com/NickDJM/accessible-menu/compare/v2.1.1...v2.2.0) (2021-03-24)


### Features

* **menu:** add expand/collapse events to MenuToggles ([b736c1a](https://github.com/NickDJM/accessible-menu/commit/b736c1adbc41d51f7c7b05e0c4fdc153c9b6444d)), closes [#90](https://github.com/NickDJM/accessible-menu/issues/90)


### Bug Fixes

* **event:** check if menu isHoverable before running event code ([638778d](https://github.com/NickDJM/accessible-menu/commit/638778de1016fe597dc6cdc958b0d74fabd0303a)), closes [#84](https://github.com/NickDJM/accessible-menu/issues/84)
* **event:** properly pass event object to keydown and keyup events ([fc281bf](https://github.com/NickDJM/accessible-menu/commit/fc281bf81059e8dcd897d554a614bba3536d151b))
* **menubar:** wait for menu to render before focussing child ([21f50ee](https://github.com/NickDJM/accessible-menu/commit/21f50ee0aa420500eaf43ef3f7761c8e080fd431)), closes [#99](https://github.com/NickDJM/accessible-menu/issues/99)
* **polyfill:** add CustomEvent constructor polyfill for IE ([d08cb2d](https://github.com/NickDJM/accessible-menu/commit/d08cb2d7c35dbae4bdfab99f299f4baa8e217d0a)), closes [#97](https://github.com/NickDJM/accessible-menu/issues/97)


### Documentation

* mention new expand/collapse events in the toggle documentation ([f65ce32](https://github.com/NickDJM/accessible-menu/commit/f65ce32829cc00350c8ff7027863619ffc92887b))


### Build System

* **npm:** update dev dependencies to latest ([accc5ba](https://github.com/NickDJM/accessible-menu/commit/accc5ba143f01bfb37a06c67ecb6ac8925af4e3b))

### [2.1.1](https://github.com/NickDJM/accessible-menu/compare/v2.1.0...v2.1.1) (2020-11-05)


### Bug Fixes

* **accessibility:** handle various scenarios causing inaccessible IDs ([c55ff1d](https://github.com/NickDJM/accessible-menu/commit/c55ff1d0df6145c51ad8da4f1eb35956116d8acc)), closes [#87](https://github.com/NickDJM/accessible-menu/issues/87)


### Build System

* **npm:** update dependencies and security violations ([d05e1c6](https://github.com/NickDJM/accessible-menu/commit/d05e1c6bdcf53d0c705d24c18dba8f738e9e673e))
* **polyfills:** add polyfill for String.prototype.endsWith() ([82b345a](https://github.com/NickDJM/accessible-menu/commit/82b345a47a211656385703e3e82efe7d2ac68d59))

## [2.1.0](https://github.com/NickDJM/accessible-menu/compare/v2.0.0...v2.1.0) (2020-07-25)


### Features

* **menu:** allow for empty open and close classes ([a58b1e3](https://github.com/NickDJM/accessible-menu/commit/a58b1e335c54ec9c4d919075463248c0ef62f316)), closes [#72](https://github.com/NickDJM/accessible-menu/issues/72)
* **menu:** allow for multiple open and close classes ([b4bc19f](https://github.com/NickDJM/accessible-menu/commit/b4bc19f4d4acd987f6ee1749192799387b533355)), closes [#73](https://github.com/NickDJM/accessible-menu/issues/73)


### Bug Fixes

* **events:** make click handling a lot more strict ([7f91256](https://github.com/NickDJM/accessible-menu/commit/7f91256be4e2ad016be02f2cc41c210ac72b34da))
* **toggle:** allow for multiple open/close classes in IE with loop ([608450d](https://github.com/NickDJM/accessible-menu/commit/608450d51214cd35bc44fa4ebcc40cb2dfdb95ac)), closes [#72](https://github.com/NickDJM/accessible-menu/issues/72)


### Documentation

* **usage:** update example to be plain html ([302a87c](https://github.com/NickDJM/accessible-menu/commit/302a87cdba7abb510ea85a4f78d6be58eed0df30)), closes [#75](https://github.com/NickDJM/accessible-menu/issues/75)


### Build System

* **deps-dev:** bump standard-version from 7.1.0 to 8.0.1 ([7b6a2c2](https://github.com/NickDJM/accessible-menu/commit/7b6a2c21da5ad96c98799a63e3e1cceed6736378)), closes [#82](https://github.com/NickDJM/accessible-menu/issues/82)
* **deps-dev:** bump standard-version from 7.1.0 to 8.0.1 ([0fc954f](https://github.com/NickDJM/accessible-menu/commit/0fc954fea531393ec2443aee713de2ab8974c784))

## [2.0.0](https://github.com/NickDJM/accessible-menu/compare/v1.1.0...v2.0.0) (2020-05-21)


### ⚠ BREAKING CHANGES

* **menutoggle:** Bootstrap users will need to adjust their custom styles to handle not having the
parent's class altered when menus are toggled
* **menu:** AccessibleMenu is no longer a constructor, so uses will have to use
AccessibleMenu.Menubar
* **menu:** Anything relying on the menu.js file will need to be updated to _baseMenu.js
* **menu:** Using old getters/setter will result in an error

### Features

* **events:** use keyup events instead of keydown events ([4b8a5ad](https://github.com/NickDJM/accessible-menu/commit/4b8a5ad5a6219e1fac1b98b936036788694aecdc))
* **menu:** add ability to make submenu's open/close on hover ([6b30546](https://github.com/NickDJM/accessible-menu/commit/6b30546e4da5c3b30013b753856539508518e737))
* **menu:** add DisclosureMenu class ([9ade527](https://github.com/NickDJM/accessible-menu/commit/9ade527c1d222e5b494b37fbd6bbc37f8c60cc2e)), closes [#61](https://github.com/NickDJM/accessible-menu/issues/61)
* **menu:** add menuLinkSelector property to Menu class ([6b4e1f2](https://github.com/NickDJM/accessible-menu/commit/6b4e1f2c6dc1c6f771f3a363c2ff37dde1fc0e8a)), closes [#61](https://github.com/NickDJM/accessible-menu/issues/61)
* **menu:** add new methods for setting dom elements in the menu ([f55951c](https://github.com/NickDJM/accessible-menu/commit/f55951c1213e65cfc7dc1bb6534d93f16c6624a9))
* **menu:** add support for a closed class ([0668b56](https://github.com/NickDJM/accessible-menu/commit/0668b56dc43f8f12ec56fe1012aedb990bf9e71b))
* **menu:** remove focus changing when user is using a mouse ([0b02fb0](https://github.com/NickDJM/accessible-menu/commit/0b02fb06f294d4fd686957ffeb9aa3ebc6bc2998))
* **menu:** split out menubar functionality into it's own class ([3466db1](https://github.com/NickDJM/accessible-menu/commit/3466db1ce166035b617ed105dd145ebf90bdea04)), closes [#61](https://github.com/NickDJM/accessible-menu/issues/61)


### Bug Fixes

* **events:** use touchup and mouseup events instead of click ([24f8eaf](https://github.com/NickDJM/accessible-menu/commit/24f8eaf3a3ca2e82188275646ada2d46b64f576d))
* **ie:** add string.prototype.startsWith polyfill ([181194b](https://github.com/NickDJM/accessible-menu/commit/181194b1143b373fb9247455c9f48b2a7cd97300))
* **importing:** update index to match new structure ([5e7a09b](https://github.com/NickDJM/accessible-menu/commit/5e7a09b31031caf1b3b20e2fbf890287191113df))
* **menu:** pass hoverDelay to all submenus ([4eca2aa](https://github.com/NickDJM/accessible-menu/commit/4eca2aaac8355be0c4d97a0af5a5713dfdc5b7d4))
* **package:** adjust files ([4bd259a](https://github.com/NickDJM/accessible-menu/commit/4bd259a26a62c22fb7faea12684748cff61693a9))
* correct paths ([ee62bc3](https://github.com/NickDJM/accessible-menu/commit/ee62bc37aa5d4c81e72a3b1df2cd7d088c65cd14))
* **menubar:** ensure escape will always close open menus ([c42d2e5](https://github.com/NickDJM/accessible-menu/commit/c42d2e585f26284977802a01bb580b53b84aceae))


### Performance Improvements

* **events:** add menu-level event tracking ([338a2b0](https://github.com/NickDJM/accessible-menu/commit/338a2b0d6814395fa0cfe76c02ff5eeff9196efc)), closes [#61](https://github.com/NickDJM/accessible-menu/issues/61)
* **menu:** set default menuItemSelector to li ([98e7ec5](https://github.com/NickDJM/accessible-menu/commit/98e7ec5dea58345b12413a6f53b129a66173e904))
* **toggle:** clean up close function and create collapse ([131d22d](https://github.com/NickDJM/accessible-menu/commit/131d22db6b02d1c6457cc97cf452bb7692f24ddc))
* **toggle:** only add button role if toggle isn't a button ([95f2cfb](https://github.com/NickDJM/accessible-menu/commit/95f2cfb855342033aa0612cf129468c3b29d5c3a))
* **validation:** condense more of the validation ([d9064ac](https://github.com/NickDJM/accessible-menu/commit/d9064ac1127cd20205f63ba4b61d055b475ee675))
* **validation:** move validation to its own file for code reuse ([9df795d](https://github.com/NickDJM/accessible-menu/commit/9df795da6ddac0b7f592798d804d724796f3c699))


### Build System

* update dependencies and config ([aa10023](https://github.com/NickDJM/accessible-menu/commit/aa100231f8c90885fbe9c5332e162006425b1e48))


### Documentation

* update documentation for 2.0.0 ([794b553](https://github.com/NickDJM/accessible-menu/commit/794b5533b53f837c475cecc57e454e46bec4fee4))
* update jsdocs to have proper default values declared ([e7335a1](https://github.com/NickDJM/accessible-menu/commit/e7335a18d277b22bf7effc6891ffe102023054fb))


### Code Refactoring

* **events:** move toggle events into main menu ([04fcc98](https://github.com/NickDJM/accessible-menu/commit/04fcc98b34680e94b1a0b8a22357d70711e18bf0)), closes [#61](https://github.com/NickDJM/accessible-menu/issues/61)
* **menu:** change constructors, getters, and setters for menus ([3800046](https://github.com/NickDJM/accessible-menu/commit/3800046e197f1d56a5ced5bd3a0250dc4ebbc358)), closes [#61](https://github.com/NickDJM/accessible-menu/issues/61)
* **menu:** rename Menu to BaseMenu ([6ad7ec6](https://github.com/NickDJM/accessible-menu/commit/6ad7ec637229120dd48196987f101bd0d3ff7a2c)), closes [#61](https://github.com/NickDJM/accessible-menu/issues/61)
* **menutoggle:** only alter controlled menu classes on open/close ([8099df8](https://github.com/NickDJM/accessible-menu/commit/8099df84e73f635ab7b81473fd3fc9f92012730f))

## [1.1.0](https://github.com/NickDJM/accessible-menu/compare/v1.0.6...v1.1.0) (2020-03-09)


### Features

* add built-in ie11 support to cdn  ([0fbba5b](https://github.com/NickDJM/accessible-menu/commit/0fbba5b6620ba6102938e17d08a06b183434b495)), closes [#58](https://github.com/NickDJM/accessible-menu/issues/58)


### Bug Fixes

* **menu:** add handlers for enter/space in root level menus ([4b26192](https://github.com/NickDJM/accessible-menu/commit/4b26192e499b8fa8c97de9683a50b745f4406b07)), closes [#56](https://github.com/NickDJM/accessible-menu/issues/56)


### Build System

* **npm:** fix commitizen ([244e5b1](https://github.com/NickDJM/accessible-menu/commit/244e5b1d9b5a2c5ac9a802740be1ad76e94a6fc1))


### Documentation

* **general:** add jsfiddle example for the library ([8304580](https://github.com/NickDJM/accessible-menu/commit/8304580fea306610580e1c81fa3cacc64168d82e))
* **general:** update description ([6427d56](https://github.com/NickDJM/accessible-menu/commit/6427d568c1a386593270a407bdcd1d7d86af9758))

### [1.0.6](https://github.com/NickDJM/accessible-menu/compare/v1.0.5...v1.0.6) (2020-02-26)


### Bug Fixes

* **accessibility:** correct role declarations on menu items ([66aca2f](https://github.com/NickDJM/accessible-menu/commit/66aca2f230c9d065e1770e68c01b0b2726084780)), closes [#54](https://github.com/NickDJM/accessible-menu/issues/54)

### [1.0.5](https://github.com/NickDJM/accessible-menu/compare/v1.0.4...v1.0.5) (2020-02-14)


### Bug Fixes

* **menu:** focus menuitem on tab instead of whole menu ([e24c2eb](https://github.com/NickDJM/accessible-menu/commit/e24c2eb070dbe6c3dc79edd8d8aaf2154cefb9b0)), closes [#52](https://github.com/NickDJM/accessible-menu/issues/52)

### [1.0.4](https://github.com/NickDJM/accessible-menu/compare/v1.0.3...v1.0.4) (2019-12-15)


### Bug Fixes

* **menu:** keep focus on root item after left/right arrows ([f0d1499](https://github.com/NickDJM/accessible-menu/commit/f0d149968e153b22b3fdd7ba6dc9c9fda0ed2edb)), closes [#50](https://github.com/NickDJM/accessible-menu/issues/50)
* **menu:** prevent default event on arrow up/down on top level menus ([d9410f3](https://github.com/NickDJM/accessible-menu/commit/d9410f30955110e17fa7500afefb270f41cefbf3)), closes [#47](https://github.com/NickDJM/accessible-menu/issues/47)


### Build System

* **npm:** disallow .files from being packaged ([73e0579](https://github.com/NickDJM/accessible-menu/commit/73e0579a559b3529d65cb201c1aeb8f8f39efaa4))
* **npm:** ensure build is run and committed with release ([a9f03ff](https://github.com/NickDJM/accessible-menu/commit/a9f03ff2bac8809c16a564f2a7a267569f5d1c79))


### Code Refactoring

* **main:** change main.js to index.js to keep to internal standard ([c4091ab](https://github.com/NickDJM/accessible-menu/commit/c4091abcc70c978511823911b293a2157ff72f67))

### [1.0.3](https://github.com/NickDJM/accessible-menu/compare/v1.0.2...v1.0.3) (2019-11-25)


### Bug Fixes

* **menu:** fix typo in build ([8a9a72d](https://github.com/NickDJM/accessible-menu/commit/8a9a72d9b5569cc9f9e9081f5c47c193056711ab))

### [1.0.2](https://github.com/NickDJM/accessible-menu/compare/v1.0.1...v1.0.2) (2019-11-25)


### Bug Fixes

* **menu:** correct type in tab event ([d0d9420](https://github.com/NickDJM/accessible-menu/commit/d0d9420813dc60e2579e072e6015760f1b2b3ca6))


### Documentation

* **general:** update version in cdn example ([da78b06](https://github.com/NickDJM/accessible-menu/commit/da78b066c3c046a6122cf047c0448cd2ed8ccf2f))
* **general:** update version in cdn example ([588dd78](https://github.com/NickDJM/accessible-menu/commit/588dd782a6a920d16d744d6e6eab45a684088bd9))

### [1.0.1](https://github.com/NickDJM/accessible-menu/compare/v1.0.0...v1.0.1) (2019-11-24)


### Documentation

* **setup:** remove notes on initialization ([7aa1f4d](https://github.com/NickDJM/accessible-menu/commit/7aa1f4d7220ef7e853a3c6a9c1724e5e9176ce06))

## [1.0.0](https://github.com/NickDJM/accessible-menu/compare/v1.0.0-beta.4...v1.0.0) (2019-11-24)


### Bug Fixes

* **menu:** add proper event handling for older browsers ([ef62b61](https://github.com/NickDJM/accessible-menu/commit/ef62b6116ca28afaf6747ad7f0a5368aacefc47a)), closes [#16](https://github.com/NickDJM/accessible-menu/issues/16)
* **menu:** close top-level dropdowns on click away ([5c9ae7c](https://github.com/NickDJM/accessible-menu/commit/5c9ae7c3c3f9336950af19b8a851d66bc2e55c42)), closes [#42](https://github.com/NickDJM/accessible-menu/issues/42)
* **menu:** fix focus on exit ([576b540](https://github.com/NickDJM/accessible-menu/commit/576b540554675ec1705505d0e26bd44210bf4232))
* **menu:** focus menu controller on exit ([a89539c](https://github.com/NickDJM/accessible-menu/commit/a89539c24c7c8f5f8778a236aeb16183d28f03ea))
* **toggle:** handle non-existant parent menu properly ([82e0156](https://github.com/NickDJM/accessible-menu/commit/82e0156f0c23dd49554c2e0d47920f7fd49d953e))


### Build System

* **npm:** update dependencies ([2b18bbb](https://github.com/NickDJM/accessible-menu/commit/2b18bbbd3a4f8fb008e993740e4b194bdb307fb8))


### Documentation

* **contribution:** keep all contributing docs in contributing.md ([9c252c0](https://github.com/NickDJM/accessible-menu/commit/9c252c0e34675a03bb48c69f51f8fce5274ac90a))
* **general:** add class and usage documentation ([b007134](https://github.com/NickDJM/accessible-menu/commit/b0071344f9f98ad2fd7737a0c655ab368994590b)), closes [#38](https://github.com/NickDJM/accessible-menu/issues/38)
* **readme:** add basic instructions for IE/Edge support ([fa0e3ee](https://github.com/NickDJM/accessible-menu/commit/fa0e3ee69a4015fe13ae236b365b2ce127d67e39)), closes [#37](https://github.com/NickDJM/accessible-menu/issues/37)
* **readme:** add browser support icons ([081ce1b](https://github.com/NickDJM/accessible-menu/commit/081ce1b71620a71f4f3457096d588fdf94bb6bae))


### Code Refactoring

* **menu:** allow submenu selectors to be null ([db1c4d8](https://github.com/NickDJM/accessible-menu/commit/db1c4d80ae717768740823eeee11cc7591a10750))
* **menu:** overhaul keydown handling ([ccf3ddc](https://github.com/NickDJM/accessible-menu/commit/ccf3ddc947494761c4bfd4dbd31f974bfac54000)), closes [#43](https://github.com/NickDJM/accessible-menu/issues/43) [#44](https://github.com/NickDJM/accessible-menu/issues/44)
* **toggle:** move click event into handleClick ([337a275](https://github.com/NickDJM/accessible-menu/commit/337a275aba2d0db156da00b7094a8f699c568d1f))

## [1.0.0-beta.4](https://github.com/NickDJM/accessible-menu/compare/v1.0.0-beta.3...v1.0.0-beta.4) (2019-11-22)


### ⚠ BREAKING CHANGES

* **menu:** Constructor params converted to object

### Features

* **menu:** add support for root dropdown menus ([1f85f4e](https://github.com/NickDJM/accessible-menu/commit/1f85f4e729fee4b1a05b7847d77c73209502a08b)), closes [#15](https://github.com/NickDJM/accessible-menu/issues/15)

## [1.0.0-beta.3](https://github.com/NickDJM/accessible-menu/compare/v1.0.0-beta.2...v1.0.0-beta.3) (2019-11-21)


### Features

* **menu:** add support for a-z keys ([ecf80f8](https://github.com/NickDJM/accessible-menu/commit/ecf80f81de33f1dcfd492e6e1dc062ff6105dc0d)), closes [#8](https://github.com/NickDJM/accessible-menu/issues/8)


### Performance Improvements

* **menu:** provide minified source files ([d690bad](https://github.com/NickDJM/accessible-menu/commit/d690badc5e1b693da853f3b47f9f9ea591d71a87)), closes [#31](https://github.com/NickDJM/accessible-menu/issues/31)

## [1.0.0-beta.2](https://github.com/NickDJM/accessible-menu/compare/v1.0.0-beta.1...v1.0.0-beta.2) (2019-11-20)


### Features

* **menu:** add aria-controls to menu toggles ([ed3cfd2](https://github.com/NickDJM/accessible-menu/commit/ed3cfd2f1737358086f3c9993a714c06f82e5e18)), closes [#9](https://github.com/NickDJM/accessible-menu/issues/9)
* **menu:** add aria-label/labelledby to submenus ([6f6f2ac](https://github.com/NickDJM/accessible-menu/commit/6f6f2ac9049329628f30f6062c2a8344e6003e86)), closes [#10](https://github.com/NickDJM/accessible-menu/issues/10)
* **menu:** add basic type error handling ([b705d47](https://github.com/NickDJM/accessible-menu/commit/b705d474776307e856ee8d6cc46d5f42fda9aff2)), closes [#26](https://github.com/NickDJM/accessible-menu/issues/26)
* **menu:** compile menu through babel ([46d4efd](https://github.com/NickDJM/accessible-menu/commit/46d4efd3e86d5edb4c50cd18bba110ebcf836972))


### Build System

* **npm:** add babel ([4910dcc](https://github.com/NickDJM/accessible-menu/commit/4910dcc2c4a3e28b17067eab3dfdd4c2ae1697cb))


### Documentation

* **contributing:** update contributing guidelines with more information ([8b7563b](https://github.com/NickDJM/accessible-menu/commit/8b7563bcd5b3f3b3216e7b9a9aff23b0f1083889))
* **development:** add specific release documentation ([84f908c](https://github.com/NickDJM/accessible-menu/commit/84f908c9efe761911912017c76a0d59a7bc6841c))
* **menu:** add usage documentation ([5552e68](https://github.com/NickDJM/accessible-menu/commit/5552e689d2e86e4f075b6fc9dde52c4beccc16e6)), closes [#25](https://github.com/NickDJM/accessible-menu/issues/25)

## [1.0.0-beta.1](https://github.com/NickDJM/accessible-menu/compare/v1.0.0-beta.0...v1.0.0-beta.1) (2019-11-18)


### Bug Fixes

* **menu:** remove tab capturing from menus ([012e458](https://github.com/NickDJM/accessible-menu/commit/012e458000441088e57775da6860963e55f2fa15)), closes [#19](https://github.com/NickDJM/accessible-menu/issues/19)


### Code Refactoring

* **menu:** adjust keybindings to properly follow spec ([df3db91](https://github.com/NickDJM/accessible-menu/commit/df3db91c8227bb6f0ad3d5f13006b65bec4f96da)), closes [#21](https://github.com/NickDJM/accessible-menu/issues/21)

## [1.0.0-beta.0](https://github.com/NickDJM/accessible-menu/compare/v1.0.0-alpha.1...v1.0.0-beta.0) (2019-11-17)


### Features

* **menu:** add bundled library ([5b89937](https://github.com/NickDJM/accessible-menu/commit/5b89937f6026fe3daf1c2ec5e426c456c30b8167)), closes [#11](https://github.com/NickDJM/accessible-menu/issues/11)

## [1.0.0-alpha.1](https://github.com/NickDJM/accessible-menu/compare/v1.0.0-alpha.0...v1.0.0-alpha.1) (2019-11-17)


### ⚠ BREAKING CHANGES

* **menu:** The submenuItem class no longer exists, and the menuToggle class has been added.

### Bug Fixes

* **menu:** properly exit menu on escape ([b5113e9](https://github.com/NickDJM/accessible-menu/commit/b5113e9bea30c412192526efdc8d3bb0be8e45c0))
* **package:** correct entry point to ([de6b439](https://github.com/NickDJM/accessible-menu/commit/de6b439cf37c1d2568a1ef94eae1dba63a659551)), closes [#12](https://github.com/NickDJM/accessible-menu/issues/12)


### Documentation

* **readme:** add release and license badges ([cea2814](https://github.com/NickDJM/accessible-menu/commit/cea2814b5e971463acca9ad02e05b8b3043f3cb6))


### Code Refactoring

* **menu:** replace submenuItem with menuToggle ([e43ad22](https://github.com/NickDJM/accessible-menu/commit/e43ad220962766b284f6cc33277bf194013fde13))

## 1.0.0-alpha.0 (2019-11-17)


### Features

* **menu:** add menu, menuitem, and submenuitem classes ([d0b26ab](https://github.com/NickDJM/accessible-menu/commit/d0b26ab99d996dce4c859c40722914197261027e))
* initial commit ([248b6ee](https://github.com/NickDJM/accessible-menu/commit/248b6ee65ea8b1b658a29306bd3e09ea1c4ef43b))


### Build System

* **npm:** add standard-version ([1b9b3af](https://github.com/NickDJM/accessible-menu/commit/1b9b3af5be9f4bae55ffc7d8135659183bc97846)), closes [#6](https://github.com/NickDJM/accessible-menu/issues/6)
* **npm:** implement basic githooks ([ace93a7](https://github.com/NickDJM/accessible-menu/commit/ace93a7c850d86f024aaf11e1991231c9c947d7a)), closes [#3](https://github.com/NickDJM/accessible-menu/issues/3)
* **npm:** implement eslint and hook ([b05128c](https://github.com/NickDJM/accessible-menu/commit/b05128c1f90ee662a214cbc9580d825bc5388c8e)), closes [#3](https://github.com/NickDJM/accessible-menu/issues/3)


### Documentation

* **conduct:** add code of conduct ([0ba3a83](https://github.com/NickDJM/accessible-menu/commit/0ba3a8345519fe052235624b5a8fa971da715742)), closes [#1](https://github.com/NickDJM/accessible-menu/issues/1)
* **contributing:** add contributing guidelines ([c9a97d2](https://github.com/NickDJM/accessible-menu/commit/c9a97d26dd710aba044978fdbec8ddc8fb6793eb))
* **license:** add license file ([b5f70bb](https://github.com/NickDJM/accessible-menu/commit/b5f70bb7c581f67a459060d1c1356b4519970e37)), closes [#1](https://github.com/NickDJM/accessible-menu/issues/1)
* **readme:** add initial readme ([2e79315](https://github.com/NickDJM/accessible-menu/commit/2e79315597bb2672d5cd4eb9a2cd07c4c3d05ae9)), closes [#1](https://github.com/NickDJM/accessible-menu/issues/1)
* **readme:** add versioning docs ([e76a5a9](https://github.com/NickDJM/accessible-menu/commit/e76a5a9f849fd80c345ae47a1e61327e82b7ae21))
* **templates:** add issue and pr templates ([f5a55b3](https://github.com/NickDJM/accessible-menu/commit/f5a55b36f2974ae1213dfdf85067dd8cb4f0bd33))

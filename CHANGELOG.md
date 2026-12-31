## [5.35.2](https://github.com/confusedbuffalo/phone-report/compare/v5.35.1...v5.35.2) (2026-12-31)

### Bug Fixes

* update opening_hours ([ea91d82](https://github.com/confusedbuffalo/phone-report/commit/ea91d82467b2909000efe149ed668fd1abd16a1e)), closes [#511](https://github.com/confusedbuffalo/phone-report/issues/511) [#647](https://github.com/confusedbuffalo/phone-report/issues/647)

## [5.35.1](https://github.com/confusedbuffalo/phone-report/compare/v5.35.0...v5.35.1) (2026-12-10)

### Bug Fixes

* don't allow blank inputs to be saved [#640](https://github.com/confusedbuffalo/phone-report/issues/640) ([77ceaa4](https://github.com/confusedbuffalo/phone-report/commit/77ceaa41788af14be7b6e84a656d200222e1a3f7))

# [5.35.0](https://github.com/confusedbuffalo/phone-report/compare/v5.34.6...v5.35.0) (2026-11-30)


### Features

* add Albania ([#637](https://github.com/confusedbuffalo/phone-report/issues/637)) ([330abb9](https://github.com/confusedbuffalo/phone-report/commit/330abb91d7e76c403e87df21112c8e498d40c44a))

## [5.34.6](https://github.com/confusedbuffalo/phone-report/compare/v5.34.5...v5.34.6) (2026-10-09)


### Bug Fixes

* couldn't edit a phone item that had bad tags or foreign numbers ([4d9c701](https://github.com/confusedbuffalo/phone-report/commit/4d9c701008d30bf66f386f8a72b90edca57a373c))

## [5.34.5](https://github.com/confusedbuffalo/phone-report/compare/v5.34.4...v5.34.5) (2026-10-07)


### Bug Fixes

* fix assumption label ([8a8fa2d](https://github.com/confusedbuffalo/phone-report/commit/8a8fa2d91268232d388ad510395c45d4c7633a14))

## [5.34.4](https://github.com/confusedbuffalo/phone-report/compare/v5.34.3...v5.34.4) (2026-10-06)


### Bug Fixes

* disable invalid country label as it is often not really the correct reason ([d87fad7](https://github.com/confusedbuffalo/phone-report/commit/d87fad7cebb121344264a30ae31d5ea352a9636f))

## [5.34.3](https://github.com/confusedbuffalo/phone-report/compare/v5.34.2...v5.34.3) (2026-10-02)


### Bug Fixes

* check download failure limit from download queue ([f2c1cf3](https://github.com/confusedbuffalo/phone-report/commit/f2c1cf3296f1575014ea5c5fa3d4efce41f4dac9))

## [5.34.2](https://github.com/confusedbuffalo/phone-report/compare/v5.34.1...v5.34.2) (2026-10-01)


### Bug Fixes

* fix cache retrieval for single level divisions ([58d5a3b](https://github.com/confusedbuffalo/phone-report/commit/58d5a3b298bd0fea89c9e19059bb1919872112e7))

## [5.34.1](https://github.com/confusedbuffalo/phone-report/compare/v5.34.0...v5.34.1) (2026-09-30)


### Bug Fixes

* don't show edit button for foreign or bad tag items ([49f0e50](https://github.com/confusedbuffalo/phone-report/commit/49f0e50e2a1a75c9953884ce934f382f9a7a2aac))
* missing name should never be a mismatched name ([b2f9568](https://github.com/confusedbuffalo/phone-report/commit/b2f956872bab64d8f9a8a30bc7204eb37f59e2ef))

# [5.34.0](https://github.com/confusedbuffalo/phone-report/compare/v5.33.1...v5.34.0) (2026-09-29)


### Bug Fixes

* fix pinhead icon resolution, add tests ([47789db](https://github.com/confusedbuffalo/phone-report/commit/47789db8f9f7f5e69b5a23a09e3bf1f7a42a66e6))
* fix stuck loading spinner ([0218754](https://github.com/confusedbuffalo/phone-report/commit/021875421818922e7bb47f823b7e84afc2285d8c))
* reject quick edit if value has not changed ([8fd1ed3](https://github.com/confusedbuffalo/phone-report/commit/8fd1ed33138dc6b0dc8156234c8a714dc559a0c2)), closes [#553](https://github.com/confusedbuffalo/phone-report/issues/553)


### Features

* add section for questionable phone tags ([c4b4242](https://github.com/confusedbuffalo/phone-report/commit/c4b4242b956e5cb93d1ba6d83324e0a25f845597)), closes [#524](https://github.com/confusedbuffalo/phone-report/issues/524)
* add warnings for dates in the past and invalid assumptions ([3de30ed](https://github.com/confusedbuffalo/phone-report/commit/3de30ed41eeb2d958f1e5863454585f8d321027f)), closes [#503](https://github.com/confusedbuffalo/phone-report/issues/503)
* include edit in place for phones and autofixable items ([4b75549](https://github.com/confusedbuffalo/phone-report/commit/4b75549e38df6c849324c5c825561aa4c22698be))
* separate missing names from mismatching names ([2f77900](https://github.com/confusedbuffalo/phone-report/commit/2f77900f8431bf6e636cb2603b98542e98d7bee1)), closes [#490](https://github.com/confusedbuffalo/phone-report/issues/490)

## [5.33.1](https://github.com/confusedbuffalo/phone-report/compare/v5.33.0...v5.33.1) (2026-09-28)


### Bug Fixes

* fix cache fallback stats generation ([a80a54b](https://github.com/confusedbuffalo/phone-report/commit/a80a54bc4d9ff4dd2c77dd11373629ff4131fde0))

# [5.33.0](https://github.com/confusedbuffalo/phone-report/compare/v5.32.0...v5.33.0) (2026-09-15)


### Features

* cache build output and fallback if download fails ([51d5fe3](https://github.com/confusedbuffalo/phone-report/commit/51d5fe312576164340964ddeb012e4462329f517))

# [5.32.0](https://github.com/confusedbuffalo/phone-report/compare/v5.31.0...v5.32.0) (2026-09-11)


### Bug Fixes

* add concurrency limit to downloader ([d198e1a](https://github.com/confusedbuffalo/phone-report/commit/d198e1a63fb776f44c62c23442d8bf9acdd3b15a))
* don't suggest changes to spaces around a plus ([2bdabe2](https://github.com/confusedbuffalo/phone-report/commit/2bdabe23dc8a006ce013501da398598814978f99))


### Features

* Add Finland, Greece, Hungary, Iceland, Romania, Ukraine ([#565](https://github.com/confusedbuffalo/phone-report/issues/565)) ([e82920e](https://github.com/confusedbuffalo/phone-report/commit/e82920e33063773e8eba64fe3750a50e18f5bd63))

# [5.31.0](https://github.com/confusedbuffalo/phone-report/compare/v5.30.3...v5.31.0) (2026-08-29)


### Features

* add country coverage checking script ([#558](https://github.com/confusedbuffalo/phone-report/issues/558)) ([102a472](https://github.com/confusedbuffalo/phone-report/commit/102a4724d9057d750597107118e2f03512f06c7e))

## [5.30.3](https://github.com/confusedbuffalo/phone-report/compare/v5.30.2...v5.30.3) (2026-08-28)


### Bug Fixes

* cancel the process if 5 or more downloads fail ([4cb9d31](https://github.com/confusedbuffalo/phone-report/commit/4cb9d3114e4dce7b23a4dbda5f51ba99d3102c82))
* never flag whatsapp numbers as foreign ([c0736d7](https://github.com/confusedbuffalo/phone-report/commit/c0736d790163dda3cb3531296a2e632019213155))

## [5.30.2](https://github.com/confusedbuffalo/phone-report/compare/v5.30.1...v5.30.2) (2026-08-26)


### Bug Fixes

* try running report generation later to resolve stale data and timeouts ([df7c135](https://github.com/confusedbuffalo/phone-report/commit/df7c135df3dd519f169a8ed5222064c87eb084dc))

## [5.30.1](https://github.com/confusedbuffalo/phone-report/compare/v5.30.0...v5.30.1) (2026-08-25)


### Bug Fixes

* service times with easter and possible offset has days specified ([508bedc](https://github.com/confusedbuffalo/phone-report/commit/508bedceef24c7e7d4d52dd6adf9eb4801d976dc))

# [5.30.0](https://github.com/confusedbuffalo/phone-report/compare/v5.29.2...v5.30.0) (2026-08-17)


### Bug Fixes

* allow service_times=no or none ([3180299](https://github.com/confusedbuffalo/phone-report/commit/3180299b494e43e918b3eb4721a6dd7913faa86a))


### Features

* add LI ([945a4c7](https://github.com/confusedbuffalo/phone-report/commit/945a4c74f3efc734ffd1593815e68c64ed02e7ad))

## [5.29.2](https://github.com/confusedbuffalo/phone-report/compare/v5.29.1...v5.29.2) (2026-08-11)


### Bug Fixes

* use England state code for GB to allow for holiday validation ([a82722a](https://github.com/confusedbuffalo/phone-report/commit/a82722abaf982eb4fc9e3afc069825aa4d6c23e8))

## [5.29.1](https://github.com/confusedbuffalo/phone-report/compare/v5.29.0...v5.29.1) (2026-08-08)


### Bug Fixes

* remove duplicate spinner ([020cf73](https://github.com/confusedbuffalo/phone-report/commit/020cf737725bbef4b56065a0d1bdabf01681949c))

# [5.29.0](https://github.com/confusedbuffalo/phone-report/compare/v5.28.1...v5.29.0) (2026-08-07)


### Bug Fixes

* fix minification of report-main ([5a6dbfb](https://github.com/confusedbuffalo/phone-report/commit/5a6dbfb8614338f04787f81bf5393da1ebd9464e)), closes [#522](https://github.com/confusedbuffalo/phone-report/issues/522)
* fix report pages for names and phones ([eba3358](https://github.com/confusedbuffalo/phone-report/commit/eba3358e41bf7146651364ba325a7d52853d13f3))


### Features

* add refresh button to reports ([0114256](https://github.com/confusedbuffalo/phone-report/commit/011425632ea468171ef87bfd8d2d021f4ddb2c32))

## [5.28.1](https://github.com/confusedbuffalo/phone-report/compare/v5.28.0...v5.28.1) (2026-08-06)


### Bug Fixes

* do not show invalid hours where the only error is SH not being defined ([560b6c6](https://github.com/confusedbuffalo/phone-report/commit/560b6c6abe671eb225f17e3e82fb600569145f68))
* include location and time in evaluation tool link ([eccc032](https://github.com/confusedbuffalo/phone-report/commit/eccc03240ee6ccf19eac9d651d1c5fb0490b820c))

# [5.28.0](https://github.com/confusedbuffalo/phone-report/compare/v5.27.1...v5.28.0) (2026-08-05)


### Bug Fixes

* check for changes to target value for all report types ([1c2ca55](https://github.com/confusedbuffalo/phone-report/commit/1c2ca555d669973f5652f0fc0226a080ac7a64dd)), closes [#492](https://github.com/confusedbuffalo/phone-report/issues/492)
* closed with a comment counts as having days specified ([329d7ab](https://github.com/confusedbuffalo/phone-report/commit/329d7ab935f1875effce2d80ea780a422b01530b))
* try different extract servers for some locations that had been experiencing timeouts ([34097b9](https://github.com/confusedbuffalo/phone-report/commit/34097b9e93d02a6914b4de3a0a54726512c1de39))


### Features

* add button to edit in place for opening hours values ([40d8a37](https://github.com/confusedbuffalo/phone-report/commit/40d8a37bed88a66e345e4c31d7761311136c7d3b)), closes [#508](https://github.com/confusedbuffalo/phone-report/issues/508)

## [5.27.1](https://github.com/confusedbuffalo/phone-report/compare/v5.27.0...v5.27.1) (2026-08-03)


### Bug Fixes

* opening hours as closed should count as having days specified ([bbead8f](https://github.com/confusedbuffalo/phone-report/commit/bbead8f0a8046bb938fb2cd3731e7ae1989be203))

# [5.27.0](https://github.com/confusedbuffalo/phone-report/compare/v5.26.0...v5.27.0) (2026-08-02)


### Bug Fixes

* add loading spinner while checking for updates ([ddf24aa](https://github.com/confusedbuffalo/phone-report/commit/ddf24aa2e0172cc3cf88368e41680dbdb8795dad))
* also check for changed values in invalid and missing categories ([35ebcf2](https://github.com/confusedbuffalo/phone-report/commit/35ebcf25dadc245d62fdc42675f14d6e42db799b))
* fix names country pages ([3359db3](https://github.com/confusedbuffalo/phone-report/commit/3359db3b1b9feb91145715d091a536709035f762))
* fix report js minification ([9c1f8eb](https://github.com/confusedbuffalo/phone-report/commit/9c1f8eb6fdef952afb19ba1fa16fd02cf138e246))
* improve hours warnings and parsing ([c6a43d1](https://github.com/confusedbuffalo/phone-report/commit/c6a43d16484cb2e16003539f91f8005557f7c50c)), closes [#389](https://github.com/confusedbuffalo/phone-report/issues/389) [#422](https://github.com/confusedbuffalo/phone-report/issues/422) [#486](https://github.com/confusedbuffalo/phone-report/issues/486)
* only check for updated items if logged in ([980601d](https://github.com/confusedbuffalo/phone-report/commit/980601da20136569a425c111dd57fb35dba4be75))
* try different server for ID extract ([345ec3d](https://github.com/confusedbuffalo/phone-report/commit/345ec3d5933e82dc60c637811953acb078d42b75))


### Features

* limit osmium commands to two at a time ([5cf77ec](https://github.com/confusedbuffalo/phone-report/commit/5cf77ec5e252ac31d70ac51ae53be1b1e23d1560))
* run subdivision downloads concurrently ([b04eee8](https://github.com/confusedbuffalo/phone-report/commit/b04eee8b33c676176347553a0ee3d18ab69c6483))

# [5.26.0](https://github.com/confusedbuffalo/phone-report/compare/v5.25.3...v5.26.0) (2026-07-31)


### Bug Fixes

* fix local stats update on country page ([f4a809f](https://github.com/confusedbuffalo/phone-report/commit/f4a809f6a28c075cfdb07e8f1d641796e7eff975))
* format number on country page per locale again ([6017b9f](https://github.com/confusedbuffalo/phone-report/commit/6017b9f637b9009a9c7955d4fc4a78c722b8f39f))
* update percentage on report page if edits have been made ([e660c85](https://github.com/confusedbuffalo/phone-report/commit/e660c858b1c6dcf258fd8a469c7031e25975e356))
* update percentages on country page when local edits have been made ([479bab0](https://github.com/confusedbuffalo/phone-report/commit/479bab00c932a2875f4f112a48145a4a070ebedb))


### Features

* check for and hide items whose values have changed since report creation ([a8d5451](https://github.com/confusedbuffalo/phone-report/commit/a8d54510a4017ecc3283ea377c5ef072a1bec460)), closes [#512](https://github.com/confusedbuffalo/phone-report/issues/512) [#33](https://github.com/confusedbuffalo/phone-report/issues/33) [#492](https://github.com/confusedbuffalo/phone-report/issues/492)

## [5.25.3](https://github.com/confusedbuffalo/phone-report/compare/v5.25.2...v5.25.3) (2026-07-30)


### Bug Fixes

* try limit to 5 concurrent processes ([a403836](https://github.com/confusedbuffalo/phone-report/commit/a40383677ee95db42829f3e05fb0fc47d27a3779))

## [5.25.2](https://github.com/confusedbuffalo/phone-report/compare/v5.25.1...v5.25.2) (2026-07-30)


### Bug Fixes

* make DiskSpaceManager limit concurrency ([#518](https://github.com/confusedbuffalo/phone-report/issues/518)) ([e5c3ea1](https://github.com/confusedbuffalo/phone-report/commit/e5c3ea11d379938a968fadfdd22eef3df011cac2))

## [5.25.1](https://github.com/confusedbuffalo/phone-report/compare/v5.25.0...v5.25.1) (2026-07-30)


### Bug Fixes

* fallback to current time if timestamp fails to fetch ([0e345cf](https://github.com/confusedbuffalo/phone-report/commit/0e345cf23e2ee957fe563f11bc9a5a101dd93580))

# [5.25.0](https://github.com/confusedbuffalo/phone-report/compare/v5.24.4...v5.25.0) (2026-07-30)


### Features

* Speed up report with `Promise.all()` ([#477](https://github.com/confusedbuffalo/phone-report/issues/477)) ([cc2576b](https://github.com/confusedbuffalo/phone-report/commit/cc2576bdc213f5e48d501d79b5fdc15276fe6603)), closes [#457](https://github.com/confusedbuffalo/phone-report/issues/457)

## [5.24.4](https://github.com/confusedbuffalo/phone-report/compare/v5.24.3...v5.24.4) (2026-07-28)


### Bug Fixes

* fix uploaded edits key storing to aid stats display ([7b8f5c8](https://github.com/confusedbuffalo/phone-report/commit/7b8f5c8cbaff269a2645df1b3a426a50a3785362))

## [5.24.3](https://github.com/confusedbuffalo/phone-report/compare/v5.24.2...v5.24.3) (2026-07-25)


### Bug Fixes

* update stats on country page when edits have been uploaded ([005c240](https://github.com/confusedbuffalo/phone-report/commit/005c24039d0357d069d73aaa76208cfddd1f0158)), closes [#448](https://github.com/confusedbuffalo/phone-report/issues/448)

## [5.24.2](https://github.com/confusedbuffalo/phone-report/compare/v5.24.1...v5.24.2) (2026-07-22)


### Bug Fixes

* fix nearby note message ([e90c8aa](https://github.com/confusedbuffalo/phone-report/commit/e90c8aaf8932991512061d5981a777c0560b34da))

## [5.24.1](https://github.com/confusedbuffalo/phone-report/compare/v5.24.0...v5.24.1) (2026-07-19)


### Bug Fixes

* fixed opening hours values that are too long are not autofixable ([916c266](https://github.com/confusedbuffalo/phone-report/commit/916c266a1c192739bb93a19438cdcd0561cd3415))

# [5.24.0](https://github.com/confusedbuffalo/phone-report/compare/v5.23.2...v5.24.0) (2026-07-15)


### Bug Fixes

* exit script if poly files fail to fetch ([deea049](https://github.com/confusedbuffalo/phone-report/commit/deea0498b1f9c77707f033ff8c9c60966d585d47))
* update stats box when fixes are applied ([5c29b24](https://github.com/confusedbuffalo/phone-report/commit/5c29b249b22b4e6e888717971ef5bab34e05baac)), closes [#448](https://github.com/confusedbuffalo/phone-report/issues/448)
* Updated German translation ([#478](https://github.com/confusedbuffalo/phone-report/issues/478)) ([8a34efa](https://github.com/confusedbuffalo/phone-report/commit/8a34efa0ce871eda333df247ad0f074f70f04026))


### Features

* try JP Kanto prefectures again ([0e52f8c](https://github.com/confusedbuffalo/phone-report/commit/0e52f8c5c247f1cea691fa172af97254c39153bb))

## [5.23.2](https://github.com/confusedbuffalo/phone-report/compare/v5.23.1...v5.23.2) (2026-07-14)


### Bug Fixes

* fix bbbike download links ([2080bf1](https://github.com/confusedbuffalo/phone-report/commit/2080bf1d0d40b8527e173cada62cf9ae8cf1d34d))

## [5.23.1](https://github.com/confusedbuffalo/phone-report/compare/v5.23.0...v5.23.1) (2026-07-14)


### Bug Fixes

* Revert JP region change ([#474](https://github.com/confusedbuffalo/phone-report/issues/474)) ([928cfa3](https://github.com/confusedbuffalo/phone-report/commit/928cfa3ee157da1e3882f1bc5a669a119b963280))

# [5.23.0](https://github.com/confusedbuffalo/phone-report/compare/v5.22.0...v5.23.0) (2026-07-14)


### Bug Fixes

* standardise filtering for hours reports ([1333c02](https://github.com/confusedbuffalo/phone-report/commit/1333c0288d1219370cb725751a9454ca518d53f2))
* try website button on its own row for hours ([0c2616e](https://github.com/confusedbuffalo/phone-report/commit/0c2616e8fd5fd0c454027aa13eafd144373882e5))


### Features

* split Kanto (JP) into prefectures ([72312a4](https://github.com/confusedbuffalo/phone-report/commit/72312a4ef82128eb8f6d7093528887ba0a38d6a4))

# [5.22.0](https://github.com/confusedbuffalo/phone-report/compare/v5.21.0...v5.22.0) (2026-07-12)


### Bug Fixes

* fix Estado de Mexico state name ([#469](https://github.com/confusedbuffalo/phone-report/issues/469)) ([dd5c2d8](https://github.com/confusedbuffalo/phone-report/commit/dd5c2d8d769b196799baf938a616284eb957b9b4))


### Features

* add HR ([ec459ac](https://github.com/confusedbuffalo/phone-report/commit/ec459ac14ebdf3a537bef16c53c83557fa7f3071))

# [5.21.0](https://github.com/confusedbuffalo/phone-report/compare/v5.20.0...v5.21.0) (2026-07-11)


### Bug Fixes

* replace machine translated nl strings with en strings [#465](https://github.com/confusedbuffalo/phone-report/issues/465) ([c88244d](https://github.com/confusedbuffalo/phone-report/commit/c88244d6e2a5914432a8214926692148365907a9))


### Features

* add JP fixes [#466](https://github.com/confusedbuffalo/phone-report/issues/466) ([ec160f8](https://github.com/confusedbuffalo/phone-report/commit/ec160f81bd8598fd10d0b44360fac7aa8c4f85c2))

# [5.20.0](https://github.com/confusedbuffalo/phone-report/compare/v5.19.0...v5.20.0) (2026-07-10)


### Features

* add CZ and SK ([43b6d66](https://github.com/confusedbuffalo/phone-report/commit/43b6d66b639836086fa6b37a86297c6b8d04d850))
* add México ([#464](https://github.com/confusedbuffalo/phone-report/issues/464)) ([c38d720](https://github.com/confusedbuffalo/phone-report/commit/c38d7205a4093d2351b659dd40de7e0d671b5976))

# [5.19.0](https://github.com/confusedbuffalo/phone-report/compare/v5.18.2...v5.19.0) (2026-06-28)


### Features

* track bot edits to avoid edit wars ([fac186c](https://github.com/confusedbuffalo/phone-report/commit/fac186c26fe7b3c9abec5b2b428f79e8de97839b))

## [5.18.2](https://github.com/confusedbuffalo/phone-report/compare/v5.18.1...v5.18.2) (2026-06-26)


### Bug Fixes

* fix js-yaml import ([99a60ca](https://github.com/confusedbuffalo/phone-report/commit/99a60ca967bcc1789b9186b14435555d861a23c9))

## [5.18.1](https://github.com/confusedbuffalo/phone-report/compare/v5.18.0...v5.18.1) (2026-06-25)


### Bug Fixes

* fix and add test for missing names ([f5f8067](https://github.com/confusedbuffalo/phone-report/commit/f5f80670425fba964eb17f5eba0720a13117c32b))

# [5.18.0](https://github.com/confusedbuffalo/phone-report/compare/v5.17.0...v5.18.0) (2026-06-25)


### Bug Fixes

* don't suggest fix for opening_hours=no ([4d0de82](https://github.com/confusedbuffalo/phone-report/commit/4d0de829c29a413e36de8f5a676271fd88e0c878)), closes [#438](https://github.com/confusedbuffalo/phone-report/issues/438)


### Features

* suggest fix for BR mobile numbers missing 9 after state code ([#440](https://github.com/confusedbuffalo/phone-report/issues/440)) ([7a4d602](https://github.com/confusedbuffalo/phone-report/commit/7a4d602d703d5c37b699d2a65de8378b4c75ac0a))
* support multilingual names ([#423](https://github.com/confusedbuffalo/phone-report/issues/423)) ([c12b2e0](https://github.com/confusedbuffalo/phone-report/commit/c12b2e0931e66a78373bfddaebd9679038fa761b))

# [5.17.0](https://github.com/confusedbuffalo/phone-report/compare/v5.16.0...v5.17.0) (2026-06-23)


### Bug Fixes

* allow happy_hours to be yes or no ([6f7f2fb](https://github.com/confusedbuffalo/phone-report/commit/6f7f2fb5ef9fe84fb6b423e4b4e2c5b33a696639)), closes [#434](https://github.com/confusedbuffalo/phone-report/issues/434)
* skip subdivision on download error ([ce7db4d](https://github.com/confusedbuffalo/phone-report/commit/ce7db4dc9788eb2cf94de52bbc83df38b062b064))
* whatsapp numbers always need to be international format ([45c89a6](https://github.com/confusedbuffalo/phone-report/commit/45c89a699c402b3bc3dd16f95e7eed1fa06e63b0))


### Features

* fix longer alternate endings in BR ([bd039ee](https://github.com/confusedbuffalo/phone-report/commit/bd039ee1f3206f328a6861f104e513556ccfbf82))

# [5.16.0](https://github.com/confusedbuffalo/phone-report/compare/v5.15.0...v5.16.0) (2026-06-22)


### Bug Fixes

* allow hyphens as spacing characters in ID ([7f499b4](https://github.com/confusedbuffalo/phone-report/commit/7f499b4ddb91d8ffe70e33bc14cdbcdba0e652a5))
* number in ID could start with 62, don't suggest fix for missing plus/zero ([3d60bef](https://github.com/confusedbuffalo/phone-report/commit/3d60befe66c98ab75d3d6c01c6990b5e46ad6757)), closes [#430](https://github.com/confusedbuffalo/phone-report/issues/430)
* translate logout and save buttons ([5191e81](https://github.com/confusedbuffalo/phone-report/commit/5191e8178a1badc944b2f5d2205e2fb1cfc09cb0))


### Features

* enable bot in BR ([f5eb458](https://github.com/confusedbuffalo/phone-report/commit/f5eb4589d2bb6d7c5cb39189a8ca889fab088761))

# [5.15.0](https://github.com/confusedbuffalo/phone-report/compare/v5.14.1...v5.15.0) (2026-06-21)


### Features

* add Indonesia ([#427](https://github.com/confusedbuffalo/phone-report/issues/427)) ([678287a](https://github.com/confusedbuffalo/phone-report/commit/678287a68370aeb8f4d1e5c348566ff9fe7ddf96))

## [5.14.1](https://github.com/confusedbuffalo/phone-report/compare/v5.14.0...v5.14.1) (2026-06-20)


### Bug Fixes

* Service times don't need days of the week if they are specified as dates. ([9689856](https://github.com/confusedbuffalo/phone-report/commit/9689856c1681f2eb83a6d062bf9bc78090c5278f)), closes [#421](https://github.com/confusedbuffalo/phone-report/issues/421)

# [5.14.0](https://github.com/confusedbuffalo/phone-report/compare/v5.13.3...v5.14.0) (2026-06-18)


### Bug Fixes

* don't show suggested fix for service times with warning when the imtes are the same ([d5bdb6c](https://github.com/confusedbuffalo/phone-report/commit/d5bdb6cf41b3daf57c6ffe6ffba3850c18c6f17a))
* some valid service times should not have warnings for no days specified and move assumptions out of autofix ([139ae7e](https://github.com/confusedbuffalo/phone-report/commit/139ae7e2663e7b8d69899839f20e7f863db4e23e))


### Features

* enable bot in AR ([68d2e40](https://github.com/confusedbuffalo/phone-report/commit/68d2e40e754e18005507429edbbce6e568b1600a))
* force BR toll free as national ([169d6f6](https://github.com/confusedbuffalo/phone-report/commit/169d6f68d35ab1d7eab7503a56e771f47e0f7ecd))

## [5.13.3](https://github.com/confusedbuffalo/phone-report/compare/v5.13.2...v5.13.3) (2026-06-13)


### Bug Fixes

* fix quote typo ([0427bf1](https://github.com/confusedbuffalo/phone-report/commit/0427bf1ff6ff93c1281735fc67b35dd3a2afbc38))

## [5.13.2](https://github.com/confusedbuffalo/phone-report/compare/v5.13.1...v5.13.2) (2026-06-13)


### Bug Fixes

* fix manual review link in bot changesets ([d24b3a9](https://github.com/confusedbuffalo/phone-report/commit/d24b3a97f4f6be6ffd9aa67dfa4d83414126b509))

## [5.13.1](https://github.com/confusedbuffalo/phone-report/compare/v5.13.0...v5.13.1) (2026-06-11)


### Bug Fixes

* fix imports in refactored phone processing ([dc1137f](https://github.com/confusedbuffalo/phone-report/commit/dc1137fb3e1775f532b23fbf7d34adb3e4133839))

# [5.13.0](https://github.com/confusedbuffalo/phone-report/compare/v5.12.0...v5.13.0) (2026-06-11)


### Features

* add warning for service times without a day specified and stop ambiguous hours being fixable ([4c1b443](https://github.com/confusedbuffalo/phone-report/commit/4c1b443a3cb602cdb5fc994be43cae96d9ad43b8))

# [5.12.0](https://github.com/confusedbuffalo/phone-report/compare/v5.11.0...v5.12.0) (2026-06-10)


### Features

* enable bot in PT and TR ([252ac9c](https://github.com/confusedbuffalo/phone-report/commit/252ac9cdc12ef3648bd2b7abbedd92ddef84953d))

# [5.11.0](https://github.com/confusedbuffalo/phone-report/compare/v5.10.0...v5.11.0) (2026-06-09)


### Bug Fixes

* offer better fix for NANP numbers if formatted in a standard way even when technically valid in another country ([dc76a31](https://github.com/confusedbuffalo/phone-report/commit/dc76a316d9ac8471837fb0ba7bed7fdc14726171)), closes [#295](https://github.com/confusedbuffalo/phone-report/issues/295)


### Features

* add BG ([e05d517](https://github.com/confusedbuffalo/phone-report/commit/e05d517499920e608cfd79d4b8be1b95e2ff4728)), closes [#399](https://github.com/confusedbuffalo/phone-report/issues/399)

# [5.10.0](https://github.com/confusedbuffalo/phone-report/compare/v5.9.0...v5.10.0) (2026-06-06)


### Bug Fixes

* skip admin boundaries for names ([24ea151](https://github.com/confusedbuffalo/phone-report/commit/24ea151bccda4920027469094909cf6ec3ef9eb1))


### Features

* add retry for temporary downloading errors ([c6e23b9](https://github.com/confusedbuffalo/phone-report/commit/c6e23b9191d21031bdc77e23a9ce9011bbd37db0))

# [5.9.0](https://github.com/confusedbuffalo/phone-report/compare/v5.8.0...v5.9.0) (2026-06-03)


### Features

* retry bot edits on 5xx errors up to 3 times ([df866f4](https://github.com/confusedbuffalo/phone-report/commit/df866f45fe1c0ab995b5dfd0ace1d10f66645d15))
* TR 444 numbers should be national format and allow BR to have hyphen before final 4 digits ([f54dac0](https://github.com/confusedbuffalo/phone-report/commit/f54dac02beef9108747f8c8597b41c706353ee8b))

# [5.8.0](https://github.com/confusedbuffalo/phone-report/compare/v5.7.3...v5.8.0) (2026-06-01)


### Features

* allow AR numbers to have a final hyphen and fix more toll free formatting issues ([08f763c](https://github.com/confusedbuffalo/phone-report/commit/08f763cd61ecc842e4cc1d365a7f1ffaf7cf81d0))
* flatten some FR divisions ([9a10ed4](https://github.com/confusedbuffalo/phone-report/commit/9a10ed41e1ab46359d581462eacc95c6dcf871a3))

## [5.7.3](https://github.com/confusedbuffalo/phone-report/compare/v5.7.2...v5.7.3) (2026-05-31)


### Bug Fixes

* shared cost numbers in DE are reachable internationally so need a country code ([85031a3](https://github.com/confusedbuffalo/phone-report/commit/85031a3db7dc7820aa48afb4178daaced4f5761c))
* some phone numbers with extensions were incorrectly shown as invalid ([1174e07](https://github.com/confusedbuffalo/phone-report/commit/1174e07499f712080366cfb2182629d667ebd2cb))

## [5.7.2](https://github.com/confusedbuffalo/phone-report/compare/v5.7.1...v5.7.2) (2026-05-30)


### Bug Fixes

* ensure that foreign toll free numbers are in international format ([17374b4](https://github.com/confusedbuffalo/phone-report/commit/17374b42894576a55a27f218f78207796b193a68))
* make edit buttons go grey when middle clicked ([fcb2e17](https://github.com/confusedbuffalo/phone-report/commit/fcb2e178afca0b86019220539d934e4235af16c8))
* suggest fix for foreign whatsapp numbers in urls ([e2d0817](https://github.com/confusedbuffalo/phone-report/commit/e2d081724c1aa6b67d4a4a36c2ac5d2c5ecd61a7))
* Use official languages by region in names report ([827d9b7](https://github.com/confusedbuffalo/phone-report/commit/827d9b778d4576722d8d9608a54ee5a33ea95f96)), closes [#380](https://github.com/confusedbuffalo/phone-report/issues/380)

## [5.7.1](https://github.com/confusedbuffalo/phone-report/compare/v5.7.0...v5.7.1) (2026-05-29)


### Bug Fixes

* Reconsider toll free formatting. ([0b15be8](https://github.com/confusedbuffalo/phone-report/commit/0b15be86f9ddbc9749d2e52a135ade5ffa8d2a6b))

# [5.7.0](https://github.com/confusedbuffalo/phone-report/compare/v5.6.0...v5.7.0) (2026-05-29)


### Bug Fixes

* Add prolonged sound mark as another incorrect hyphen type ([f3e5973](https://github.com/confusedbuffalo/phone-report/commit/f3e5973f603ad51f8f88bbee913028dcee206908))
* add PY to incorrect leading plus fix ([021435b](https://github.com/confusedbuffalo/phone-report/commit/021435be1d21789dfacde09fd19d26b98f303583))
* Autofix toll free numbers changing from international to national format ([2b09746](https://github.com/confusedbuffalo/phone-report/commit/2b097464c439d988b3b5d08f2e3c3297a7ba2bc0))
* Remove evaluation tool text from description now that there are individual links ([d62bdf0](https://github.com/confusedbuffalo/phone-report/commit/d62bdf011324605c4a1a397833434551c64a32ec))
* Toll free numbers with extensions were treated as invalid in NANP ([b26e224](https://github.com/confusedbuffalo/phone-report/commit/b26e224b34e337cbb49c70301415994e556e538f))


### Features

* BR: Use states instead of regions for divisions ([b39e032](https://github.com/confusedbuffalo/phone-report/commit/b39e0323c03c7de318010f98c049b77a836c28df))
* enable safe fix bot in SE ([9de8476](https://github.com/confusedbuffalo/phone-report/commit/9de847639ead7936546abee7402698eb1a63b38f))
* support undelimited multilingual names in some regions ([#375](https://github.com/confusedbuffalo/phone-report/issues/375)) ([5e44c96](https://github.com/confusedbuffalo/phone-report/commit/5e44c96e9f87e64ac4a3b338b12d5d8cf284a36c))

# [5.6.0](https://github.com/confusedbuffalo/phone-report/compare/v5.5.0...v5.6.0) (2026-05-28)


### Bug Fixes

* All toll free and other similar non-standard cost numbers should be in national format worldwide except NANP ([c01dbcf](https://github.com/confusedbuffalo/phone-report/commit/c01dbcf77a507650e81d140496fdfa48e34df837))
* More limited warning for ambiguous single-digit hours ([8faedc9](https://github.com/confusedbuffalo/phone-report/commit/8faedc979a33aee69c905e74f0ab6bfc3fe9f20b))


### Features

* Add link to hours evaluation tool for each item ([f75223c](https://github.com/confusedbuffalo/phone-report/commit/f75223c2c1bc2a008818a84be5129104683c4729))

# [5.5.0](https://github.com/confusedbuffalo/phone-report/compare/v5.4.0...v5.5.0) (2026-05-27)


### Bug Fixes

* No spaces around opening hours fallback separator is valid ([d584a25](https://github.com/confusedbuffalo/phone-report/commit/d584a250c02bef87dad9d9d496ef96800373ef01))
* Show problem labels for hours with no suggested fix ([f356d7a](https://github.com/confusedbuffalo/phone-report/commit/f356d7a05a8ce59f4f2c403cfcce4a4455bdce0d))


### Features

* Add initial basic warning for ambiguous single-digit hours ([eafeb51](https://github.com/confusedbuffalo/phone-report/commit/eafeb5196d420bb766fc119cd070a51d8a0173c4))

# [5.4.0](https://github.com/confusedbuffalo/phone-report/compare/v5.3.1...v5.4.0) (2026-05-26)


### Bug Fixes

* Avoid missing key in footer on initial load ([bc22a52](https://github.com/confusedbuffalo/phone-report/commit/bc22a52421ba786410690b02a481e828282d0051))
* Disconnected hours rules are not autofixable ([95939e4](https://github.com/confusedbuffalo/phone-report/commit/95939e4ce04ed66b4d720cf99cbb0c165a7cad74))
* Escape labels for mobile showing literal html ([b213f25](https://github.com/confusedbuffalo/phone-report/commit/b213f25f970229eb75c2e3d349003dd4ae093e04))
* Fix via comment in notes ([2ce2727](https://github.com/confusedbuffalo/phone-report/commit/2ce2727ed82d1ed2bff9c61d472047992e4c0dd1))


### Features

* Add login button to upload modal ([c755014](https://github.com/confusedbuffalo/phone-report/commit/c755014b5e01a5a33e6bdbf3e4fc8ebeaaffb8a0))
* Flatten IE regions ([9de3dd3](https://github.com/confusedbuffalo/phone-report/commit/9de3dd32ada50fce243918c9753c0b5cbe39e743))

## [5.3.1](https://github.com/confusedbuffalo/phone-report/compare/v5.3.0...v5.3.1) (2026-05-25)


### Bug Fixes

* Add message for no invalid opening hours ([30a79cf](https://github.com/confusedbuffalo/phone-report/commit/30a79cfb3580c52d94ee6df75640ac69ce7d130c))
* Consider any spacing between month and days with colon valid ([19911e2](https://github.com/confusedbuffalo/phone-report/commit/19911e21ff8a4fe0482a8f33c659a16423997da9))
* Don't mark disconnected ranges as fixable if there is no fix ([9489689](https://github.com/confusedbuffalo/phone-report/commit/94896899396924c176996ccc7971fc30c6f6d86d))
* Fix warning showing up for all invalid opening hours values ([e2764e5](https://github.com/confusedbuffalo/phone-report/commit/e2764e521d1c88232da622955594ee867e147ab5))
* Use pointer cursor on modal buttons ([36136e3](https://github.com/confusedbuffalo/phone-report/commit/36136e3fc6e70a96c17d6c7e0b4d37bbeec182d8))

# [5.3.0](https://github.com/confusedbuffalo/phone-report/compare/v5.2.0...v5.3.0) (2026-05-24)


### Bug Fixes

* Detect and fix "w." as marking an extension (PL) ([9ba375d](https://github.com/confusedbuffalo/phone-report/commit/9ba375dea34808c6f3024e1f29a2ee255782015c))
* Ensure that invisible characters are detected and filtered out when processing phone numbers ([5a9e967](https://github.com/confusedbuffalo/phone-report/commit/5a9e96741b3e2af8223cf1fcc33f563316f4f822))
* Ensure URLs consistently use encoded components ([dad2eaf](https://github.com/confusedbuffalo/phone-report/commit/dad2eaf57af8755309d762e13be3dfcca8fbcf64))
* Fix English names in French history ([30410c8](https://github.com/confusedbuffalo/phone-report/commit/30410c8d9dbecb7f5213331865d99e42f805e00d))
* Give country sort buttons initial style to avoid flash ([e9cc65b](https://github.com/confusedbuffalo/phone-report/commit/e9cc65b5da5eed64a3eadef1515991054e047c11))


### Features

* Add South American countries ([00785ab](https://github.com/confusedbuffalo/phone-report/commit/00785abd345694b38d3331e6fff898d4b873ab7e))
* Add warning label for disconnected times used in one rule for opening hours ([48cdc0c](https://github.com/confusedbuffalo/phone-report/commit/48cdc0c498de6f275985a8a00a94a75d3fe8f533))

# [5.2.0](https://github.com/confusedbuffalo/phone-report/compare/v5.1.3...v5.2.0) (2026-05-23)


### Bug Fixes

* Fix overflowing title on some progress pages ([5494273](https://github.com/confusedbuffalo/phone-report/commit/549427316c2bb564fa774caba23da27de6bc8c89))


### Features

* Add custom legend on progress pages fixes [#349](https://github.com/confusedbuffalo/phone-report/issues/349) ([0cd6e72](https://github.com/confusedbuffalo/phone-report/commit/0cd6e7223dc5bd04d5136a6e392d9de19d846696))

## [5.1.3](https://github.com/confusedbuffalo/phone-report/compare/v5.1.2...v5.1.3) (2026-05-21)


### Bug Fixes

* Don't put problem labels for invalid number consisting of multiple numbers ([c20e772](https://github.com/confusedbuffalo/phone-report/commit/c20e7724082257ea05dae5234730a34bad7ef3ae))
* Ensure raw metadata is escaped or encoded before being injected into links ([e9bfd02](https://github.com/confusedbuffalo/phone-report/commit/e9bfd021007e38be0a3805db65a0c2569ebb6d1d))
* Fallback to default translations and remove bad hours history ([#348](https://github.com/confusedbuffalo/phone-report/issues/348)) ([fe3203e](https://github.com/confusedbuffalo/phone-report/commit/fe3203e9f1d0791cd46672e81d7321a3ed22fb5c))
* Fix country page stats display ([7187631](https://github.com/confusedbuffalo/phone-report/commit/7187631328a351c0c91f37c6f0a4983a460fbd7f))
* Fix extra spacing on report page ([09a0948](https://github.com/confusedbuffalo/phone-report/commit/09a0948ac5ef26b68f5bd06b26af4b8764023218))
* Fix overflowing tag values ([0e8f243](https://github.com/confusedbuffalo/phone-report/commit/0e8f243e1109db01a19342037db5b956ce0ea262))


### Performance Improvements

* Remove duplicate preset parsing ([cac14f3](https://github.com/confusedbuffalo/phone-report/commit/cac14f3b15ee89cc812af4f501674f67b110bda3))

## [5.1.2](https://github.com/confusedbuffalo/phone-report/compare/v5.1.1...v5.1.2) (2026-05-20)


### Bug Fixes

* allow off and closed to be title case in opening hours ([9b11371](https://github.com/confusedbuffalo/phone-report/commit/9b11371c58df54704d90eeed52b0f3685733ac3b))
* Double escaping in sort label ([2fbf78c](https://github.com/confusedbuffalo/phone-report/commit/2fbf78ca61fa428d22a04684259ce85c80eaf623))
* Fix length issue labels not displaying ([efcb36c](https://github.com/confusedbuffalo/phone-report/commit/efcb36c758fdb1682e4d1d67607a1b8d2e9d0ce6))
* Fix login issues ([3fd0950](https://github.com/confusedbuffalo/phone-report/commit/3fd09505705dd43f82418ba4fbf1aa67b7b06b2f))
* Flag fewer issues with spacing and capitalisation in opening hours ([cd99ee9](https://github.com/confusedbuffalo/phone-report/commit/cd99ee91b17d7552a6e5abe35b60ae802fe247b1))
* show full error when bot edit fails ([0dea34c](https://github.com/confusedbuffalo/phone-report/commit/0dea34cfa53f898ccb65e012dbf0bdf53d961c24))
* Use more natural wrapping for tag values ([d2a7b8b](https://github.com/confusedbuffalo/phone-report/commit/d2a7b8b71ea96a6017a02f78c7449bb512f8c04d))


### Performance Improvements

* Add LRU cache for phone validation ([6c6c4b7](https://github.com/confusedbuffalo/phone-report/commit/6c6c4b7280c8d52b94d86e6ac0f728340069dd70))
* Optimise primary name checking ([31539ab](https://github.com/confusedbuffalo/phone-report/commit/31539abb4322f4337343403801ab5ae435ec5dd4))
* Refactor website tag lookup and optimise area calculation for points ([6aa26a3](https://github.com/confusedbuffalo/phone-report/commit/6aa26a3b2e70971b3eb69bac31ed15a04a296df8))

## [5.1.1](https://github.com/confusedbuffalo/phone-report/compare/v5.1.0...v5.1.1) (2026-05-19)


### Bug Fixes

* locale for hours processing ([8d8ae76](https://github.com/confusedbuffalo/phone-report/commit/8d8ae76122f000a210315909e5ac86d921b54546))

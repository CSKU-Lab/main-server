# [0.42.0](https://github.com/CSKU-Lab/main-server/compare/v0.41.2...v0.42.0) (2026-12-05)


### Features

* **my-courses:** sort and filter by semester ([8d3d310](https://github.com/CSKU-Lab/main-server/commit/8d3d310c5bac6d5bb63d09a0ee5cd11ded5478e4))

## [0.41.2](https://github.com/CSKU-Lab/main-server/compare/v0.41.1...v0.41.2) (2026-12-05)


### Bug Fixes

* **input-submissions:** scope latest answer by section and require section_id ([#43](https://github.com/CSKU-Lab/main-server/issues/43)) ([6f09d73](https://github.com/CSKU-Lab/main-server/commit/6f09d73bc8f4048daedf2f0df1d0368bbbbe8054))

## [0.41.1](https://github.com/CSKU-Lab/main-server/compare/v0.41.0...v0.41.1) (2026-10-19)


### Bug Fixes

* **deps:** keep go directive at 1.25 for CI toolchain ([ab0ea3d](https://github.com/CSKU-Lab/main-server/commit/ab0ea3db42b82d84da27a02d37ca12649ff02ac2))

# [0.41.0](https://github.com/CSKU-Lab/main-server/compare/v0.40.2...v0.41.0) (2026-10-19)


### Features

* **metrics:** expose HTTP latency and runtime metrics for Prometheus ([2b62095](https://github.com/CSKU-Lab/main-server/commit/2b62095a92a348658cd06d87b417fcc4e8ea98cc))

## [0.40.2](https://github.com/CSKU-Lab/main-server/compare/v0.40.1...v0.40.2) (2026-10-19)


### Performance Improvements

* **submissions:** batch submission payload loading ([0f20418](https://github.com/CSKU-Lab/main-server/commit/0f2041860636bef8cd40e7250ff8e231b7b04466))

## [0.40.1](https://github.com/CSKU-Lab/main-server/compare/v0.40.0...v0.40.1) (2026-10-19)


### Performance Improvements

* **lab-status:** batch latest submissions query and add indexes ([855788e](https://github.com/CSKU-Lab/main-server/commit/855788e2d8ca20e5108f0af474602828a5aa289d))

# [0.40.0](https://github.com/CSKU-Lab/main-server/compare/v0.39.0...v0.40.0) (2026-10-01)


### Features

* expose CMS paths to admins ([ca68ad2](https://github.com/CSKU-Lab/main-server/commit/ca68ad291642f4c3ddc17321c5afca2f37f2bbb6))


### Performance Improvements

* **sidebar:** avoid eager nested data loading ([421b895](https://github.com/CSKU-Lab/main-server/commit/421b895c66d358d16de02cacf8f8a82e42a64414))

# [0.39.0](https://github.com/CSKU-Lab/main-server/compare/v0.38.2...v0.39.0) (2026-10-01)


### Features

* preserve decimal typing scores ([c155aa0](https://github.com/CSKU-Lab/main-server/commit/c155aa0a51e6cf7f9d4ba77500b13ba5dc13425a))

## [0.38.2](https://github.com/CSKU-Lab/main-server/compare/v0.38.1...v0.38.2) (2026-10-01)


### Bug Fixes

* respect scheduled lab visibility ([5f6de8a](https://github.com/CSKU-Lab/main-server/commit/5f6de8a780aeaa0f01a786b2e32a0c0f9242d3d4))

## [0.38.1](https://github.com/CSKU-Lab/main-server/compare/v0.38.0...v0.38.1) (2026-09-27)


### Bug Fixes

* rank typing submissions by mode ([9fffa57](https://github.com/CSKU-Lab/main-server/commit/9fffa5744e18e1a93cc89d3f4f713d266550e441))

# [0.38.0](https://github.com/CSKU-Lab/main-server/compare/v0.37.5...v0.38.0) (2026-08-30)


### Features

* **main:** enforce resource visibility ([09ddc81](https://github.com/CSKU-Lab/main-server/commit/09ddc8169f9033992fa1a61d529f46f180e1b9e6))

## [0.37.5](https://github.com/CSKU-Lab/main-server/compare/v0.37.4...v0.37.5) (2026-08-15)


### Bug Fixes

* **cms:** include submission IDs in submissions ([b2e7c34](https://github.com/CSKU-Lab/main-server/commit/b2e7c34be42691185dd33767b704cc58925f3a34))

## [0.37.4](https://github.com/CSKU-Lab/main-server/compare/v0.37.3...v0.37.4) (2026-08-12)


### Bug Fixes

* hidden lab student access permission ([2743bc3](https://github.com/CSKU-Lab/main-server/commit/2743bc3ec97619750d28e4f375e34751e809d4a0))

## [0.37.3](https://github.com/CSKU-Lab/main-server/compare/v0.37.2...v0.37.3) (2026-08-11)


### Bug Fixes

* expose lab status with material details ([13aeeb8](https://github.com/CSKU-Lab/main-server/commit/13aeeb8ce1225d5fbd2658f12bbd4fe0140c5c0d))

## [0.37.2](https://github.com/CSKU-Lab/main-server/compare/v0.37.1...v0.37.2) (2026-08-11)


### Bug Fixes

* enforce lab readonly and disabled access ([b8275ac](https://github.com/CSKU-Lab/main-server/commit/b8275ac9108e70fc1dc46e4d4c55ad4bab42d37a))

## [0.37.1](https://github.com/CSKU-Lab/main-server/compare/v0.37.0...v0.37.1) (2026-07-14)


### Bug Fixes

* count input embeds in document detail page status ([727bfff](https://github.com/CSKU-Lab/main-server/commit/727bfff4696e7a6303f68db1fcdcec2a54658fb5))

# [0.37.0](https://github.com/CSKU-Lab/main-server/compare/v0.36.2...v0.37.0) (2026-07-14)


### Features

* **input-embed:** regrade document material submissions ([4659509](https://github.com/CSKU-Lab/main-server/commit/4659509f95775053a8cc87a6a55166d6b2665073))

## [0.36.2](https://github.com/CSKU-Lab/main-server/compare/v0.36.1...v0.36.2) (2026-07-14)


### Bug Fixes

* **input-embed:** grade legacy nodes as regex ([9172743](https://github.com/CSKU-Lab/main-server/commit/91727430182bf593b73affc4a3597c30a647b0c1))

## [0.36.1](https://github.com/CSKU-Lab/main-server/compare/v0.36.0...v0.36.1) (2026-07-14)


### Bug Fixes

* **cms:** count document materials in lab completion ([17a3962](https://github.com/CSKU-Lab/main-server/commit/17a3962b2ee882630a96920ddcd0c16bc86ab81d))

# [0.36.0](https://github.com/CSKU-Lab/main-server/compare/v0.35.0...v0.36.0) (2026-07-12)


### Features

* aggregate input embed scores + manual grading workflow ([cf547da](https://github.com/CSKU-Lab/main-server/commit/cf547dab288846bffad3ada02537c67ff955ec8c))

# [0.35.0](https://github.com/CSKU-Lab/main-server/compare/v0.34.7...v0.35.0) (2026-07-12)


### Features

* force account selection on google oauth ([442c0aa](https://github.com/CSKU-Lab/main-server/commit/442c0aa644c1782160bd70229e7ed8eaeeab9005))
* include test case group name in submission detail ([a5c7b86](https://github.com/CSKU-Lab/main-server/commit/a5c7b8663fde37958353abd9ddb94f93a1742d3e))
* let course creators manage public materials ([090c421](https://github.com/CSKU-Lab/main-server/commit/090c421db35e96cef4d483eb6126dcf00591cf73))

## [0.34.7](https://github.com/CSKU-Lab/main-server/compare/v0.34.6...v0.34.7) (2026-07-08)


### Bug Fixes

* **pubsub:** retry postgres LISTEN reconnect until success ([9811f8d](https://github.com/CSKU-Lab/main-server/commit/9811f8d9848314382b8b56a98dca0c668fdec563))

## [0.34.6](https://github.com/CSKU-Lab/main-server/compare/v0.34.5...v0.34.6) (2026-07-07)


### Bug Fixes

* **submissions:** show compare feedback to students on hidden test cases ([4245931](https://github.com/CSKU-Lab/main-server/commit/4245931951e716b3d273cc52214c04e54aecd51a))

## [0.34.5](https://github.com/CSKU-Lab/main-server/compare/v0.34.4...v0.34.5) (2026-07-06)


### Bug Fixes

* **submission:** claim outbox before publish; mark sent only after terminal ([a3f79f3](https://github.com/CSKU-Lab/main-server/commit/a3f79f37bf85929158cdace0927392c5d22ee377))

## [0.34.4](https://github.com/CSKU-Lab/main-server/compare/v0.34.3...v0.34.4) (2026-07-05)


### Bug Fixes

* **regrade:** harden background grade dispatch ([c351fb6](https://github.com/CSKU-Lab/main-server/commit/c351fb6e35718c16b3d2b4ca85c51621e2c96f1a))

## [0.34.3](https://github.com/CSKU-Lab/main-server/compare/v0.34.2...v0.34.3) (2026-07-04)


### Bug Fixes

* **gradebook:** compute document max score from live embedded materials ([6946176](https://github.com/CSKU-Lab/main-server/commit/69461765c7800626bb2e520037051a7da7a0e28f))

## [0.34.2](https://github.com/CSKU-Lab/main-server/compare/v0.34.1...v0.34.2) (2026-07-04)


### Performance Improvements

* **gradebook:** batch section submissions into one query ([647f55b](https://github.com/CSKU-Lab/main-server/commit/647f55b664420b9c9270e7f99da77ed6407a728a))

## [0.34.1](https://github.com/CSKU-Lab/main-server/compare/v0.34.0...v0.34.1) (2026-07-01)


### Performance Improvements

* **submission:** cut grade→student status latency ([6bd0e67](https://github.com/CSKU-Lab/main-server/commit/6bd0e6703993c59bcf286e0d144e0284e007600a))

# [0.34.0](https://github.com/CSKU-Lab/main-server/compare/v0.33.0...v0.34.0) (2026-07-01)


### Features

* **analytics:** track sign-in/refresh + real-time active users ([92b69a6](https://github.com/CSKU-Lab/main-server/commit/92b69a62054ea26f6991bed90d0e41f6d001b835))

# [0.33.0](https://github.com/CSKU-Lab/main-server/compare/v0.32.0...v0.33.0) (2026-07-01)


### Features

* inline input embed for document materials (CS-212) ([2690bc4](https://github.com/CSKU-Lab/main-server/commit/2690bc4905b905c9aaf0446cb1b16973b9d54d8d))

# [0.32.0](https://github.com/CSKU-Lab/main-server/compare/v0.31.0...v0.32.0) (2026-06-30)


### Features

* expose analytics overview to instructors via /cms ([e66e503](https://github.com/CSKU-Lab/main-server/commit/e66e50371c898af64e221185a638e8800eea147e))

# [0.31.0](https://github.com/CSKU-Lab/main-server/compare/v0.30.2...v0.31.0) (2026-06-29)


### Features

* **submission:** show expected output to students, gate message by hide flags ([7416a12](https://github.com/CSKU-Lab/main-server/commit/7416a12ecd64b2bcfb7a7df750eb59aa8369f333))

## [0.30.2](https://github.com/CSKU-Lab/main-server/compare/v0.30.1...v0.30.2) (2026-06-29)


### Bug Fixes

* **sidebar:** hide hidden labs from student sidebar ([b8dbef5](https://github.com/CSKU-Lab/main-server/commit/b8dbef56faff18ff37ceabf1d446a3c600f9288d))

## [0.30.1](https://github.com/CSKU-Lab/main-server/compare/v0.30.0...v0.30.1) (2026-06-28)


### Bug Fixes

* include document material embed scores in section gradebook ([4c6b052](https://github.com/CSKU-Lab/main-server/commit/4c6b0524bd2485b7be877510f5db6158f32dd50e))

# [0.30.0](https://github.com/CSKU-Lab/main-server/compare/v0.29.0...v0.30.0) (2026-06-28)


### Features

* **section:** skip invalid usernames when adding students ([e9a748b](https://github.com/CSKU-Lab/main-server/commit/e9a748b2f534cee16f789713815bf866592f17cf))

# [0.29.0](https://github.com/CSKU-Lab/main-server/compare/v0.28.4...v0.29.0) (2026-06-28)


### Features

* **submission:** persist editable_segments + return runner_id ([709fdac](https://github.com/CSKU-Lab/main-server/commit/709fdac16d4efdcc0085ae2aa7f15bb96d6636b1))

## [0.28.4](https://github.com/CSKU-Lab/main-server/compare/v0.28.3...v0.28.4) (2026-06-27)


### Bug Fixes

* **document-material:** synthesize submission entry when no direct row exists ([9a59c0d](https://github.com/CSKU-Lab/main-server/commit/9a59c0d07f5609038bfdb2844a277155844d3f9d))

## [0.28.3](https://github.com/CSKU-Lab/main-server/compare/v0.28.2...v0.28.3) (2026-06-27)


### Bug Fixes

* **s3:** drop bucket from ToS3Path, S3_FRONTEND_URL now includes /storage ([a730de7](https://github.com/CSKU-Lab/main-server/commit/a730de73e46c0b91ed2337bd687d39cb0a85f4f2))

## [0.28.2](https://github.com/CSKU-Lab/main-server/compare/v0.28.1...v0.28.2) (2026-06-27)


### Bug Fixes

* **document-material:** derive status and per-embed scores from embedded code submissions ([4aefdb3](https://github.com/CSKU-Lab/main-server/commit/4aefdb3d68d121b422c54658c22b2853cf7a37d5))

## [0.28.1](https://github.com/CSKU-Lab/main-server/compare/v0.28.0...v0.28.1) (2026-06-27)


### Bug Fixes

* **storage:** remove HTTP proxy handler, MinIO now served directly via ingress ([c964d59](https://github.com/CSKU-Lab/main-server/commit/c964d59677c9239900d56b7b42ccf844cce83f73))

# [0.28.0](https://github.com/CSKU-Lab/main-server/compare/v0.27.4...v0.28.0) (2026-06-27)


### Features

* **submission:** compute document material scores from embedded code submissions ([6d6537c](https://github.com/CSKU-Lab/main-server/commit/6d6537c274e814f555faaeed8537bdc9e279c3e2))

## [0.27.4](https://github.com/CSKU-Lab/main-server/compare/v0.27.3...v0.27.4) (2026-06-27)


### Bug Fixes

* **storage:** add public /storage proxy route ([fb01d46](https://github.com/CSKU-Lab/main-server/commit/fb01d4622736a377edb44063509f757f7fb229cb))

## [0.27.3](https://github.com/CSKU-Lab/main-server/compare/v0.27.2...v0.27.3) (2026-06-27)


### Bug Fixes

* **ip:** read real client IP from X-Forwarded-For behind Traefik ([b187567](https://github.com/CSKU-Lab/main-server/commit/b187567ad56d3d6b6ee5c39054bfbc8684a7065f))

## [0.27.2](https://github.com/CSKU-Lab/main-server/compare/v0.27.1...v0.27.2) (2026-06-27)


### Bug Fixes

* **submission:** close subscribe-after-publish race in listen SSE ([9c8d212](https://github.com/CSKU-Lab/main-server/commit/9c8d2125438757b9c46ff45177863f8c0928e062))

## [0.27.1](https://github.com/CSKU-Lab/main-server/compare/v0.27.0...v0.27.1) (2026-06-27)


### Bug Fixes

* **submission:** stop panic in typing CMS submissions view ([e9a6d64](https://github.com/CSKU-Lab/main-server/commit/e9a6d6441f8f36f79c056b17944283bd7df19c4b))

# [0.27.0](https://github.com/CSKU-Lab/main-server/compare/v0.26.1...v0.27.0) (2026-06-27)


### Features

* **material:** per-field testcase visibility (hide input/output) (CS-233) ([614147e](https://github.com/CSKU-Lab/main-server/commit/614147e2bd257ac2ed11bdbfe1e729bc2ea8d388))

## [0.26.1](https://github.com/CSKU-Lab/main-server/compare/v0.26.0...v0.26.1) (2026-06-27)


### Bug Fixes

* **material:** hide grader-only segment data from students (CS-232) ([33a52cb](https://github.com/CSKU-Lab/main-server/commit/33a52cb8bc10b4267bf9d5822cec752bdac48a6b))


### Performance Improvements

* **analytics:** index created_at on submissions and auth_logs ([9995ebb](https://github.com/CSKU-Lab/main-server/commit/9995ebb85305212809480d1d45bcf15a4ed5b2b1))

# [0.26.0](https://github.com/CSKU-Lab/main-server/compare/v0.25.0...v0.26.0) (2026-06-27)


### Features

* **analytics:** admin-only analytics overview endpoint ([39f2696](https://github.com/CSKU-Lab/main-server/commit/39f2696a546629c21e32f3cb6c2a2ad01ff56a7c))

# [0.25.0](https://github.com/CSKU-Lab/main-server/compare/v0.24.0...v0.25.0) (2026-06-26)


### Features

* **material:** add clone endpoint for same-course duplication ([0119ace](https://github.com/CSKU-Lab/main-server/commit/0119ace9a9a12e16387ddac057fc5819fbccd0c6))

# [0.24.0](https://github.com/CSKU-Lab/main-server/compare/v0.23.2...v0.24.0) (2026-06-25)


### Features

* **submissions:** hide hidden segments from student submission view ([cf3bba9](https://github.com/CSKU-Lab/main-server/commit/cf3bba9d01e285f82983d846e3400b1c957ecbd9))

## [0.23.2](https://github.com/CSKU-Lab/main-server/compare/v0.23.1...v0.23.2) (2026-06-25)


### Bug Fixes

* **lab-material:** renumber positions atomically on reorder ([f3ab6eb](https://github.com/CSKU-Lab/main-server/commit/f3ab6eb6bc05483b579b3f4ef56af6a06efe96fc))

## [0.23.1](https://github.com/CSKU-Lab/main-server/compare/v0.23.0...v0.23.1) (2026-06-25)


### Bug Fixes

* **regrade:** use detached context for regrade goroutines ([cc4f60a](https://github.com/CSKU-Lab/main-server/commit/cc4f60a7dad440e4a66de900c9ca14d4e799c5c4))

# [0.23.0](https://github.com/CSKU-Lab/main-server/compare/v0.22.4...v0.23.0) (2026-06-24)


### Features

* show best typing submissions in CMS material submissions view ([8059cf4](https://github.com/CSKU-Lab/main-server/commit/8059cf4bb96987bac2270fa84337bcd6cb000a45))

## [0.22.4](https://github.com/CSKU-Lab/main-server/compare/v0.22.3...v0.22.4) (2026-06-24)


### Bug Fixes

* evaluate typing submission status on pass criteria for practice and exam modes ([be7b0ee](https://github.com/CSKU-Lab/main-server/commit/be7b0eed5382222cc639ce86f6b2c8ab56e2f9cb))

# [0.22.0](https://github.com/CSKU-Lab/main-server/compare/v0.21.0...v0.22.0) (2026-06-23)


### Bug Fixes

* **CS-189:** expose auto_score in submission responses for typing materials ([50d2854](https://github.com/CSKU-Lab/main-server/commit/50d2854a1f665c80351f6e8f92c5d57ca3be22ca))
* **CS-214:** register legacy "type" alias and cleanup orphan materials ([92f4d9f](https://github.com/CSKU-Lab/main-server/commit/92f4d9f2427dd07585f5a724141a9a9a1748a42b))
* **CS-215:** register DocumentSubmission handler in submission registry ([e4ad202](https://github.com/CSKU-Lab/main-server/commit/e4ad202189fa9b7ae5781aafafbdedd8173bb299))
* **CS-216:** double core API rate limit to reduce false 429s on material switch ([622e75f](https://github.com/CSKU-Lab/main-server/commit/622e75f6141b05981dbc7d746f6b85a028aee14b))
* merge CS-214 and CS-215 registry changes ([fd9ae96](https://github.com/CSKU-Lab/main-server/commit/fd9ae96158935bbaa2f399d4b5216e430ce44cc2))


### Features

* **CS-189:** replace typing thresholds with practice/exam mode and evaluate formula ([bf41072](https://github.com/CSKU-Lab/main-server/commit/bf41072cc298c357dc7f4f738dcb707b3134a0c5))
* **CS-191:** add section-scoped typing submissions export endpoint ([35d8c9f](https://github.com/CSKU-Lab/main-server/commit/35d8c9fddc024dd620288f8a0f849aa7f4d71f94))
* **CS-210:** score propagation for document materials with embedded code problems ([306dc63](https://github.com/CSKU-Lab/main-server/commit/306dc63989cb446058266624857e108a435d333b))
* **CS-211:** add segment support to code material and submission assembly ([37bb5c3](https://github.com/CSKU-Lab/main-server/commit/37bb5c3270bee369e5b73c5bda52eab44e6e6285))
* **CS-211:** regenerate genproto with Segment message in File ([ae47032](https://github.com/CSKU-Lab/main-server/commit/ae4703281818ff6f6cdcad58a18ff8dee0356b4a))
* expose section name and semester in my courses response ([53b0e40](https://github.com/CSKU-Lab/main-server/commit/53b0e40f17824b4b9cc711fbd302a6ebfe66e2cc))

# [0.21.0](https://github.com/CSKU-Lab/main-server/compare/v0.20.1...v0.21.0) (2026-06-21)


### Features

* add multi-provider auth support per user ([dfa3f8a](https://github.com/CSKU-Lab/main-server/commit/dfa3f8a62d6f3c17078d89a3b95f6412c1877d85))

## [0.20.1](https://github.com/CSKU-Lab/main-server/compare/v0.20.0...v0.20.1) (2026-06-21)


### Bug Fixes

* prioritize admin role over instructor in permission checks ([a785649](https://github.com/CSKU-Lab/main-server/commit/a785649ac1cd787c8b4a09fd09b670b21560529f))

# [0.20.0](https://github.com/CSKU-Lab/main-server/compare/v0.19.0...v0.20.0) (2026-06-21)


### Bug Fixes

* allow course creators to create sections ([b244443](https://github.com/CSKU-Lab/main-server/commit/b2444438956c39274c2f15c01ac58f9989281998))
* **CS-206:** add backend tag search and fix material type filter validation ([a1d1a2d](https://github.com/CSKU-Lab/main-server/commit/a1d1a2d033dfbc17535e37e4af6c116c5323ac43))
* **CS-208:** fix section lab mutation permission and status transition ([7c9bbe5](https://github.com/CSKU-Lab/main-server/commit/7c9bbe5317fe1691b62d46b92fd9ff94dda63596))
* support array fields in filter builder for roles filter ([80ad4e5](https://github.com/CSKU-Lab/main-server/commit/80ad4e528995463449b4f5036b752be765209f49))
* use section banner instead of course banner for private sections in my-courses API ([3e9c674](https://github.com/CSKU-Lab/main-server/commit/3e9c67486fd819017d071d4700906fc50e268d3b))


### Features

* **CS-208:** enforce instructor role restrictions on CMS API ([2317da6](https://github.com/CSKU-Lab/main-server/commit/2317da6cb204f6e3b7dfaf523dcb10240809e6d8))
* strip score and auto_score from core submission routes ([e757811](https://github.com/CSKU-Lab/main-server/commit/e7578117d2c36807088bca27fd3fb80d65c30720))

# [0.19.0](https://github.com/CSKU-Lab/main-server/compare/v0.18.0...v0.19.0) (2026-06-20)


### Features

* **CS-197:** add system settings with default compare script fallback for grading ([96ff0b4](https://github.com/CSKU-Lab/main-server/commit/96ff0b4079bfbf9fd62d9e9b4fe02ee3fc135aa5))
* **CS-197:** set default compare script on code material creation ([2da4c68](https://github.com/CSKU-Lab/main-server/commit/2da4c6811cb0a36e2f9dd3adcf037d95e0aeeb78))

# [0.18.0](https://github.com/CSKU-Lab/main-server/compare/v0.17.0...v0.18.0) (2026-06-20)


### Features

* **CS-199:** add instructor delete submission endpoint ([21d072c](https://github.com/CSKU-Lab/main-server/commit/21d072ca8231c9650d7135809cbef30d4d187ba5))

# [0.17.0](https://github.com/CSKU-Lab/main-server/compare/v0.16.1...v0.17.0) (2026-06-20)


### Bug Fixes

* allow mistyped chars in typing submission and fix adjWPM ([53b0f56](https://github.com/CSKU-Lab/main-server/commit/53b0f56fcdda3ee7e266ea4f9016eb04f1a6eeec))


### Features

* **cms:** add Regrade All endpoint for code materials ([6b00d4f](https://github.com/CSKU-Lab/main-server/commit/6b00d4fcd1f7761bbda0ec653985c2702a9eadc0))

## [0.16.1](https://github.com/CSKU-Lab/main-server/compare/v0.16.0...v0.16.1) (2026-06-20)


### Bug Fixes

* use correct material ID for student status lookup and sort by position ([05c8656](https://github.com/CSKU-Lab/main-server/commit/05c865615573cbb53fc9c00de6a452a6ea06269b))

# [0.16.0](https://github.com/CSKU-Lab/main-server/compare/v0.15.0...v0.16.0) (2026-06-20)


### Features

* support upsert on user import route ([8311dfa](https://github.com/CSKU-Lab/main-server/commit/8311dfa8ed10f4df281e6e2c4c12fbc128608b57))

# [0.15.0](https://github.com/CSKU-Lab/main-server/compare/v0.14.3...v0.15.0) (2026-06-20)


### Features

* extend JWT access token expiry to 6 hours ([6645295](https://github.com/CSKU-Lab/main-server/commit/6645295efe00168412b248a6fddbc7a85bfba941))

## [0.14.3](https://github.com/CSKU-Lab/main-server/compare/v0.14.2...v0.14.3) (2026-06-19)


### Bug Fixes

* allow enrolled students to create submissions ([b50eefe](https://github.com/CSKU-Lab/main-server/commit/b50eefe69beef7e2bd8a75fc7975f9def7154c27))

## [0.14.2](https://github.com/CSKU-Lab/main-server/compare/v0.14.1...v0.14.2) (2026-06-03)


### Bug Fixes

* typing submission error rates ([222a4ae](https://github.com/CSKU-Lab/main-server/commit/222a4ae45ad149d8b264aa24a485ea83d718f9d3))

## [0.14.1](https://github.com/CSKU-Lab/main-server/compare/v0.14.0...v0.14.1) (2026-05-24)


### Bug Fixes

* build failed ([87e41d0](https://github.com/CSKU-Lab/main-server/commit/87e41d099c535b06295826c4b365a27b3031bc31))

# [0.14.0](https://github.com/CSKU-Lab/main-server/compare/v0.13.0...v0.14.0) (2026-05-24)


### Features

* add og resync internal endpoint ([b6efdae](https://github.com/CSKU-Lab/main-server/commit/b6efdaeae19219cd97d995e5c10bcb8dbb42be0f))

# [0.13.0](https://github.com/CSKU-Lab/main-server/compare/v0.12.2...v0.13.0) (2026-05-24)


### Features

* add GET /api/v1/lsp/token endpoint ([9e8aaa3](https://github.com/CSKU-Lab/main-server/commit/9e8aaa305f1f92f61222d6e372366c805f52307a))

## [0.12.2](https://github.com/CSKU-Lab/main-server/compare/v0.12.1...v0.12.2) (2026-05-24)


### Bug Fixes

* reconnect postgres pubsub and bump queue to v0.3.2 ([165122e](https://github.com/CSKU-Lab/main-server/commit/165122e2a684052e4da66ab1df747e63aec9dc03))
* use dedicated og service ([b9753ae](https://github.com/CSKU-Lab/main-server/commit/b9753aede43554d3148c7ce7f2a5822f8fbee448))

## [0.12.1](https://github.com/CSKU-Lab/main-server/compare/v0.12.0...v0.12.1) (2026-05-23)


### Bug Fixes

* change typo from Limit -> Limits ([114176d](https://github.com/CSKU-Lab/main-server/commit/114176d4fb427bafca2a536d0f46099030f269d7))

# [0.12.0](https://github.com/CSKU-Lab/main-server/compare/v0.11.0...v0.12.0) (2026-05-23)


### Features

* implement rate limit middleware ([78bf470](https://github.com/CSKU-Lab/main-server/commit/78bf4705243e2c0376868d5b03b961c1eb48f736))

# [0.11.0](https://github.com/CSKU-Lab/main-server/compare/v0.10.0...v0.11.0) (2026-05-23)


### Bug Fixes

* empty submission gradebook return null ([992a9d1](https://github.com/CSKU-Lab/main-server/commit/992a9d17b3a73d9d72a585a492f736a5715b833e))


### Features

* add section lab affected entities ([71280b6](https://github.com/CSKU-Lab/main-server/commit/71280b6fa0cce3ed977b219608b17b646dbd2966))
* **core:** add search route for command palette ([e5a5da8](https://github.com/CSKU-Lab/main-server/commit/e5a5da8ed305237002e25dff987d6da11957530d))

# [0.10.0](https://github.com/CSKU-Lab/main-server/compare/v0.9.1...v0.10.0) (2026-05-23)


### Bug Fixes

* enforce user validation on create ([1d32147](https://github.com/CSKU-Lab/main-server/commit/1d32147e0854a04cb7649a0c58ac8d2e44a41499))
* response error back when add non student user to the section ([b7f8b7c](https://github.com/CSKU-Lab/main-server/commit/b7f8b7c3a940d4008d374509540ccffce0e65e82))


### Features

* add section lab search ([42c7377](https://github.com/CSKU-Lab/main-server/commit/42c7377ee0be6a7b12c87a53a817a25da61dab02))
* improve section lab status to able to force status ([fa77188](https://github.com/CSKU-Lab/main-server/commit/fa771882501992e6feeee1bffc0d8b03d41f67ea))

## [0.9.1](https://github.com/CSKU-Lab/main-server/compare/v0.9.0...v0.9.1) (2026-05-23)


### Bug Fixes

* import user ([6ca1695](https://github.com/CSKU-Lab/main-server/commit/6ca1695e98ed4d28011f645952e928a2615089cc))

# [0.9.0](https://github.com/CSKU-Lab/main-server/compare/v0.8.0...v0.9.0) (2026-05-22)


### Features

* **search:** implement fuzzy search for cms route ([6a2240e](https://github.com/CSKU-Lab/main-server/commit/6a2240ecc9d4bb46fb2f62f6ddfefcfe6e84b9fe))

# [0.8.0](https://github.com/CSKU-Lab/main-server/compare/v0.7.0...v0.8.0) (2026-05-22)


### Features

* **material:** add a new document material type ([508c78d](https://github.com/CSKU-Lab/main-server/commit/508c78dfd205dcf106b7f64d6709e8ee1f196196))

# [0.7.0](https://github.com/CSKU-Lab/main-server/compare/v0.6.1...v0.7.0) (2026-05-21)


### Features

* **course:** update course lab materials logic follow frontend ([da2ec28](https://github.com/CSKU-Lab/main-server/commit/da2ec28df56fee0fa87b1c5d8df79babdf908a85))

## [0.6.1](https://github.com/CSKU-Lab/main-server/compare/v0.6.0...v0.6.1) (2026-05-20)


### Bug Fixes

* reconnect RabbitMQ on channel/connection closed error in submission worker ([541f9c3](https://github.com/CSKU-Lab/main-server/commit/541f9c32caf23eb40d82976b1cd1796685483977))

# [0.6.0](https://github.com/CSKU-Lab/main-server/compare/v0.5.0...v0.6.0) (2026-05-19)


### Features

* update material domain and fix atlas schema ([7194e25](https://github.com/CSKU-Lab/main-server/commit/7194e256d881b60881d26bd72843efb0ac6383e4))

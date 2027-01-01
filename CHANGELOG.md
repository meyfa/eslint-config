# Changelog

## [10.0.0](https://github.com/meyfa/eslint-config/compare/v9.0.0...v10.0.0) (2027-01-01)


### ⚠ BREAKING CHANGES

* **deps:** update dependency @stylistic/eslint-plugin to v6 ([#383](https://github.com/meyfa/eslint-config/issues/383))
* **deps:** update dependency eslint-plugin-unicorn to v80 ([#388](https://github.com/meyfa/eslint-config/issues/388))
* Enable more eslint-plugin-unicorn rules ([#387](https://github.com/meyfa/eslint-config/issues/387))
* Added `@typescript-eslint/no-meaningless-void-operator`
* **deps:** update dependency eslint-plugin-unicorn to v79 ([#380](https://github.com/meyfa/eslint-config/issues/380))
* **deps:** update dependency eslint-plugin-jsdoc to v65 ([#376](https://github.com/meyfa/eslint-config/issues/376))
* Requires ESLint 10.15.0 or later.
* The 'import/' rules need to be changed to 'import-x/'.
* **deps:** update dependency eslint-plugin-jsdoc to v63 ([#353](https://github.com/meyfa/eslint-config/issues/353))
* **deps:** update dependency eslint-plugin-n to v18 ([#351](https://github.com/meyfa/eslint-config/issues/351))
* Enable object-curly-newline ([#349](https://github.com/meyfa/eslint-config/issues/349))
* Enable curly-newline ([#348](https://github.com/meyfa/eslint-config/issues/348))
* Enable switch-case-break-position ([#347](https://github.com/meyfa/eslint-config/issues/347))
* Enable object-shorthand, no-useless-rename ([#345](https://github.com/meyfa/eslint-config/issues/345))
* Enable no-useless-iterator-to-array rule ([#342](https://github.com/meyfa/eslint-config/issues/342))
* **deps:** update dependency eslint-plugin-unicorn to v64 ([#341](https://github.com/meyfa/eslint-config/issues/341))
* Enable method-signature-style rule ([#332](https://github.com/meyfa/eslint-config/issues/332))
* Enforce consistency for type-only imports ([#329](https://github.com/meyfa/eslint-config/issues/329))
* Add rule for prefix increment/decrement ([#323](https://github.com/meyfa/eslint-config/issues/323))
* Enable curly rule to enforce braces ([#322](https://github.com/meyfa/eslint-config/issues/322))
* Enable stylistic/jsx-wrap-multilines ([#320](https://github.com/meyfa/eslint-config/issues/320))
* Enable JSX stylistic rules ([#318](https://github.com/meyfa/eslint-config/issues/318))
* Enable import/order and import/newline-after-import ([#317](https://github.com/meyfa/eslint-config/issues/317))
* Enable unicorn/no-useless-collection-argument ([#316](https://github.com/meyfa/eslint-config/issues/316))
* Enable unicorn/isolated-functions ([#315](https://github.com/meyfa/eslint-config/issues/315))
* **deps:** update dependency eslint-plugin-jsdoc to v62 ([#304](https://github.com/meyfa/eslint-config/issues/304))
* **deps:** update dependency eslint-plugin-unicorn to v63 ([#307](https://github.com/meyfa/eslint-config/issues/307))
* Require Node.js 22.18.0 or later ([#308](https://github.com/meyfa/eslint-config/issues/308))

### Features

* Add floating promise exception for node:test ([#319](https://github.com/meyfa/eslint-config/issues/319)) ([d99cf21](https://github.com/meyfa/eslint-config/commit/d99cf2134142a10ae6639a90d6f2db893c153f99))
* Add rule for prefix increment/decrement ([#323](https://github.com/meyfa/eslint-config/issues/323)) ([7dd6dad](https://github.com/meyfa/eslint-config/commit/7dd6dad3e796c2c5fe78cbcf1eadee9ab6213378))
* Enable 'unicorn/no-instanceof-builtins' ([#313](https://github.com/meyfa/eslint-config/issues/313)) ([d89e65d](https://github.com/meyfa/eslint-config/commit/d89e65d85d5dc52d9774b1a1ebfd9492f43f1c3a))
* Enable curly rule to enforce braces ([#322](https://github.com/meyfa/eslint-config/issues/322)) ([6982942](https://github.com/meyfa/eslint-config/commit/6982942903c6538c09add19578ddc477fabc6df9))
* Enable curly-newline ([#348](https://github.com/meyfa/eslint-config/issues/348)) ([e26da8f](https://github.com/meyfa/eslint-config/commit/e26da8fb66eee916d1e90fa13d7d768cea21fed7))
* Enable import/order and import/newline-after-import ([#317](https://github.com/meyfa/eslint-config/issues/317)) ([6cf579d](https://github.com/meyfa/eslint-config/commit/6cf579dd89e5351199b298455da75958c2550307))
* Enable JSX stylistic rules ([#318](https://github.com/meyfa/eslint-config/issues/318)) ([6a0f984](https://github.com/meyfa/eslint-config/commit/6a0f984be1a98289f8e02b70fcecf37e91586bfe))
* Enable method-signature-style rule ([#332](https://github.com/meyfa/eslint-config/issues/332)) ([32cf836](https://github.com/meyfa/eslint-config/commit/32cf8364a0758f080259cd2a9ee756bb80f9f383))
* Enable more eslint-plugin-unicorn rules ([#387](https://github.com/meyfa/eslint-config/issues/387)) ([705d246](https://github.com/meyfa/eslint-config/commit/705d246525ab0a70b20bf5c9f84a6bdc5c82c418))
* Enable no-useless-iterator-to-array rule ([#342](https://github.com/meyfa/eslint-config/issues/342)) ([9f9ee51](https://github.com/meyfa/eslint-config/commit/9f9ee513c04a61d225311de7fa2c60d21c0468df))
* Enable object-curly-newline ([#349](https://github.com/meyfa/eslint-config/issues/349)) ([d31175a](https://github.com/meyfa/eslint-config/commit/d31175a476d164e6731adf8a5bf970c4b33ed316))
* Enable object-shorthand, no-useless-rename ([#345](https://github.com/meyfa/eslint-config/issues/345)) ([9920d4f](https://github.com/meyfa/eslint-config/commit/9920d4f4470484a256892ac42ac6969183d03982))
* Enable stylistic/jsx-wrap-multilines ([#320](https://github.com/meyfa/eslint-config/issues/320)) ([9f66fd2](https://github.com/meyfa/eslint-config/commit/9f66fd2d11231745ba550b6289327ba3fd5bf90c))
* Enable switch-case-break-position ([#347](https://github.com/meyfa/eslint-config/issues/347)) ([cf37cd3](https://github.com/meyfa/eslint-config/commit/cf37cd336690ecf74d4aa12082d6bdca5f9da3c3))
* Enable unicorn/isolated-functions ([#315](https://github.com/meyfa/eslint-config/issues/315)) ([bfba7cf](https://github.com/meyfa/eslint-config/commit/bfba7cf4f99b7b30b60e5206716b04e459ccc2df))
* Enable unicorn/no-useless-collection-argument ([#316](https://github.com/meyfa/eslint-config/issues/316)) ([1b3fffe](https://github.com/meyfa/eslint-config/commit/1b3fffe6d246e35ff8051a8b8715d6c617f9658c))
* Enforce consistency for type-only imports ([#329](https://github.com/meyfa/eslint-config/issues/329)) ([86e87a9](https://github.com/meyfa/eslint-config/commit/86e87a97505fbc1fb8c4e46b70c3c106bf59758d))
* Migrate to eslint-plugin-import-x ([#384](https://github.com/meyfa/eslint-config/issues/384)) ([acbdef8](https://github.com/meyfa/eslint-config/commit/acbdef8e9b8a8029c8c2bb3724111df98fded845))
* Update to ESLint 10 ([#385](https://github.com/meyfa/eslint-config/issues/385)) ([ce770e1](https://github.com/meyfa/eslint-config/commit/ce770e142f44af8bc5017ec1b7cae5e0f423b65b))
* Update typescript-eslint, inc. rule changes ([#386](https://github.com/meyfa/eslint-config/issues/386)) ([2a1a746](https://github.com/meyfa/eslint-config/commit/2a1a74687e52aa8deaf37689ae7f6702d61e0451))


### Bug Fixes

* **deps:** update dependencies (non-major) ([#294](https://github.com/meyfa/eslint-config/issues/294)) ([034d586](https://github.com/meyfa/eslint-config/commit/034d586cf597bc312470e225f6127f49bab41b9d))
* **deps:** update dependencies (non-major) ([#296](https://github.com/meyfa/eslint-config/issues/296)) ([a709bc5](https://github.com/meyfa/eslint-config/commit/a709bc548f89f0d92c658ec73c7402072c1de8e4))
* **deps:** update dependencies (non-major) ([#338](https://github.com/meyfa/eslint-config/issues/338)) ([2f6d396](https://github.com/meyfa/eslint-config/commit/2f6d3967593812ee2cb20ccc54f8f25cd66cd941))
* **deps:** update dependencies (non-major) ([#339](https://github.com/meyfa/eslint-config/issues/339)) ([eb41516](https://github.com/meyfa/eslint-config/commit/eb4151666c865c228d30ac22712e3d4fe3670c9a))
* **deps:** update dependencies (non-major) ([#344](https://github.com/meyfa/eslint-config/issues/344)) ([3dce4b6](https://github.com/meyfa/eslint-config/commit/3dce4b64a02dc6177a10ebe00236792c7ecd31b9))
* **deps:** update dependencies (non-major) ([#350](https://github.com/meyfa/eslint-config/issues/350)) ([bd1c9dd](https://github.com/meyfa/eslint-config/commit/bd1c9dde419b6481534013ac6e4b576aebbed1e2))
* **deps:** update dependencies (non-major) ([#360](https://github.com/meyfa/eslint-config/issues/360)) ([62774ff](https://github.com/meyfa/eslint-config/commit/62774ff4207a45a6e8a86b55d3bc8289f2719558))
* **deps:** update dependencies (non-major) ([#363](https://github.com/meyfa/eslint-config/issues/363)) ([d73aa03](https://github.com/meyfa/eslint-config/commit/d73aa03332c7cba515e31a198ea3bbac7b0a598a))
* **deps:** update dependencies (non-major) ([#389](https://github.com/meyfa/eslint-config/issues/389)) ([7feebc3](https://github.com/meyfa/eslint-config/commit/7feebc301858e2f548771490feedecef1b721c2b))
* **deps:** update dependencies (non-major) ([#393](https://github.com/meyfa/eslint-config/issues/393)) ([ad0f0d3](https://github.com/meyfa/eslint-config/commit/ad0f0d37cceff2bc17ecfb6d5e8ae057a1c26fc4))
* **deps:** update dependency @stylistic/eslint-plugin to v5.10.0 ([#328](https://github.com/meyfa/eslint-config/issues/328)) ([9e4f3aa](https://github.com/meyfa/eslint-config/commit/9e4f3aa7efcc1f1e142cc536fd8dfda9eb98fb9a))
* **deps:** update dependency @stylistic/eslint-plugin to v6 ([#383](https://github.com/meyfa/eslint-config/issues/383)) ([9286352](https://github.com/meyfa/eslint-config/commit/9286352d3bf1daaabe0e8df25925fa384f014f6b))
* **deps:** update dependency eslint-plugin-jsdoc to v62 ([#304](https://github.com/meyfa/eslint-config/issues/304)) ([958706d](https://github.com/meyfa/eslint-config/commit/958706d613921f1ce2cf44c3c43de2e034d45418))
* **deps:** update dependency eslint-plugin-jsdoc to v63 ([#353](https://github.com/meyfa/eslint-config/issues/353)) ([9d8332e](https://github.com/meyfa/eslint-config/commit/9d8332e177ca9b126f11d56a738ae471873e573c))
* **deps:** update dependency eslint-plugin-jsdoc to v65 ([#376](https://github.com/meyfa/eslint-config/issues/376)) ([56f7bc9](https://github.com/meyfa/eslint-config/commit/56f7bc9633e4cc7b2db66b679dc33e878188debb))
* **deps:** update dependency eslint-plugin-n to v18 ([#351](https://github.com/meyfa/eslint-config/issues/351)) ([84fb64b](https://github.com/meyfa/eslint-config/commit/84fb64b783b4102287c38a196f825418f06af043))
* **deps:** update dependency eslint-plugin-n to v18.5.0 ([#369](https://github.com/meyfa/eslint-config/issues/369)) ([7b6d34d](https://github.com/meyfa/eslint-config/commit/7b6d34dac8885aff32ef785dbb1c12265315d477))
* **deps:** update dependency eslint-plugin-unicorn to v63 ([#307](https://github.com/meyfa/eslint-config/issues/307)) ([1a75524](https://github.com/meyfa/eslint-config/commit/1a7552402e501cc0c3562b35ab245bc23ae756cc))
* **deps:** update dependency eslint-plugin-unicorn to v64 ([#341](https://github.com/meyfa/eslint-config/issues/341)) ([40a3b92](https://github.com/meyfa/eslint-config/commit/40a3b92a7d0c7a5dbd5a389dcd0d6241d30cc9b5))
* **deps:** update dependency eslint-plugin-unicorn to v79 ([#380](https://github.com/meyfa/eslint-config/issues/380)) ([6e31fb1](https://github.com/meyfa/eslint-config/commit/6e31fb100d943f31eb3832e4372edad35a06e797))
* **deps:** update dependency eslint-plugin-unicorn to v80 ([#388](https://github.com/meyfa/eslint-config/issues/388)) ([870ca18](https://github.com/meyfa/eslint-config/commit/870ca18f6e8df24b828da910142085c178556010))
* **deps:** update dependency eslint-plugin-unicorn to v81 ([#395](https://github.com/meyfa/eslint-config/issues/395)) ([3a74693](https://github.com/meyfa/eslint-config/commit/3a746934c43d91aaf348741316514dbe778945a4))
* **deps:** update dependency typescript-eslint to v8.64.0 ([#365](https://github.com/meyfa/eslint-config/issues/365)) ([0d99d65](https://github.com/meyfa/eslint-config/commit/0d99d65f75e42e575167b4134fa3155376e36240))
* Restore documented JSDoc export behavior ([#333](https://github.com/meyfa/eslint-config/issues/333)) ([9e0dcb5](https://github.com/meyfa/eslint-config/commit/9e0dcb5dbaf934b958ec329fdba900f5fe61dd72))


### Miscellaneous Chores

* Require Node.js 22.18.0 or later ([#308](https://github.com/meyfa/eslint-config/issues/308)) ([2d0dbcd](https://github.com/meyfa/eslint-config/commit/2d0dbcda9ebf40e72e6a79fca5ece66b53f4c2d7))

## [9.0.0](https://github.com/meyfa/eslint-config/compare/v8.0.1...v9.0.0) (2025-09-21)


### ⚠ BREAKING CHANGES

* **deps:** update dependency eslint-plugin-unicorn to v61 ([#284](https://github.com/meyfa/eslint-config/issues/284))
* Require eslint 9.36.0 or later ([#292](https://github.com/meyfa/eslint-config/issues/292))
* Require Node.js 20.10 or later ([#291](https://github.com/meyfa/eslint-config/issues/291))
* **deps:** update dependency eslint-plugin-jsdoc to v60 ([#290](https://github.com/meyfa/eslint-config/issues/290))
* **deps:** update dependency eslint-plugin-unicorn to v59 ([#272](https://github.com/meyfa/eslint-config/issues/272))

### Bug Fixes

* **deps:** update dependencies (non-major) ([#258](https://github.com/meyfa/eslint-config/issues/258)) ([a12c54d](https://github.com/meyfa/eslint-config/commit/a12c54d412e086347edf44ac71aeec37781f3908))
* **deps:** update dependencies (non-major) ([#261](https://github.com/meyfa/eslint-config/issues/261)) ([a922210](https://github.com/meyfa/eslint-config/commit/a9222105f9eb47ec562d78fcf455489c0e659287))
* **deps:** update dependencies (non-major) ([#263](https://github.com/meyfa/eslint-config/issues/263)) ([062d98d](https://github.com/meyfa/eslint-config/commit/062d98dd74b4b0b95f196cd2a12685cf260394ea))
* **deps:** update dependencies (non-major) ([#269](https://github.com/meyfa/eslint-config/issues/269)) ([52962f8](https://github.com/meyfa/eslint-config/commit/52962f89538f86d5e30acae65f349865269b7385))
* **deps:** update dependencies (non-major) ([#271](https://github.com/meyfa/eslint-config/issues/271)) ([406b10a](https://github.com/meyfa/eslint-config/commit/406b10afae890d7a09727d34c9b14a7235cbe54e))
* **deps:** update dependencies (non-major) ([#274](https://github.com/meyfa/eslint-config/issues/274)) ([43604db](https://github.com/meyfa/eslint-config/commit/43604db841c3e7ffeebe2d820f9d7c49730a5460))
* **deps:** update dependency @stylistic/eslint-plugin to v4 ([#264](https://github.com/meyfa/eslint-config/issues/264)) ([efd0731](https://github.com/meyfa/eslint-config/commit/efd0731129145edb29282cd5b6a8d335a547145d))
* **deps:** update dependency @stylistic/eslint-plugin to v5 ([#276](https://github.com/meyfa/eslint-config/issues/276)) ([6fa4472](https://github.com/meyfa/eslint-config/commit/6fa44720112c16c3d66f502320377e34362988cb))
* **deps:** update dependency eslint-plugin-jsdoc to v60 ([#290](https://github.com/meyfa/eslint-config/issues/290)) ([66c5cec](https://github.com/meyfa/eslint-config/commit/66c5cec2ab2d8da43ef005f3bb3443c1870b4d19))
* **deps:** update dependency eslint-plugin-unicorn to v57 ([#266](https://github.com/meyfa/eslint-config/issues/266)) ([08a13b7](https://github.com/meyfa/eslint-config/commit/08a13b7b8d2d125e9efd2e1e05d9c545356dc0a9))
* **deps:** update dependency eslint-plugin-unicorn to v59 ([#272](https://github.com/meyfa/eslint-config/issues/272)) ([986e2ad](https://github.com/meyfa/eslint-config/commit/986e2adf053ece4e39d5a31414ea185db91ad5ca))
* **deps:** update dependency eslint-plugin-unicorn to v61 ([#284](https://github.com/meyfa/eslint-config/issues/284)) ([361a45f](https://github.com/meyfa/eslint-config/commit/361a45ff6e7592fc238ba9bd8d3d2b0b5f73f11f))
* **deps:** update dependency typescript-eslint to v8.16.0 ([#254](https://github.com/meyfa/eslint-config/issues/254)) ([793ef95](https://github.com/meyfa/eslint-config/commit/793ef95fa229742dc2294a2ed21478d27619eed7))
* **deps:** update dependency typescript-eslint to v8.17.0 ([#260](https://github.com/meyfa/eslint-config/issues/260)) ([8bda25e](https://github.com/meyfa/eslint-config/commit/8bda25eff1e87484ff25f1ece8d13377ed02eb7d))
* Use defineConfig from eslint core ([#293](https://github.com/meyfa/eslint-config/issues/293)) ([87a6cf9](https://github.com/meyfa/eslint-config/commit/87a6cf99ee1e09aa9a0092b68f8fcd95b8cfc1c5))


### Miscellaneous Chores

* Require eslint 9.36.0 or later ([#292](https://github.com/meyfa/eslint-config/issues/292)) ([2b04f7c](https://github.com/meyfa/eslint-config/commit/2b04f7c04e312356ff46d4e3d6a5523447c285de))
* Require Node.js 20.10 or later ([#291](https://github.com/meyfa/eslint-config/issues/291)) ([f28100d](https://github.com/meyfa/eslint-config/commit/f28100d96c86ad22e2a66b55b194920c65d7125a))

## [8.0.1](https://github.com/meyfa/eslint-config/compare/v8.0.0...v8.0.1) (2024-11-19)


### Bug Fixes

* **deps:** update dependency @stylistic/eslint-plugin to v2.10.1 ([#242](https://github.com/meyfa/eslint-config/issues/242)) ([72b7d2e](https://github.com/meyfa/eslint-config/commit/72b7d2e4547b428ce4cf120e1f34ecbf79ac3076))
* **deps:** update dependency eslint-plugin-jsdoc to v50.5.0 ([#227](https://github.com/meyfa/eslint-config/issues/227)) ([4c83c35](https://github.com/meyfa/eslint-config/commit/4c83c358bbdfe12159c6568021b0f5ca51cdd457))
* **deps:** update dependency eslint-plugin-n to v17.13.2 ([#241](https://github.com/meyfa/eslint-config/issues/241)) ([16a54f1](https://github.com/meyfa/eslint-config/commit/16a54f1a2f82602ef31885d0640d0e5445628c7c))
* **deps:** update dependency typescript-eslint to v8.14.0 ([#236](https://github.com/meyfa/eslint-config/issues/236)) ([4579d6c](https://github.com/meyfa/eslint-config/commit/4579d6c4a5eefde70bdbbde0ffb45feb3272fe6a))
* **deps:** update dependency typescript-eslint to v8.15.0 ([#246](https://github.com/meyfa/eslint-config/issues/246)) ([022150b](https://github.com/meyfa/eslint-config/commit/022150b0c2f62af5b0a0aa4f821396723923ee6d))

## [8.0.0](https://github.com/meyfa/eslint-config/compare/v7.0.0...v8.0.0) (2024-10-13)


### ⚠ BREAKING CHANGES

* There will be many changes in the lint results.
* **deps:** update dependency @typescript-eslint/eslint-plugin to v8 ([#203](https://github.com/meyfa/eslint-config/issues/203))
* Some rules have changed and new errors are possible.

### Features

* Migrate to fork of eslint-plugin-import ([#206](https://github.com/meyfa/eslint-config/issues/206)) ([c302aaf](https://github.com/meyfa/eslint-config/commit/c302aaf55ce1cf3dcd0ffe7aef87854fe80fee2a))
* Provide ESLint v9 flat configs ([#238](https://github.com/meyfa/eslint-config/issues/238)) ([5d86788](https://github.com/meyfa/eslint-config/commit/5d86788e2279c0a6af7342f1b49f8b1b06963ab1))
* Revert back to eslint-plugin-import ([#237](https://github.com/meyfa/eslint-config/issues/237)) ([6a120a9](https://github.com/meyfa/eslint-config/commit/6a120a9e158b628eca232f9de46a7444c2ab7cdc))
* Use stylistic rules from eslint-stylistic ([#205](https://github.com/meyfa/eslint-config/issues/205)) ([c701e43](https://github.com/meyfa/eslint-config/commit/c701e438a58c54630b97e9ad3c7d87f295dbb4a0))


### Bug Fixes

* **deps:** update dependency @rushstack/eslint-patch to v1.10.4 ([#198](https://github.com/meyfa/eslint-config/issues/198)) ([135afbc](https://github.com/meyfa/eslint-config/commit/135afbcdd51f05a6285f5d7cc1460c38cbb3a593))
* **deps:** update dependency @stylistic/eslint-plugin to v2.7.2 ([#214](https://github.com/meyfa/eslint-config/issues/214)) ([5b9497a](https://github.com/meyfa/eslint-config/commit/5b9497ab629626dda25dbe8d729442d1af764160))
* **deps:** update dependency @stylistic/eslint-plugin to v2.8.0 ([#225](https://github.com/meyfa/eslint-config/issues/225)) ([7f1d5e7](https://github.com/meyfa/eslint-config/commit/7f1d5e7d287f958ed2565d331c8da2f5197b2d55))
* **deps:** update dependency @typescript-eslint/eslint-plugin to v7.18.0 ([#202](https://github.com/meyfa/eslint-config/issues/202)) ([164b01c](https://github.com/meyfa/eslint-config/commit/164b01cdb2cfaadb280b17b0cad5b88315f9f7f7))
* **deps:** update dependency @typescript-eslint/eslint-plugin to v8 ([#203](https://github.com/meyfa/eslint-config/issues/203)) ([246cdc7](https://github.com/meyfa/eslint-config/commit/246cdc76a966ec1f34fc6ca44e34acd093e7617c))
* **deps:** update dependency @typescript-eslint/eslint-plugin to v8.0.1 ([#210](https://github.com/meyfa/eslint-config/issues/210)) ([978c2a5](https://github.com/meyfa/eslint-config/commit/978c2a5a974c200ffe43cfc5cad52bc713d276a9))
* **deps:** update dependency @typescript-eslint/eslint-plugin to v8.2.0 ([#216](https://github.com/meyfa/eslint-config/issues/216)) ([9440c44](https://github.com/meyfa/eslint-config/commit/9440c44e959dead07b0c54fd43ba3d6b679293ed))
* **deps:** update dependency @typescript-eslint/eslint-plugin to v8.3.0 ([#219](https://github.com/meyfa/eslint-config/issues/219)) ([e30a11e](https://github.com/meyfa/eslint-config/commit/e30a11ea97042bfd58aa67a232d3b60740e71160))
* **deps:** update dependency @typescript-eslint/eslint-plugin to v8.5.0 ([#226](https://github.com/meyfa/eslint-config/issues/226)) ([1218288](https://github.com/meyfa/eslint-config/commit/1218288287673d48eb2d17025a38154f97f4135e))
* **deps:** update dependency @typescript-eslint/eslint-plugin to v8.6.0 ([#229](https://github.com/meyfa/eslint-config/issues/229)) ([29ebf0a](https://github.com/meyfa/eslint-config/commit/29ebf0a6f7ee9d77a87154db4419126ce76f1328))
* **deps:** update dependency @typescript-eslint/eslint-plugin to v8.8.0 ([#232](https://github.com/meyfa/eslint-config/issues/232)) ([597e6ac](https://github.com/meyfa/eslint-config/commit/597e6acd0e277e94fe04a6cc6a7204dea1283eb9))
* **deps:** update dependency eslint-plugin-import-x to v4 ([#220](https://github.com/meyfa/eslint-config/issues/220)) ([6ab8931](https://github.com/meyfa/eslint-config/commit/6ab8931ebad9091a7e603cfb5bb5e1095ca0c563))
* **deps:** update dependency eslint-plugin-import-x to v4.2.1 ([#223](https://github.com/meyfa/eslint-config/issues/223)) ([5230c5b](https://github.com/meyfa/eslint-config/commit/5230c5bd58ba5500cb7ea1b2cc01e3385eafb310))
* **deps:** update dependency eslint-plugin-jsdoc to v48.11.0 ([#201](https://github.com/meyfa/eslint-config/issues/201)) ([fe6b0f7](https://github.com/meyfa/eslint-config/commit/fe6b0f70c4eb66bca9a519ac8973949bb793b4f6))
* **deps:** update dependency eslint-plugin-jsdoc to v50 ([#213](https://github.com/meyfa/eslint-config/issues/213)) ([3a7f127](https://github.com/meyfa/eslint-config/commit/3a7f127c4f311386d391b74ec692574ea6556235))
* **deps:** update dependency eslint-plugin-jsdoc to v50.2.2 ([#217](https://github.com/meyfa/eslint-config/issues/217)) ([aef8056](https://github.com/meyfa/eslint-config/commit/aef805626b5b80407bdf3fd577053d39527be326))
* **deps:** update dependency eslint-plugin-promise to v7.1.0 ([#211](https://github.com/meyfa/eslint-config/issues/211)) ([abd81ce](https://github.com/meyfa/eslint-config/commit/abd81cebdf626c95592004160c5e975e06ca87eb))

## [7.0.0](https://github.com/meyfa/eslint-config/compare/v6.1.0...v7.0.0) (2024-07-26)


### ⚠ BREAKING CHANGES

* Vendor eslint-config-standard ([#196](https://github.com/meyfa/eslint-config/issues/196))
* Vendor base config and update TypeScript ESLint plugin to v7 ([#195](https://github.com/meyfa/eslint-config/issues/195))
* Raise Node.js version requirement, drop support for v16 ([#193](https://github.com/meyfa/eslint-config/issues/193))
* May break linting, and requires higher ESLint version.

### Features

* Raise Node.js version requirement, drop support for v16 ([#193](https://github.com/meyfa/eslint-config/issues/193)) ([9e1ddea](https://github.com/meyfa/eslint-config/commit/9e1ddea40621388850b6bfb8cc8395c393eab998))
* Upgrade to eslint-config-standard-with-typescript v38 ([#190](https://github.com/meyfa/eslint-config/issues/190)) ([813e9ac](https://github.com/meyfa/eslint-config/commit/813e9aca7b6912a4f5a88242584453545144e071))
* Vendor base config and update TypeScript ESLint plugin to v7 ([#195](https://github.com/meyfa/eslint-config/issues/195)) ([1985621](https://github.com/meyfa/eslint-config/commit/19856212a8a01ec455dbf9a7b84057f15f874530))
* Vendor eslint-config-standard ([#196](https://github.com/meyfa/eslint-config/issues/196)) ([59a6bb1](https://github.com/meyfa/eslint-config/commit/59a6bb1f82aa848c678a930e0408d672f1083e58))


### Bug Fixes

* **deps:** update dependency eslint-plugin-n to v17 ([#197](https://github.com/meyfa/eslint-config/issues/197)) ([fe2b33d](https://github.com/meyfa/eslint-config/commit/fe2b33d6863e2181e50dabbf23cd38798d2654ef))
* **deps:** update dependency eslint-plugin-promise to v7 ([#188](https://github.com/meyfa/eslint-config/issues/188)) ([83c969c](https://github.com/meyfa/eslint-config/commit/83c969c9fbfeb64771480f1cce73d6f01f575670))

## [6.1.0](https://github.com/meyfa/eslint-config/compare/v6.0.0...v6.1.0) (2024-07-25)


### Features

* **deps:** update dependency eslint-plugin-unicorn to v55 ([#189](https://github.com/meyfa/eslint-config/issues/189)) ([d5b1b6b](https://github.com/meyfa/eslint-config/commit/d5b1b6b29f39e6568f04717b062efb420aca7b58))


### Bug Fixes

* **deps:** update dependency eslint-plugin-jsdoc to v48.7.0 ([#179](https://github.com/meyfa/eslint-config/issues/179)) ([2b688b8](https://github.com/meyfa/eslint-config/commit/2b688b84e24268d446b850d96e2521220e0c255e))
* **deps:** update dependency eslint-plugin-jsdoc to v48.8.1 ([#182](https://github.com/meyfa/eslint-config/issues/182)) ([8d22728](https://github.com/meyfa/eslint-config/commit/8d22728833a31e21bff3f050eada777d4267c697))
* **deps:** update dependency eslint-plugin-jsdoc to v48.8.3 ([#185](https://github.com/meyfa/eslint-config/issues/185)) ([1260e36](https://github.com/meyfa/eslint-config/commit/1260e366f6bfa6532deeb5b58812b03c75085d42))
* **deps:** update dependency eslint-plugin-promise to v6.5.0 ([#183](https://github.com/meyfa/eslint-config/issues/183)) ([9b8c3ed](https://github.com/meyfa/eslint-config/commit/9b8c3ed48e16490006fb6ea466426d97e4e2a36b))
* **deps:** update dependency eslint-plugin-promise to v6.5.1 ([#184](https://github.com/meyfa/eslint-config/issues/184)) ([d067e62](https://github.com/meyfa/eslint-config/commit/d067e62ba32cf8672d548a75f6101e74a4e8c514))
* **deps:** update dependency eslint-plugin-promise to v6.6.0 ([#187](https://github.com/meyfa/eslint-config/issues/187)) ([be39aeb](https://github.com/meyfa/eslint-config/commit/be39aebf2f112b883a7b0d00b8b4ccd3e942854f))

## [6.0.0](https://github.com/meyfa/eslint-config/compare/v5.1.0...v6.0.0) (2024-07-07)


### ⚠ BREAKING CHANGES

* **deps:** update dependency eslint-plugin-unicorn to v54 ([#173](https://github.com/meyfa/eslint-config/issues/173))

### Bug Fixes

* **deps:** update dependency @rushstack/eslint-patch to v1.10.1 ([#160](https://github.com/meyfa/eslint-config/issues/160)) ([3343f33](https://github.com/meyfa/eslint-config/commit/3343f3395fbc5e6001d9d32f3e1a958f9b92fe37))
* **deps:** update dependency @rushstack/eslint-patch to v1.10.3 ([#169](https://github.com/meyfa/eslint-config/issues/169)) ([88a0a0a](https://github.com/meyfa/eslint-config/commit/88a0a0aae1529a99b62fc09a6c031a96ab37626e))
* **deps:** update dependency @rushstack/eslint-patch to v1.7.0 ([#151](https://github.com/meyfa/eslint-config/issues/151)) ([bc84df2](https://github.com/meyfa/eslint-config/commit/bc84df26911c130dfbe3059607d90b5aac9f8eaf))
* **deps:** update dependency @rushstack/eslint-patch to v1.7.2 ([#153](https://github.com/meyfa/eslint-config/issues/153)) ([3cf991b](https://github.com/meyfa/eslint-config/commit/3cf991baca102b028bc0fe099a415bdbd153519f))
* **deps:** update dependency eslint-plugin-jsdoc to v48.2.1 ([#154](https://github.com/meyfa/eslint-config/issues/154)) ([3d7c49e](https://github.com/meyfa/eslint-config/commit/3d7c49e7b4fa624c88825d220127adb053b0a1fa))
* **deps:** update dependency eslint-plugin-jsdoc to v48.2.2 ([#162](https://github.com/meyfa/eslint-config/issues/162)) ([23e235b](https://github.com/meyfa/eslint-config/commit/23e235b5436d00101d5b0dac16a476f78080e57b))
* **deps:** update dependency eslint-plugin-jsdoc to v48.4.0 ([#164](https://github.com/meyfa/eslint-config/issues/164)) ([1854721](https://github.com/meyfa/eslint-config/commit/18547210afbcab6f98a407b7df464b56eeafed4b))
* **deps:** update dependency eslint-plugin-jsdoc to v48.5.2 ([#175](https://github.com/meyfa/eslint-config/issues/175)) ([4410460](https://github.com/meyfa/eslint-config/commit/4410460baef1b03b89ae87c5839226b86bded262))
* **deps:** update dependency eslint-plugin-n to v16.6.2 ([#150](https://github.com/meyfa/eslint-config/issues/150)) ([1d96acc](https://github.com/meyfa/eslint-config/commit/1d96acca8bec51e8139eb71665de093206bdc3dd))
* **deps:** update dependency eslint-plugin-promise to v6.2.0 ([#172](https://github.com/meyfa/eslint-config/issues/172)) ([e0edcf0](https://github.com/meyfa/eslint-config/commit/e0edcf0fb1bc3948e5230a3a601b05328c3ecb8a))
* **deps:** update dependency eslint-plugin-promise to v6.4.0 ([#177](https://github.com/meyfa/eslint-config/issues/177)) ([ab050b1](https://github.com/meyfa/eslint-config/commit/ab050b18ea1e2662b0b52841396c7acd7743eab4))
* **deps:** update dependency eslint-plugin-unicorn to v51 ([#156](https://github.com/meyfa/eslint-config/issues/156)) ([8da39da](https://github.com/meyfa/eslint-config/commit/8da39da232f9245f35bf96281843212860d7d2a3))
* **deps:** update dependency eslint-plugin-unicorn to v52 ([#163](https://github.com/meyfa/eslint-config/issues/163)) ([ba2f543](https://github.com/meyfa/eslint-config/commit/ba2f543920551e5c5611b4e94e4f608a37af1bba))
* **deps:** update dependency eslint-plugin-unicorn to v54 ([#173](https://github.com/meyfa/eslint-config/issues/173)) ([2ceab11](https://github.com/meyfa/eslint-config/commit/2ceab119157438bb7ccea5b3330fddb4cf825cd5))

## [5.1.0](https://github.com/meyfa/eslint-config/compare/v5.0.1...v5.1.0) (2024-01-03)


### Features

* Add 'jsdoc' sub-config ([#146](https://github.com/meyfa/eslint-config/issues/146)) ([83314bb](https://github.com/meyfa/eslint-config/commit/83314bbead581e23e5fb1c914daaadd8ca042557))


### Bug Fixes

* **deps:** update dependency eslint-plugin-jsdoc to v48.0.2 ([#147](https://github.com/meyfa/eslint-config/issues/147)) ([1de5b2f](https://github.com/meyfa/eslint-config/commit/1de5b2fda892f2f3203abc99dbe9478c3885f12f))
* **deps:** update dependency eslint-plugin-n to v16.6.1 ([#145](https://github.com/meyfa/eslint-config/issues/145)) ([c86535a](https://github.com/meyfa/eslint-config/commit/c86535aa38b90f6b776caef5d5bcd0bed8949c99))

## [5.0.1](https://github.com/meyfa/eslint-config/compare/v5.0.0...v5.0.1) (2024-01-01)


### Bug Fixes

* **deps:** update dependency @rushstack/eslint-patch to v1.5.0 ([#121](https://github.com/meyfa/eslint-config/issues/121)) ([a46bd23](https://github.com/meyfa/eslint-config/commit/a46bd23a4982d99742cc222997f4f482a3b9418c))
* **deps:** update dependency @rushstack/eslint-patch to v1.5.1 ([#124](https://github.com/meyfa/eslint-config/issues/124)) ([c012529](https://github.com/meyfa/eslint-config/commit/c01252969fecc33ae28ecaef08c9ea8d15604cf2))
* **deps:** update dependency @rushstack/eslint-patch to v1.6.1 ([#137](https://github.com/meyfa/eslint-config/issues/137)) ([6890ba2](https://github.com/meyfa/eslint-config/commit/6890ba25c99c2c872972e55e87e0c37c8e12be73))
* **deps:** update dependency eslint-plugin-import to v2.29.0 ([#130](https://github.com/meyfa/eslint-config/issues/130)) ([8625333](https://github.com/meyfa/eslint-config/commit/8625333bef321def0ae6ade818d7daefcd36fbc9))
* **deps:** update dependency eslint-plugin-import to v2.29.1 ([#142](https://github.com/meyfa/eslint-config/issues/142)) ([072fa15](https://github.com/meyfa/eslint-config/commit/072fa1542a160e8ddb0f4fb82dd37a95a08e5c4a))
* **deps:** update dependency eslint-plugin-n to v16.3.1 ([#127](https://github.com/meyfa/eslint-config/issues/127)) ([e1feb1c](https://github.com/meyfa/eslint-config/commit/e1feb1cabebb5a8bcfa091ee9501d5d0937aa7a1))
* **deps:** update dependency eslint-plugin-n to v16.6.0 ([#141](https://github.com/meyfa/eslint-config/issues/141)) ([71b6fd3](https://github.com/meyfa/eslint-config/commit/71b6fd3208b6cae9fecee6a36c0c8d04cf50d03e))
* **deps:** update dependency eslint-plugin-unicorn to v49 ([#132](https://github.com/meyfa/eslint-config/issues/132)) ([c05af9a](https://github.com/meyfa/eslint-config/commit/c05af9a5383d6aa846f83e4afbe50a0367597ff2))
* **deps:** update dependency eslint-plugin-unicorn to v50 ([#144](https://github.com/meyfa/eslint-config/issues/144)) ([16b2e2b](https://github.com/meyfa/eslint-config/commit/16b2e2bcfc445c7f2d3e66416cc8a578a2af4f8d))

## [5.0.0](https://github.com/meyfa/eslint-config/compare/v4.0.1...v5.0.0) (2023-09-16)


### ⚠ BREAKING CHANGES

* Add some rules from eslint-plugin-unicorn ([#116](https://github.com/meyfa/eslint-config/issues/116))

### Features

* Add some rules from eslint-plugin-unicorn ([#116](https://github.com/meyfa/eslint-config/issues/116)) ([5e3810a](https://github.com/meyfa/eslint-config/commit/5e3810aa7f6f3280f043392b620b2aa1c84a1ca1))


### Bug Fixes

* **deps:** update dependency @rushstack/eslint-patch to v1.3.3 ([#103](https://github.com/meyfa/eslint-config/issues/103)) ([c5a6e6a](https://github.com/meyfa/eslint-config/commit/c5a6e6afae414031ca19b1b110e3ff6c74d074ad))
* **deps:** update dependency @rushstack/eslint-patch to v1.4.0 ([#115](https://github.com/meyfa/eslint-config/issues/115)) ([5c7c7cf](https://github.com/meyfa/eslint-config/commit/5c7c7cf671e98f2a8e690cb6cca2ba682e3b7832))
* **deps:** update dependency eslint-plugin-import to v2.28.1 ([#100](https://github.com/meyfa/eslint-config/issues/100)) ([8f59dc5](https://github.com/meyfa/eslint-config/commit/8f59dc522b0be83657120792f4d08ad53f17cfc7))
* **deps:** update dependency eslint-plugin-n to v16.0.2 ([#105](https://github.com/meyfa/eslint-config/issues/105)) ([66828e2](https://github.com/meyfa/eslint-config/commit/66828e2da9242306cb46dffd7aed04a962d25358))
* **deps:** update dependency eslint-plugin-n to v16.1.0 ([#114](https://github.com/meyfa/eslint-config/issues/114)) ([b17111e](https://github.com/meyfa/eslint-config/commit/b17111ebaa30cf834ed5a484decd9c3c3ef49031))

## [4.0.1](https://github.com/meyfa/eslint-config/compare/v4.0.0...v4.0.1) (2023-07-23)


### Miscellaneous Chores

* Publish with provenance ([#97](https://github.com/meyfa/eslint-config/issues/97)) ([181f180](https://github.com/meyfa/eslint-config/commit/181f18049020ade5cf0f58003ac919b60baae671))

## [4.0.0](https://github.com/meyfa/eslint-config/compare/v3.0.1...v4.0.0) (2023-07-17)


### ⚠ BREAKING CHANGES

* Update eslint-config-standard-with-typescript to v36 ([#95](https://github.com/meyfa/eslint-config/issues/95))

### Features

* Update eslint-config-standard-with-typescript to v36 ([#95](https://github.com/meyfa/eslint-config/issues/95)) ([a46e623](https://github.com/meyfa/eslint-config/commit/a46e623f84b38fed48b38594ddd22f1f5718ec54))


### Bug Fixes

* **deps:** update dependency @rushstack/eslint-patch to v1.3.2 ([#86](https://github.com/meyfa/eslint-config/issues/86)) ([e7cbc0d](https://github.com/meyfa/eslint-config/commit/e7cbc0d790d7275c1f2a46686421e46998b91bc7))
* **deps:** update dependency @typescript-eslint/eslint-plugin to v5.62.0 ([#84](https://github.com/meyfa/eslint-config/issues/84)) ([534b910](https://github.com/meyfa/eslint-config/commit/534b910fa58652baf6d44e2c3d385123d960eeec))

## [3.0.1](https://github.com/meyfa/eslint-config/compare/v3.0.0...v3.0.1) (2023-04-20)


### Bug Fixes

* **deps:** update dependency @typescript-eslint/eslint-plugin to v5.59.0 ([#60](https://github.com/meyfa/eslint-config/issues/60)) ([e1f9cea](https://github.com/meyfa/eslint-config/commit/e1f9cea1d964bd5dfc75e6fe2af81387dadd2cdc))
* **deps:** update dependency eslint-plugin-import to v2.27.5 ([#64](https://github.com/meyfa/eslint-config/issues/64)) ([1c28eb9](https://github.com/meyfa/eslint-config/commit/1c28eb9aeee7d7a67b039d0c562075085cb268c1))
* **deps:** update dependency eslint-plugin-n to v15.7.0 ([#63](https://github.com/meyfa/eslint-config/issues/63)) ([0d2d099](https://github.com/meyfa/eslint-config/commit/0d2d099a35059a5e0792e9a5b8ac608c9f776865))

## [3.0.0](https://github.com/meyfa/eslint-config/compare/v2.1.2...v3.0.0) (2022-12-27)


### ⚠ BREAKING CHANGES

* **deps:** update dependency eslint-config-standard-with-typescript to v24 ([#57](https://github.com/meyfa/eslint-config/issues/57))

### Bug Fixes

* Allow extensionless imports from NPM packages ([#58](https://github.com/meyfa/eslint-config/issues/58)) ([3fa074c](https://github.com/meyfa/eslint-config/commit/3fa074c9a6379b017f8986d63cbb4d6c245a878e))
* **deps:** update dependency @typescript-eslint/eslint-plugin to v5.47.1 ([#52](https://github.com/meyfa/eslint-config/issues/52)) ([8840b27](https://github.com/meyfa/eslint-config/commit/8840b27feb9940ee3ba6750da6719736b62c0740))
* **deps:** update dependency eslint-config-standard-with-typescript to v24 ([#57](https://github.com/meyfa/eslint-config/issues/57)) ([13caa44](https://github.com/meyfa/eslint-config/commit/13caa44cc8e46255d3df489a0e33445bbccd86f7))
* **deps:** update dependency eslint-plugin-n to v15.6.0 ([#55](https://github.com/meyfa/eslint-config/issues/55)) ([6d27c40](https://github.com/meyfa/eslint-config/commit/6d27c404f1545300f35492ca0f53c8cb6441556d))

## [2.1.2](https://github.com/meyfa/eslint-config/compare/v2.1.1...v2.1.2) (2022-11-21)


### Bug Fixes

* **deps:** update dependency @typescript-eslint/eslint-plugin to v5.43.0 ([#43](https://github.com/meyfa/eslint-config/issues/43)) ([45753f0](https://github.com/meyfa/eslint-config/commit/45753f0515e56dd9e2176cc85ff70ed459be5582))
* **deps:** update dependency eslint-plugin-n to v15.5.1 ([#49](https://github.com/meyfa/eslint-config/issues/49)) ([4814c66](https://github.com/meyfa/eslint-config/commit/4814c6604a76bbc84a7c5db1a2405cf39066c498))
* **deps:** update dependency eslint-plugin-promise to v6.1.0 ([#44](https://github.com/meyfa/eslint-config/issues/44)) ([ea3e544](https://github.com/meyfa/eslint-config/commit/ea3e5444de429a1b435680158de7dede77d08d6c))
* **deps:** update dependency eslint-plugin-promise to v6.1.1 ([#47](https://github.com/meyfa/eslint-config/issues/47)) ([eaaf32b](https://github.com/meyfa/eslint-config/commit/eaaf32b054233b3874f8a5fb76a18c299239c866))

## [2.1.1](https://github.com/meyfa/eslint-config/compare/v2.1.0...v2.1.1) (2022-10-03)


### Bug Fixes

* **deps:** update dependency @rushstack/eslint-patch to v1.2.0 ([#34](https://github.com/meyfa/eslint-config/issues/34)) ([75bca30](https://github.com/meyfa/eslint-config/commit/75bca30e78d35ae5746ef30581efa9bdf8cd0603))
* **deps:** update dependency @typescript-eslint/eslint-plugin to v5.39.0 ([#36](https://github.com/meyfa/eslint-config/issues/36)) ([1e72a5a](https://github.com/meyfa/eslint-config/commit/1e72a5aa833e584503e1f176e04c528edab49ccf))
* **deps:** update dependency eslint-plugin-n to v15.3.0 ([#37](https://github.com/meyfa/eslint-config/issues/37)) ([39ddae3](https://github.com/meyfa/eslint-config/commit/39ddae321372664954db8014b7027bdc40a9375a))

## [2.1.0](https://github.com/meyfa/eslint-config/compare/v2.0.2...v2.1.0) (2022-09-14)


### Features

* Bump minor version due to updated base config ([#32](https://github.com/meyfa/eslint-config/issues/32)) ([f86eb78](https://github.com/meyfa/eslint-config/commit/f86eb78bcce94a8c59489d5d858e75451e1f581b))


### Bug Fixes

* **deps:** update dependency @typescript-eslint/eslint-plugin to v5.36.2 ([#26](https://github.com/meyfa/eslint-config/issues/26)) ([eb39d62](https://github.com/meyfa/eslint-config/commit/eb39d62b2db290b6ce21a7dda4f3575ad5ec5ee7))
* **deps:** update dependency @typescript-eslint/eslint-plugin to v5.37.0 ([#30](https://github.com/meyfa/eslint-config/issues/30)) ([2d9d2ff](https://github.com/meyfa/eslint-config/commit/2d9d2ff87c734f0201c108d60c10e318f4478b67))
* **deps:** update dependency eslint-config-standard-with-typescript to v23 ([#31](https://github.com/meyfa/eslint-config/issues/31)) ([5efa874](https://github.com/meyfa/eslint-config/commit/5efa8748f68aaa6c8cc7dbae7237f823899e3316))

## [2.0.2](https://github.com/meyfa/eslint-config/compare/v2.0.1...v2.0.2) (2022-08-27)


### Bug Fixes

* Lockfile maintenance ([#24](https://github.com/meyfa/eslint-config/issues/24)) ([8af0f98](https://github.com/meyfa/eslint-config/commit/8af0f980ec30c9eb044d6783e04e8fd3422812e7))

## [2.0.1](https://github.com/meyfa/eslint-config/compare/v2.0.0...v2.0.1) (2022-08-27)


### Bug Fixes

* **deps:** update dependency @typescript-eslint/eslint-plugin to v5.35.1 ([#15](https://github.com/meyfa/eslint-config/issues/15)) ([cd96207](https://github.com/meyfa/eslint-config/commit/cd9620788abd5d1aca14ef76ab0afa238eff6089))
* **deps:** update dependency eslint-plugin-n to v15.2.5 ([#20](https://github.com/meyfa/eslint-config/issues/20)) ([838283f](https://github.com/meyfa/eslint-config/commit/838283f3350311cf4fdcd250eaa4cea22c642cae))
* **deps:** update dependency eslint-plugin-promise to v6.0.1 ([#21](https://github.com/meyfa/eslint-config/issues/21)) ([89bc0bb](https://github.com/meyfa/eslint-config/commit/89bc0bba0585c2be231b0c9af3a725df30881c97))

## [2.0.0](https://github.com/meyfa/eslint-config/compare/v1.0.1...v2.0.0) (2022-07-06)


### ⚠ BREAKING CHANGES

* Require ESLint 8 and update other dependencies (#13)

### Features

* Require ESLint 8 and update other dependencies ([#13](https://github.com/meyfa/eslint-config/issues/13)) ([deb46fe](https://github.com/meyfa/eslint-config/commit/deb46fe47c2917cc64b38aff1fdb9d6eefaf7d9c))

## [1.0.1](https://github.com/meyfa/eslint-config/compare/v1.0.0...v1.0.1) (2022-07-04)


### Documentation

* **readme:** Add usage info ([73ba725](https://github.com/meyfa/eslint-config/commit/73ba7257c118aab2c5af07a8836efe9e2f0972d8))

## [1.0.0](https://github.com/meyfa/eslint-config/compare/v1.0.0...v1.0.0) (2022-07-04)


### Features

* Initial import of project files ([#1](https://github.com/meyfa/eslint-config/issues/1)) ([b252f2c](https://github.com/meyfa/eslint-config/commit/b252f2c45b929ed5f113c9586de0542e5ac462ee))


### Miscellaneous Chores

* **release-please:** Publish with access 'public' ([#9](https://github.com/meyfa/eslint-config/issues/9)) ([553a655](https://github.com/meyfa/eslint-config/commit/553a655123622f31612a08d71ad8c0ccefd543f9))

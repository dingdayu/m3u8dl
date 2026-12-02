# Changelog

## [0.1.8](https://github.com/dingdayu/m3u8dl/compare/v0.1.7...v0.1.8) (2026-12-02)


### Bug Fixes

* **ci:** bump golangci-lint to v2.15.0 for Go 1.27.4 export data ([#27](https://github.com/dingdayu/m3u8dl/issues/27)) ([265fcb3](https://github.com/dingdayu/m3u8dl/commit/265fcb3f94c1c293acd39a01d7a2fdfbbf7e315b))

## [0.1.7](https://github.com/dingdayu/m3u8dl/compare/v0.1.6...v0.1.7) (2026-09-02)


### Bug Fixes

* **release:** force tag creation so draft releases set a stable baseline ([ecdf823](https://github.com/dingdayu/m3u8dl/commit/ecdf823dc2b522cf19f44289da9abde8b4235192))

## [0.1.6](https://github.com/dingdayu/m3u8dl/compare/v0.1.5...v0.1.6) (2026-09-02)


### Bug Fixes

* **release:** declare RELEASE_PLEASE_PAT secret on workflow_call ([4e757c5](https://github.com/dingdayu/m3u8dl/commit/4e757c5e4e075548a07c781e0a469b652a167543))
* **release:** make release tag creation rerunnable ([a86bc1b](https://github.com/dingdayu/m3u8dl/commit/a86bc1b26c97529391ea2a88aa057b355cc59b3d))

## [0.1.5](https://github.com/dingdayu/m3u8dl/compare/v0.1.4...v0.1.5) (2026-09-01)


### Features

* add git hooks, China download guide and zh docs ([7056bc8](https://github.com/dingdayu/m3u8dl/commit/7056bc864ed33f7d0936ae54cbac20fe9af76e07))
* **http:** HTTP/2 pooling, byte-level Range resume, and --rate-limit ([#14](https://github.com/dingdayu/m3u8dl/issues/14)) ([5b12241](https://github.com/dingdayu/m3u8dl/commit/5b122410ad97b20695f1f128c47f073604200a6d))
* **skills:** add m3u8dl Agent Skill (canonical source) ([a11e434](https://github.com/dingdayu/m3u8dl/commit/a11e434f4b46e2ee177819e0fc9f80dd88b2c960))
* **skills:** add sync-skills.sh and generated .claude mirror ([27c5558](https://github.com/dingdayu/m3u8dl/commit/27c55585153b0019e07ec544de691defbbe2bf65))
* **skills:** embed skills in binary, add skills install/list ([c81108f](https://github.com/dingdayu/m3u8dl/commit/c81108f7f42e177000dc3c41d4ac958492d55c23))
* 多线程 m3u8 下载器初始提交 ([3ddd853](https://github.com/dingdayu/m3u8dl/commit/3ddd8533c2ee6ef45b55ba3fa544f3a12b778bee))


### Bug Fixes

* **ci:** checkout release commit and create tag for draft release ([668e4ad](https://github.com/dingdayu/m3u8dl/commit/668e4adaed7b9fd371f323d3d3db2f5abd9bd760))
* **ci:** drop standalone on:push from release-please workflow ([d4ac4eb](https://github.com/dingdayu/m3u8dl/commit/d4ac4ebf453a94519f57336fef54589818bdc07a))
* **ci:** grant pull-requests write permission for release-please workflow ([eeb853e](https://github.com/dingdayu/m3u8dl/commit/eeb853ea55647a1add7b775597e279958ac9985b))
* handle errors on MkdirAll and filelist write ([e3eeaa2](https://github.com/dingdayu/m3u8dl/commit/e3eeaa2a9577f54a04f6f423b03fc1293a4d2fd7))

## [0.1.4](https://github.com/dingdayu/m3u8dl/compare/v0.1.3...v0.1.4) (2026-09-01)


### Features

* add git hooks, China download guide and zh docs ([7056bc8](https://github.com/dingdayu/m3u8dl/commit/7056bc864ed33f7d0936ae54cbac20fe9af76e07))
* **http:** HTTP/2 pooling, byte-level Range resume, and --rate-limit ([#14](https://github.com/dingdayu/m3u8dl/issues/14)) ([5b12241](https://github.com/dingdayu/m3u8dl/commit/5b122410ad97b20695f1f128c47f073604200a6d))
* **skills:** add m3u8dl Agent Skill (canonical source) ([a11e434](https://github.com/dingdayu/m3u8dl/commit/a11e434f4b46e2ee177819e0fc9f80dd88b2c960))
* **skills:** add sync-skills.sh and generated .claude mirror ([27c5558](https://github.com/dingdayu/m3u8dl/commit/27c55585153b0019e07ec544de691defbbe2bf65))
* **skills:** embed skills in binary, add skills install/list ([c81108f](https://github.com/dingdayu/m3u8dl/commit/c81108f7f42e177000dc3c41d4ac958492d55c23))
* 多线程 m3u8 下载器初始提交 ([3ddd853](https://github.com/dingdayu/m3u8dl/commit/3ddd8533c2ee6ef45b55ba3fa544f3a12b778bee))


### Bug Fixes

* **ci:** drop standalone on:push from release-please workflow ([d4ac4eb](https://github.com/dingdayu/m3u8dl/commit/d4ac4ebf453a94519f57336fef54589818bdc07a))
* **ci:** grant pull-requests write permission for release-please workflow ([eeb853e](https://github.com/dingdayu/m3u8dl/commit/eeb853ea55647a1add7b775597e279958ac9985b))
* handle errors on MkdirAll and filelist write ([e3eeaa2](https://github.com/dingdayu/m3u8dl/commit/e3eeaa2a9577f54a04f6f423b03fc1293a4d2fd7))

## [0.1.3](https://github.com/dingdayu/m3u8dl/compare/v0.1.2...v0.1.3) (2026-09-01)


### Features

* add git hooks, China download guide and zh docs ([7056bc8](https://github.com/dingdayu/m3u8dl/commit/7056bc864ed33f7d0936ae54cbac20fe9af76e07))
* **http:** HTTP/2 pooling, byte-level Range resume, and --rate-limit ([#14](https://github.com/dingdayu/m3u8dl/issues/14)) ([5b12241](https://github.com/dingdayu/m3u8dl/commit/5b122410ad97b20695f1f128c47f073604200a6d))
* **skills:** add m3u8dl Agent Skill (canonical source) ([a11e434](https://github.com/dingdayu/m3u8dl/commit/a11e434f4b46e2ee177819e0fc9f80dd88b2c960))
* **skills:** add sync-skills.sh and generated .claude mirror ([27c5558](https://github.com/dingdayu/m3u8dl/commit/27c55585153b0019e07ec544de691defbbe2bf65))
* **skills:** embed skills in binary, add skills install/list ([c81108f](https://github.com/dingdayu/m3u8dl/commit/c81108f7f42e177000dc3c41d4ac958492d55c23))
* 多线程 m3u8 下载器初始提交 ([3ddd853](https://github.com/dingdayu/m3u8dl/commit/3ddd8533c2ee6ef45b55ba3fa544f3a12b778bee))


### Bug Fixes

* **ci:** grant pull-requests write permission for release-please workflow ([eeb853e](https://github.com/dingdayu/m3u8dl/commit/eeb853ea55647a1add7b775597e279958ac9985b))
* handle errors on MkdirAll and filelist write ([e3eeaa2](https://github.com/dingdayu/m3u8dl/commit/e3eeaa2a9577f54a04f6f423b03fc1293a4d2fd7))

## [0.1.2](https://github.com/dingdayu/m3u8dl/compare/v0.1.1...v0.1.2) (2026-09-01)


### Features

* add git hooks, China download guide and zh docs ([7056bc8](https://github.com/dingdayu/m3u8dl/commit/7056bc864ed33f7d0936ae54cbac20fe9af76e07))
* **http:** HTTP/2 pooling, byte-level Range resume, and --rate-limit ([#14](https://github.com/dingdayu/m3u8dl/issues/14)) ([5b12241](https://github.com/dingdayu/m3u8dl/commit/5b122410ad97b20695f1f128c47f073604200a6d))
* **skills:** add m3u8dl Agent Skill (canonical source) ([a11e434](https://github.com/dingdayu/m3u8dl/commit/a11e434f4b46e2ee177819e0fc9f80dd88b2c960))
* **skills:** add sync-skills.sh and generated .claude mirror ([27c5558](https://github.com/dingdayu/m3u8dl/commit/27c55585153b0019e07ec544de691defbbe2bf65))
* **skills:** embed skills in binary, add skills install/list ([c81108f](https://github.com/dingdayu/m3u8dl/commit/c81108f7f42e177000dc3c41d4ac958492d55c23))
* 多线程 m3u8 下载器初始提交 ([3ddd853](https://github.com/dingdayu/m3u8dl/commit/3ddd8533c2ee6ef45b55ba3fa544f3a12b778bee))


### Bug Fixes

* handle errors on MkdirAll and filelist write ([e3eeaa2](https://github.com/dingdayu/m3u8dl/commit/e3eeaa2a9577f54a04f6f423b03fc1293a4d2fd7))

# Changelog

## [0.9.0](https://github.com/JorisJonkers-dev/renovate-config/compare/v0.8.1...v0.9.0) (2026-12-11)


### Features

* let GitHub's own actions skip the soak and call github-workflows at [@v1](https://github.com/v1) ([#58](https://github.com/JorisJonkers-dev/renovate-config/issues/58)) ([904e909](https://github.com/JorisJonkers-dev/renovate-config/commit/904e909b2064f775778dc292bc567ea029294aed))
* open vulnerability fixes at once, outside the soak and the schedule ([#50](https://github.com/JorisJonkers-dev/renovate-config/issues/50)) ([6ee15ef](https://github.com/JorisJonkers-dev/renovate-config/commit/6ee15ef1c2ec0f6107d22f4d91cb8a3b05baf9d9))


### Bug Fixes

* give Renovate the proxy token for Gradle distribution downloads ([#56](https://github.com/JorisJonkers-dev/renovate-config/issues/56)) ([a268808](https://github.com/JorisJonkers-dev/renovate-config/commit/a26880811aabce247a165c36e7a93c3b4cd2d432))
* keep github-workflows at its major tag instead of pinning the release ([#62](https://github.com/JorisJonkers-dev/renovate-config/issues/62)) ([1e2d9fb](https://github.com/JorisJonkers-dev/renovate-config/commit/1e2d9fbf998fb821efd86373ac52bdbdefbb805f))
* let an update without a release timestamp through ([#54](https://github.com/JorisJonkers-dev/renovate-config/issues/54)) ([8bbf71e](https://github.com/JorisJonkers-dev/renovate-config/commit/8bbf71e6fdb1b1f91f4d499339d4e710442d34af))
* look packages up on the public registries instead of the packages proxy ([#61](https://github.com/JorisJonkers-dev/renovate-config/issues/61)) ([bbff444](https://github.com/JorisJonkers-dev/renovate-config/commit/bbff4445448724122df05e7277a38eb433519683))
* resolve npm packages from the public registry ([#53](https://github.com/JorisJonkers-dev/renovate-config/issues/53)) ([224f34e](https://github.com/JorisJonkers-dev/renovate-config/commit/224f34ebf223c7b9f9c7693413fd437cd7adcc29))
* run go mod tidy after a Go update ([#55](https://github.com/JorisJonkers-dev/renovate-config/issues/55)) ([815c211](https://github.com/JorisJonkers-dev/renovate-config/commit/815c211f0016c6ddf174bdd68fb405bcae8c92d3))

## [0.8.1](https://github.com/JorisJonkers-dev/renovate-config/compare/v0.8.0...v0.8.1) (2026-11-20)


### Bug Fixes

* **ci:** cancel superseded runs and skip label events ([#40](https://github.com/JorisJonkers-dev/renovate-config/issues/40)) ([fb46c83](https://github.com/JorisJonkers-dev/renovate-config/commit/fb46c8370140a1ecfc857bd6ce136135eec5f8cc))

## [0.8.0](https://github.com/JorisJonkers-dev/renovate-config/compare/v0.7.2...v0.8.0) (2026-11-20)


### Features

* update first-party Cargo git dependencies at once, without soak ([#42](https://github.com/JorisJonkers-dev/renovate-config/issues/42)) ([5532968](https://github.com/JorisJonkers-dev/renovate-config/commit/553296836cd17ec468eb3b93edc1ba8c267acbc4))

## [0.7.2](https://github.com/JorisJonkers-dev/renovate-config/compare/v0.7.1...v0.7.2) (2026-11-12)


### Bug Fixes

* **gradle:** hold the wrapper below 9.8 until detekt supports it ([#34](https://github.com/JorisJonkers-dev/renovate-config/issues/34)) ([3c3b54b](https://github.com/JorisJonkers-dev/renovate-config/commit/3c3b54b4ded340997c4bd9852ef22b61ece534a7))
* **hygiene:** never cancel a run of the required hygiene checks ([#39](https://github.com/JorisJonkers-dev/renovate-config/issues/39)) ([ed0ee24](https://github.com/JorisJonkers-dev/renovate-config/commit/ed0ee2413d03d30f41fc136c3e3cd8390557556d))

## [0.7.1](https://github.com/JorisJonkers-dev/renovate-config/compare/v0.7.0...v0.7.1) (2026-11-10)


### Bug Fixes

* **deps:** never pin requires-python ([#32](https://github.com/JorisJonkers-dev/renovate-config/issues/32)) ([4583771](https://github.com/JorisJonkers-dev/renovate-config/commit/4583771c831985fcbdec14fc06768e09a1b1f61c))

## [0.7.0](https://github.com/JorisJonkers-dev/renovate-config/compare/v0.6.0...v0.7.0) (2026-11-09)


### Features

* resolve package lookups and lockfiles through the package proxy ([#26](https://github.com/JorisJonkers-dev/renovate-config/issues/26)) ([edf4904](https://github.com/JorisJonkers-dev/renovate-config/commit/edf4904b0581f17268c3e970207e141ac182d319))

## [0.6.0](https://github.com/JorisJonkers-dev/renovate-config/compare/v0.5.0...v0.6.0) (2026-10-21)


### Features

* every update but a major merges itself once the required checks pass ([#22](https://github.com/JorisJonkers-dev/renovate-config/issues/22)) ([5a1aa60](https://github.com/JorisJonkers-dev/renovate-config/commit/5a1aa6097973411a0e93c5b8b4b43219cf159ea8))

## [0.5.0](https://github.com/JorisJonkers-dev/renovate-config/compare/v0.4.0...v0.5.0) (2026-10-20)


### Features

* update Nix flake inputs through Renovate, one grouped PR a week ([#19](https://github.com/JorisJonkers-dev/renovate-config/issues/19)) ([c390d9d](https://github.com/JorisJonkers-dev/renovate-config/commit/c390d9d6edb4f983b685cf4a039b6194dc84715c))


### Bug Fixes

* leave go.mod's go directive alone ([#21](https://github.com/JorisJonkers-dev/renovate-config/issues/21)) ([c0f4394](https://github.com/JorisJonkers-dev/renovate-config/commit/c0f439475413ae5ce091b73d640bc81203730adb))

## [0.4.0](https://github.com/JorisJonkers-dev/renovate-config/compare/v0.3.1...v0.4.0) (2026-09-22)


### Features

* publish first-party releases without a soak period ([#15](https://github.com/JorisJonkers-dev/renovate-config/issues/15)) ([6259f1b](https://github.com/JorisJonkers-dev/renovate-config/commit/6259f1ba76a3f250f3fc653db6b70ee4da155485))


### Bug Fixes

* stop proposing first-party npm bumps Renovate cannot complete ([#17](https://github.com/JorisJonkers-dev/renovate-config/issues/17)) ([51858f6](https://github.com/JorisJonkers-dev/renovate-config/commit/51858f67f5ec89c1b8a96347906e0a84b5a202ad))

## [0.3.1](https://github.com/JorisJonkers-dev/renovate-config/compare/v0.3.0...v0.3.1) (2026-08-27)


### Bug Fixes

* **renovate:** resolve first-party versions from tags, not GitHub Packages ([#8](https://github.com/JorisJonkers-dev/renovate-config/issues/8)) ([c1946e5](https://github.com/JorisJonkers-dev/renovate-config/commit/c1946e54360363f1d0b4151898029d461abd1d61))

## [0.3.0](https://github.com/JorisJonkers-dev/renovate-config/compare/v0.2.0...v0.3.0) (2026-06-29)


### Features

* add deploy-v2 renovate managers ([#5](https://github.com/JorisJonkers-dev/renovate-config/issues/5)) ([49a180d](https://github.com/JorisJonkers-dev/renovate-config/commit/49a180d08ca032808a227e5b4613354dd5c05319))

## [0.2.0](https://github.com/JorisJonkers-dev/renovate-config/compare/v0.1.0...v0.2.0) (2026-06-28)


### Features

* seed shared Renovate preset ([#1](https://github.com/JorisJonkers-dev/renovate-config/issues/1)) ([418f764](https://github.com/JorisJonkers-dev/renovate-config/commit/418f76487511700c0e949a1544e1b395cbc2643b))

# Changelog

## [0.2.2](https://github.com/maikbasel/changelog-x/compare/v0.2.1...v0.2.2) (2026-12-13)


### Bug Fixes

* **release:** build Apple Silicon on macos-15 ([#95](https://github.com/maikbasel/changelog-x/issues/95)) ([2c0a696](https://github.com/maikbasel/changelog-x/commit/2c0a69633c9f2b30de9f3003e950c5d5e4006d61))

## [0.2.1](https://github.com/maikbasel/changelog-x/compare/v0.2.0...v0.2.1) (2026-12-13)


### Bug Fixes

* **deps:** resolve RustSec advisories via dependency updates ([#93](https://github.com/maikbasel/changelog-x/issues/93)) ([2f1a79e](https://github.com/maikbasel/changelog-x/commit/2f1a79ea9abeba868f7943f13b36f2178d917939))

## [0.2.0](https://github.com/maikbasel/changelog-x/compare/v0.1.1...v0.2.0) (2026-07-30)


### Features

* **update:** add self update command and daily update notice ([57b04e4](https://github.com/maikbasel/changelog-x/commit/57b04e4da1dcce489509fa9df92658c21af3001f))


### Bug Fixes

* **deps:** clear quinn-proto vulnerabilities and rand unsoundness ([6baa056](https://github.com/maikbasel/changelog-x/commit/6baa056050f71a87fe09ab7906e643ef18100b82))
* **deps:** update dependencies to clear RUSTSEC advisories ([6517ea3](https://github.com/maikbasel/changelog-x/commit/6517ea337c10146513ebea49c9d05f8be098ee0d))
* **deps:** update rust crate git-conventional to v1 ([f138dfc](https://github.com/maikbasel/changelog-x/commit/f138dfc72fadb321741431146ffcdcc626e827bb))
* **deps:** update rust crate git-conventional to v1 ([0e62f6d](https://github.com/maikbasel/changelog-x/commit/0e62f6d4c750724a952336503d875f665a0a639f))
* **deps:** update rust-dependencies ([#17](https://github.com/maikbasel/changelog-x/issues/17)) ([896a9b1](https://github.com/maikbasel/changelog-x/commit/896a9b110dae5f83c1df66805a57cbc36932ab3d))
* **deps:** update time to 0.3.54 to clear RUSTSEC-2026-0009 ([6a82ea5](https://github.com/maikbasel/changelog-x/commit/6a82ea504065ce41d2dbe89c45627917a7dd44db))
* **deps:** upgrade aws-lc-sys to 0.39.0 to resolve RUSTSEC-2026-0044..0049 ([f59120e](https://github.com/maikbasel/changelog-x/commit/f59120e8df026614387c5a87f2f01923cf40a6ed))
* update vulnerable dependencies and resolve cargo-deny failures ([9fe553f](https://github.com/maikbasel/changelog-x/commit/9fe553f96820114ce7717eeb94585dd36f223f48))
* update vulnerable dependencies and resolve cargo-deny failures ([e671131](https://github.com/maikbasel/changelog-x/commit/e671131337e984609e83be34ea0c8fd2df61a095))


### Documentation

* add pre-built binary install instructions to README ([1e222f7](https://github.com/maikbasel/changelog-x/commit/1e222f74254190b2bfd9bb1ea75b855c5aad47d1))
* **readme:** add release and download badges ([b6c5cab](https://github.com/maikbasel/changelog-x/commit/b6c5cabbb165c5ee1f5214d29edf528320bbfab2))
* update README to reflect AI-first generation approach ([42f7c7a](https://github.com/maikbasel/changelog-x/commit/42f7c7a8758fcbf5122185b0f88935369a6b7872))

## [0.1.1](https://github.com/maikbasel/changelog-x/compare/v0.1.0...v0.1.1) (2026-03-15)


### Bug Fixes

* add libdbus-1-dev system dependency for Linux release builds ([ab4e997](https://github.com/maikbasel/changelog-x/commit/ab4e99749120b3bc735e82e072e24dc14c5accbb))
* **deps:** update rust crate schemars to v1 ([cb1949f](https://github.com/maikbasel/changelog-x/commit/cb1949f9768ee9b21def12b642c854c78ee6ec25))
* **deps:** update rust crate schemars to v1 ([43a828c](https://github.com/maikbasel/changelog-x/commit/43a828cbb2eef7b60f32c904b434a5fa50afb4b0))
* **deps:** update rust crate toml to v1 ([dfa20ec](https://github.com/maikbasel/changelog-x/commit/dfa20ec677b88ed225e821810ec6069327010e12))
* **deps:** update rust crate toml to v1 ([6eae2f8](https://github.com/maikbasel/changelog-x/commit/6eae2f837013c7fae2b2db1c270981e779f06434))

## 0.1.0 (2026-03-07)


### Features

* add progress pipeline UI and unreleased flag conflict tests ([efc489a](https://github.com/maikbasel/changelog-x/commit/efc489abc6aa3d57363a44b19b729012256aca76))
* **ai:** add direct changelog generation from structured git commit data ([479fef0](https://github.com/maikbasel/changelog-x/commit/479fef0927dc25bd049bf18783aab54717cf45ef))
* **ai:** add model suggestions with autocomplete to setup prompt ([21cc35c](https://github.com/maikbasel/changelog-x/commit/21cc35c423036af9acaf5d8277368db1ecf3f32f))
* **ai:** implement AI-powered changelog enhancement pipeline ([5e11a13](https://github.com/maikbasel/changelog-x/commit/5e11a1350a14994399a0e827d672b635cc7be9cf))
* **ai:** implement setup, status, and auth subcommands for AI configuration ([259c89d](https://github.com/maikbasel/changelog-x/commit/259c89de6e5d72355d012ae6e1e0c001f3b3d633))
* **ai:** improve outcome ([68a2282](https://github.com/maikbasel/changelog-x/commit/68a2282e649f6861985fec380b2723465de3ea5d))
* implement config subcommands ([2882be5](https://github.com/maikbasel/changelog-x/commit/2882be5b16f71446aa45f22c59a080158c002eb9))
* **init:** setup project skeleton ([928b16d](https://github.com/maikbasel/changelog-x/commit/928b16db9b82c36c628ce32a786d9032649c4868))


### Bug Fixes

* **ci:** downgrade GitHub Actions versions to match cargo-dist v0.30.3 ([7beb53b](https://github.com/maikbasel/changelog-x/commit/7beb53bad0de8667377bd66722f7e3186e13ee3c))
* set release-please manifest to 0.0.0 for initial release ([e395640](https://github.com/maikbasel/changelog-x/commit/e3956405a293fe2a5140edd364b69adc3b40a498))


### Dependencies

* bump the rust-dependencies group with 5 updates ([0a24b0a](https://github.com/maikbasel/changelog-x/commit/0a24b0af3aab4a556f78f41902d74f018fe8755f))


### Documentation

* add badges to readme ([8aac4ff](https://github.com/maikbasel/changelog-x/commit/8aac4ff2346a96be91f851391981afd86322518d))
* add readme ([7fd9ed5](https://github.com/maikbasel/changelog-x/commit/7fd9ed5efc09392dd2dd2cf2c16f76ce3dbe71d6))
* update readme ([a49a75b](https://github.com/maikbasel/changelog-x/commit/a49a75bb0cd1cf8564882c9841fb626a712ae631))

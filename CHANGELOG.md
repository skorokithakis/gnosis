# Changelog

## [0.5.9](https://github.com/skorokithakis/gnosis/compare/v0.5.8...v0.5.9) (2026-12-10)


### Features

* Add decision strength guidance to doctrine ([6ca0734](https://github.com/skorokithakis/gnosis/commit/6ca073447b35ca741f0cf411a8f68a9e60cb1512))

## [0.5.8](https://github.com/skorokithakis/gnosis/compare/v0.5.7...v0.5.8) (2026-11-23)


### Features

* Add gn verify and stale-entry housekeeping in gn help review ([f013c26](https://github.com/skorokithakis/gnosis/commit/f013c26550cdc6d6429a7551d82eaf3307bfd090))

## [0.5.7](https://github.com/skorokithakis/gnosis/compare/v0.5.6...v0.5.7) (2026-11-11)


### Features

* Add gn version command ([a0e7fc2](https://github.com/skorokithakis/gnosis/commit/a0e7fc24adc247d0726eb1b17c4262934167e20f))

## [0.5.6](https://github.com/skorokithakis/gnosis/compare/v0.5.5...v0.5.6) (2026-11-10)


### Bug Fixes

* Make search work for Chinese and Japanese text ([6789df9](https://github.com/skorokithakis/gnosis/commit/6789df97a58ff76eddd1328da5b51fa572b03fa8))

## [0.5.5](https://github.com/skorokithakis/gnosis/compare/v0.5.4...v0.5.5) (2026-11-02)


### Features

* Reject extra positional arguments in gn write ([692a89f](https://github.com/skorokithakis/gnosis/commit/692a89fd52f44331d50d0763dcaebd84e9ffd752))
* Tell the agent to commit the .gnosis directory ([4bf572d](https://github.com/skorokithakis/gnosis/commit/4bf572d00a32223f8d8f5fd03470b3011ce71e17))
* Union-merge gnosis entries and warn on duplicate IDs ([9959008](https://github.com/skorokithakis/gnosis/commit/9959008f2d23b805c2978a79f58180c3861bb935))


### Bug Fixes

* Keep entries sorted by ID instead of union-merging them ([9045e96](https://github.com/skorokithakis/gnosis/commit/9045e96ace02b2bcd91b1686d51eade78efcc35c))

## [0.5.4](https://github.com/skorokithakis/gnosis/compare/v0.5.3...v0.5.4) (2026-07-10)


### Features

* add author attribution to entries ([a9382b8](https://github.com/skorokithakis/gnosis/commit/a9382b81d5e03c0acf6d05672b4d4cd95931c935))
* add Windows support ([c24d99b](https://github.com/skorokithakis/gnosis/commit/c24d99b9324ced5ce5749e0a87d962f533a2375f))

## [0.5.3](https://github.com/skorokithakis/gnosis/compare/v0.5.2...v0.5.3) (2026-05-23)


### Features

* Add non-interactive mode to gn edit ([1eb0aa7](https://github.com/skorokithakis/gnosis/commit/1eb0aa7e575945154c79b65871446cffa07a1847))


### Bug Fixes

* avoid FTS5 SQL error when hyphenated terms mix with OR/AND/NOT ([ad31769](https://github.com/skorokithakis/gnosis/commit/ad317698cfc81091c4f709d73dabf95808ac3281))

## [0.5.2](https://github.com/skorokithakis/gnosis/compare/v0.5.1...v0.5.2) (2026-04-28)


### Features

* Add design note on FTS5 vs Bleve for search indexing ([2ccc56d](https://github.com/skorokithakis/gnosis/commit/2ccc56d5bb72ceeeb57f41d00b1d58a27d88532e))
* Add gn latest command ([cbe0a52](https://github.com/skorokithakis/gnosis/commit/cbe0a52c47a31354a09258210d6065ea990e78d2))
* add updated-date column to latest and search output ([e6db0ce](https://github.com/skorokithakis/gnosis/commit/e6db0ced8fb97a66b40f94409f3c326eee66231a))
* fix search result formatting for updated date ([743f576](https://github.com/skorokithakis/gnosis/commit/743f57638ad56f843a450b98c20c4e1b92a0d649))
* Update doctrine to prioritize human-provided context ([fb53422](https://github.com/skorokithakis/gnosis/commit/fb53422e29e9402306d5c4d739017ac20038eaaf))

## [0.5.1](https://github.com/skorokithakis/gnosis/compare/v0.5.0...v0.5.1) (2026-04-25)


### Features

* add terminal-aware text wrapping to show command ([378f6b9](https://github.com/skorokithakis/gnosis/commit/378f6b979182fd7e400e4b7c680db004ce73922a))
* Move flock file from repository to cache directory ([6dce548](https://github.com/skorokithakis/gnosis/commit/6dce54806f8d013740adf039cb450e24429de316))

## [0.5.0](https://github.com/skorokithakis/gnosis/compare/v0.4.0...v0.5.0) (2026-04-24)


### Features

* add Homebrew tap support to goreleaser ([8785033](https://github.com/skorokithakis/gnosis/commit/8785033f1cc6423cdd72799e15b6d4e3a3d28f08))
* Highlight search results with bold red formatting ([cf4e53f](https://github.com/skorokithakis/gnosis/commit/cf4e53f8e8320dc536ba7719bf1e20101e2c8f03))

## [0.4.0](https://github.com/skorokithakis/gnosis/compare/v0.3.0...v0.4.0) (2026-04-24)


### Features

* Add color support to terminal output ([132fa8e](https://github.com/skorokithakis/gnosis/commit/132fa8e02bddb2ca6fd5e44968ca5cda95ab3a01))
* Implement ID prefix resolution and enforce 7-char topic minimum ([c5097e7](https://github.com/skorokithakis/gnosis/commit/c5097e735fd448d0c6953bb09e7cf76b73ed4da7))
* Split gn help into granular plan and review topics ([6428d57](https://github.com/skorokithakis/gnosis/commit/6428d5719ef457cc6d63bff1e9ffab5563afa533))
* Switch release workflow to goreleaser ([dbfbf29](https://github.com/skorokithakis/gnosis/commit/dbfbf29014f8d14570db82419014d76061513bf1))

## [0.3.0](https://github.com/skorokithakis/gnosis/compare/v0.2.0...v0.3.0) (2026-04-24)


### Features

* Consolidate release binary builds into release-please workflow ([aec6011](https://github.com/skorokithakis/gnosis/commit/aec601173327320b54b75baec104dc8264f57995))
* Rename binary from gnosis to gn ([e63f53b](https://github.com/skorokithakis/gnosis/commit/e63f53b7c83dc6c06155fa8bac7974ac2f101b46))

## [0.2.0](https://github.com/skorokithakis/gnosis/compare/v0.1.0...v0.2.0) (2026-04-24)


### Features

* Close repository creation ticket and update README instructions ([be2e6ac](https://github.com/skorokithakis/gnosis/commit/be2e6acf2c25ede22a0ce25e9597ec145f282f82))

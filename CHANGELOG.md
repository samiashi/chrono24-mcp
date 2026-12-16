# Changelog

## [0.6.1](https://github.com/samiashi/chrono24-mcp/compare/v0.6.0...v0.6.1) (2026-12-16)


### Bug Fixes

* preserve seller disclosures in watch descriptions ([e6b949b](https://github.com/samiashi/chrono24-mcp/commit/e6b949b403568c64fb2c76f68c601df07c784edd))

## [0.6.0](https://github.com/samiashi/chrono24-mcp/compare/v0.5.0...v0.6.0) (2026-09-01)


### Features

* field-test optimizations - bulk dealer vetting, telemetry, challenge heartbeat, truthful currency ([8755eb4](https://github.com/samiashi/chrono24-mcp/commit/8755eb4dd8943bb1bad2713a4aa06994af9185b9))
* zero-result guidance, global deal benchmark, spread degradation, challenge backoff ([e0f03a0](https://github.com/samiashi/chrono24-mcp/commit/e0f03a057860afbba7854cda773ad14483ca32ca))


### Bug Fixes

* make progress notifications strictly monotonic per request ([df11c1c](https://github.com/samiashi/chrono24-mcp/commit/df11c1c3a28bfe35470ce2c4924089c93b6e462b))

## [0.5.0](https://github.com/samiashi/chrono24-mcp/compare/v0.4.0...v0.5.0) (2026-09-01)


### Features

* deal finding, saved searches, spread stats, portfolio valuation, prompts ([486683f](https://github.com/samiashi/chrono24-mcp/commit/486683f831ae0c87ff34b777b2c6bd6f74f26538))
* model buying guides, listing photos, watched listings, health check ([c7895f6](https://github.com/samiashi/chrono24-mcp/commit/c7895f6cd4532e40399af887043e281da3d5086d))
* structured output, dealer rating summary, richer payloads and caching ([e4230a3](https://github.com/samiashi/chrono24-mcp/commit/e4230a3950cce713c3afbe06dc43bc4a012c0cb7))


### Bug Fixes

* model-name chip labels, accessory listings, out-of-range paging, brand lookup ([beab394](https://github.com/samiashi/chrono24-mcp/commit/beab394fad4de28eba1e0e9be7ee9aa799ea462b))
* pagination, referenceNumber filter, and audit follow-ups ([53673bd](https://github.com/samiashi/chrono24-mcp/commit/53673bdd07067214c1117897d7d997d137a3b6a5))
* request serialization, browser lifecycle, UA fingerprint and parsing correctness ([6e61d42](https://github.com/samiashi/chrono24-mcp/commit/6e61d4265630d1e6a9a4c84bd428773ececa881b))


### Performance Improvements

* progress notifications, disk-cached UA and models, compact payloads ([e72fadc](https://github.com/samiashi/chrono24-mcp/commit/e72fadc6a6ee854d11361eaa911b5509b7ac9297))

## [0.4.0](https://github.com/samiashi/chrono24-mcp/compare/v0.3.0...v0.4.0) (2026-08-25)


### Features

* dealer tools, facet filters and price statistics ([c4b526b](https://github.com/samiashi/chrono24-mcp/commit/c4b526b0760e6f5a14dd2bf0c215413beaff7b50))

## [0.3.0](https://github.com/samiashi/chrono24-mcp/compare/v0.2.0...v0.3.0) (2026-08-25)


### Features

* brand/model taxonomy tools with offline fixture tests ([00ff7ce](https://github.com/samiashi/chrono24-mcp/commit/00ff7ce22bfc6ae3827290d64f2c02a905c72a3a))


### Bug Fixes

* recover from stale Chrome singleton lock after a hard kill ([f6ff9b1](https://github.com/samiashi/chrono24-mcp/commit/f6ff9b15b7138ccacb7e95ee8272926920aaa1eb))

## [0.2.0](https://github.com/samiashi/chrono24-mcp/compare/v0.1.0...v0.2.0) (2026-08-25)


### Features

* add optional limit parameter to search_listings ([f20ec55](https://github.com/samiashi/chrono24-mcp/commit/f20ec55e5539067d4367886ee79402d6dc735060))
* chrono24 MCP server v0.1.0 - search_listings, get_watch, get_watches ([896bf08](https://github.com/samiashi/chrono24-mcp/commit/896bf089ca209fa2951435b1713250168672c9e0))
* npm-ready distribution via npx - swap playwright for playwright-core ([7a7e1c8](https://github.com/samiashi/chrono24-mcp/commit/7a7e1c813fe0a39b3ebe5fc30b1e706fe2085152))

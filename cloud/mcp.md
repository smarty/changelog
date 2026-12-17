# Changelog - Smarty MCP

All notable changes to the Smarty MCP Server will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
## 1.15.0 - 2026-12-16

### ADDED
- A client can connect and list the tools with no credential. The `initialize`, `notifications/initialized`, `server/discover`, and `tools/list` methods do not require a credential. All other methods, which include every tool call, still require one.

### CHANGED
- With OAuth sign-in, the server sends the `401` sign-in challenge on the first request that needs a credential (normally the first tool call), not at connect time.
- The server limits requests that have no credential by the address of the client.
- A `GET` or `DELETE` request that has no credential gets HTTP `405` with `Allow: POST`.

## 1.14.0 - 2026-12-10

### ADDED
- `smartykey` feature for `International_Addresses` and `International_Addresses_Bulk`. The feature returns `metadata.smarty_key` and requires `geocode` to be `true`. An international SmartyKey is unique only in its country and is not compatible with the `US_*_Smartykey` tools.

### CHANGED
- Tool titles now follow one pattern, and each tool sends its title in the annotations too.
- Upgraded to latest smarty go-sdk.
- Code maintenance and upstream dependency updates.

## 1.13.1 - 2026-11-24

### FIXED
- `US_Address_Bulk` returns an empty candidates list for an address with no match.

## 1.13.0 - 2026-11-24

### ADDED
- Tool annotations on every tool.

### CHANGED
- Most clients now ask for approval before a bulk lookup.

### FIXED
- Lookups that find no results now return a response that agrees with the tool output schema.

## 1.12.0 - 2026-11-20

### ADDED
- Support for OAuth sign-in with a Smarty account. Secret-key authentication does not change.

### CHANGED
- Code maintenance and upstream dependency updates.

## 1.11.0 - 2026-11-10

### CHANGED
- Upgraded to latest smarty go-sdk.
- Code maintenance and upstream dependency updates.

## 1.10.1 - 2026-10-27

### CHANGED
- Code maintenance and upstream dependency updates

## 1.10.0 - 2026-09-23

### CHANGED
- Code maintenance and upstream dependency updates

## 1.9.0 - 2026-08-05

### CHANGED
- The server now operates statelessly: no server-side sessions or initialization handshake are required between requests.
- `server/discover` is exempt from authentication, alongside the legacy handshake methods.
- Upgraded `modelcontextprotocol/go-sdk` to v1.7.0.

## 1.8.1 - 2026-07-15

### FIXED
- Upstream Smarty API calls are now bounded by a 50-second timeout (including SDK retry sleeps), so a slow upstream call no longer holds a pooled client indefinitely.
- Invalid connection pool retry configuration is rejected at startup with an error instead of panicking; `POOL_RETRIES=0` is now accepted.

## 1.8.0 - 2026-07-13

### FIXED
- Enrichment "Not Modified" (304) responses now conform to the tool output schema and are correctly distinguished from results that changed to empty.

### CHANGED
- Updated Go toolchain to 1.26.5 and `smartystreets-go-sdk` to v1.39.0.

## 1.7.0 - 2026-06-20

### ADDED
- Business name search for `US_Business_Summary_Components`: look up business data by `business_name` plus city/state/ZIP.

### CHANGED
- Updated Go toolchain to 1.26.4 and dependencies.

## 1.6.1 - 2026-05-14

### FIXED
- Publish release artifacts to the production data GCS bucket.

## 1.6.0 - 2026-05-13

### ADDED
- `US_Address` and `US_Address_Bulk` now accept parsed address component fields in addition to freeform input.

## 1.5.0 - 2026-05-11

### ADDED
- Support for Consul service URLs.

### CHANGED
- Updated Go toolchain to 1.26.3.

## 1.4.0 - 2026-05-05

### ADDED
- `max_candidates` parameter for `US_Address` (return up to 10 candidates for partial or ambiguous input).

## 1.3.0 - 2026-05-04

### ADDED
- `match_strategy` parameter for `US_Address` and `US_Address_Bulk` (`strict`, `invalid`, or `enhanced`).

## 1.2.1 - 2026-04-17

### ADDED
- Automated release pipeline.

## 1.2.0 - 2026-04-17

### ADDED
- New business data tools: `US_Business_Summary_Smartykey`, `US_Business_Summary_Components`, and `US_Business_Detail`.

## 1.1.1 - 2026-04-14

### FIXED
- Prevent mid-request session termination.

## 1.1.0 - 2026-04-10

### ADDED
- Basic authentication middleware.

### CHANGED
- Migrated shutdown orchestration to `github.com/smarty/dominoes`.
- Added built-in panic recovery
- Updated Go toolchain and dependencies.

## 1.0.1 - 2026-04-01

### FIXED
- Track in-flight GET/SSE requests to prevent premature session expiration.

## 1.0.0 - 2026-03-31

### ADDED
- Initial release of Smarty MCP Server
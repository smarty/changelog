# [Go SDK](https://www.smarty.com/docs/sdk/go)

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.3.0] - 2026-12-03
- international-street-api
  - Added the `SmartyKey` field to candidate `Metadata`, read from `metadata.smarty_key`. Request it with `FeatureSmartyKey`, which requires `Geocode` to be `true`.
  - **Breaking:** `Lookup.Features` changed from `string` to `[]Feature`. Replace a comma-separated string with a slice of the new constants: `FeatureOccupantUse`, `FeatureGeocodeClassification`, `FeatureGeocodePrecisionEnhanced`, and `FeatureSmartyKey`.
- us-enrichment-api
  - **Breaking:** `Lookup.Features` changed from `string` to `[]Feature`. Replace `"financial"` with `[]Feature{FeatureFinancial}`.
- In both APIs, feature entries are joined with commas, surrounding whitespace is trimmed, and empty entries are skipped. The `features` parameter is omitted when no entries remain.

## [2.2.0] - 2026-10-29
- international-postal-code
  - Added `max_results` and `language` lookup parameters
  - Added `thoroughfare` candidate field
- international-street
  - Added `max_results` lookup parameter

## [2.1.0] - 2026-10-19
- us-enrichment-api
  - **Breaking:** Remove Secondary.MatchedAddress in us-enrichment-api since the API now returns it in the response
  - Added matched_address to BusinessSummaryResponse, SecondaryResponse, and SecondaryCountResponse.
  - Added root_address to SecondaryCountResponse.
  - num_of_pcs_range and num_of_pcs_total are now number_of_pcs_range and number_of_pcs_total.
  - Added SendProperty and SendPropertyWithContextAndAuth, which call /lookup/{key}/property, the path our docs now list.
  - SendPropertyPrincipal* still calls the legacy /property/principal path and is now marked deprecated.

## [2.0.2] - 2026-10-01
- international-autocomplete-api
  - Added the `Language` field to `Lookup`, with `Native` and `Latin` constants. Unset uses the country's default output language; `Native` is required for French diacritics in Canada, and `Latin` removes diacritics.
  
## [2.0.1] - 2026-09-17
Just fixing up tags.

## [2.0.0] - 2026-09-15
This is the first release on the `/v2` module path. Unlike the `2.x` tags that were folded into `1.38.0`, this release carries the `/v2` suffix in `go.mod` that Go requires for a major version, so it is installable. Upgrade with `go get github.com/smartystreets/smartystreets-go-sdk/v2` and change every import from `github.com/smartystreets/smartystreets-go-sdk/...` to `github.com/smartystreets/smartystreets-go-sdk/v2/...`.

- **Breaking:** Module path is now `github.com/smartystreets/smartystreets-go-sdk/v2`. Existing `v1` import paths keep resolving to the `1.x` releases.
- **Breaking:** Requires Go 1.27 or later.
- JSON encoding and decoding now use the standard library's `encoding/json/v2`. Struct tags were updated for the v2 rules (`omitzero` on `bool`, numeric, and pointer fields) so request bodies keep the same shape.
- The SDK has no runtime dependencies outside the standard library. `golang.org/x/net` was removed; `EnableCleartextHTTP2` and `DisableHTTP2` are implemented with `http.Transport.Protocols`.
- `WithMaxIdleConnections` now applies when `EnableCleartextHTTP2` is set. `ViaProxy` is still ignored in that mode because an h2c connection cannot traverse an HTTP proxy.
- Retry backoff jitter now sleeps a whole number of seconds from 0 to `min(attempt, 10)` inclusive; the previous range excluded the upper bound.
- Errors from building an HTTP request are returned to the caller instead of being discarded.
- us-enrichment-api
  - **Breaking:** All `Send*` methods now return `(result, error)` instead of `(error, result)`, matching Go convention. Swap the two return values at each call site.
- international-street-api
  - The `Language` field is case-insensitive. `"Latin"` and `"latin"` are both accepted and sent to the API in lowercase.
- Examples for us-street-api, us-zipcode-api, and us-extract-api note that batch requests are sent by POST and therefore require a secret key; embedded (website) keys are GET-only.
- Rewrote the README with installation, quick start, authentication, client option, batch, and error handling sections.
- `make examples` runs every example program, and each example has its own target (for example `make us-street-api-list`).

## [1.39.0] - 2026-07-08
- us-autocomplete-api
  - Added `Urbanization` field to the `Suggestion` struct, for Puerto Rico addresses.

## [1.38.0] - 2026-06-26
This release consolidates the work that was briefly tagged `2.0.0` through `2.3.0`. Those v2 tags have been removed from the remote and the changes now ship as a single minor release. The v2 tags were never installable: the module path in `go.mod` was never given the `/v2` suffix that Go's semantic import versioning requires for a major version bump, so `go get`-ing any `v2.x` would have failed and no one could have been depending on it. Note that some of the changes below are breaking relative to `1.37.0`.

- **Breaking:** 304 Not Modified responses are no longer returned as errors. They now return empty results with the updated ETag stored on the lookup's `ResponseETag` field. Callers previously using `client.IsHTTPErrorCode(err, http.StatusNotModified)` should instead check for empty results.
- **Breaking:** `Source` field on `us-autocomplete-api`, `us-autocomplete-pro-api`, and `us-reverse-geo-api` lookups changed from `string` to a typed `Source` constant. Replace string literals (e.g. `"all"`) with the provided constants (`SourceAll`, `SourcePostal`).
- Added US Autocomplete V2.
- Clients now negotiate HTTP/2 by default, falling back to HTTP/1.1 when it isn't available. Use the `DisableHTTP2` option to force HTTP/1.1.
- Added the `EnableCleartextHTTP2` option to route requests over cleartext HTTP/2 (h2c) using prior knowledge, intended for local development or a TLS-terminating proxy/sidecar in front of the API. Requires an `http://` base URL set via `CustomBaseURL`.
- API error messages from response bodies are now surfaced in error text; unknown status codes include the raw response body as a fallback.
- Added handling for HTTP 408 (Request Timeout) and 502 (Bad Gateway) status codes.
- international-street-api
  - **Breaking:** Removed `Address9`–`Address12` fields from the `Addresses` struct.
  - **Breaking:** Removed `AdministrativeAreaShort` and `AdministrativeAreaLong` fields from the `Components` struct.
  - Added `Attention`, `ShortAddressCode`, `SubBuildingLeadingType`, `SubBuildingBlock`, `SubBuildingDoor`, and `SubBuildingStaircase` fields to the `Components` struct.
- us-enrichment-api
  - Added `ResponseETag` field to `Lookup` to capture the refreshed ETag from 304 Not Modified responses.
- Added us-street-api match strategy example.

## [1.37.0] - 2026-06-08
- 429 errors sleep one time for default 10s between tries and do not infinitely retry (default 5 retries)
- international-street-api
  - Returns error when Language field provides invalid value

## [1.36.0] - 2026-05-18
- us-enrichment-api
  - **Breaking:** Removed the risk dataset (`RiskResponse`, `RiskAttributes`, `SendRisk`, and `SendRiskWithContextAndAuth`). The corresponding endpoint has been removed from the API.

## [1.35.0] - 2026-04-15
- us-enrichment-api
  - Added support for the business dataset, including example code and the new `lookup/business/{business_id}` detail view URL format.
  - Switched internal calls to use basic auth.

## [1.34.0] - 2026-04-02
- Per-request authentication now accepts a `Credential` interface instead of string parameters; `Credential.Sign` errors are propagated to callers.

## [1.33.0] - 2026-04-01
- us-street-api
  - Added `SmartyKeyEXT` field to candidate result object.

## [1.32.0] - 2026-03-12
- international-autocomplete-api
  - string -> bool for Geolocation. String value is set for the user. 

## [1.31.2] - 2026-03-10
- international-street-api
  - Added minimum requirement check for international street lookup.

## [1.31.1] - 2026-03-06
- us-street-api
  - Fixed batch mode to set default match to enhanced, include custom parameters, and not exclude defaults in request.

## [1.31.0] - 2026-03-04
- us-street-api
  - Add the new IANA time zone fields to us-street-api and the new iana-timezone feature flag

## [1.30.0] - 2026-03-03
- international-postal-code-api
  - Added thoroughfare field 

## [1.29.3] - 2026-02-05
- Add AppendedHeader option for single-value header support for headers like (User-Agent)

## [1.29.2] - 2026-02-05
- Add SendUniversalLookupWithContext to us-enrichment-api and more tests

## [1.29.1] - 2026-02-04
- Context-Aware Retry with Retry-After Header Support
  - Retry-After Header Support (429 responses)
  - Context Cancellation Support
  - backOffRateLimit constant changed from 5 to 10 seconds

## [1.29.0] - 2026-01-23
- us-street-api
  - Default match is now set to Enhanced if not explicitly set.

## [1.28.0] - 2026-01-19
- Enable all client to use BasicAuth for authentication.
- us-enrichment-api
    - Expose the financial history struct to users of the sdk.
  
## [1.27.0] - 2025-12-01
- us-enrichment-api
    - Moved financial_history to property/principal response.
- international-postal-code-api
    - Added support for International Postal Code API

## [1.26.1] - 2025-11-10
- Fixed custom comma separated query option, added tests

## [1.26.0] - 2025-10-09

- us-street-api
    - Added support for component analysis.

## [1.25.0] - 2025-10-09

- us-street-api
    - Added custom query client for adding additional custom parameters.

## [1.24.0] - 2025-10-06

- us-street-api
    - Added custom parameter option.

## [1.23.1] - 2025-09-19

- us-enrichment
  - Added features input parameter.
  - Added financial_history to property/principal data response.
- international-street
  - Added occupant_use to metadata in response.

## [1.23.0] - 2025-08-04

- us-enrichment
  - Added support for the new risk dataset.

## [1.22.0] - 2025-06-19

- us-autocomplete
  - Removed support for deprecated api (use us-autocomplete-pro)
- Removed .withLicense from examples. This is an edge case that is rarely used.

## [1.21.2] - 2025-06-13

- us-reverse-geo-api
  - Added support for Smartykey


## [1.21.1] - 2024-12-26

- Enable Smarty Key bypass to allow non-Smarty Key searches in US Enrichment API

## [1.21.0] - 2024-12-13

- Added support for the county_source input field to US Street

## [1.20.1] - 2024-11-08

- Added new output field to International Street
  - administrative_area_iso2


## [1.19.7] - 2024-10-02

- Added new fields to International Street
  - Applicable to Canada Only
    - additional_content
    - delivery_installation_type
    - delivery_installation_qualifier_name
    - route_type
    - route_number


## [1.19.6] - 2024-09-06

- Added street query parameters to the request.
- Added street query example code.


## [1.19.5] - 2024-07-17

- Added Secondary Data and Secondary Counts to US Enrichment API.


## [1.19.4] - 2024-07-03

- International Autocomplete API
  - Added two new fields to expose the administrative area long name and short (abbreviated) form:
    - administrative_area_short
    - administrative_area_long


## [1.19.3] - 2024-03-19

### Changed:

- Updated return fields of `us-enrichment` to match the corresponding live api response

## [1.19.0] - 2024-02-26

### Changed:

- Added a Universal lookup for the US Enrichment API SDK that returns a JSON byte slice for a lookup to a specific Dataset and/or Data Subset
- Added examples for using SendUniversalLookup

## [1.18.2] - 2024-01-30

### Changed:

- Updated International Autocomplete SDK example license value with correct value for v2
- Corrected host value for International Autocomplete SDK

## [1.18.1] - 2023-11-14

### Changed:

- Updated International Autocomplete SDK example license value with correct value for v2
- Corrected host value for International Autocomplete SDK


## [1.19.1] - 2024-03-01

### Changed:

- Updated US Enrichment calls to include a Universal call for all datasets and subsets.
- Added GeoReference to US Enrichment which will be release shortly.


## [1.18.0] - 2023-11-10

### Changed:

- Update International Autocomplete to v2
 - Change default endpoint of international-autocomplete-api to: "https://international-autocomplete.api.smarty.com/v2/lookup"
 - Remove `super-administrative-area` and `sub-administrative-area` fields from `Candidate`
 - Add `entries` (int) , `address_text` (string), and `address_id` (string) fields to `Candidate`
  - Add functionality to append `address_id` to URL path, not as query parameter
 - Remove `distance` , `geolocation` , `include_only_administrative_area` , `latitude` , and `longitude` fields from `Lookup`
 - Remove `international_geolocate_type`
 - In `international_autocomplete/client` `send()` function, add check to ensure i) `country` field on lookup is set and ii) `search` || `address_id` field is set
 - Update unit tests to cover behavior above

## [1.17.3] - 2023-10-30

### Changed:

- Update field in enrichment response

## [1.17.2] - 2023-10-26

### Changed:

- Added format field to us-street api.

## [v1.17.1] - 2023-10-26

### Changed:

- Reset go.mod to go 1.13

## [v1.17.0] - 2023-10-26

### Changed:

- Added US Enrichment API.

## [v1.16.3] - 2023-08-17

### Changed:

- Added "selected" field to us-autocomplete-pro-api lookup struct.

## [v1.16.1] - 2023-7-26

### Changed:

- Changed default domain for all apis to *.api.smarty.com (was *.api.smartystreets.com). This change could affect firewall rules that allowed only the previous domain name

## [1.16.0] - 2023-06-29

### Changed:

- Added smarty_key to us-street api.

## [1.15.5] - 2023-06-27

### Changed:

- Added "source" input and output fields to US Reverse Geo.


## [v1.15.4] - 2023-2-17

### Changed:

- Added match strategy to us-extract api.

## [v1.15.3] - 2023-1-23

### Changed:

- Added new fields in international-autocomplete-api results:
  - super_administrative_area, sub_administrative_area

## [v1.15.2] - 2023-1-19

### Changed:

- Added new fields in international-autocomplete-api:
  - max_results, distance, geolocation, latitude, longitude

## [v1.15.1] - 2022-11-8

### Changed:

- Added new fields in international-street:
  - administrative_area_short, administrative_area_long, level_type, level_number 

## [v1.15.0] - 2022-5-26

### Changed:

- Remove recent Option KeepTryingOnRateLimit introduced in v1.14.0 and deprecated in v1.14.5.
- Add json serialization tags to us-extract Lookup object.
- Add json serialization tag to us-zipcode Lookup.Result field.
- Update corporate name in copyright and clarify license disclaimer.

## [v1.14.11] - 2022-5-12

### Changed:

- Update handling of rate limiting and other specific 4xx http codes in RetryClient to also apply to GET requests. 

## [v1.14.10] - 2022-5-11

### Bug Fixes:

- Fixed issue for the international street client where the language field would be sent to the API in uppercase and would not be recognized.


## [v1.14.9] - 2022-05-11

### Changed:

- Incremented version.


## [v1.14.8] - 2022-05-11

### Changed:

- Catching potential panic from nil response.


## [v1.14.7] - 2022-05-10

### Changed:

- US Street examples default to us-core-cloud license.

## [v1.14.6] - 2022-04-27

### Changed:

- Enhanced retries when reading the body of a response to prevent timeouts.

## [v1.14.5] - 2022-03-26

### Changed:

- Revert timeout change from `v1.14.2` that could result in open file handle exhaustion.
- Mark option KeepTryingOnRateLimit as deprecated.

## [v1.14.4] - 2022-03-24

### Changed:

- Change handling of rate limiting and other specific 4xx http codes in RetryClient:
  - Rate limited HTTP responses (code 429) are now retried indefinitely.
  - Specific other HTTP responses (codes 400 to 422) are not retried. 
- Incremented version.

## [v1.14.3] - 2022-01-24

### Changed:

- Incremented version.

## [v1.14.2] - 2022-01-24

### Changed:

- Remove timeout in Option KeepTryingOnRateLimit.


## [v1.14.1] - 2022-01-12

### Changed:

- Incremented version.


## [v1.14.0] - 2022-01-12

### Changed:

- New option to continue calling API until caller is within bounds of their rate limit.


## [v1.13.11] - 2022-01-04

### Changed:

- Incremented version.


## [v1.13.10] - 2022-01-04

### Changed:

- Default candidates is 5 for enhanced matching.


## [v1.13.9] - 2021-12-14

### Changed:

- Code to access static credentials in US Autocomplete Pro provided in example.
- Incremented version.


## [v1.13.8] - 2021-12-06

### Changed:

- Incremented version.


## [v1.13.7] - 2021-12-06

### Changed:

- Added a DialContext as to avoid context cancelled errors.


## [v1.13.6] - 2021-11-24

### Changed:

- Incremented version.


## [v1.13.5] - 2021-11-24

### Changed:

- Fixed broken tests.


## [v1.13.4] - 2021-11-24

### Changed:

- Fixes to how filters are delimited in US Autocomplete Pro.


## [v1.13.3] - 2021-10-27

### Changed:

- Incremented version.


## [v1.13.2] - 2021-10-27

### Changed:

- Go structure fixed to properly house the new international autocomplete response body.


## [v1.13.1] - 2021-10-04

### Changed:

- Incremented version.


## [v1.13.0] - 2021-10-04

### Changed:

- Support for International Autocomplete API.


## [v1.12.1] - 2021-09-23

### Changed:

- Incremented version.


## [v1.12.0] - 2021-09-23

### Changed:

- Source field added to lookup.


## [v1.11.2] - 2021-08-20

### Changed:

- Removed autocomplete basic example.


## [v1.11.1] - 2021-07-14

### Changed:

- Incremented version.


## [v1.11.0] - 2021-07-14

### Changed:

- New match strategy "enhanced".


## [v1.10.6] - 2021-07-02

### Changed:

- Removed match_mode, renamed match_details to enhanced_match.


## [v1.10.5] - 2021-06-11

### Changed:

- US Street enhanced matching integration fields in Analysis.


## [v1.10.4] - 2021-05-24

### Changed:

- Removed logging dependency.


## [v1.10.3] - 2021-05-24

### Changed:

- License field descriptions in the examples.
- Removed clock dependency.


## [v1.10.2] - 2021-03-24

### Changed:

- In accordance with [published documentation](https://www.smarty.com/docs/cloud/authentication#htmlkeys), now using 'key' instead of 'auth-id' in query string for embedded (website) key authentication.


## [v1.10.1] - 2021-03-23

### Changed:

- n/a


## [v1.10.0] - 2021-03-23

### Changed:

- Defined new fields for us-street-api analysis object: `dpv_no_stat`
- Functionality added to handle the US Autocomplete Pro API.


## [v1.9.0] - 2021-02-19

## Changed;

- Defined new fields for us-street-api analysis object: `dpv_no_stat`


## [v1.8.1] - 2020-09-28

## Changed:

- Fixes to makefile for publishing new versions.


## [v1.8.0] - 2020-09-17

### Changed:

- Functionality added to handle the new US Reverse Geocoding API.


## [v1.6.3] - 2020-08-28

### Changed:

- Retry client now employs exponential backoff strategy complete with 'jitter'. (Fixes [Issue #17](https://github.com/smartystreets/smartystreets-go-sdk/issues/17) via [PR #18](https://github.com/smartystreets/smartystreets-go-sdk/pull/18))



## [v1.6.2] - 2020-08-25

### Bug Fixes:

- Incorporate the path of supplied `WithBaseURL` value into the http request. This allows the client to send requests to locally hosted APIs that reside behind a non-blank path. From the most recent version of the godocs:

> The address provided will be consulted for scheme, host, and path values. Any other URL components such as the query string or fragment will be ignored.


## [v1.6.1] - 2020-08-14

### Bug Fixes:

- Filter out blank values passed to `WithLicenses` function option.


## [v1.6.0] - 2020-08-13

### Changed:

- Introduced a new function option for wireup: `WithLicenses`. This option is useful when targeting specific capabilities of an API based on the subscription level. See the documentation for possible values. Most callers need not supply this flag.


## [v1.5.1] - 2020-07-30

### Changed:

- Incremented version.


## [v1.5.0] - 2020-07-30

### Changed:

- WithContext option now available for all clients.


## [v1.4.3] - 2020-06-12

### Changed:

- Latest dependencies and build instructions.


## [v1.4.2] - 2020-04-30

### Changed:

- Version is not incrementing properly.


## [v1.4.1] - 2020-04-30

### Changed:

- Incremented version.


## [v1.4.0] - 2020-04-29

### Changed:

- Option to allow caller to pass in their own http.Client.


## [v1.3.5] - 2020-03-16

### Changed:

- Latest internal testing dependencies.


## [v1.3.4] - 2019-11-26

### Changed:

- Revising build process


## [v1.3.3] - 2019-11-25

### Changed:

- Incremented version


## [v1.3.2] - 2019-11-25

### Changed:

- Comment added to clarify match strategy


## [v1.3.1] - 2019-11-25

### Changed:

- Incremented version.


## [v1.3.0] - 2019-11-25

### Changed:

- Updated tests.


## [v1.2.1] - 2019-09-25

### Changed:

- Incremented version.


## [v1.2.0] - 2019-09-25

### Changed:

- Input ID added to result in examples.


## [v1.1.0] - 2019-06-13

### Changed:

- New client builder option for disabling http2.


## [v1.0.0] - 2019-06-03

### Changed:

- Populated relevant input fields in examples.
- Moved to GoMods.
- Fixed lack of parameters in Zip query.
- Additional wireup option for website key in client builder.


## [8.3.0] - 2019-03-13

### Changed:

- Moved changelog.
- Introduced changes struct to International Street API, added RootLevel to accomodate.


## [8.2.1] - 2019-02-26

### Changed:

- Match strategy added to examples, set to invalid.
- Altered log message when running 'make publish'.


## [8.2.0] - 2019-02-07

### Changed:

- Tests for json response deserialization.
- ews_match moved from analysis to metadata.

## [8.1.6] - 2018-09-26

### Changed:

- Now running `make` targets on the host environment.

## [Earlier]

For details on earlier changes, please see the [releases listing](https://github.com/smartystreets/smartystreets-go-sdk/releases).

------------

[Unreleased]: https://github.com/smartystreets/smartystreets-go-sdk/compare/8.1.6...HEAD
[8.1.6]: https://github.com/smartystreets/smartystreets-go-sdk/compare/8.1.5...8.1.6
[Earlier]: https://github.com/smartystreets/smartystreets-go-sdk/releases

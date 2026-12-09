# [iOS SDK](https://www.smarty.com/docs/sdk/ios)

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [11.4.1] - 2026-12-09
- Fixed a crash when the API returned an empty or malformed response body. These now return `false` with an `NSError` (`ObjectInvalidTypeError`) instead of crashing.
  - us-autocomplete-api
  - us-autocomplete-pro-api
  - us-extract-api
    - A response missing `meta` or `addresses` now yields `nil` for `metadata` or `addresses` on `USExtractResult` instead of empty defaults, matching US Autocomplete Pro.

## [11.4.0] - 2026-10-29
- international-postal-code
  - Added `max_results` and `language` lookup parameters
  - Added `thoroughfare` candidate field
- international-street
  - Added `max_results` lookup parameter

## [11.3.0] - 2026-10-01
- international-autocomplete-api
  - Added `language` to `InternationalAutocompleteLookup`, typed as the new `InternationalAutocompleteLanguageMode`. Unset uses the country's default output language; `Native` is required for French diacritics in Canada, and `Latin` removes diacritics.

## [11.2.0] - 2026-07-08
- us-autocomplete-api
  - Added `urbanization` property to `USAutocompleteSuggestion`, for Puerto Rico addresses.

## [11.1.0] - 2026-06-24
- Added US Autocomplete V2

## [11.0.0] - 2026-06-23
- **Breaking:** 304 Not Modified responses are no longer returned as an `NSError` with `NotModifiedInfo` code. They now return successfully with `nil` data. Callers previously checking for `NotModifiedInfo` errors should instead check for nil/empty results.
- **Breaking:** `source` property on `USAutocompleteProLookup` and `USReverseGeoLookup` changed from `String` to the new `USAutocompleteProSource` / `USReverseGeoSource` enum type.
- international-street-api
  - **Breaking:** Removed `address9`–`address12` fields from the `InternationalStreetCandidate` and `InternationalStreetChanges` structs.
  - **Breaking:** Removed `administrativeAreaShort` and `administrativeAreaLong` fields from the `InternationalStreetComponents` struct.
  - Added `attention`, `shortAddressCode`, `subBuildingLeadingType`, `subBuildingBlock`, `subBuildingDoor`, and `subBuildingStaircase` fields to `InternationalStreetComponents`.
- Added handling for HTTP 403 (Forbidden), 408 (Request Timeout), and 502 (Bad Gateway) status codes.
- API error messages from response bodies are now surfaced in error text; unknown status codes include the raw response body as a fallback.
- us-enrichment-api
  - Added `business_name` input field to enrichment lookup for name-based business search.

## [10.2.0] - 2026-06-08
- 429 errors check Retry-After value for retry sleep time with a default of 10s.
- Updated the sdk error handling so 400, 401, 402, 403, 413, and 422 errors from the api are correctly returned.

## [10.1.1] - 2026-05-29
- international-street-api
  - Made LanguageMode init public.

## [10.1.0] - 2026-05-18
- us-enrichment-api
  - **Breaking:** Removed the risk dataset (`RiskEnrichmentLookup`, `RiskResult`, `RiskAttributes`, `RiskSerializer`, and the `sendRiskLookup` client methods). The corresponding endpoint has been removed from the API.

## [10.0.0] - 2026-04-23
- us-enrichment-api
  - Added support for the `business` dataset.
  - Added ETag round-trip support on all enrichment lookups.
  - Breaking: all `sendXxxLookup` methods now fail fast with `FieldNotSetError` when the lookup has no `smartyKey`, `street`, or `freeform` set (whitespace-only values count as unset). Previously these calls would proceed to the network with a malformed URL.

## [9.5.0] - 2026-04-01
- us-street-api
  - Added `smartyKeyExt` field to candidate result object.

## [9.4.0] - 2026-03-26
- Added `withSender()` option to `ClientBuilder`, allowing a custom HTTP sender to be used as the innermost transport while keeping the full middleware chain intact (signing, retries, status codes, headers, URL prefix, license).
- Added an error when `withSender()` is combined with `withMaxTimeout()`, `withProxy()`, or `withDebug()`, as these options only apply to the built-in HTTP transport.

## [9.3.0] - 2026-03-12
- international-autocomplete-api
  - Added `max_group_results` field to lookup (default 100).
  - Added `geolocation` field to lookup (boolean, sends "on" when true).

## [9.2.2] - 2026-03-10
- international-street-api
  - Fixed the minimum lookup requirements.

## [9.2.1] - 2026-03-09
- us-street-api
  - Always send `match` parameter in requests (previously omitted for strict).
  - Apply `match` and `candidates` defaults consistently in both single (query string) and batch (JSON) requests.

## [9.2.0] - 2026-03-04
- us-street-api
  - Added IANA timezone fields (iana_time_zone, iana_utc_offset, iana_dst) to metadata response, accessible via the "iana-timezone" feature flag.

## [9.1.0] - 2026-02-06
- Added append header functionality for headers that are not multi-value.

## [9.0.0] - 2026-01-23
- Added support for Basic Auth
- us-street-api
  - Default match is now set to Enhanced if not explicitly set.

## [8.21.1] - 2025-11-21
- us-enrichment-api
    - Moved financial_history to property/principal response.

## [8.21.0] - 2025-11-17
- international-street-api
    - Added geocode_classification metadata response

## [8.20.0] - 2025-11-08
- international-postal-code-api
    - Added support for International Postal Code API

## [8.19.0] - 2025-10-23
- us-street-api
    - Added support for component analysis.

## [8.18.0] - 2025-10-14
- us-street-api
    - Added custom query client for adding additional custom parameters.

## [8.17.2] - 2025-09-23
- us-enrichment
    - Added features input parameter.
    - Added financial_history to property/principal data response.
- international-street
    - Added occupant_use to metadata in response.
  
## [8.17.1] - 2025--8-29
- Removed debugging print statement.

## [8.17.0] - 2025-08-04
- us-enrichment-api
  - Added support for risk dataset
  - Added return of matched address data in result
  - Added secondary datast support

## [8.16.0] - 2025-06-20
- us-autocomplete
  - Removed support for deprecated api (use us-autocomplete-pro)
- Removed .withLicense from examples. This is an edge case that is rarely used.

## [8.15.0] - 2025-05-09
- Added administrative_area_iso2 to international-street.

## [8.14.0] - 2025-01-25
- us-enrichment-api
  - Added Address Search
  - Added Etag header
  - Added include and exclude parameters
- us-street-api 
  - Added county_source parameter
- Added custom parameter functionality for all APIs
- Modified example ClientBuilder statements to avoid explicitly specifying a license value
- Updated tests


## [8.13.1] - 2024-10-16
- international-street-api
  - Added new return fields additionalContent
    - deliveryInstallation
    - deliveryInstallationType
    - deliveryInstallationQualifierName
    - route
    - routeNumber
    - routeType

## [8.13.0] - 2024-09-06
- us-address-enrichment-api
  - Added GeoReference Endpoint for the US Address Enrichment API
  - Added Secondary Endpoint for the US Address Enrichment API
  - Added Secondary Count Endpoint for the US Address Enrichment API
  - Updated Enrichment Example for new endpoints and consistency with other examples

## [8.12.4] - 2024-07-03

- International Autocomplete API
  - Added two new fields to expose the administrative area long name and short (abbreviated) form:
    - administrative_area_short
    - administrative_area_long


## [8.12.3] - 2024-03-21

### Changed:

- Fixed urlPrefix bug related to retries

## [8.12.2] - 2023-11-14

### Changed:

- Updated International Autocomplete SDK example license value with correct value for v2


## [8.12.1] - 2023-11-14

### Changed:

- Updated US Autocomplete Pro SDK example to reflect correct use of Preferred City filter


## [8.12.0] - 2023-11-10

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

## [8.11.1] - 2023-10-26

### Changed:

- Added format field to us-street api.
- Changed default domain for all apis to *.api.smarty.com (was *.api.smartystreets.com). This change could affect firewall rules that allowed only the previous domain name

## [8.11.0] - 2023-07-06

### Changed:

- Added smarty_key field to us-street api.


## [8.10.22] - 2023-06-27

### Changed:

- Added "source" input and output fields to US Reverse Geo.


## [8.10.21] - 2023-02-28

### Changed:

- Added match type and example to us extract api.

## [8.10.20] - 2023-02-06

### Changed:

- Added new fields in international-autocomplete-api results:
  - super_administrative_area, sub_administrative_area

## [8.10.19] - 2023-02-01

### Changes:

- Added new fields in international-autocomplete-api:
  - distance, geolocation, latitude, longitude
- Removed objectiveC examples (no longer supporting these)
- Fixed problems with us-zipcode multiple lookups. content type for POST needed to be set to application/json
- Fixed USReverseGeoAddress state_abbreviation problem

## [8.10.18] - 2022-11-08

### Changes:

- Added new fields in international-street:
    - administrative_area_short, administrative_area_long, level_type, level_number


## [8.10.17] - 2022-09-12

### Changes:

- When a 429 error response is received, we want to surface the real error message from the server.

## [8.10.16] - 2022-07-20

### Changes:

- Fixed crash for bulk us-street-api when returning more than one candidate.

## [8.10.15] - 2022-05-10

### Changes:

- Incremented version.


## [8.10.14] - 2022-05-10

### Changes:

- US Street examples default to us-core-cloud license.


## [8.10.13] - 2022-04-20

### Changes:

- Incremented version.


## [8.10.12] - 2022-04-20

### Changes:

- Sleep for 5 seconds on 429 status code.


## [8.10.11] - 2022-04-11

### Changes:

- Incremented version.


## [8.10.10] - 2022-04-11

### Changes:

- Made fields in the US Street API public.


## [8.10.9] - 2022-03-02

### Changes:

- Incremented version.


## [8.10.8] - 2022-03-02

### Changes:

- Messages in US Street examples are more accurate pertaining to address validity.


## [8.10.7] - 2022-01-12

### Changes:

- Incremented version.


## [8.10.6] - 2022-01-12

### Changes:

- Default candidates is 5 for enhanced matching.


## [8.10.5] - 2021-12-15

### Changes:

- Incremented version.


## [8.10.4] - 2021-12-15

### Changes:

- Code to access static credentials in US Autocomplete Pro provided in example.


## [8.10.3] - 2021-11-11

### Changes:

- Removed redundant URL Encoding.


## [8.10.2] - 2021-10-21

### Changes:

- Incremented version.


## [8.10.1] - 2021-10-21

## Changes:

- Fixes to broken International Autocomplete Client tests.


## [8.10.0] - 2021-10-21

### Changes:

- Support for International Autocomplete API.


## [8.9.0] - 2021-09-23

### Changed:

- Ensuring proper URL encoding on US Autocomplete Pro requests.
- Source field added to US Autocomplete Pro lookup.


## [8.8.8] - 2021-08-20

### Changed:

- Incremented version.


## [8.8.7] - 2021-08-20

### Changed:

- Removed Autocomplete Basic example.


## [8.8.6] - 2021-07-08

### Changed:

- CodingKeys allows Analysis deserialization.


## [8.8.5] - 2021-07-07

### Changed:

- Incremented version.


## [8.8.4] - 2021-07-07

### Changed:

- Http response from the International API is properly written to output.


## [8.8.3] - 2021-07-06

### Changed:

- Incremented version.


## [8.8.2] - 2021-07-06

### Changed:

- Removed match_mode, renamed match_details to enhanced_match.


## [8.8.1] - 2021-06-11

### Changed:

- Incremented version.

## [8.8.0] - 2021-06-11

### Changed:

- US Street enhanced matching integration fields in Analysis.
- License field descriptions in the examples.


## [8.7.3] - 2021-05-07

### Changed:

- Incremented version.


## [8.7.2] - 2021-05-07

### Changed:

- Handling requests sent without internet connection.


## [8.7.1] - 2021-03-12

### Changed:

- Defined new fields for us-street-api analysis object: `dpv_no_stat`


## [8.6.5] - 2021-02-24

### Changed:

- Incremented version.


## [8.6.4] - 2021-02-24

### Changed:

- Percentage encoding is extended to all urlHostAllowed special characters.


## [8.6.3] - 2020-11-20

### Changed:

- License parameter is decoded from the US Reverse Geocoding API response.


## [8.6.1] - 2020-10-23

### Changed:

- Functionality added to handle the new US Reverse Geocoding API.


## [8.5.1] - 2020-09-08

### Changed:

- User can now specify the license to be used.


## [8.4.3] - 2020-07-30

### Changed:

- Fixed Makefile


## [8.4.2] - 2020-07-30

### Changed:

- Fixed support for Swift Package Manager


## [8.4.1] - 2019-12-10

### Changed:

- Changes in Makefile to compile
- US-Autocomplete-Pro API added
- Comments in examples clarify match strategy


## [8.4.0] - 2019-10-07

### Changed:

- Contrained cd operations in Makefile
- Renamed directories
- Added paths to fix Package targets
- UI Samples added in Objective-C and Swift
- Only Shared Credentials allowed for appropriate use of sdk
- Objective-C samples included


## [8.3.3] - 2019-07-10

### Changed:

- Sender tools made public.
- Sender has more flexibility with nil returns.


## [8.3.2] - 2019-07-10

### Changed:

- Additional input fields in examples.


## [8.3.1] - 2019-07-10

### Changed:

- Incremented version.


## [8.3.0] - 2019-07-10

### Changed:

- Objective C examples created.


## [8.2.1] - 2019-07-10

### Changed:

- Incremented version.


## [8.2.0] - 2019-07-10

### Changed:

- Separated executables from library.

## [8.1.1] - 2019-07-10

### Changed:

- Incremented version.


## [8.1.0] - 2019-08-05

### Changed:

- Accept gzip encoded requests.


## [8.0.0] - 2019-07-01

### Changed:

- Library changed from Objective C to Swift.


## [7.7.3] - 2019-03-15

### Changed:

- Incremented version.


## [7.7.2] - 2019-03-15

### Changed:

- Incremented version.


## [7.7.1] - 2019-03-14

### Changed:

- Incremented version.


## [7.7.0] - 2019-03-14

### Changed:

- Changes field added to Analysis object. (Rootlevel added to accomodate)
- Changelog moved to separate repository.
- Match=invalid added to example.


## [7.6.7] - 2019-02-26

### Changed:

- Incremented version.


## [7.6.6] - 2019-02-26

### Changed:

- Incremented version.


## [7.6.5] - 2019-02-26

### Changed:

- Incremented version.


## [7.6.4] - 2019-02-26

### Changed:

- Incremented version.


## [7.6.3] - 2019-02-26

### Changed:

- Incremented version.


## [7.6.2] - 2019-02-26

### Changed:

- Incremented version.


## [7.6.1] - 2019-02-26

### Changed:

- Incremented version.


## [7.6.0] - 2019-02-26

### Changed:

- Deprecated EWS Match.
- Moved EWS Match to Metadata.


## [7.5.4] - 2018-09-24

### Changed:

- Now running `make` targets on the host environment.

## [Earlier]

For details on earlier changes, please see the [releases listing](https://github.com/smartystreets/smartystreets-ios-sdk/releases).

------------

[Unreleased]: https://github.com/smartystreets/smartystreets-ios-sdk/compare/7.5.4...HEAD
[7.5.4]: https://github.com/smartystreets/smartystreets-ios-sdk/compare/7.5.3...7.5.4
[Earlier]: https://github.com/smartystreets/smartystreets-ios-sdk/releases

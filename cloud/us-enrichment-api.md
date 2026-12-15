# Changelog - [US Enrichment API](https://www.smarty.com/docs/cloud/us-enrichment-api)

All notable changes to the US Enrichment API will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 1.5.51 - 2026-12-15
CHANGES:
- Improved the format of business operating hours. Hours in 24-hour time now convert correctly to AM/PM, and invalid hours keep their original source value.

## 1.5.50 - 2026-11-09
CHANGES:- Updated property, geo-reference, secondary data to 2026.11.A.
        - Added some new exterior building material codes in exterior_walls field for more granular detail.

## 1.5.46 - 2026-10-14
CHANGES:- Updated property, geo-reference, secondary data to 2026.10.A.

## 1.5.46 - 2026-09-22
CHANGES:
- Normal code maintenance.

## 1.5.45 - 2026-09-21
CHANGES:
- To be deployed throughout the day.
- Updated business data to 2026.09.A.

## 1.5.43 - 2026-09-08
CHANGES:
- To be deployed throughout the day.
- Updated property, geo-reference, secondary data to 2026.09.A.
- Added the root_address to the secondary/count response.

## 1.5.41 - 2026-08-06
CHANGES:
- To be deployed throughout the day.
- Fixed an issue to prevent 1900-01-01 from being returned as a date.

## 1.5.39 - 2026-07-07
CHANGES:
- Updated property, geo-reference, secondary data to 2026.07.A.
- Normal code maintenance.

## 1.5.38 - 2026-06-08
CHANGES:
- Updated property, geo-reference, secondary data to 2026.06.A.
- Normal code maintenance.

## 1.5.37 - 2026-06-02
CHANGES:
- Updated business data to 2026.05.B. This encodes holding_id, hq_id, and sub_hq_id so you can use those to query other businesses.
- Normal code maintenance.

## 1.5.36 - 2026-05-15
CHANGES:
- Normal code maintenance.

## 1.5.33 - 2026-05-11
CHANGES:
- Normal code maintenance.

## 1.5.32 - 2026-04-29
CHANGES:
- Changed business summary search so it will not consume a lookup.

## 1.5.29 - 2026-04-23
CHANGES:
- New April Business data 2026.04.F
- Fixed malformed business data addresses for PO Boxes, HC, RR, and PSC. 
- Changed two field names in business data (num_of_pcs_total to number_of_pcs_total, num_of_pcs_range to number_of_pcs_range).


## 1.5.25 - 2026-04-21

CHANGES:
- Fixed issue where some census_tract codes would not be in the 6 digit format.


## 1.5.20 - 2026-04-15

CHANGES:
- Enabled include/exclude parameters to Business data queries.


## 1.5.15 - 2026-04-10

CHANGES:
- New April data 2026.04.A
- Added a new dataset: Business data.


## 1.5.10 - 2026-02-13

CHANGES:
- Fixed an issue with the secondary/count subset not returning the correct value for lookups consumed.


## 1.5.8 - 2025-12-09

CHANGES:
- Normal maintenance
- New data


## 1.5.5 - 2025-11-24

CHANGES:
- Removed the property/financial endpoint. This functionality has been merged into property/principal when using the features=financial feature flag.


## 1.5.1 - 2025-10-22

CHANGES:
- Fixed a small issue that would not affect API results.


## 1.5.0 - 2025-10-21

CHANGES:
- Updated Secondary and Geo-Reference data
- Improved sorting of secondaries.


## 1.4.3 - 2025-09-19

CHANGES:
- Property data with the principal data subset (`property/principal`) with now return `financial_history` data when the feature is requested. This is done by using the new `features` input parameter with a value of `financial`.
  - Example: `features=financial`
  - This feature will work with all current plans.


## 1.4.2 - 2025-09-09

CHANGES:
- Normal code maintenance.
- When requesting `property/financial`, if there is no financial history data available, the format of the `financial_history` field has been changed.
  - Was: `"financial_history": [{}],`
  - Now: `"financial_history": [],`


## 1.3.9 - 2025-08-07

CHANGES:
- Normal code maintenance.


## 1.3.7 - 2025-07-30

CHANGES:
- Released the risk dataset.
- Normal code maintenance.


## 1.3.6 - 2025-06-09

CHANGES:
- June data release of Property and Secondary data


## 1.3.6 - 2025-06-05

CHANGES:
- June data release of GeoReference data
- Normal code maintenance.


## 1.2.38 - 2025-04-07

CHANGES:
- April data release
- Normal code maintenance.


## 1.2.36 - 2025-02-27

CHANGES:
- Resolved spurious 500 errors when performing an address search.


## 1.2.33 - 2025-01-07

CHANGES:
- Normal code maintenance.


## 1.2.31 - 2024-12-12

CHANGES:
- Introducing geo-reference vintage census data subsets.
  - Get current census data: geo-reference
  - Get 2010 census data:    geo-reference/2010
  - Get 2020 census data:    geo-reference/2020
  - A new output field has been added to show the census version date:
    - Example: "data_set_version": "census-2024"


## 1.2.11 - 2024-10-09

CHANGES:
- Normal code maintenance.


## 1.2.10 - 2024-09-27

CHANGES:
- Fixed an issue where getting secondary counts would use more than one lookup.


## 1.2.4 - 2024-09-09

CHANGES:
- Normal code maintenance.


## 1.2.1 - 2024-09-03

CHANGES:
- Added an internal feature that allows filtering of sensitive data.


## 1.2.0 - 2024-08-17

CHANGES:
- Added ability to perform queries by address in addition to SmartyKey. The capability requires a specific subscription.


## 1.1.6 - 2024-08-13

CHANGES:
- Code maintenance that does not affect results.


## 1.1.1 - 2024-05-14

CHANGES:
- Prepare for a new dataset to be launched soon.


## 1.0.29 - 2024-03-13

CHANGES:
- Fixed casing where letters follow numbers in the same word.
- Updated data. See: us-enrichment-data.md


## 1.0.27 - 2024-02-20

CHANGES:
- Added new GeoReference data set.
- Updated data. See: us-enrichment-data.md


## 1.0.25 - 2024-01-26

CHANGES:
- Added the ETag feature that allows you to query with the previous ETag value (returned with each query) to see if any data in the record was updated. If an ETag value is provided and the data has not been updated, you are not charged for the lookup. See the documentation for details.
- Updated data.


## 1.0.14 - 2024-01-11

CHANGES:
- Added a feature that allows attribute groups to be used to narrow the list of returned attributes. The documentation for this feature will be released Mon Jan 15.


## 1.0.8 - 2023-11-3

CHANGES:
- Added field "document_type_description" to help clarify financial data.
- Better standardized casing for many fields.
- Updated a few fields for clarity.

## 1.0.4 - 2023-10-25

CHANGES:
- Hide zero value fields when not providing value.
- Updated a few fields for clarity.

BUG FIXES:
- Fixed an issue where a few fields were not populating data.

## 1.0.1 - 2023-09-29
- Initial release of API
- Property Data with Principal and Financial data.

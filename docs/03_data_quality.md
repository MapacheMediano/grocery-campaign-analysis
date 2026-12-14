# Data Quality Report

## 1. Duplicates
- **coupon:** 5,164 duplicate rows (about 4%). The same coupon, product and campaign appear twice. They will be removed in the cleaning phase, so they don't inflate product counts per campaign.

## 2. Hidden missing values
Some missing values are written as text (for example "Unknown" or "NO COMMODITY DESCRIPTION"), so `isna()` doesn't find them.

- **Columns we don't use** (CURR_SIZE_OF_PRODUCT, MARITAL_STATUS_CODE, HOMEOWNER_DESC): they have many missing values, but they don't affect our analysis.

- **KID_CATEGORY_DESC:** About 70% of the values say "None/Unknown". Because they are written as words instead of empty cells, Python reads them as real information. This number is misleading, because it mixes two different things: "None" (no kids) and "Unknown" (we don't know). Using HH_COMP_DESC, we found that 494 of these households have no kids, and only 64 households (8%) are really unknown. In the cleaning phase, we will create a new column `has_kids` that combines both columns.
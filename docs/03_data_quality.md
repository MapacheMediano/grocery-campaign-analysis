# Data Quality Report

## 1. Duplicates
- **coupon:** 5,164 duplicate rows (about 4%). The same coupon, product and campaign appear twice. They will be removed in the cleaning phase, so they don't inflate product counts per campaign.

## 2. Hidden missing values
Some missing values are written as text (for example "Unknown" or "NO COMMODITY DESCRIPTION"), so `isna()` doesn't find them.

- **Columns we don't use** (CURR_SIZE_OF_PRODUCT, MARITAL_STATUS_CODE, HOMEOWNER_DESC): they have many missing values, but they don't affect our analysis.

- **KID_CATEGORY_DESC:** About 70% of the values say "None/Unknown". Because they are written as words instead of empty cells, Python reads them as real information. This number is misleading, because it mixes two different things: "None" (no kids) and "Unknown" (we don't know). Using HH_COMP_DESC, we found that 494 of these households have no kids, and only 64 households (8%) are really unknown. In the cleaning phase, we will create a new column `has_kids` that combines both columns.

## 3. Strange values in transaction_data
- **Very large quantities:** The biggest QUANTITY values (up to 89,638) are in KIOSK-GAS (the gas station) and MISC SALES TRAN. For these products, QUANTITY isn't the number of items. Our metrics use SALES_VALUE and BASKET_ID, not QUANTITY. Gas and miscellaneous transactions will be excluded from the spend analysis, because coupon campaigns don't affect them.
- **Positive discounts:** 36 rows have RETAIL_DISC > 0, which is probably an error. They are too few to change the results.
- **$0 sales:**  18,850 rows (0.7%) have a SALES_VALUE of 0. They are probably free items, like promotional products or "buy one, get one free" offers. We will keep them, because they add $0 to total spend and don't change the results. Many of these rows (7,839) belong to products with an empty DEPARTMENT, another hidden missing value.
- **Time range:** DAY goes from 1 to 711 and WEEK_NO from 1 to 102, about 2 years of data, as expected.


## 4. Campaign overview
- **3 campaign types with different designs:** TypeA has 5 large campaigns (about 796 households each), TypeB has 19 small campaigns (about 140 households each), and TypeC has 6 long campaigns (about 74 days, about 96 households each). Because of these differences, campaign types will be compared per campaign and per household, not by total sales.
- **Baseline period:** The first campaign starts on day 224. The first 223 days have no campaigns, so they show how much customers spend normally. This period will be used as the "before" in the spend lift.
- **Incomplete last campaign:** The last campaign ends on day 719, but the transaction data ends on day 711. We can't see the last 8 days of that campaign, so it will only be measured until day 711.


## 5. Cleaning summary
| Problem | Action | Result |
|---|---|---|
| Duplicate coupons | Removed with `drop_duplicates()` | 124,548 → 119,384 rows |
| Gas and misc transactions | Excluded KIOSK-GAS and MISC SALES TRAN | 2,595,732 → 2,567,623 rows (about 1% removed) |
| "None/Unknown" in KID_CATEGORY_DESC | New column `has_kids` using HH_COMP_DESC | Yes: 243, No: 494, Unknown: 64 |

Clean tables are saved in `data/processed/`. The raw files were not modified.
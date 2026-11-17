# Data Map

| Table | One row represents | Connects to other tables through |
|---|---|---|
| transaction_data | One product bought in one shopping trip (basket) | household_key, PRODUCT_ID, STORE_ID, WEEK_NO |
| product | One product in the store catalog | PRODUCT_ID |
| hh_demographic |One row = One hose hold's profile | household_key |
| campaign_desc |One row represents a campaign when starts and when ends|DESCRIPTION, CAMPAIGN |
| campaign_table |One row = One household that recieved one campaign  |DESCRIPTION, household_key, CAMPAIGN |
| coupon |One row = One coupon valid for one product, in one campaign |CAMPAIGN, PRODUCT_ID, COUPON_UPC |
| coupon_redempt |One row = one coupon used by one household on one day |household_key, CAMPAIGN, DAY, COUPON_UPC |
| causal_data |One row = one product in one storage in one week | PRODUCT_ID, STORE_ID, WEEK_NO |

## Limitations 
- **Demographics are incomplete:** We only have demographic data for 801 of about 2,500 households (around 32%). The rest are unknown, probably because those customers didn’t answer the survey. Because of this, any conclusions about demographics (for example, “families with kids buy more”) are based on a smaller group that may not represent all customers.
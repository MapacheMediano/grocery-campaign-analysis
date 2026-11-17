# Project Planning

## Context
The client is a US grocery retailer with many stores. Its marketing team sends campaigns and coupons to customers. Before investing more money in marketing, the team needs to know whether campaigns actually increase sales, which of the three campaign types (A, B or C) works best, and which customers should receive them.
## Objective
Analyze two years of transactions from about 2,500 households, plus campaign and coupon data, to measure whether campaigns increase customer spending and which campaign types work best, and recommend how to target future campaigns.
## Business Questions
## Business Questions

### 1. Do campaigns work?
- Do households spend more during a campaign than before it started?
- Do households that redeem coupons spend more than households that don't?

### 2. Which campaign type works best?
- Which campaign type (A, B or C) has the highest coupon redemption rate?
- Which campaign type generates the biggest increase in sales?

### 3. Which customers should receive campaigns?
- Do households with kids redeem more coupons than households without kids?
- Do older households or higher-income households respond better to campaigns?

# Success Metrics
## Success Metrics

| Metric | Definition | Answers |
|---|---|---|
| Spend lift | % change in average weekly spend per household, before vs. during a campaign | Q1, Q4 |
| Visit frequency | Average number of baskets (store visits) per household per week | Q1 |
| Redemption rate | % of households that received a campaign and used at least one coupon | Q2, Q3, Q5, Q6 |

Metrics will be broken down by campaign type (A, B, C) and by demographics (age, income, kids).

## Scope and Limitations
- **Demographics are incomplete:** We only have demographic data for 801 of about 2,500 households (around 32%). The rest are unknown, probably because those customers didn’t answer the survey. Because of this, any conclusions about demographics (for example, “families with kids buy more”) are based on a smaller group that may not represent all customers.
- - **Campaigns were not randomly assigned:** The retailer chose which households received each campaign, probably its best customers. So if those households spend more, it may be because they were already good customers, not because of the campaign. Our results will show relationships, not proof of cause and effect.
# TechHeaven dataset

TechHeaven is a fictional electronics retailer. Every customer, order and review is synthetic and comes from the scripts in `database/seeders/`. No client data is involved.

## Version

| | |
|---|---|
| Version | 4 July 2026, commit `a275047` |
| Files | `data/`, in JSON |
| Orders dated | 8 January 2025 to 29 June 2026 |
| Software | Bagisto 2.4.7 |
| Licence | MIT |

Use the files in `data/` when you need results that others can repeat. A store you seed yourself has different dates.

## Records

| File | Records | Notes |
|---|---|---|
| `data/catalog/products.json` | 291 | 43 brands in 15 top-level categories |
| `data/transactions/orders.json` | 5,000 | 3,750 completed, 500 processing, 500 cancelled, 250 pending. 1,000 customers |
| `data/transactions/order_items.json` | 15,000 | Order lines |
| `data/reviews/reviews.json` | 5,000 | 59 different comments |
| `data/knowledge_base/policies.json` | 9 | Store policies |
| `data/knowledge_base/faq.json` | 8 | Questions and answers |
| `data/knowledge_base/guides.json` | 2 | Buying guides |

## How it was made

- **Products** use the names and brands of real products. SKUs, prices, stock levels and descriptions were written for this platform. Specifications have not been checked against the manufacturers.
- **Orders** come from fixed formulas in `OrderSeeder.php`. No random numbers are used. Customers take turns, and basket sizes run from one to five in rotation.
- **Baskets** follow rules in the same file. For example, a basket that starts with a gaming laptop can gain a gaming mouse.
- **Reviews** take a star rating from a fixed mix (45% five stars, 30% four, 15% three, 7% two, 3% one) and a comment from a list for that rating.
- **Dates** count back from the day the scripts run.

## What it cannot show

- **Loyalty, repeat buying or churn.** Every customer has exactly five orders and five reviews.
- **What people buy together.** A model that finds a pattern has found the rules in the script.
- **Seasonal demand.** The script adds a holiday season. In these files the peak falls in October and November 2025.
- **How accurate a sentiment model is.** Comments were chosen to match their rating, and 59 comments repeat across 5,000 reviews.

Use public data from real customers when you need to test accuracy. The [playbooks](https://github.com/Nub-Labs/playbooks) do this with the UCI Online Retail datasets.

## Known gaps

- The knowledge base export removed tables from four policy sections, so some details are missing from the text.
- The return and refund policies disagree about opened items.
- `make export` writes CSV files without a header row, and commas inside text are not quoted. The JSON files do not have this problem.

# CPG Revenue Growth Command Center (Trade Optimization Simulation)

Built a revenue growth and trade optimization “command center” using Dominick’s retail scanner data plus synthetic commercial modeling to evaluate promotion mechanics, channel ROI, SKU promo dependency, and trade reallocation impact.

## Key Results (Base → Optimized)
- **Revenue:** $6.77M → $7.00M (**+3.3%**)
- **Trade Spend:** $449K → $391K (**-13.0%**)
- **Net Profit:** $2.10M → $2.24M (**+6.7%**)

## What’s in this repo
- **Slides:** `slides/CPG_Revenue_Growth_Command_Center.pdf`
- **Excel command center:** `outputs/Kinder_Revenue_Growth_Command_Center.xlsx`
- **Notebook (end-to-end model):** `notebooks/Revenue_Growth_Command_Center_Clean.ipynb`

## Methods (high level)
- Built an 18-SKU portfolio from top-volume UPCs
- Simulated 3 channels (Mass, Club, Natural) via store segmentation
- Modeled promo mechanics (TPR, Feature, Display), trade spend, and margins
- Added portfolio realism via **35% cannibalization within SKU tiers**
- Ran a trade reallocation scenario to improve portfolio efficiency

## Assumptions (summary)
- Trade rates: TPR 15%, Feature 20%, Display 25%
- Cannibalization: 35% within SKU tier (store-week level)
- Scenario: Natural trade -30%, Feature -20%, Mass Display intensity +20%

## Data
Dominick’s Finer Foods (DFF) scanner dataset (academic use). Raw files are not included due to size.
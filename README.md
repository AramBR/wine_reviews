# Wine Reviews EDA

Project for the data analysis course. I used the wine reviews dataset from Kaggle: https://www.kaggle.com/datasets/zynicide/wine-reviews

It has around 130k wine reviews from Wine Enthusiast magazine, 13 columns. There's numeric stuff (points, price), categorical stuff (country, variety, taster, winery...) and some text (description, title).

## What I did

**EDA**
- checked missing values and why they're missing
- checked for duplicates
- looked at the points and price distributions
- price vs points, points by country / variety / taster
- review length vs points

**Cleaning**
- removed duplicates (9,983 rows, which is a lot)
- dropped taster_twitter_handle because it's basically the same as taster_name
- dropped region_2 because it's 61% empty and only exists for US wines anyway
- dropped the ~60 rows with no country or variety
- filled missing prices with the median price for the same country + variety
- filled the other missing values with "Unknown", "No designation", etc.
- didn't remove price outliers since they're real expensive wines, used log price instead

After cleaning: 119,928 rows, no missing values.

**Feature engineering**
Made 21 new features, for example:
- vintage year from the title + wine age
- review length
- quality and price categories
- points per dollar
- wine color (red/white/rosé/sparkling)
- critic-adjusted score
- some keyword flags (oak, cherry, etc.)

## Findings
- more expensive wines get higher scores, but not always (correlation 0.61)
- Austria and Germany have the highest scores, Portugal is the best value for the price
- some critics just give higher scores than others, and Spain goes from 10th to 3rd place when you adjust for that
- red wines score the highest and rosé the lowest
- longer reviews = higher scores, and if a review says "simple" the wine usually scored lower
- wine age doesn't really matter

## How to run
```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook wine_reviews_eda.ipynb
```

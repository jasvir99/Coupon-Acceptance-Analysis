# Will the Customer Accept the Coupon?

An exploratory analysis of a driving-coupon survey: which drivers accept a coupon once it reaches their phone?

**Notebook:** [prompt.ipynb](prompt.ipynb)

## Data
The data comes from the UCI Machine Learning repository (an Amazon Mechanical Turk survey of 12,684 driving scenarios, saved in `data/coupons.csv`). Each row describes the driver (age, income, how often they visit bars, coffee houses and restaurants), the situation (destination, weather, time of day, passenger) and the coupon (type and expiration). The target `Y` is 1 if the driver would accept the coupon and 0 if not.

## Summary of findings
Overall, 57% of coupons were accepted. I looked closely at two coupon groups.

**Bar coupons (41% accepted)**
- Drivers who already go to a bar at least once a month accepted 69% of the time, compared with 29% for those who go less (p < 0.001).
- Regular bar-goers under 30 accepted 72% of the time.
- Eating out often at cheap restaurants did not help (46%), so the habit has to match the coupon.

**Coffee house coupons (50% accepted)**
- Regular coffee house visitors accepted 66% of the time, compared with 35% for everyone else; people who never go accepted only 19%.
- Coupons delivered at 10AM were accepted 64% of the time, compared with 41% at 6PM.
- A one-day coupon (58%) beat a 2-hour coupon (43%), and having friends or a partner in the car raised acceptance (57-60% vs. 44% alone).

**Recommendations:** target coupons at customers who already visit that kind of business, send coffee coupons in the morning, use longer expiration windows, and test these changes with an A/B experiment.

These are stated answers in survey scenarios, so the results show association, not cause. Some cutoffs (for example "more than once a month" or "under 30") can only be approximated from the grouped survey categories, and the survey may contain repeated answers from the same people, so the p-values are a rough guide.

## Missing data
The `car` column was dropped because 99% of its values are missing. The five frequency columns (`Bar`, `CoffeeHouse`, `CarryAway`, `RestaurantLessThan20`, `Restaurant20To50`) each miss 1-2% of rows, so those rows are kept and only left out of analyses that use the missing column.

## Run it yourself
```
pip install pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook prompt.ipynb
```

# criteo-ad-campaign-optimization-for-burritosonline
Data analysis and ad spend optimization strategy for Criteo campaigns for BurritosOnline using DuckDB (SQL) and Python.


3 suggested optimizations :-> 

1) Stop bidding on the "Unknown" placement and lower the bids for the 'mno' placement for "High" engagement users. Right now, the algorithm is paying too much for these clicks. For "Unknown", we are paying $0.55 per click but only making $0.05. Also, the 'mno' placement caused an $11.2k loss.

Expected Impact: Pausing these will immediately save us over $12,000 in wasted spend. This one step is enough to fix the net loss we saw in June and make the overall campaign profitable again.

2) Move the ad budget from Campaign 3 to Campaigns 1 and 2. Campaign 3 is performing poorly. It costs the most to get a customer (CPA is $1.51) and brings in the lowest number of sales.

Expected Impact: If we shift Campaign 3's $7,400 budget to Campaign 2 (which has a huge 51% profit margin), we will directly add about $3,700 in extra profit for Criteo. Putting the remaining budget in Campaign 1 keeps the client happy because it drives massive sales volume.

3) Pause banner sizes that are losing money and focus on the '240 x 400' size. Our analysis showed that sizes like '468 x 60' have a negative ROI. On the other hand, the '240 x 400' banner is our star performer, driving over 269k conversions with a great 24.2% conversion rate.

Expected Impact: By stopping the bad banners, we stop paying for empty clicks. If we spend that saved money on the '240 x 400' banners, we will drive thousands of extra conversions without needing to increase our overall ad spend.

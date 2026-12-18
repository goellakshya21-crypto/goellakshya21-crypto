# Lakshya Goel

I'm a **Data Analyst Intern at Moon Beverages**, where I build dashboards. I also build AI workflows and study how people use products. I'm looking for internships in data science, analytics, and applied AI.

## Selected projects

### [Lost & Fund](https://github.com/goellakshya21-crypto/lost-n-fund) · Customer retention

When a regular stops paying at a shop, did they switch shops, change payment apps, or just miss a visit? I built a pipeline that estimates the risk of losing a customer, looks for a likely explanation, and decides when to offer cashback.

On a later period of **synthetic payment data**, the gradient boosting model scored **0.755 ROC AUC** against **0.730** for logistic regression. A separate experiment compares customers who received offers with a holdout group. The simulated sample was too small to establish a reliable increase in return visits.

[Try the demo](https://lost-n-fund.vercel.app/) · [View the pitch](https://lost-n-fund.vercel.app/pitch) · [Inspect the model](https://github.com/goellakshya21-crypto/lost-n-fund/blob/main/lost_n_fund/model.py)

### [Tally MCP](https://github.com/goellakshya21-crypto/RTY-Hackathon_Tally/tree/portfolio) · AI for accounting

“Which customers owe us the most?” I built a Python server that gives an AI assistant **10 tools** to query TallyPrime and turn its XML responses into readable tables. It handles debit and credit signs, Indian currency formatting, and financial reports that include stock adjustments.

I added a mock Tally service so the [offline tests](https://github.com/goellakshya21-crypto/RTY-Hackathon_Tally/blob/main/tally-mcp/test_offline.py) can check report totals without a live company file. This was my submission to the Masters' Union buildathon.

### [Developer Personas](https://github.com/goellakshya21-crypto/developer-personas-unsupervised-ml) · Unsupervised learning

Our team grouped **6,255 file changes into 373 commits** so a single large change wouldn't count as dozens of separate coding sessions. We used K-means to identify four commit patterns, compared clustering with and without PCA, and visualized how three developers split their work across those patterns.

[Explore the cluster comparison](https://github.com/goellakshya21-crypto/developer-personas-unsupervised-ml/blob/main/plots/08_with_without_pca.png) · [See the results by developer](https://github.com/goellakshya21-crypto/developer-personas-unsupervised-ml/blob/main/plots/06_dev_cluster_heatmap.png)

### [Stonevo](https://github.com/goellakshya21-crypto/stonevo-new) · AI visualization and product analytics

Stonevo lets people preview natural stone in a room. Its [analytics dashboard](https://github.com/goellakshya21-crypto/stonevo-new/blob/main/src/components/AdminInsights.jsx) tracks how many visitors view a stone, generate a preview, and build a shortlist. It can filter out team activity and combines rapid search edits so typing one query doesn't inflate the search count.

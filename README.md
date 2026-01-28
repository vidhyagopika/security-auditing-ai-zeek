# 🔐 Security Auditing Tool Using AI

This project analyzes Zeek `conn.log` network traffic using unsupervised machine learning to detect anomalies and potential zero-day attacks.

## 🚀 Features

- Feature engineering from Zeek logs: duration, byte ratios, packet rates, average packet sizes
- Clustering with:
  - **KMeans** (Elbow method + Silhouette score)
  - **DBSCAN** (density-based anomaly detection)
  - **Isolation Forest** (tree-based anomaly scoring)
- Zero-day detection logic combining DBSCAN and Isolation Forest
- Visualizations: Elbow curve, scatter plots, cluster distributions
- Security effectiveness comparison across models

## 📁 Input

- Zeek `conn.log` file (tab-separated)
- Columns used: `duration`, `orig_bytes`, `resp_bytes`, `orig_pkts`, `resp_pkts`, `missed_bytes`, etc.

## 🧠 ML Models Used

| Model            | Purpose                          | Output Label |
|------------------|----------------------------------|--------------|
| KMeans           | Behavioral clustering            | `kmeans_cluster` |
| DBSCAN           | Dense pattern + noise detection  | `conn_dbscan_label` |
| Isolation Forest | Rare anomaly detection           | `conn_if_anomaly` |

## 📊 Sample Visuals

- Elbow Method for KMeans
- DBSCAN cluster distribution
- Isolation Forest anomaly scatter plot
- Zero-day attack detection chart

## 🧪 Tech Stack

- Python
- pandas, numpy
- scikit-learn
- matplotlib
- Google Colab

## 👩‍💻 Author

**Vidhya V**  
Cyber Threat Analyst @ BEL  
GitHub: [vidhyagopika](https://github.com/vidhyagopika)

---

### 3. **Add Media**
Upload:
- Screenshots of your Colab notebook (Elbow curve, DBSCAN plot, anomaly scatter)
- PDF of your full pipeline (optional)
- Link to your LinkedIn project if available

---

Want me to generate a `requirements.txt` or a sample `.ipynb` starter notebook for this repo? I can help you set it up cleanly. Let’s make this repo shine!

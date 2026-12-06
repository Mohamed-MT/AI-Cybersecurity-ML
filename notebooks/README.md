# Notebook guide

These notebooks document seven practical security-data workflows. They are intended to be explored in order where one workflow produces data used by another. The public notebook copies have cleared cell outputs to keep them lighter and make reruns straightforward; the charts in `../assets/figures/` summarize selected results recorded during the original experiments.

| Notebook | Focus | Main techniques |
|---|---|---|
| `01_network_flow_feature_analysis_and_decision_tree.ipynb` | Network-flow exploration and baseline classification | pandas, feature screening, Decision Tree, confusion matrix, feature importance |
| `02_network_flow_classification_and_clustering.ipynb` | Network-flow model comparison and clustering | Random Forest, SVM, class-level metrics, K-Means |
| `03_iot_pcap_traffic_analysis.ipynb` | IoT packet inspection and feature extraction | Wireshark, Scapy, directional-flow aggregation, PPS analysis |
| `04_iot_traffic_classification_and_clustering.ipynb` | IoT traffic classification and clustering | Random Forest, MLP, K-Means, PCA, DBSCAN |
| `05_pe_header_malware_classification.ipynb` | Five-class malware-family classification | PE-header features, Random Forest, MLP, confusion matrices, feature importance |
| `06_network_flow_dbscan_lab.ipynb` | Density-based network-flow exploration | Random Forest, DBSCAN, k-distance plot, PCA, silhouette analysis |
| `07_binary_pe_malware_detection_lab.ipynb` | Binary benign/malware classification | PE-derived features, imputation, Random Forest, false-positive/false-negative analysis |

## Running a notebook

Open a notebook in Google Colab, Jupyter Notebook/JupyterLab, or VS Code. Install the dependencies listed in the repository-level `requirements.txt`. Supply your own input files and update any paths, filenames, feature columns, and label names to match your data. See [`../data/README.md`](../data/README.md) for the expected input types.

The original class datasets and PCAP files are intentionally not included in this public repository.

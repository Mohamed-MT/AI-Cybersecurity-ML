# Input data guide

The original course datasets, packet captures, and executable files are intentionally **not included** in this public repository. They were used for learning and analysis and may have redistribution restrictions. To reproduce a workflow, provide your own data from a source you are authorized to use.

| Notebook | Expected input | Notes |
|---|---|---|
| `01_network_flow_feature_analysis_and_decision_tree.ipynb` | `traffic_flows.csv` | Labeled flow telemetry used for feature exploration and a Decision Tree baseline.
| `02_network_flow_classification_and_clustering.ipynb` | `traffic_flows.csv` | Uses the same flow dataset for Random Forest, SVM, and K-Means experiments.
| `03_iot_pcap_traffic_analysis.ipynb` | `iot_benign.pcap`, `iot_scanning.pcap`, `iot_ddos.pcap` | PCAP captures used to extract packet metadata, directional flows, and per-second packet rates.
| `04_iot_traffic_classification_and_clustering.ipynb` | `iot_benign_flows.csv`, `iot_scanning_flows.csv`, `iot_ddos_flows.csv` | These flow CSVs are produced by Notebook 03, or can be replaced with equivalent labeled flow datasets.
| `05_pe_header_malware_classification.ipynb` | `PEHeader.csv` | Pre-extracted static PE-header features; executable files are not required.
| `06_network_flow_dbscan_lab.ipynb` | `traffic_flows.csv` | Labeled network-flow telemetry used for classification and density-based clustering.
| `07_binary_pe_malware_detection_lab.ipynb` | `dataset_train.csv`, `dataset_test.csv` | Labeled training data and a separate unlabeled feature set for prediction.

## Adapting the notebooks to another dataset

Before running a notebook with different data, check and update:

1. **Input path and filename** — upload the file in Colab, place it in the working folder, or point the notebook to its location.
2. **Column names** — update the feature list, identifier columns, and target-label column.
3. **Data types and missing values** — confirm that model inputs are numeric where required and choose preprocessing that fits the new data.
4. **Labels and class count** — adjust expected class names, label mappings, confusion-matrix labels, and any cluster comparisons.
5. **Feature assumptions** — review whether the selected measurements make sense for the new traffic or PE dataset; do not copy a feature list blindly.

For Google Colab, upload the files when prompted. For local Jupyter or VS Code, place the data in a local folder and update the paths. The notebooks are teaching and portfolio examples, not plug-and-play models for arbitrary datasets.

**Data handling:** Do not publish private telemetry, proprietary packet captures, sensitive records, or executable malware samples. Keep raw input data outside the public repository unless you have clear permission to redistribute it.

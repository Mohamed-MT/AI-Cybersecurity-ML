<div align="center">

<img src="assets/banner.png" alt="Cybersecurity telemetry, machine learning, malware analysis, and defensive security" width="100%" />

# AI in Cybersecurity

### Applied Machine Learning · Network Analysis · Malware Classification

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-computing-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![scikit--learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Scapy](https://img.shields.io/badge/Scapy-packet%20analysis-1679A7)](https://scapy.net/)
[![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Google Colab](https://img.shields.io/badge/Google%20Colab-compatible-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/)

</div>

---

## About this portfolio

This repository brings together practical work I completed while taking **IT 499/375 — Applications of AI in Cybersecurity**. It demonstrates how I applied Python, data analysis, and machine-learning techniques to cybersecurity problems involving network traffic, IoT devices, and malware.

The work follows a practical security-data workflow: inspect raw telemetry, extract and prepare features, train classification models, evaluate false positives and false negatives, explore unlabeled data, and interpret model behavior. The goal is not simply to report accuracy, but to understand what the models detect, what they miss, and where the data or approach creates limitations.

<img src="assets/figures/learning_workflow.png" alt="Workflow from PCAP and PE data through parsing, feature engineering, model training, evaluation, and clustering" width="100%" />

## Skills and technologies

| Area | Techniques and tools |
|---|---|
| **Programming and analysis** | Python, pandas, NumPy, Matplotlib, Seaborn |
| **Network traffic** | Wireshark, Scapy, PCAP parsing, packet metadata, directional flow aggregation |
| **Feature engineering** | Feature categorization, identifier removal, correlation analysis, aggregation, log transformation, imputation, standardization |
| **Supervised learning** | Decision Trees, Random Forest, Support Vector Machines, Multi-Layer Perceptron |
| **Unsupervised learning** | K-Means, DBSCAN, PCA, silhouette analysis, k-nearest-neighbor distance plots |
| **Evaluation** | Stratified train/test splits, accuracy, balanced accuracy, precision, recall, F1-score, confusion matrices, feature importance |
| **Reproducibility** | Jupyter notebooks, scikit-learn pipelines, fixed random states, training-only preprocessing, CSV outputs |

---

## Project work

<a id="network-flow-baseline"></a>
### <img src="https://img.shields.io/badge/01-Network%20flow%20analysis-0E7490?style=for-the-badge" alt="01 Network flow analysis" />

## 1. Network-flow feature analysis and baseline classification

**Objective:** Explore labeled network-flow data, identify useful behavioral measurements, and build a baseline classifier.

**What I did**
- Inspected a dataset containing **3,000 network flows**, 61 columns, and seven traffic labels.
- Reviewed data types, class distribution, missing values, constant features, and highly correlated attributes.
- Separated behavioral measurements from identifiers and contextual fields such as IP addresses, ports, and flow identifiers.
- Compared baseline, reduced-feature, and feature-engineered Decision Tree experiments.
- Evaluated the classifier with precision, recall, F1-score, a confusion matrix, and feature-importance analysis.

**Recorded result:** The baseline Decision Tree achieved **98.00% accuracy** and **0.9709 weighted F1** on its recorded split. That overall result hid a serious class-level weakness: all **15 Portmap** test samples were classified as NetBIOS, giving Portmap **0.00 recall**.

<img src="assets/figures/network_flow_classifier_comparison.png" alt="Recorded accuracy and weighted F1 results for Decision Tree, Random Forest, and SVM network-flow experiments" width="100%" />

<details>
<summary><strong>View the Decision Tree confusion matrix</strong></summary>

<img src="assets/figures/network_flow_decision_tree_confusion_matrix.png" alt="Seven-class Decision Tree confusion matrix; Portmap samples are predicted as NetBIOS" width="100%" />

The matrix makes the missed minority class visible: the Portmap row has 15 samples in the NetBIOS prediction column and zero on its diagonal.
</details>

**What I took away:** High accuracy can hide a complete miss on a small class. Reviewing the confusion matrix and class-level recall gave a more useful picture than accuracy alone.

**Notebook:** [`01_network_flow_feature_analysis_and_decision_tree.ipynb`](notebooks/01_network_flow_feature_analysis_and_decision_tree.ipynb)

---

<a id="network-flow-models"></a>
### <img src="https://img.shields.io/badge/02-Model%20comparison-2563EB?style=for-the-badge" alt="02 Model comparison" />

## 2. Network-flow classification and clustering

**Objective:** Compare supervised classifiers on the same flow dataset and investigate whether unlabeled traffic naturally separates into groups.

**What I did**
- Retained **46 numerical traffic-behavior features** after screening identifiers, constant fields, and redundant measurements.
- Trained Random Forest and Support Vector Machine (SVM) classifiers using a stratified 70/30 split.
- Compared class-level precision, recall, F1-score, and confusion matrices.
- Repeated the Random Forest experiment with a 90/10 split to observe the effect of changing the training-data proportion.
- Applied K-Means without supplying class labels to the clustering algorithm, then compared the discovered groups with the known labels.

| Model / setup | Accuracy | Weighted F1 |
|---|---:|---:|
| Random Forest · 70/30 | **97.44%** | **96.54%** |
| SVM · 70/30 | 93.33% | 92.38% |
| Random Forest · 90/10 | 98.00% | — |

**What stood out:** Portmap remained difficult to detect, with **0.00 recall** in both 70/30 classifier runs. K-Means produced seven clusters with a **0.4512 silhouette score**. Changing the Random Forest split from 70/30 to 90/10 increased recorded accuracy by 0.56 percentage points; this is a comparison of those particular runs, not proof that a larger training split always improves generalization.

<table>
<tr>
<td align="center"><strong>Random Forest</strong><br/><img src="assets/figures/network_flow_random_forest_confusion_matrix.png" alt="Random Forest network-flow confusion matrix" width="100%" /></td>
<td align="center"><strong>Support Vector Machine</strong><br/><img src="assets/figures/network_flow_svm_confusion_matrix.png" alt="SVM network-flow confusion matrix" width="100%" /></td>
</tr>
</table>

**What I took away:** Models can perform well on the dominant classes while failing on rare traffic categories. Class balance, feature selection, and the choice of evaluation metric all matter when interpreting a security classifier.

**Notebook:** [`02_network_flow_classification_and_clustering.ipynb`](notebooks/02_network_flow_classification_and_clustering.ipynb)

---

<a id="pcap-analysis"></a>
### <img src="https://img.shields.io/badge/03-PCAP%20traffic%20analysis-0D9488?style=for-the-badge" alt="03 PCAP traffic analysis" />

## 3. IoT packet-capture analysis and flow-feature extraction

**Objective:** Turn raw packet captures into structured traffic data that can be analyzed and reused by machine-learning workflows.

**What I did**
- Inspected three IoT traffic captures labeled **Benign, Scanning, and DDoS**.
- Used **Scapy** to parse packet timestamps, source and destination IP addresses, ports, protocols, and packet lengths.
- Aggregated packets into directional flows and exported three labeled CSV datasets.
- Calculated packet-per-second (PPS) rates using one-second time bins, preserving intervals with zero packets.
- Compared average rates, peak rates, protocol mixes, endpoint diversity, and packet-size statistics.

**Data produced:** **65,510 packet records** and **3,783 directional flows**.

| Capture | Packets | Duration | Average PPS | Peak PPS |
|---|---:|---:|---:|---:|
| Benign | 2,391 | 7,624.85 s | 0.314 | 16 |
| Scanning | 58,857 | 905.47 s | 64.964 | 269 |
| DDoS | 4,262 | 13,945.86 s | 0.306 | 24 |

<img src="assets/figures/iot_pps_summary.png" alt="Average and peak packet-per-second measurements for Benign, Scanning, and DDoS captures" width="100%" />

**What stood out:** Scanning had much higher average and peak PPS in these captures. Benign and DDoS had very similar average PPS, demonstrating that packet rate alone is not enough to identify traffic type. The Scanning capture also contained a large volume of non-IP frames, which is important context when interpreting raw packet counts.

**Notebook:** [`03_iot_pcap_traffic_analysis.ipynb`](notebooks/03_iot_pcap_traffic_analysis.ipynb)

---

<a id="iot-ml"></a>
### <img src="https://img.shields.io/badge/04-IoT%20classification%20%26%20clustering-16A34A?style=for-the-badge" alt="04 IoT classification and clustering" />

## 4. IoT traffic classification and unsupervised clustering

**Objective:** Use the extracted IoT flow data to compare supervised classifiers and test whether clustering can reveal structure without using traffic labels as model inputs.

**What I did**
- Combined the three labeled flow datasets into **3,783 records**.
- Selected six behavioral features: packet count, total bytes, minimum/maximum/average packet size, and flow duration.
- Excluded the packet-rate and byte-rate fields because each contained **2,544 missing values** in the source data, largely due to zero-duration flows.
- Trained Random Forest and MLP models on the same stratified 70/30 split.
- Evaluated per-class metrics and confusion matrices, then explored K-Means, PCA, and DBSCAN.

| Classifier | Accuracy | Macro F1 | Weighted F1 |
|---|---:|---:|---:|
| Random Forest | 55.07% | **0.6190** | 0.5596 |
| MLP | **69.16%** | 0.5815 | **0.5923** |

**Important detection result:** MLP reached **0.9949 DDoS recall**, but only **0.03 Benign recall**. Its higher accuracy therefore did not mean it was the better balanced classifier. Random Forest achieved the higher macro-F1 in this run.

<img src="assets/figures/iot_classifier_comparison.png" alt="Random Forest and MLP metric comparison for IoT traffic classification" width="100%" />

<table>
<tr>
<td align="center"><strong>Random Forest confusion matrix</strong><br/><img src="assets/figures/iot_random_forest_confusion_matrix.png" alt="IoT Random Forest confusion matrix" width="100%" /></td>
<td align="center"><strong>MLP confusion matrix</strong><br/><img src="assets/figures/iot_mlp_confusion_matrix.png" alt="IoT MLP confusion matrix" width="100%" /></td>
</tr>
</table>

**Unsupervised results**

- K-Means (`k=3`) produced clusters of **965, 2,772, and 46 flows**, with a **0.5207 silhouette score**.
- DBSCAN was tested with `min_samples=5` and `eps` values of 0.50, 0.75, and 1.00. It produced 13, 9, and 9 non-noise clusters and marked 33, 27, and 19 flows as noise, respectively.
- DBSCAN silhouette values were calculated on non-noise points only; they should be interpreted with that exclusion in mind.

<img src="assets/figures/iot_clustering_summary.png" alt="K-Means cluster sizes and DBSCAN noise counts across epsilon settings" width="100%" />

**What I took away:** Classification and clustering answer different questions. Supervised models learn from known labels, while clustering exposes data structure that may not align neatly with those labels. Neither a high accuracy nor a high silhouette score should be interpreted without examining class-level behavior and preprocessing choices.

**Notebook:** [`04_iot_traffic_classification_and_clustering.ipynb`](notebooks/04_iot_traffic_classification_and_clustering.ipynb)

---

<a id="pe-header"></a>
### <img src="https://img.shields.io/badge/05-PE%20malware%20classification-EA580C?style=for-the-badge" alt="05 PE malware classification" />

## 5. Static PE-header malware-family classification

**Objective:** Test how well static Windows Portable Executable (PE) header attributes distinguish malware families without executing the files.

**What I did**
- Explored **18,551 samples**, 54 columns, and five malware categories.
- Removed the SHA256 identifier from model inputs and used the remaining **52 numerical PE-header attributes**.
- Reviewed class imbalance and created a stratified training/testing split.
- Trained Random Forest and MLP classifiers, comparing class-wise precision, recall, F1-score, and confusion matrices.
- Ranked the Random Forest's most influential PE-header attributes.

<img src="assets/figures/peheader_class_distribution.png" alt="Distribution of five malware families in the static PE-header dataset" width="100%" />

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Random Forest | 34.66% | 0.2600 |
| MLP | **40.46%** | **0.2777** |

The MLP performed better on the overall metrics in this run, but both models struggled to separate the five families. Backdoor and Ransomware had particularly low recall. The leading Random Forest features included `TimeDateStamp`, `AddressOfEntryPoint`, `SizeOfCode`, `SizeOfImage`, and `SizeOfInitializedData`.

<img src="assets/figures/peheader_classifier_comparison.png" alt="Random Forest and MLP performance on five-class PE-header malware classification" width="100%" />

<details>
<summary><strong>View Random Forest and MLP confusion matrices</strong></summary>

<img src="assets/figures/peheader_rf_mlp_confusion_matrices.png" alt="Side-by-side confusion matrices for Random Forest and MLP PE-header malware classification" width="100%" />
</details>

<img src="assets/figures/peheader_feature_importance.png" alt="Top Random Forest PE-header feature importances" width="100%" />

**What I took away:** PE-header metadata provides useful structural signals, but these results show that static attributes alone were not sufficient for reliable five-way classification on this dataset. Feature importance describes which attributes a model relied on; it does not prove that an attribute is malicious or causal.

**Notebook:** [`05_pe_header_malware_classification.ipynb`](notebooks/05_pe_header_malware_classification.ipynb)

---

<a id="dbscan-lab"></a>
### <img src="https://img.shields.io/badge/06-Density%20based%20analysis-7C3AED?style=for-the-badge" alt="06 Density based analysis" />

## 6. Network-flow classification and density-based analysis

**Objective:** Examine multiclass flow-detection quality and use DBSCAN to identify dense groups and observations that do not fit those groups.

**What I did**
- Screened numerical flow features and removed constant fields.
- Trained a Random Forest classifier and reviewed accuracy, balanced accuracy, and class-level recall.
- Applied DBSCAN to standardized features without supplying traffic labels to the clustering algorithm.
- Used a k-distance plot to guide the neighborhood-radius choice and PCA to visualize high-dimensional flow data.
- Compared discovered DBSCAN groups with known labels only after clustering was complete.

**Recorded classification result:** **97.3% accuracy** and **86.6% balanced accuracy**. Portmap recall was **0.17**, substantially lower than the larger classes.

**Recorded DBSCAN result:** **61 non-noise clusters** and **541 noise points** (18.0% of 3,000 flows), with a **0.512 silhouette score** calculated after excluding noise. The first two PCA components represented approximately 41.5% of the variance.

<table>
<tr>
<td align="center"><strong>Random Forest confusion matrix</strong><br/><img src="assets/figures/network_flow_dbscan_lab_rf_confusion_matrix.png" alt="Random Forest confusion matrix from network-flow density analysis lab" width="100%" /></td>
<td align="center"><strong>DBSCAN neighborhood selection</strong><br/><img src="assets/figures/network_flow_dbscan_k_distance.png" alt="k-nearest-neighbor distance plot used to select DBSCAN epsilon" width="100%" /></td>
</tr>
</table>

<img src="assets/figures/network_flow_dbscan_pca_comparison.png" alt="PCA view of network-flow observations after dimensionality reduction" width="88%" />

**What I took away:** DBSCAN does not need a preselected cluster count and can mark sparse observations as noise, but its output depends heavily on the distance metric, scaling, `eps`, and `min_samples`. Noise points are not automatically malicious; they are simply observations that do not meet the configured density criteria.

**Notebook:** [`06_network_flow_dbscan_lab.ipynb`](notebooks/06_network_flow_dbscan_lab.ipynb)

---

<a id="binary-malware"></a>
### <img src="https://img.shields.io/badge/07-Binary%20malware%20detection-B91C1C?style=for-the-badge" alt="07 Binary malware detection" />

## 7. Binary malware detection using PE-derived features

**Objective:** Build a binary classifier that distinguishes benign and malicious executable samples using pre-extracted PE metadata.

**What I did**
- Prepared **19,611 labeled samples** with 75 numerical input features.
- Built a pipeline with median imputation and a Random Forest classifier.
- Used a stratified 80/20 validation split and reviewed out-of-bag performance.
- Evaluated precision, recall, F1-score, and the confusion matrix, paying close attention to false positives and false negatives.
- Generated predictions for a separate set of 17 unlabeled executable-feature records. Those predictions were not treated as accuracy results because their true labels were unavailable.

**Recorded result:** **98.77% out-of-bag score** and **98.75% validation accuracy**. Validation recall was **0.96 for Benign** and **1.00 for Malware**. The confusion matrix included 43 benign samples flagged as malware and 6 malware samples predicted as benign.

<table>
<tr>
<td align="center"><strong>Validation metrics</strong><br/><img src="assets/figures/binary_malware_metrics.png" alt="Precision, recall, and F1 metrics for benign and malware classes" width="100%" /></td>
<td align="center"><strong>Validation confusion matrix</strong><br/><img src="assets/figures/binary_malware_confusion_matrix.png" alt="Binary PE malware detection confusion matrix showing false positives and false negatives" width="100%" /></td>
</tr>
</table>

**What I took away:** In malware detection, false negatives and false positives have different operational consequences. A strong validation score is useful, but it must be read alongside the confusion matrix and the way the validation data was constructed.

**Notebook:** [`07_binary_pe_malware_detection_lab.ipynb`](notebooks/07_binary_pe_malware_detection_lab.ipynb)

---

## Running the notebooks

The notebooks are provided so the workflows can be explored and rerun in **Google Colab, Jupyter Notebook/JupyterLab, or Visual Studio Code**. You do not need to set up a Git repository to use them.

### Option 1 — Google Colab

1. Download the repository as a ZIP from the GitHub page using **Code → Download ZIP**, then extract it on your computer.
2. Open [Google Colab](https://colab.research.google.com/) and choose **File → Upload notebook**. Select a notebook from the extracted `notebooks/` folder.
3. When the notebook asks for input data, upload your own dataset or packet captures. If the notebook uses a fixed file path instead, update that path to match where you uploaded or mounted the data.
4. Install any missing dependencies in a Colab code cell:

   ```python
   !pip install pandas numpy matplotlib seaborn scikit-learn scapy
   ```

5. Run the cells from top to bottom and review the outputs before interpreting the results.

### Option 2 — Jupyter Notebook / JupyterLab

1. Download and extract the ZIP archive.
2. Open a terminal in the extracted repository folder and create an environment:

   ```bash
   python -m venv .venv

   # Windows PowerShell
   .venv\Scripts\Activate.ps1

   # macOS / Linux
   source .venv/bin/activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter and open the notebook you want to explore:

   ```bash
   jupyter lab
   # or
   jupyter notebook
   ```

### Option 3 — Visual Studio Code

1. Download and extract the ZIP archive, then open the folder in VS Code.
2. Install the Python and Jupyter extensions if they are not already installed.
3. Select the `.venv` interpreter, or create a virtual environment using the commands above.
4. Install `requirements.txt`, open a notebook under `notebooks/`, select the kernel, and run the cells.

### Bring your own data

**The original course datasets, PCAP captures, and executable files are intentionally not included.** They were supplied for coursework and are not redistributed here. To run a notebook, you must supply your own data from a source you are authorized to use.

- See [`data/README.md`](data/README.md) for the input files expected by each notebook.
- For the IoT flow-classification notebook, either run the PCAP-analysis notebook first to generate the labeled flow CSVs, or provide your own equivalent flow datasets.
- If your data uses different filenames, column names, feature types, or target labels, update the loading paths and preprocessing code accordingly. The notebooks are examples of analysis workflows, not universal drop-in classifiers for arbitrary datasets.
- Do not upload private telemetry, proprietary packet captures, sensitive samples, or executable malware to a public repository.

---

## Repository structure

```text
AI-Cybersecurity-ML-Portfolio/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md                  # Input-data guide; datasets are not included
├── notebooks/
│   ├── 01_network_flow_feature_analysis_and_decision_tree.ipynb
│   ├── 02_network_flow_classification_and_clustering.ipynb
│   ├── 03_iot_pcap_traffic_analysis.ipynb
│   ├── 04_iot_traffic_classification_and_clustering.ipynb
│   ├── 05_pe_header_malware_classification.ipynb
│   ├── 06_network_flow_dbscan_lab.ipynb
│   └── 07_binary_pe_malware_detection_lab.ipynb
└── assets/
    ├── banner.png
    └── figures/                   # Charts and recorded confusion matrices
```

## Scope and responsible use

- The PE-header workflows use pre-extracted static metadata. No live malware is included or executed by these notebooks.
- Original datasets and PCAPs are omitted; obtain data from an authorized source and follow its handling requirements.
- Reported results are tied to the specific datasets, features, preprocessing, and splits used in each experiment. They are learning results, not production detection guarantees.
- Some notebooks represent different experiments or split configurations; metrics shown side by side should not be treated as a controlled benchmark unless the data split and evaluation conditions match.
- AI tools were used as a study and debugging aid for explanations and troubleshooting. I reviewed the notebooks and reported results and take responsibility for the published work.

---

<div align="center">

**Python · pandas · NumPy · scikit-learn · Scapy · Wireshark · Jupyter**

</div>

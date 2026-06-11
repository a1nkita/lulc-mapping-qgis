# lulc-mapping-qgis
# Land Use Land Cover (LULC) Classification using QGIS & SCP

## Objective

To perform Land Use/Land Cover (LULC) classification using supervised and unsupervised machine learning algorithms in QGIS and analyze their performance.

---

## Tools & Technologies

* QGIS
* Semi-Automatic Classification Plugin (SCP)
* Multispectral Satellite Imagery

---

## Study Area & Data

* Multispectral satellite imagery with multiple spectral bands
* Native coordinate reference system maintained
* Band combination performed using SCP Band Set

---

## Land Cover Classes

The classification was performed for five categories:

* Water Bodies
* Urban / Built-up Areas
* Dense Vegetation
* Agricultural Land
* Open / Barren Land

---

## Methodology

### 1. Data Preparation

* Imported raster satellite images into QGIS
* Created band composite using SCP

### 2. Training Data Collection

* Digitized Regions of Interest (ROIs)
* 20–40 pixels per class used for training

### 3. Classification Algorithms

#### Supervised Methods:

* Support Vector Machine (SVM)
* Random Forest (RF)
* Artificial Neural Network (ANN)
* K-Nearest Neighbors (KNN)
* Maximum Likelihood Classification (MLC)
* Naïve Bayes (NB)

#### Unsupervised Methods:

* K-Means
* ISODATA

---

## Results & Analysis

* **SVM & Random Forest** → Very High accuracy and stable results
* **ANN** → Good performance but sensitive to training data
* **KNN** → Moderate accuracy with noisy outputs
* **MLC & Naïve Bayes** → Lower accuracy due to assumptions
* **K-Means** → Variable results
* **ISODATA** → More adaptive than K-Means

### Key Insight:

Non-parametric classifiers (SVM, RF) outperformed parametric and unsupervised methods.

---

## Final Output

* Generated LULC classification map
* Included cartographic elements:

  * Legend
  * Scale bar
  * North arrow

---

## Key Learnings

* Supervised learning provides better classification accuracy
* Non-parametric models handle real-world data better
* Training data quality significantly impacts results
* Unsupervised methods require manual interpretation

---

## Applications

* Urban planning
* Environmental monitoring
* Land resource management

---

## Project Files

* QGIS Project File (.qgz)
* Map Output Image (PNG/JPG)

---

## Conclusion

The project demonstrates that machine learning-based classification in QGIS is effective for LULC mapping. Among all methods, **SVM and Random Forest achieved the best performance**, making them suitable for real-world geospatial analysis tasks.

## 📌 Project Title

**Comparative Study: Multi-Layer Perceptron (Dense/Wide) vs. Convolutional Neural Networks for Image Classification**

---

## **1. Problem Statement & Goal**

The project aims to **compare the performance of Dense (MLP) architectures** — often referred to as "wide" networks — with **Convolutional Neural Networks (CNNs)** on image datasets.
Dense layers treat all input features independently, causing the loss of spatial structure in images, while CNNs preserve and exploit spatial locality.

**Goal:** Demonstrate why CNNs consistently outperform MLPs for computer vision tasks by leveraging their ability to detect hierarchical spatial features.

---

## **2. Why CNN for Image Data**

In image datasets, **spatial relationships matter** — pixels close to each other often share more context than those far apart.
Dense layers flatten images, discarding these relationships, forcing the model to relearn positional dependencies from scratch.

**CNN advantages:**

* **Preserve spatial locality** through convolutional filters.
* Detect **edges, textures, and shapes** in early layers.
* Build **hierarchical feature representations** in deeper layers.
* Require **fewer parameters** (via weight sharing), improving training efficiency and generalization.

---

## **3. Solution Approach**

* **Data Preprocessing:** Standard normalization, label encoding, and dataset splits (train/validation/test).
* **Model 1 – MLP (Dense/Wide):**

  * Flattened input images.
  * Multiple dense layers with dropout for regularization.
  * Trained with Adam optimizer.
* **Model 2 – CNN:**

  * Convolutional + pooling layers to extract spatial features.
  * Fully connected layers for classification.
  * Data augmentation applied to improve robustness.
* **Hyperparameter Tuning:**

  * Used **KerasTuner** for Random Search and Bayesian Optimization.
  * Tuned parameters: number of layers, filter sizes, dropout rates, and learning rate.
* **Evaluation Metrics:**

  * Accuracy, F1-score, Precision, Recall, ROC-AUC, and Loss.

---

## **4. Technologies & Libraries**

* **Python 3**
* **TensorFlow / Keras**
* **scikit-learn**
* **Pandas / NumPy**
* **Matplotlib / Seaborn**
* **KerasTuner**
* **nbconvert** (for notebook exports)

---

## **5. Dataset**

* Source: CIFAR-10 / CIFAR-100 (from TensorFlow Datasets).
* **Shape:** 32×32 color images.
* **Classes:** 10 or 100 categories depending on dataset.

---

## **6. Installation & Execution**

```bash
# Clone the repository
git clone <your-repo-link>
cd <repo-folder>

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook classification.ipynb
```

---

## **7. Key Results**

| Dataset | Model         | Accuracy | F1-Score | ROC-AUC | Precision | Recall |
| ------- | ------------- | -------- | -------- | ------- | --------- | ------ |
| Train   | Before Tuning | 84.40%   | 84.25%   | 98.84%  | 85.64%    | 84.40% |
| Train   | After Tuning  | 91.58%   | 91.53%   | 99.61%  | 91.89%    | 91.58% |
| Val     | Before Tuning | 81.58%   | 81.33%   | 98.31%  | 82.88%    | 81.58% |
| Val     | After Tuning  | 86.99%   | 86.86%   | 99.10%  | 87.40%    | 86.99% |
| Test    | Before Tuning | 81.60%   | 81.37%   | 98.34%  | 82.86%    | 81.60% |
| Test    | After Tuning  | 87.06%   | 86.97%   | 99.09%  | 87.45%    | 87.06% |

---

## **8. Visualizations**

* **Scatter Plots:** Comparing Accuracy, F1-score, Precision, Recall across models.
* **Radar Charts:** Visualizing multi-metric performance improvement after tuning.
* **Training Curves:** Accuracy & Loss progression.

---

## **9. Additional Learnings / Reflections**

* MLPs, while general-purpose, fail to capture **spatial correlations** in images.
* CNNs significantly outperform MLPs for image classification, especially with **data augmentation** and **hyperparameter tuning**.
* Visualization of metrics is crucial for **model interpretability** in comparative studies.

---

## 👤 Author

**Mehran Asgari**
📧 **Email:** [imehranasgari@gmail.com](mailto:imehranasgari@gmail.com)
💻 **GitHub:** [https://github.com/imehranasgari](https://github.com/imehranasgari)

---

## 📄 License

This project is licensed under the **Apache 2.0 License** – see the `LICENSE` file for details.

---

💡 *Some interactive outputs (e.g., plots, widgets) may not display correctly on GitHub. If so, please view this notebook via [nbviewer.org](https://nbviewer.org) for full rendering.*

---

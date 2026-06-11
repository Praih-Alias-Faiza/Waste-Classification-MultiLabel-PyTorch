# ♻️ Waste Classification — Multi-Label Image Classification

---
**Course:** Computer Vision (Spring 2026)  
**Program:** BS Computer Science (Semester VIII)  
**Instructor:** Dr. Mohammad Asif Khan  
**Framework:** PyTorch  
**Models Evaluated:** ResNet50, EfficientNet-B0, MobileNetV2  

## 👥 Group Members
1. **Zaneera Gul** (023-22-0177)
2. **Praih Alias Faiza** (023-222-0055)

---

## 📝 Project Description
This project implements a state-of-the-art **Multi-Label Image Classification** model to categorize waste using deep learning. Unlike standard single-label systems, this model can detect multiple waste categories in a single image simultaneously (e.g., detecting both a bottle and a plastic bag in a single frame).

To ensure strong model generalization, advanced regularization techniques such as **Dropout**, **Weight Decay (L2)**, and **Early Stopping** were implemented and comparative analysis was done between models with and without regularization.

### 📊 Target Classes
| Label | Description |
|---|---|
| 🛍️ Plastic bag | Shopping bags, polythene bags |
| 🥫 Tin can | Cola cans, food tins |
| 🍾 Bottle | Water bottles, glass bottles |
| 📰 Paper | Newspaper, white paper |
| 📦 Cardboard | Cardboard boxes, cartons |

---

## 📁 Dataset Details & Pipeline
* **Source:** Open Images V7 (Google) downloaded dynamically using the `FiftyOne` library.
* **Volume Guarantee:** Filtered to dynamic targets. If the volume is under 5,000 images, standard data augmentations are systematically applied to ensure a strictly monitored minimum dataset rule of **5,000+ benchmark images**.
* **Split Ratio:** Train 80% | Validation 10% | Test 10%
* **Image Dimensions:** Images are standardly normalized and resized to `224x224` pixels for efficient convolution.

### ⚙️ Data Augmentations (Training Set)
* Random Horizontal & Vertical Flips
* Color Jitter (Brightness & Contrast control)
* Random Rotations (±20°)
* Random Resized Crops

---

## 🚀 Model Architecture & Pipeline
A custom data loader class transforms annotations into multi-hot binary vectors. The multi-label pipeline is powered by the following backend convolutional neural networks modified for binary classification outputs across 5 output nodes using **BCEWithLogitsLoss**:
1. **ResNet50**
2. **EfficientNet-B0**
3. **MobileNetV2**

---

## 📈 Generated Output Deliverables
The project pipeline saves the following assets inside the notebook workspace upon a complete run:
* `label_distribution.png` — Visual class imbalance breakdown.
* `training_curves.png` — Loss vs Epoch progress tracking charts.
* `test_predictions.png` — Inference matrix visualization.
* `final_comparison.png` — Combined multi-model benchmarking.
* `per_class_f1.png` — Granular per-class analysis chart.

## 🛠️ How to Setup and Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git](https://github.com/Praih-Alias-Faiza/Waste-Classification-MultiLabel-PyTorch.git)

# Potato Leaf Disease Classification Under Distribution Shift

**Accepted at ICMLANT 2026.**

Code for the paper "Potato Leaf Disease Classification Under Distribution Shift: A Comparative Study of Classical, CNN, and Transfer-Learning Approaches".

Models trained on clean, lab-style leaf images often fail on real field photos. This study measures how much performance drops when potato leaf disease classifiers trained on PlantVillage are tested on real-world images.

## Approach

- **Models compared:** MLP (classical baseline), a custom CNN, and MobileNetV2 transfer learning
- **In-distribution evaluation:** PlantVillage potato images
- **Out-of-distribution evaluation:** a real-world potato leaf dataset, to test cross-dataset generalization
- **Finding:** all models showed substantial performance degradation under distribution shift

## Data

| Dataset | Use | Classes |
|---|---|---|
| PlantVillage (potato subset, 2,152 images) | Training and in-distribution testing | Early blight (1,000), Late blight (1,000), Healthy (152) |
| Potato real-world images | Out-of-distribution testing | Same three classes |

The datasets are not included in this repository. Attach them on Kaggle or download them from their original sources.

## Setup

TensorFlow / Keras, 256x256 inputs, batch size 32, fixed seed 123. The notebook was developed on Kaggle.

## How to run

Open `potato_leaf_distribution_shift.ipynb` on Kaggle (GPU recommended), attach both datasets, update the dataset paths if needed, and run the cells in order.

## Author

**Muhammad Tasib Ahasan**, BRAC University  
[LinkedIn](https://www.linkedin.com/in/muhammad-tasib-ahasan-0b1b1121b) · [Kaggle](https://www.kaggle.com/muhammadtasibahasan)

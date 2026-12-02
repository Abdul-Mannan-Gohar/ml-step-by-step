<div align="center">

# 🤖 Step 02: Train Your First 3 ML Models

**Teach a computer to recognise flowers, then compare 3 different models.**

![Level](https://img.shields.io/badge/Level-Beginner-brightgreen)
![Time](https://img.shields.io/badge/Time-20%20minutes-blue)
![Task](https://img.shields.io/badge/Task-Classification-orange)

</div>

---

## 🎯 What you will do

You will train **3 models** on the same data and see which one is best:

| # | Model | Simple idea |
|---|-------|-------------|
| 1 | **Logistic Regression** | Draws a boundary line between groups |
| 2 | **Decision Tree** | Asks yes/no questions, like a flowchart |
| 3 | **K-Nearest Neighbors (KNN)** | Looks at the closest flowers and copies their answer |

**Data:** the famous **Iris dataset**. 150 flowers, 4 measurements each, 3 species.

---

## ✅ Before you start

Finish **[Step 01](../01-laptop-setup/README.md)** first. Jupyter must start with `jupyter notebook`.

---

## 📂 Open the notebook

Use **one** of these two ways:

### Option A: Upload the ready-made notebook ⭐ (easiest)

**1.** Start Jupyter: type `jupyter notebook` in the black window.

**2.** On the Jupyter home page click **Upload** (top right).

![Upload button](images/01-jupyter-upload.png)

**3.** Select the file `first-3-models.ipynb` from this folder, click **Open**, then click the blue **Upload** button next to it.

**4.** Click the notebook name to open it.

### Option B: Type the code yourself

Click **New > Python 3**, then copy each block from the notebook into separate cells. Typing yourself is the best way to learn.

---

## ▶️ Run the notebook

**1.** Click the first cell.

**2.** Press **Shift + Enter** and keep pressing it, cell by cell, from top to bottom.

**3.** Read the explanation above each cell before you run it.

![Notebook running](images/02-notebook-running.png)

> 💡 Or use the menu **Kernel > Restart & Run All** to run everything at once.

---

## 📊 What you will see at the end

A table and a bar chart comparing the accuracy of all 3 models.

![Comparison chart](images/03-model-comparison.png)

Usually all three get **90% to 100%** accuracy on Iris. It is an easy dataset, which makes it perfect for learning.

---

## 🧠 Words you learned

| Word | Meaning |
|------|---------|
| **Feature** | An input measurement (petal length, etc.) |
| **Target / Label** | The answer we want to predict (species) |
| **Train** | The model learns from data (`fit`) |
| **Test** | We check the model on data it has never seen |
| **Accuracy** | Percentage of correct predictions |

---

## 📝 Try it yourself

1. Change `test_size=0.2` to `0.3`. Does accuracy change?
2. Change KNN `n_neighbors=5` to `1` and `15`. What happens?
3. Change Decision Tree `max_depth=3` to `1`. Is the model still good?

---

## 📸 Screenshot list (for the repo owner)

| File name | What to capture |
|-----------|-----------------|
| `01-jupyter-upload.png` | Jupyter home page with the **Upload** button |
| `02-notebook-running.png` | Notebook with some cells already run |
| `03-model-comparison.png` | The final bar chart |

---

### ➡️ Next: Step 03 (coming soon)

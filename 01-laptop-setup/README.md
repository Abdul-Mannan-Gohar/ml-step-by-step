<div align="center">

# 💻 Step 01: Get Your Laptop Ready for Machine Learning

**From an empty laptop to a working Jupyter Notebook in 5 simple steps.**

![Level](https://img.shields.io/badge/Level-Absolute%20Beginner-brightgreen)
![Time](https://img.shields.io/badge/Time-30%20minutes-blue)
![OS](https://img.shields.io/badge/OS-Windows-0078D6)
![Python](https://img.shields.io/badge/Python-3.12%20or%203.13-yellow)

</div>

---

## 🧰 What we will install

| # | Tool | Why we need it |
|---|------|----------------|
| 1 | 🐍 **Python** | The language we write ML code in |
| 2 | 📦 **Libraries** (NumPy, Pandas, Matplotlib, Seaborn, scikit-learn) | Ready-made tools for data, graphs and ML |
| 3 | 📓 **Jupyter Notebook** | A page where you write code and see results instantly |

> ✅ Nothing else is needed. No virtual environment, no extra tools. Keep it simple.

---

## 🟢 Step 1: Install Python

**1.** Open your browser and go to 👉 **https://www.python.org/downloads/**

**2.** Click the yellow **Download Python 3.x.x** button.

![Python download page](images/01-python-download.png)

**3.** Open the downloaded file.

**4.** ⚠️ **Most important step:** tick the box **"Add python.exe to PATH"** at the bottom.

**5.** Click **Install Now** and wait for **"Setup was successful"**.

![Install Python with PATH ticked](images/02-python-install-path.png)

> ❌ If you forget to tick **Add python.exe to PATH**, nothing will work later. Run the installer again and tick it.

---

## 🟢 Step 2: Check that Python works

**1.** Press the **Windows key**, type **cmd**, press **Enter**. A black window opens (Command Prompt).

**2.** Type this and press **Enter**:

```
python --version
```

**3.** You should see something like:

```
Python 3.12.4
```

![Python version check](images/03-python-version.png)

✅ Version number is showing? Go to the next step.
❌ Error? See [Troubleshooting](#-troubleshooting) below.

---

## 🟢 Step 3: Install the libraries

In the same black window, type this **one line** and press **Enter**:

```
python -m pip install jupyter numpy pandas matplotlib seaborn scikit-learn
```

⏳ Wait 3 to 10 minutes. You will see many lines of text. This is normal. Wait until you see the cursor again (`C:\Users\...>`).

![Installing libraries](images/04-pip-install.png)

**What each library does:**

| Library | Simple meaning |
|---------|----------------|
| `jupyter` | The notebook where we write code |
| `numpy` | Fast maths with numbers |
| `pandas` | Tables of data (like Excel, in code) |
| `matplotlib` | Draws graphs |
| `seaborn` | Draws nicer graphs |
| `scikit-learn` | Contains the ML models |

---

## 🟢 Step 4: Start Jupyter Notebook

**1.** In the black window, type:

```
jupyter notebook
```

**2.** Your browser opens automatically with the Jupyter home page.

![Jupyter home](images/05-jupyter-home.png)

> 💡 If the browser does not open, copy the link that starts with `http://localhost:8888` from the black window and paste it into your browser.

> ⚠️ **Do not close the black window** while you work. Closing it stops Jupyter.

---

## 🟢 Step 5: Create a notebook and test everything

**1.** In Jupyter, click **New** (top right) then **Python 3 (ipykernel)**.

![Create new notebook](images/06-new-notebook.png)

**2.** Click on the first empty box (called a **cell**), paste this code:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import sklearn

print("NumPy        :", np.__version__)
print("Pandas       :", pd.__version__)
print("scikit-learn :", sklearn.__version__)
print()
print("🎉 Setup is working!")
```

**3.** Press **Shift + Enter** to run it.

**4.** You should see version numbers and **"Setup is working!"** below the cell.

![Test output](images/07-test-output.png)

---

## 🏁 Your laptop is ready!

You now have Python, all the ML libraries and Jupyter Notebook.

### ➡️ Go to **[Step 02: Train Your First 3 ML Models](../02-first-models/README.md)**

---

## ⌨️ 4 Jupyter shortcuts you need

| Shortcut | What it does |
|----------|--------------|
| `Shift + Enter` | Run the cell and go to the next one |
| `Esc` then `B` | Add a new cell below |
| `Esc` then `D` `D` | Delete the cell |
| `Ctrl + S` | Save the notebook |

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---------|-----|
| `'python' is not recognized...` | You did not tick **Add python.exe to PATH**. Run the Python installer again, choose **Uninstall**, then install again with the box ticked. Open a **new** black window afterwards. |
| `'pip' is not recognized` | Always use `python -m pip install ...` as shown in Step 3. |
| `jupyter` is not recognized | Run `python -m notebook` instead of `jupyter notebook`. |
| `ModuleNotFoundError: No module named 'sklearn'` | Run `python -m pip install scikit-learn` in the black window, then restart Jupyter. |
| Installation is very slow or stops | Check your internet and run the same command again. It continues where it stopped. |
| Notebook is stuck | In Jupyter click **Kernel > Restart**, then run the cells again. |

---

## 📸 Screenshot list (for the repo owner)

Take screenshots with **Windows key + Shift + S** while following this guide. Save them in the `images/` folder with these exact names:

| File name | What to capture |
|-----------|-----------------|
| `01-python-download.png` | python.org downloads page |
| `02-python-install-path.png` | Installer with **Add python.exe to PATH** ticked |
| `03-python-version.png` | Black window showing `python --version` |
| `04-pip-install.png` | Black window while libraries install |
| `05-jupyter-home.png` | Jupyter home page in the browser |
| `06-new-notebook.png` | **New > Python 3** menu |
| `07-test-output.png` | Output of the test cell |

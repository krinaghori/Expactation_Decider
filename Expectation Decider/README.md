<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Expectation Decider Banner">
</p>

<div align="center">
<br/>

![Python](https://img.shields.io/badge/Python-3.14.4-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Computation-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visuals-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Probability_%26_Statistics-7C3AED?style=for-the-badge)
![Students](https://img.shields.io/badge/Students-1%2C000-10B981?style=for-the-badge)
![Pass Rate](https://img.shields.io/badge/Pass_Rate-33.8%25-EC4899?style=for-the-badge)
![Missing Values](https://img.shields.io/badge/Missing_Values-0-06B6D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-22C55E?style=for-the-badge)

<br/>

[![Watch the Presentation](https://img.shields.io/badge/%E2%96%B6_Watch_the_Presentation-EF4444?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1UdXku2RrwFGCwNMezTBnLh-yQ8r3QB15/view?usp=drive_link)
[![Visual Preview](https://img.shields.io/badge/%F0%9F%96%BC_Visual_Preview-7C3AED?style=for-the-badge)](#-visual-preview)
[![Key Insights](https://img.shields.io/badge/%F0%9F%8F%86_Key_Insights-F59E0B?style=for-the-badge)](#-results--insights)
[![How to Run](https://img.shields.io/badge/%E2%96%B6_How_to_Run-10B981?style=for-the-badge)](#-how-to-open--use)

<br/>

> 🚀 A **comprehensive Python & Jupyter Notebook project** — **Expectation Decider** — that turns **academic records for 1,000 students** into clear probability insights: empirical vs theoretical probability, binomial distribution modelling, Venn diagram set analysis, contingency tables, independence testing, Bayes' theorem and exam-outcome comparisons — all driven directly from `expectation_decider_dataset.csv`.

</div>

---

## 📑 Table of Contents

1. [Overview](#-overview)
2. [Problem Statement](#-problem-statement)
3. [Features](#-features)
4. [Key Features](#-key-features)
5. [Project Structure](#-project-structure)
6. [Analysis Layout](#-analysis-layout)
7. [Data Preparation & Analysis Workflow](#-data-preparation--analysis-workflow)
8. [Dataset & Variables](#-dataset--variables)
9. [Panel 1 — Probability Basics & Events](#-panel-1--probability-basics--events)
10. [Panel 2 — Empirical vs Theoretical Probability](#-panel-2--empirical-vs-theoretical-probability)
11. [Panel 3 — Binomial Distribution](#-panel-3--binomial-distribution)
12. [Panel 4 — Venn Diagram: Study Hours & Attendance](#-panel-4--venn-diagram-study-hours--attendance)
13. [Panel 5 — Contingency Table & Probabilities](#-panel-5--contingency-table--probabilities)
14. [Panel 6 — Independence & Mutual Exclusivity](#-panel-6--independence--mutual-exclusivity)
15. [Panel 7 — Bayes' Theorem Application](#-panel-7--bayes-theorem-application)
16. [Panel 8 — Summary by Final Exam Result](#-panel-8--summary-by-final-exam-result)
17. [Tech Stack](#-tech-stack)
18. [Results & Insights](#-results--insights)
19. [Advantages](#-advantages)
20. [How to Open & Use](#-how-to-open--use)
21. [Project Presentation](#-project-presentation)
22. [Visual Preview](#-visual-preview)
23. [License](#-license)
24. [Author](#-author)
25. [Acknowledgements](#-acknowledgements)

---

## 🔭 Overview

**Expectation Decider** is an end-to-end **Probability and Statistical Analysis** notebook built in Python that analyses a synthetic educational dataset of **1,000 students** to examine how **study hours, lecture attendance, group-discussion participation and previous internal test scores** relate to the final examination result (`Pass` / `Fail`).

Every table, metric, formula and chart is computed directly inside `Expectation_Decider.ipynb` using `pandas`, `numpy`, `matplotlib` and Python's built-in `math.comb` — progressing smoothly from core probability definitions all the way to **Binomial modelling**, **set overlap (Venn)**, **joint / marginal / conditional probability**, **independence & mutual exclusivity checks**, and **Bayes' theorem**.

> [!NOTE]
> **Important data note:** `expectation_decider_dataset.csv` is **synthetic educational sample data**, not real student records. The **Bayes' Theorem** calculation in Panel 7 uses separate historical percentages supplied in the assignment, not the CSV file.

<div align="center">

| 👥 **1,000** | ✅ **33.80%** | 🎲 **1.014** | 🟣 **74.4%** | 🧠 **77.78%** |
|:---:|:---:|:---:|:---:|:---:|
| Total Students | Empirical Pass Rate <code>P(Pass)</code> | Binomial Mean <code>np</code> (<code>n = 3</code>) | Study or Attendance <code>P(A ∪ B)</code> | Bayes <code>P(Pass &#124; High Att.)</code> |

</div>

---

## ❗ Problem Statement

Raw student performance logs rarely tell the full story on their own, making it hard to quantify uncertainty and answer practical academic questions such as:

- 🎯 What is the likelihood that a randomly selected student **passes the final exam**, has **high attendance (> 80%)**, or joins **group discussions**?
- ⚖️ How does **empirical probability** (from observed records) differ from **theoretical probability** (equally likely outcomes)?
- 🎲 If **3 students** are chosen at random, what is the probability that **0, 1, 2 or all 3 pass**?
- 🟣 How many students satisfy **study > 10 hrs/week**, **attendance > 80%**, **both**, or **neither**?
- 🔮 How strongly is **group-discussion participation** associated with passing — and are the two events **independent** or **mutually exclusive**?
- 🧠 Using historical attendance rates, what is the updated probability that a student passes **given high attendance**?
- 📈 How do **average study hours, attendance and previous test scores** compare between students who pass and those who fail?

**Expectation Decider** answers all seven questions clearly across **one clean, reproducible Jupyter Notebook**.

---

## ✨ Features

| Feature | Method / Visual | Description |
|---|---|---|
| 📋 **Dataset Inspection** | `pandas` DataFrame | Shape `(1000, 5)`, `head(10)`, `info()`, missing-value audit (`0` nulls) |
| 🟦 **Event Probabilities** | Empirical counts | Computes `P(A)`, `P(B)` and `P(C)` across all 1,000 students |
| 🟪 **Empirical vs Theoretical** | Formula & code | Compares `P(Pass) = 338/1000` with `P(record) = 1/1000` |
| 🟣 **Binomial Distribution** | Table + Bar Chart | Models `X ~ B(n = 3, p = 0.338)` with mean `1.014` & variance `0.6713` |
| 💙 **Venn Diagram Analysis** | Table + Venn Plot | Partitions students into `A only`, `Both`, `B only` and `Neither` |
| 🔮 **Contingency Table** | `pd.crosstab()` | Cross-tabulates `group_discussion` vs `final_exam_pass` with totals |
| 💗 **Conditional Probability** | Formula & code | Joint `P(G ∩ P)`, marginal `P(P)` and conditional <code>P(P &#124; G = Yes)</code> |
| 💠 **Independence Test** | `np.isclose()` | Checks <code>P(P &#124; G) = P(P)</code> programmatically |
| 🚫 **Mutual Exclusivity Test** | `np.isclose()` | Checks `P(G ∩ P) = 0` programmatically |
| 🔷 **Bayes' Theorem Solver** | Total prob + Bayes | Infers `P(Pass) = 0.6667`, then computes <code>P(Pass &#124; H) = 77.78%</code> |
| 🟢 **Outcome Summary Table** | `groupby().mean()` | Compares mean study hours, attendance & test scores for Pass vs Fail |
| 🎬 **Video Walkthrough** | Google Drive | Full recorded presentation explaining the project step by step |

---

## 🌟 Key Features

| Feature | Description |
|---|---|
| 🧮 **100% Data-Driven** | Every count, probability, mean and variance is calculated directly from `expectation_decider_dataset.csv` |
| 🧼 **Clean Synthetic Dataset** | `1,000` complete records × `5` columns with **zero missing values** (`39.2 KB` memory) |
| 📐 **Theory Meets Code** | Each section pairs clean mathematical notation with well-commented Python code |
| 🌈 **Color-Coded Visuals** | High-contrast Binomial Distribution bar chart and Study vs Attendance Venn Diagram |
| 🔬 **Exact Verification** | Includes built-in sanity checks (`Sum of probabilities = 1.0`, `Venn total = 1000`) |
| 🧭 **Balanced Interpretation** | Explicitly highlights that **probability ≠ certainty** and **association ≠ causation** |
| 🔄 **Fully Reproducible** | Keep the CSV beside the notebook and run all cells top-to-bottom in seconds |
| ♻️ **Lightweight Stack** | Uses only standard Python libraries (`pandas`, `numpy`, `matplotlib`, `math`) |

---

## 📁 Project Structure

```
📦 Expectation-Decider/
 ┣ 📄 README.md                          ← Project documentation (you're here!)
 ┣ 📓 Expectation_Decider.ipynb          ← Main Jupyter Notebook (7 analysis modules + summary)
 ┣ 📊 expectation_decider_dataset.csv    ← Synthetic dataset (1,000 students × 5 columns)
 ┗ 📁 assets/
    ┣ 📊 binomial_distribution.png       ← Binomial Distribution chart (n = 3, p = 0.338)
    ┣ 🟣 venn_diagram.jpg                ← Study Hours & Attendance Venn Diagram
    ┗ 🎞️ video_thumbnail.jpg             ← Clickable presentation thumbnail
```

---

## 🖥️ Analysis Layout

The notebook follows a clean, colour-coded **8-step analytical flow** from raw CSV ingestion to actionable statistical conclusions:

```
┌────────────────────────────────────────────────────────────────────────────┐
│                   🎲 EXPECTATION DECIDER — ANALYSIS FLOW                   │
├────────────────────────┬────────────────────────┬──────────────────────────┤
│  0. Load & Inspect     │  1. Basics & Events    │  2. Empirical vs         │
│  CSV (1,000 × 5)       │  P(A), P(B), P(C)      │     Theoretical          │
│  0 Missing Values      │  Pass · Att · GD       │  0.3380  vs  0.0010      │
├────────────────────────┼────────────────────────┼──────────────────────────┤
│  3. Binomial Model     │  4. Venn Diagram       │  5. Contingency Table    │
│  X ~ B(3, 0.338)       │  Study > 10h &         │  GD × Final Exam Result  │
│  Mean = 1.014          │  Attendance > 80%      │  Joint · Marginal · Cond │
├────────────────────────┼────────────────────────┼──────────────────────────┤
│  6. Event Checks       │  7. Bayes' Theorem     │  8. Summary & Conclusion │
│  Dependent?       YES  │  Historical figures    │  Pass vs Fail Averages   │
│  Mut. Exclusive?  NO   │  P(P | H) = 77.78%     │  Likelihood ≠ Causation  │
└────────────────────────┴────────────────────────┴──────────────────────────┘
```

```
┌────────────────────────────────────────────────────────────────────────────┐
│                       📊 VISUAL OUTPUTS SHOWCASE                           │
├─────────────────────────────────────┬──────────────────────────────────────┤
│   📊 Binomial Distribution          │   🟣 Venn Diagram                   │
│   Students passing out of 3         │   Study Hours (>10h) & Att (>80%)    │
│                                     │                                      │
│        0.4444                       │       ╭──────────╮                   │
│          ██   ┆ Mean = 1.014        │     ╭─┤          ├─╮                 │
│   0.2901 ██   ┆ 0.2269              │     │ │   264    │ │                 │
│     ██   ██   ┆   ██   0.0386       │ 341 │ │   Both   │ │ 139             │
│     ██   ██   ┆   ██     ██         │     ╰─┤          ├─╯                 │
│     0    1    ┆   2      3          │       ╰──────────╯                   │
│   None  One      Two    All 3       │  P(A∪B) = 0.744  ·  Neither: 256     │
└─────────────────────────────────────┴──────────────────────────────────────┘
```

---

## 🧪 Data Preparation & Analysis Workflow

| # | Step | What it does |
|:---:|---|---|
| 1️⃣ | **Load dataset** | Reads `expectation_decider_dataset.csv` with `pd.read_csv()` |
| 2️⃣ | **Inspect structure** | Verifies `(1000, 5)` shape, data types, first 10 rows and `0` missing values |
| 3️⃣ | **Define core events** | Creates boolean masks for `Pass` (`A`), `Attendance > 80%` (`B`) and `Group Discussion = Yes` (`C`) |
| 4️⃣ | **Compare probabilities** | Calculates empirical `P(Pass)` vs theoretical `P(specified record)` |
| 5️⃣ | **Model Binomial `X`** | Computes exact probabilities for `x ∈ {0, 1, 2, 3}`, mean, variance and plots bar chart |
| 6️⃣ | **Build Venn partition** | Counts `A only`, `Both`, `B only` and `Neither`; verifies total equals `1,000` |
| 7️⃣ | **Compute contingency metrics** | Uses `pd.crosstab()` for joint, marginal and conditional probabilities |
| 8️⃣ | **Test relationships** | Uses `np.isclose()` to evaluate independence and mutual exclusivity |
| 9️⃣ | **Apply Bayes' theorem** | Solves total probability for prior `P(Pass)` and updates to <code>P(Pass &#124; High attendance)</code> |
| 🔟 | **Summarise outcomes** | Groups numerical features by `final_exam_pass` to compare Pass vs Fail profiles |

---

## 📋 Dataset & Variables

**📌 Dataset at a glance**

| Metric | Value |
|---|---|
| 📄 File name | `expectation_decider_dataset.csv` |
| 📏 Shape | **1,000 rows × 5 columns** |
| 🧼 Missing values | **0** (100% complete) |
| 💾 Memory usage | **39.2 KB** |
| ✅ Passed | **338** (`33.80%`) |
| ❌ Failed | **662** (`66.20%`) |
| 🧪 Data type | Synthetic educational sample data |

**📌 Columns in the dataset**

| Column | Data Type | Description | Values / Unit |
|---|---|---|---|
| ⏱️ `study_hours` | `float64` | Number of hours studied per week | Hours / week |
| 📅 `attendance` | `float64` | Lecture attendance percentage | `%` |
| 💬 `group_discussion` | `str` | Participation in group discussions | `Yes` / `No` |
| 📝 `previous_test_score` | `int64` | Previous internal-test marks | Out of `100` |
| 🎓 `final_exam_pass` | `str` | Final examination result | `Pass` / `Fail` |

**📌 Sample records (first 5 rows from notebook)**

| # | `study_hours` | `attendance` | `group_discussion` | `previous_test_score` | `final_exam_pass` |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 12.1 | 78.0 | Yes | 60 | 🔴 Fail |
| 1 | 7.4 | 66.9 | No | 52 | 🔴 Fail |
| 2 | 13.6 | 74.7 | No | 75 | 🔴 Fail |
| 3 | 14.3 | 87.8 | Yes | 75 | 🟢 Pass |
| 4 | 4.2 | 73.6 | No | 82 | 🔴 Fail |

---

## 🟦 Panel 1 — Probability Basics & Events

> Core terminology covered: **Experiment · Outcome · Sample Space `{Pass, Fail}` · Event · Complement `P(A′) = 1 − P(A)` · Joint Event `A ∩ B` · Marginal Probability · Conditional Probability `P(A | B)`**.

| Event | Definition | Favourable | Total | Probability | Percentage | Visual |
|---|---|:---:|:---:|:---:|:---:|---|
| 🅰️ **Event A** | Student passed final exam | **338** | 1,000 | **`0.338`** | **33.8%** | 🟪🟪🟪 |
| 🅱️ **Event B** | Attendance `> 80%` | **403** | 1,000 | **`0.403`** | **40.3%** | 🟦🟦🟦🟦 |
| 🅲 **Event C** | Joined group discussion (`Yes`) | **450** | 1,000 | **`0.450`** | **45.0%** | 🟩🟩🟩🟩🟩 |

> [!TIP]
> ✅ **Reading it:** fewer than half of the students passed (**33.8%**), while **40.3%** maintained attendance above 80% and **45.0%** participated in group discussions.

---

## 🟪 Panel 2 — Empirical vs Theoretical Probability

> Compares probability estimated from **observed data** with probability derived from **equally likely outcomes**.

| Type | Formula | Calculation | Probability | Percentage |
|---|---|---|:---:|:---:|
| 📊 **Empirical** `P(Pass)` | $\frac{\text{Students who passed}}{1000}$ | `338 / 1000` | **`0.3380`** | **33.80%** |
| 🎲 **Theoretical** `P(specified record)` | $\frac{1}{1000}$ | `1 / 1000` | **`0.0010`** | **0.10%** |

> [!NOTE]
> The theoretical example calculates the chance of picking **one specific record** at random from 1,000 equally likely records — not predicting whether that student passes.

---

## 🟣 Panel 3 — Binomial Distribution

> Let **$X$ = number of students who pass out of 3 randomly selected students**. Assuming independent selections with constant pass probability $p = 0.3380$:

$$X \sim B(n = 3,\; p = 0.3380), \qquad P(X = x) = \binom{3}{x} p^x (1 - p)^{3 - x}, \quad x \in \{0, 1, 2, 3\}$$

| $X$ | Meaning | `P(X = x)` (exact) | Rounded | Percentage | Visual |
|:---:|---|:---:|:---:|:---:|---|
| **0** | Nobody passes | `0.290118` | **`0.2901`** | **29.01%** | 🟦🟦🟦🟦🟦🟦 |
| **1** | One passes *(mode)* | `0.444379` | **`0.4444`** | **44.44%** | 🟪🟪🟪🟪🟪🟪🟪🟪🟪 |
| **2** | Two pass | `0.226889` | **`0.2269`** | **22.69%** | 💗💗💗💗💗 |
| **3** | All three pass | `0.038614` | **`0.0386`** | **3.86%** | 🩵 |

<div align="center">

| 📈 **Expected Value (Mean)** | 📐 **Variance** | ✅ **Probability Sum Check** |
|:---:|:---:|:---:|
| $np = 3 \times 0.3380 =$ **`1.0140`** | $np(1 - p) = 3 \times 0.3380 \times 0.6620 =$ **`0.6713`** | **`1.0000`** *(0.9999999999999998)* |

<br/>

<img src="assets/binomial_distribution.png" alt="Binomial Distribution — students passing out of 3 (n = 3, p = 0.338)" width="780"/>

*Binomial distribution for 3 randomly selected students showing the highest probability at `X = 1` (**0.4444**) and mean dashed line at **1.014**.*

</div>

> [!TIP]
> ✅ **Reading it:** in a random group of 3 students, **exactly 1 passing** is the most likely outcome (**44.44%**), while **all 3 passing** happens only **3.86%** of the time. On average, about **1.014 students** pass. *(For strict sampling without replacement from 1,000 students, a hypergeometric model would be exact.)*

---

## 💙 Panel 4 — Venn Diagram: Study Hours & Attendance

> Defines two study-habit events across all **1,000 students**:
> - **A:** `study_hours > 10` hours per week (**605 students total**, `P(A) = 0.605`)
> - **B:** `attendance > 80%` (**403 students total**, `P(B) = 0.403`)

| Region | Set Notation | Students | Share | Visual |
|---|---|:---:|:---:|---|
| 🟣 **Study > 10 hrs only** | $A \cap B'$ | **341** | **34.1%** | 🟪🟪🟪🟪🟪🟪🟪 |
| 🔷 **Both conditions** | $A \cap B$ | **264** | **26.4%** | 🟦🟦🟦🟦🟦 |
| 💚 **Attendance > 80% only** | $B \cap A'$ | **139** | **13.9%** | 🟩🟩🟩 |
| ⚪ **Neither condition** | $(A \cup B)'$ | **256** | **25.6%** | 🟪🟪🟪🟪🟪 |
| 🏁 **Total (check)** | $S$ | **1,000** | **100.0%** | — |

<div align="center">

| 🔗 **Union `P(A ∪ B)`** | 🤝 **Intersection `P(A ∩ B)`** | 🚫 **Neither `P((A ∪ B)')`** |
|:---:|:---:|:---:|
| **`0.744`** *(744 students)* | **`0.264`** *(264 students)* | **`0.256`** *(256 students)* |

<br/>

<img src="assets/venn_diagram.png" alt="Venn Diagram — Study Hours and Attendance (1,000 students)" width="780"/>

*Overlap between studying more than 10 hours/week (`A`) and attending more than 80% of lectures (`B`).*

</div>

> [!TIP]
> ✅ **Reading it:** **74.4%** of students meet **at least one** good-habit threshold (`341 + 264 + 139 = 744`), while **256 students (25.6%)** meet neither.

---

## 🔮 Panel 5 — Contingency Table & Probabilities

> Cross-tabulates **`group_discussion` (`G`: Yes / No)** against **`final_exam_pass` (`P`: Pass / Fail)**.

| Group Discussion | 🟢 Pass | 🔴 Fail | Total | Pass Rate (within row) |
|---|:---:|:---:|:---:|:---:|
| **Yes** | **224** | 226 | **450** | **49.78%** |
| **No** | **114** | 436 | **550** | **20.73%** |
| **Total** | **338** | **662** | **1,000** | **33.80%** |

| Probability Type | Formula | Calculation | Value | Percentage |
|---|---|---|:---:|:---:|
| 🤝 **Joint** `P(G ∩ P)` | $\frac{\text{Participate and Pass}}{1000}$ | `224 / 1000` | **`0.2240`** | **22.40%** |
| 📊 **Marginal** `P(P)` | $\frac{\text{Total Pass}}{1000}$ | `338 / 1000` | **`0.3380`** | **33.80%** |
| 🎯 **Conditional** <code>P(P &#124; G = Yes)</code> | $\frac{P(P \cap G)}{P(G)}$ | `224 / 450` | **`0.4978`** | **49.78%** |

> [!TIP]
> ✅ **Reading it:** students who participated in group discussions passed at **49.78%** — **more than double** the pass rate of non-participants (**20.73%**).

---

## 💠 Panel 6 — Independence & Mutual Exclusivity

> Evaluates the relationship between **group-discussion participation (`G`)** and **passing the final exam (`P`)**.

| Test | Condition | Calculated Comparison | Result | Conclusion |
|---|---|---|:---:|---|
| ⚖️ **Independence** | $P(P \mid G) = P(P)$ | `0.4978` vs `0.3380` | ❌ **`False`** | **Dependent** — participation shifts pass probability |
| 🚫 **Mutual Exclusivity** | $P(G \cap P) = 0$ | `0.2240` vs `0` | ❌ **`False`** | **Not mutually exclusive** — 224 students both joined & passed |

> [!IMPORTANT]
> Because `P(Pass | Group discussion = Yes)` (`0.4978`) differs noticeably from `P(Pass)` (`0.3380`), the two events are **statistically dependent** in this dataset.

---

## 🔷 Panel 7 — Bayes' Theorem Application

> [!WARNING]
> **Separate historical inputs:** This section uses the **historical percentages supplied in the assignment**, **not** the generated CSV dataset.

**Given historical percentages:**
- 70% of passing students had high attendance: $P(H \mid P) = 0.70$
- 40% of failing students had high attendance: $P(H \mid F) = 0.40$
- 60% of all students had high attendance: $P(H) = 0.60$

**Step 1 — Law of Total Probability** (let $q = P(\text{Pass})$):

$$0.60 = 0.70q + 0.40(1 - q) \implies 0.20 = 0.30q \implies q = \mathbf{0.6667}$$

**Step 2 — Bayes' Theorem:**

$$P(P \mid H) = \frac{P(H \mid P) \cdot P(P)}{P(H)} = \frac{0.70 \times 0.6667}{0.60} = \mathbf{0.7778} = \mathbf{77.78\%}$$

| Quantity | Value | Percentage |
|---|:---:|:---:|
| 📥 Prior `P(Pass)` *(inferred from history)* | **`0.6667`** | **66.67%** |
| 📤 Posterior <strong><code>P(Pass &#124; High attendance)</code></strong> | **`0.7778`** | **77.78%** |
| 📈 Belief lift from knowing high attendance | **`+0.1111`** | **+11.11 pp** |

---

## 🟢 Panel 8 — Summary by Final Exam Result

> Compares mean numerical indicators grouped by `final_exam_pass` (`df.groupby("final_exam_pass").mean().round(2)`).

| Final Exam Result | Students | Avg Study Hours / Week | Avg Attendance (%) | Avg Previous Test Score |
|---|:---:|:---:|:---:|:---:|
| 🔴 **Fail** | **662** | `10.10` hrs | `74.83%` | `67.05` / 100 |
| 🟢 **Pass** | **338** | **`12.48` hrs** | **`80.71%`** | **`80.01` / 100** |
| ✨ **Gap (Pass − Fail)** | — | **`+2.38` hrs** | **`+5.88%`** | **`+12.96` marks** |

> [!TIP]
> ✅ **Reading it:** passing students average **+2.38 more study hours/week**, **+5.88% higher attendance**, and **+12.96 more marks** on the previous internal test.

---

## 🛠 Tech Stack

| Technology | Purpose |
|---|---|
| 🐍 **Python 3.14.4** | Core programming language for calculations and logic |
| 📓 **Jupyter Notebook** | Interactive markdown + code + inline visual documentation |
| 🐼 **Pandas** | CSV loading, inspection, boolean filtering, `crosstab()` and `groupby()` |
| 🔢 **NumPy** | Numerical arrays (`np.arange`) and tolerance checks (`np.isclose`) |
| 📊 **Matplotlib** | Binomial bar chart and Venn diagram plotting (`patches.Circle`) |
| 🧮 **`math.comb`** | Exact binomial coefficients $\binom{n}{x}$ |
| 🎨 **Shields.io & Typing SVG** | Colorful GitHub badges and animated hero header |

---

## 🏆 Results & Insights

| Panel | Key Insight |
|---|---|
| 👥 **Dataset Overview** | **1,000 complete records**, `0` missing values; **338 passed (33.80%)** and **662 failed (66.20%)** |
| ⚖️ **Empirical vs Theoretical** | Observed pass rate is **`0.3380`**, while randomly picking 1 specific student is **`0.0010`** |
| 🎲 **Binomial (`n = 3`)** | **1 student passing** is most likely (**44.44%**); mean = **`1.014`**, variance = **`0.6713`** |
| 🟣 **Venn Overlap** | **744 students (74.4%)** study > 10 hrs **or** attend > 80%; **264** do **both**; **256** do **neither** |
| 🔮 **Group Discussion** | Pass rate jumps from **20.73%** (`No`) to **49.78%** (`Yes`) — more than **2.4× higher** |
| 💠 **Event Checks** | `group_discussion` and `final_exam_pass` are **dependent** and **not mutually exclusive** |
| 🔷 **Bayes' Theorem** | Given separate historical figures, high attendance lifts pass probability from **66.67% → 77.78%** |
| 🟢 **Pass vs Fail Profile** | Passing students average **`12.48` hrs**, **`80.71%` attendance**, and **`80.01` previous marks** |

> [!CAUTION]
> **Remember:** Probability measures **likelihood, not certainty**, and this synthetic sample shows **association, not causation**.

---

## 💡 Advantages

- ⚡ **Beginner-Friendly & Structured** — takes you step by step from probability basics to Bayes' theorem
- 🧮 **Exact & Reproducible** — every number is generated live from the CSV with zero hard-coded outputs
- 🌈 **Colorful Visual Storytelling** — clean Binomial chart and Venn diagram make concepts effortless to grasp
- ✅ **Built-In Sanity Checks** — verifies probability sum (`≈ 1.0`) and Venn partition sum (`= 1,000`)
- 📐 **Math + Code Together** — formulas sit right above the Python cells that implement them
- 🧼 **Zero Data Quality Issues** — `1,000 × 5` synthetic dataset with `0` missing entries
- 🪶 **Minimal Dependencies** — runs anywhere with standard Python data-science libraries
- 🎬 **Presentation Included** — accompanied by a full Google Drive video walkthrough
- 🌱 **Easy to Extend** — ready for logistic regression, correlation heatmaps, hypothesis tests or hypergeometric exact models

---

## ▶️ How to Open & Use

1. 🎬 **[Watch the project presentation on Google Drive](https://drive.google.com/file/d/1UdXku2RrwFGCwNMezTBnLh-yQ8r3QB15/view?usp=drive_link)** for a guided walkthrough. 
2. 💻 Make sure **Python 3** and **Jupyter Notebook** (or VS Code with Jupyter extension) are installed.
3. 📦 Install the required packages if you haven't already:
   ```bash
   pip install pandas numpy matplotlib jupyter
   ```
4. 📂 Place `expectation_decider_dataset.csv` and `Expectation_Decider.ipynb` in the **same folder**.
5. 🚀 Launch the notebook:
   ```bash
   jupyter notebook Expectation_Decider.ipynb
   ```
6. ▶️ Click **Kernel → Restart & Run All** to reproduce every table, metric and chart.

---

## 🎬 Project Presentation

<div align="center">

<a href="https://drive.google.com/file/d/1UdXku2RrwFGCwNMezTBnLh-yQ8r3QB15/view?usp=drive_link">
  <img src="assets/video_thumbnail.png" alt="Click to watch the Expectation Decider Project Presentation" width="760"/>
</a>

**👆 Click the thumbnail to watch the full project presentation on Google Drive**

[![Watch on Google Drive](https://img.shields.io/badge/Google_Drive-Watch_the_Presentation-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1UdXku2RrwFGCwNMezTBnLh-yQ8r3QB15/view?usp=drive_link)

</div>

| 🎞️ Detail | Info |
|---|---|
| ☁️ **Hosted on** | Google Drive |
| 🎲 **Project** | Expectation Decider — Probability & Statistical Analysis |
| 📊 **Topics covered** | Probability Basics · Empirical vs Theoretical · Binomial · Venn Diagram · Contingency Table · Independence · Bayes' Theorem |
| 🛠️ **Built with** | Python, Pandas, NumPy, Matplotlib & Jupyter Notebook |

**What the presentation covers**

| Step | What you will see |
|:---:|---|
| 📋 **1** | **Project objective & dataset overview** — 1,000 synthetic student records and 5 columns |
| 🟦 **2** | **Core probability events & empirical vs theoretical** comparison |
| 🟣 **3** | **Binomial distribution (`n = 3, p = 0.338`)** — chart, mean and variance walkthrough |
| 💙 **4** | **Venn diagram** — overlap between study hours (`> 10h`) and attendance (`> 80%`) |
| 🔮 **5** | **Contingency table & event checks** — joint, marginal, conditional, independence & mutual exclusivity |
| 🔷 **6** | **Bayes' theorem & final conclusion** — <code>P(Pass &#124; High attendance) = 77.78%</code> and Pass vs Fail summary |

---

</div>

---

## 📄 License

```
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
```

---

## 👩‍💻 Author

<div align="center">

| | |
|---|---|
| 👤 **Name** | _KRINA GHORI_ |
| 🐍 **Tools** | Python · Pandas · NumPy · Matplotlib · Jupyter Notebook |
| 📁 **Project** | Expectation Decider — Probability & Statistical Analysis |
| 💡 **Purpose** | Educational probability modelling and statistical analysis of student outcomes |

<br/>

Made with 💜 using **Python & Jupyter**

![Python Love](https://img.shields.io/badge/Made%20with-%F0%9F%92%9C%20Python-7C3AED?style=for-the-badge&logo=python&logoColor=white)

</div>

---

## 🙏 Acknowledgements

- 🐍 **Python & Jupyter Community** — for the interactive computing tools behind this analysis
- 🐼 **Pandas, NumPy & Matplotlib Teams** — for reliable data wrangling, numerical routines and plotting
- 📚 **Probability & Statistics Textbooks / Resources** — for foundational formulas in Binomial distributions, conditional probability and Bayes' theorem
- 💻 **Open Source Community** — for README badge tools (shields.io) and typing SVG animations
- 🎓 **All learners** — who explore data to turn mathematical concepts into real intuition

---

<div align="center">

⭐ **Star this repo if you found it helpful!** ⭐

</div>

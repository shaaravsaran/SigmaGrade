# SigmaGrade — Real-Time Branch Grade Intelligence & Relative Cutoff Portal

> **Stop guessing where the curve lands. Track live branch cutoffs, model your Endsem targets, and engineer your CGPA.**

## The Problem with Relative Grading
In university relative grading systems, raw scores rarely tell the full story. A 68/100 might earn an **A** in a tough theoretical course or a **B** in an easy elective—and students usually find out only after final transcripts are locked. Traditional GPA calculators operate in a vacuum, ignoring class distributions, branch-specific grading leniency, and live peer performance.

**SigmaGrade** replaces guesswork with statistical clarity. Built as a lightweight, zero-backend web portal, it combines live branch-scoped score updates, Gaussian relative cutoff modeling ($\mu + k\sigma$), 3-year semester archives, and institutional senior insights into a single unified academic command center.

---

## Core Capabilities

### 1. Live Branch Marks Portal & Dynamic Target Recalculation
* **Real-Time Cutoff Shifts:** Students select their **Branch** (`CSE`, `ECE`, `ME`, `EE`, `CE`), **Semester**, and **Course**, submit their evaluated scores, and immediately see live cutoffs (`A+` through `D`) shift as new marks arrive.
* **Adaptive Endsem Targets:** Every time live cutoffs move, SigmaGrade automatically recalculates the exact End-Semester marks and percentage required to lock in your target grade (`A+`, `A`, `B+`, `B`).
* **Strict Top-Scorer Anonymity:** Highest scorers and top cohort leaders are automatically masked (`Anonymous Topper (Highest Masked)`) to protect student privacy while preserving full statistical accuracy.

### 2. Interactive Gaussian Cohort Bell Curve
* **Visual Standing:** Maps your score onto a live branch histogram and Gaussian distribution curve with dynamic cutoff markers and a live **"YOU"** indicator.
* **Multi-Model Calibration:** Compare **Standard Gaussian ($\mu + k\sigma$)**, **Lenient Relative**, and **Percentile Quota** grading formulas.

### 3. Past 3-Year × Semester Cutoff Archive
* **Historical Benchmarks:** Browse `2023`, `2024`, `2025`, 3-year rolling averages, and **Live 2026** cohort estimates across `Sem 1` through `Sem 6` for every branch.

### 4. Interactive "What-If" CGPA & SGPA Simulator + Senior Playbooks
* **Trajectory Modeling:** Test different target grades across ongoing courses to see immediate impacts on your **Current Sem SGPA** and **Cumulative CGPA**, backed by branch-specific exam tips from seniors under the senior playbooks feature.

---

## Quick Start

1. **Live Web Access:** Open `https://<your-username>.github.io/sigmagrade/` in any desktop or mobile browser.
2. **Run Locally:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/sigmagrade.git
   cd sigmagrade
   open index.html

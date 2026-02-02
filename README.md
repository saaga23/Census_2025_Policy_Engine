# Census 2025: Demographic Policy Decision Engine

### 1. The "So What?" (Project Mandate)
Local governments frequently misallocate budget due to outdated or static demographic data. This project implements a **data-driven policy recommendation engine** that ingests raw census microdata to output statistically significant investment strategies.

**Core Objective:** Determine the optimal allocation of a theoretical budget surplus between **Infrastructure Construction** (High-Density Housing) vs. **Social Investment** (Schools/Elderly Care) based on population density, age distribution, and commuter trends.

### 2. Methodological Rigor
* **Audit-First Cleaning:** Instead of silently dropping corrupt data, this pipeline implements an **Audit Trail Mechanism**. Inconsistent records (e.g., "Minors with Marital Status", "Elderly Students") are flagged in a separate vector, preserving data integrity for human review.
* **Sensitivity Analysis:** Policy decisions are tested against parameter variations to ensure recommendations are not artifacts of noise.
* **Sample Size:** Pilot analysis conducted on **N=8,552** records. 
    * *Scale Note:* For full national deployment (N > 10M), the Pandas backend would be migrated to PySpark to handle distributed memory constraints.

### 3. Key Metrics & Evaluation
The analysis utilizes **Population Pyramids** and **Commuter Flow Ratios** to drive decisions:
* **Dependency Ratio:** Calculated to measure the economic pressure on the working-age population.
* **Commuter Index:** Identifies "dormitory towns" requiring transport infrastructure vs. "economic hubs" requiring commercial zoning.

### 4. Tech Stack
* **Core:** Python 3.9+, Pandas (Vectorized cleaning).
* **Visualization:** Matplotlib (Publication-ready plotting).
* **Input:** Raw CSV Census Microdata (Faker-generated 1881-emulation format).

### 5. Quick Start
1.  **Install Dependencies:**
    ```bash
    pip install pandas numpy matplotlib
    ```
2.  **Load Data:**
    Ensure `T3A_C24census5.csv` is in the `data/` directory.
3.  **Run Analysis:**
    Execute the notebook to generate the `fig_age_pyramid.png` and the final policy report.

### 6. Repository Structure
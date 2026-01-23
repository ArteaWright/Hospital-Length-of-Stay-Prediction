# Predicting Hospital Length of Stay: Supporting Smarter Capacity Decisions (Random Forest Regressor Model)

## A Real Operational Challenge

Hospitals can operate under constant pressure. Beds are finite, staff are stretched, and patient inflow is rarely predictable. When patients remain admitted longer than expected, the effects cascade quickly. Departments become congested and operational costs rise.

This analysis addresses a question hospital leaders face every day:

> **Can we have clearer expectations of how long a patient is likely to stay to manage beds, staff, and services more efficiently?**

Using admission data, this analysis examines the operational and management factors that influence patient length of stay (LOS) and develops a machine learning model that provides early, data‑driven estimates. The intent is practical: **help hospital management move from reactive decisions to proactive planning**.

The resulting Random Forest model predicts patient length of stay with a **precision of 0.86**, using information typically available at or shortly after admission.

---

## Why Length of Stay Deserves Managerial Attention

Length of stay is often viewed as a downstream outcome, but from a management perspective, it can be a leading indicator of operational stress.

When LOS is underestimated:

* Bed availability gets unpredictable
* Staffing plans can be disruptive
* High‑demand departments can experience lengthy congestion
* Revenue lost through inefficient patient flow and delayed admissions

However, when LOS is anticipated with a reasonable level of accuracy:

* Capacity can be anticipated in advance
* Staffing adjustments can be made earlier
* Bottlenecks can be mitigated before they escalate
* Hospital overflow becomes preventable rather than inevitable

This analysis does not aim to guide clinical treatment or diagnosis, only designed to support **operational and managerial decision‑making. Human and machine collaboration**.

---

## The Data: Capturing How Care Is Delivered

The dataset holds anonymized hospital admission records. Reflecting real operational conditions within a hospital environment.

Rather than focusing on detailed clinical diagnoses, the data emphasizes the **context in which care is delivered**, including:

* Department and ward code assignment
* Types of admission (emergency, urgent, trauma, etc.)
* Severity of illness classification
* Staffing availability at the time of admission
* Hospital capacity indicators, such as available rooms
* Patient demographic and administrative attributes

### Outcome of Interest

* **Stay (In Days):** Total number of days a patient remained admitted

All personal identifiers were removed to ensure responsible and ethical use of the data.

---

## Drivers of Longer Stays

Before prediction, the analysis focused on understanding patterns that contribute to extended hospital stays.

Questions explored included:

* Which departments consistently experience longer admissions?
* How does the severity of illness affect predictability and capacity constraints?
* What role do staffing levels and room availability play?
* Are certain admission types more likely to create downstream congestion?

Exploratory analysis revealed that length of stay is influenced by a combination of **illness severity and operational context**. Departments, admission type, and available resources all contribute meaningfully to how long patients remain admitted.

These findings are valuable on their own, offering managers insight into where pressure points tend to emerge.

---

## Predictive Support

Several modeling approaches were evaluated to translate these insights into something actionable:

* Linear Regression, as a baseline
* Decision Tree Regression
* Random Forest Regression

### Why Random Forest

The Random Forest approach was selected because it:

* Captured complex, non‑linear relationships common in hospital operations
* Performed well with mixed clinical and operational data
* Remains robust to real‑world variability
* Provides feature importance, supporting transparency
* Performed well in comparison to other approaches

---

## Model Performance

* **Model:** Random Forest Regressor  
* **Primary Metric:** R²  
* **Test Performance:** **R² = 0.86**

The model explains approximately **86% of the observed variation in patient length of stay** using information available early in the admission process. This indicates that the key operational and administrative factors driving length of stay are well captured by the model.

Feature importance analysis shows that department, type of admission, severity of illness, and resource availability are among the strongest contributors to predicted length of stay.

---

## Practical Implications for Hospital Management

While exploratory in nature, the implications are operationally relevant:

* Early identification of patients likely to require longer stays
* Improved anticipation of department‑level pressure
* Better planning for bed turnover and staffing needs
* Data‑supported discussions around capacity constraints

This work is best viewed as a **decision‑support capability** and a way to complement managerial judgment with quantitative insight. Humane and machine collaboration.

---

## Running the Analysis

You can run this analysis using either a standard Python environment or a Conda-based setup (Anaconda or Miniconda).

### Option 1: Using Conda (Recommended)
```bash
# Clone the repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

# Create a new conda environment
conda create -n hospital-los python=3.9
conda activate hospital-los
```

### Option 2:
# Install dependencies
pip install -r requirements.txt

# Launch the notebook
jupyter notebook


```bash
# Clone the repository
git clone https://github.com/your-username/your-repo-name.git

# Install dependencies
pip install -r requirements.txt

# Launch the notebook
jupyter notebook
```
---

## Limitations and Responsible Use

* Predictions reflect historical patterns and may not capture sudden operational changes
* Results may vary across hospitals with different workflows and policies
* This work is **not intended for clinical decision‑making**

---

## Opportunities for Extension

* Real‑time length‑of‑stay estimation at admission
* Integration with operational dashboards
* Explainability using SHAP values
* Validation across multiple hospital systems

---

## Technology

* Python
* Pandas, NumPy
* Scikit‑learn
* Matplotlib, Seaborn
* Jupyter Notebook

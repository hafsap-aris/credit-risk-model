# credit-risk-model

## Credit Scoring Business Understanding

In modern financial risk management, building a credit scoring model requires balancing strict regulatory guidelines, robust mathematical modeling, and strategic business objectives. This section explores the fundamental concepts governing our credit risk modeling approach.

---

### 1. Basel II Accord & The Need for Model Interpretability

The **Basel II Accord** framework places a strong emphasis on risk measurement and capital adequacy through three core pillars:
1. **Minimum Capital Requirements** (calculating credit, market, and operational risk).
2. **Supervisory Review** (internal assessment processes and systemic oversight).
3. **Market Discipline** (robust public disclosures).

#### How Basel II influences the need for interpretable and well-documented models:
* **Internal Ratings-Based (IRB) Approach:** Under Basel II, financial institutions are allowed to use their own internal models to estimate key risk parameters—specifically the Probability of Default ($PD$), Loss Given Default ($LGD$), and Exposure at Default ($EAD$). Because these estimates directly dictate how much capital a bank must hold reserve, regulators require absolute transparency.
* **Auditability and Compliance:** Black-box models cannot be easily validated by internal risk committees or external regulatory bodies. An interpretable and comprehensively documented model ensures that the logical and statistical relationships between input features and default risk are mathematically sound and legally compliant.
* **Fair Lending and "Right to Explanation":** Regulators mandate that banks must be able to explain *why* a customer was denied credit. This requires clear feature attribution (e.g., scorecards with Weight of Evidence) so that adverse action notices can cite specific, actionable reasons.

---

### 2. The Role of Proxy Variables for "Default" & Associated Business Risks

In ideal credit scoring datasets, a clear, historical "default" label is explicitly provided. However, in new financial products, alternative lending, or newer datasets, a direct "default" label is often missing. 

To overcome this, we must define a **proxy variable** (e.g., defining a "default" as any customer who is **"90+ Days Past Due (DPD) within a 12-month performance window"** or who has undergone debt restructuring).

#### Why a proxy variable is necessary:
Without historical default tags, machine learning models have no target variable ($Y$) to train on. A proxy translates complex, continuous payment behaviors into a binary classification target ($0$ = Good, $1$ = Bad), allowing the model to learn and establish risk thresholds.

#### Business risks introduced by proxy-based prediction:
* **Target Misclassification (Label Noise):** A customer who is 90 days late might eventually pay back their loan in full (a "false bad"), while a customer who is 60 days late but constantly rolling over high-interest debt might be classified as "good" despite being highly risky (a "false good").
* **Performance Window Bias:** If the observation window used to define the proxy is too short (e.g., only looking at 3 months of repayment history), the model will fail to capture defaults that naturally occur later in the loan lifecycle (e.g., month 9 or 12).
* **Adverse Selection:** If the proxy underrepresents actual defaults, the bank may inadvertently lower its underwriting standards, leading to a surge in non-performing loans (NPLs) and severe capital erosion.

---

### 3. Model Trade-offs: Simple (Logistic Regression + WoE) vs. High-Performance (Gradient Boosting)

Choosing the right algorithm is a strategic decision that pits regulatory safety against predictive power. Below is a comparative breakdown of the two primary methodologies used in financial contexts:

| Evaluation Dimension | Simple Model: Logistic Regression + WoE (Weight of Evidence) | High-Performance Model: Gradient Boosting (e.g., XGBoost, LightGBM) |
| :--- | :--- | :--- |
| **Interpretability** | **Extremely High.** Easily transformed into a standard "credit scorecard." Features are monotonic, and business users can clearly see how every point is earned. | **Low (Black-Box).** Relies on complex ensembles of decision trees. Feature relationships are non-linear and highly interactive, making direct attribution difficult. |
| **Predictive Power (Gini/AUC)** | **Moderate.** Struggles to naturally capture complex, non-linear interactions unless they are manually engineered beforehand. | **High.** Automatically captures high-degree interactions and non-linear patterns, yielding superior accuracy and lower default rates. |
| **Regulatory Approval** | **Highly Favored.** Widely accepted by global regulators due to its mathematical simplicity, stability, and ease of auditing. | **Challenging.** Requires advanced explainability frameworks (e.g., SHAP, LIME) to satisfy regulators, which adds compliance overhead and model risk. |
| **Risk of Overfitting** | **Very Low.** The linear nature of the algorithm makes it highly robust to noise and stable when deployed on out-of-time datasets. | **Moderate to High.** Highly susceptible to memorizing noise in training data. Requires careful hyperparameter tuning and regularization. |

#### Strategic Recommendation in a Regulated Financial Context:
A common industry standard is to use **Gradient Boosting models as a benchmark (challenger model)** to find the upper bound of predictive performance, while deploying a **Logistic Regression + WoE scorecard (champion model)** for actual production and regulatory reporting. This ensures the business benefits from the maximum possible safety, compliance, and explanation capability, while actively understanding what predictive power is being left on the table. 
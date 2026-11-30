# Avishkar Hackathon 2026: Gear Safety Classifier

## Problem Overview
Predicting mechanical gear failure risk (`0 = Safer`, `1 = High Risk`) from operational and geometric parameters (`module_mm`, `teeth`, `face_width_mm`, `torque_Nm`, `rpm`, `tensile_strength_MPa`, `operating_temp_C`), prioritizing **High-Risk Recall** to prevent catastrophic industrial failures.

## Physics-Based Feature Engineering
To capture mechanical failure mechanics beyond raw inputs, 7 domain-specific features were engineered:
- **Pitch Circle Diameter (`pitch_diameter_mm`):** $m \times z$
- **Tangential Force (`tangential_force_N`):** $\frac{2000 \times T}{d}$
- **Lewis Bending Stress Proxy (`bending_stress_MPa`):** $\frac{F_t}{b \times m}$
- **Safety Factor (`safety_factor`):** $\frac{\sigma_{\text{tensile}}}{\sigma_{\text{bending}}}$
- **Transmitted Power (`power_kW`):** $\frac{2\pi N T}{60000}$
- **Pitch Line Velocity (`pitch_velocity_ms`):** $\frac{\pi d N}{60000}$
- **Thermal Stress Ratio (`temp_stress_ratio`):** $\frac{T_{\text{op}}}{\text{Safety Factor}}$

## Models & Performance Comparison
Multiple classifiers were trained on `train.xlsx` (480 samples) and evaluated on `test.xlsx` (120 samples):
- **Random Forest:** Accuracy `91.67%` | High-Risk Recall `92.59%` | F1-Score `0.9091`
- **Gradient Boosting:** Accuracy `91.67%` | High-Risk Recall `90.74%` | F1-Score `0.9074`
- **XGBoost:** Accuracy `92.50%` | High-Risk Recall `92.59%` | F1-Score `0.9174`
- **Soft-Voting Ensemble (Threshold = 0.35):** Accuracy `91.67%` | High-Risk Recall `92.59%` | F1-Score `0.9091` (Minimized False Negatives to 4/54)

## Repository Files
- `solution.ipynb`: End-to-end preprocessing, feature engineering, model comparison, threshold tuning, and prediction pipeline.
- `gear_safety_predictions.xlsx`: Final test predictions with risk probabilities and safety labels.
- `train.xlsx` & `test.xlsx`: Hackathon datasets.

## AI Tools Disclosure
In accordance with the Avishkar Hackathon 2026 Code of Conduct, AI assistance was used for code structuring, debugging environment issues, and documentation formatting. All feature engineering logic, model selection, and validation were executed and verified by the team.

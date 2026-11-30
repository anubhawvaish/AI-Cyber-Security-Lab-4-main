# AI in Cyber Security – Lab Assignment 4

## Explainable and Privacy-Aware AI Threat Alert

### Project Overview
This project demonstrates an AI-based login threat detection system using Python and a Decision Tree Classifier. It analyzes login activity, predicts whether an activity is Normal or Suspicious, explains model decisions, protects personal identifiers and generates responsible security alerts.

The project is implemented using Google Colab as part of the AI in Cyber Security Lab (ENSP355).

### Objectives
- Generate login activity predictions with confidence scores.
- Identify important features influencing model predictions.
- Perform controlled sensitivity testing.
- Apply privacy masking to IP addresses and account IDs.
- Generate responsible security alerts with severity, reasons and recommended actions.
- Include human review for uncertain or high-risk alerts.

### Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Decision Tree Classifier

### Experiments Covered

**Q1. Baseline Predictions with Confidence**
- Created five sanitized login activity records.
- Predicted Normal or Suspicious login activity.
- Calculated prediction confidence.
- Identified the lowest-confidence prediction.

**Q2. Feature Importance and Explanation**
- Calculated feature importance using the Decision Tree model.
- Sorted features by importance.
- Generated a feature importance bar chart.
- Explained the top three important features.

**Q3. Controlled Sensitivity Test**
- Selected a baseline login record.
- Changed failed login attempts from 2 to 8.
- Compared old and new predictions and confidence scores.
- Observed the model's sensitivity to input changes.

**Q4. Privacy Masking and Responsible-Use Rules**
- Masked IP addresses.
- Masked account identifiers.
- Displayed privacy-protected records.
- Implemented four privacy and responsible-use rules.

**Q5. Responsible Alert Generation**
- Generated security alerts.
- Assigned Low, Medium or High severity.
- Identified reasons for suspicious activity.
- Suggested recommended actions.
- Included human-review status.

### Features Used by the Model

| Feature | Description |
|---|---|
| failed_logins | Number of failed login attempts |
| login_hour | Hour of login |
| new_device | Indicates whether a new device was used |
| download_mb | Amount of data downloaded in MB |

### Project Structure

```text
AI-Cyber-Security-Lab-4/
│
├── AI_Cyber_Security_Lab_Assignment_4.ipynb
└── README.md
```

### How to Run the Project

1. Open the Google Colab notebook.
2. Run all cells sequentially.
3. The Decision Tree model will be trained using the sample dataset.
4. Execute the five experiments.
5. Observe the prediction tables, charts, sensitivity results and final security alerts.

### Expected Outcomes
- Login activity classification.
- Prediction confidence scores.
- Feature importance visualization.
- Before-and-after sensitivity comparison.
- Privacy-masked identifiers.
- Responsible security alert generation.

### Limitations
This project uses a small sample dataset for educational purposes. The model's predictions are not proof of an actual cyberattack. Human verification is necessary before taking any security-related action. The system should not automatically block or punish users.

### Conclusion
This experiment demonstrates how Explainable and Privacy-Aware AI can support cybersecurity monitoring. It combines machine learning predictions, feature explanations, sensitivity analysis, privacy protection and human oversight to generate responsible security alerts.

---

**Course:** AI in Cyber Security (ENSP355)  
**Assignment:** Lab Assignment 4  
**Platform:** Google Colab  
**Model:** Decision Tree Classifier

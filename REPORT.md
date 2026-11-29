# Mini AI Cybersecurity Assistant — Capstone Project Report

**Student:** Yash Raj | **Roll No.:** 2401010008  
**Programme:** B.Tech CSE Core, Section D | **Institution:** K.R. Mangalam University  
**Course:** ENSP355 – AI in Cyber Security | **Assignment 5 — Capstone Lab**  
**Faculty:** Manish Kumar | **Colab link:** https://colab.research.google.com/drive/1JwRe96DHIWPXFO0gocz06xJsVhxwPhS9

## 1. Abstract
This project demonstrates an educational AI-assisted cybersecurity workflow using synthetic examples. It combines rule-based message screening, a Decision Tree, a small neural network, risk scoring, privacy masking, and human-review recommendations. It is not a production security product.

## 2. Problem and objectives
Suspicious messages and unusual login activity can indicate phishing or account compromise. The project demonstrates how rules and machine-learning models can support an analyst by flagging patterns, assigning risk levels, masking selected identifiers, and escalating cases for human review.

## 3. Architecture
Synthetic messages and login data → text cleaning and privacy masking → rule-based screening + Decision Tree + neural network → scenario assessment → risk level and human-review recommendation. A human remains responsible for final action.

## 4. Data and implementation
The notebook uses 12 synthetic labelled message examples and 16 synthetic login-activity records. Login features include `failed_logins`, `login_hour`, `new_device`, and `download_mb`. Text processing lowercases and trims text, normalizes whitespace, and masks email addresses, IP addresses, and account identifiers. Rule-based checks screen suspicious phishing/malware/ransomware indicators. A Decision Tree and a small neural network provide additional classifications.

## 5. Model results
- Decision Tree accuracy: **0.750**
- Neural Network test accuracy: **1.000**
- Neural Network test loss: **0.543**

**Critical caveat:** the neural-network test set contains only four records. One changed prediction shifts accuracy by 25 percentage points. These are demonstration metrics on a tiny synthetic dataset, not evidence of real-world detection performance or generalization.

## 6. Scenario analysis
| Scenario | Rule | Decision Tree | Neural Network | Risk | Review |
|---|---|---|---|---|---|
| 1. Normal message and login | Safe | Normal | Normal | Low | No |
| 2. Urgent account-verification message | Phishing | Normal | Normal | Medium | No |
| 3. Repeated failed logins on a new device | Safe | Suspicious | Suspicious | High | Yes |
| 4. Large download at an unusual time | Safe | Normal | Suspicious | Medium | Yes |
| 5. High-risk activity requiring human review | Safe | Suspicious | Suspicious | High | Yes |

Scenario 4 is escalated because the models disagree. Scenario 5 is high risk even though the two model outputs agree; it is not a model-conflict example.

## 7. Privacy and responsible use
The notebook demonstrates masking of email addresses, IP addresses, and account identifiers (for example, `ACC-***01`, `192.168.xxx.xxx`, and `<MASKED_EMAIL>`). The dataset is synthetic. Do not upload real credentials, personal data, or confidential logs to an unapproved environment. Model output is advisory and requires human validation.

## 8. Limitations and future scope
The dataset is very small and synthetic; the test set is only four records. The models may not generalize to real attacks, and rules can produce false positives or miss new patterns. Future work includes larger governed datasets, stratified validation, precision/recall and confusion-matrix reporting, explainability, threshold calibration, and analyst feedback.

## 9. Conclusion
The capstone demonstrates an educational workflow combining rules, two ML approaches, privacy masking, risk levels, and human review. Results are a prototype demonstration, not a validated cybersecurity detector.

## 10. Repository contents
- `2401010008 yash raj ai.py` — Python implementation
- `README_Yash_Raj_ENSP355.md` — project overview and run guidance
- `Yash_Raj_ENSP355_AI_Cybersecurity_Assistant 5.ipynb` — executed notebook
- `final_combined_results.csv` — integrated scenario results
- `sample_login_activity.csv` — synthetic login activity

## 11. Reproducibility
Open the notebook in Google Colab or Jupyter and run cells in order. Keep the notebook and generated CSV in the same working folder when following repository instructions.

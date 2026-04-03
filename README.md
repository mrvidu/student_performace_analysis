# Intelligent Student Performance Analytics - V2 (Multi-Dataset)

## Anstract

This study analyzes two educational datasets to predict student success and optimize learning strategies using engineered features like engagement, performance, and attendance. Supervised and unsupervised models (ROC AUC > 0.97) identify key predictors, four student archetypes, and patterns linking disengagement to failure, enabling targeted interventions and early-warning systems.

## Conclusion

This study demonstrates that data mining effectively identifies at-risk students and reveals universal engagement-driven success patterns across datasets. Predictive models (ROC AUC > 0.85) are suitable for early-warning systems, while clustering and association rules support targeted interventions through four student archetypes. Future work includes temporal feature engineering, deep learning on event logs, and evaluating the real-world impact of interventions.



## Table of Contents

1. **Google Drive Mount and Library Imports**

---

## **PART A - OULA Dataset**
2. Load and Clean OULA Dataset  
3. OULA Feature Engineering  

---

## **PART B - EPM Dataset**
4. Load EPM Data  
5. Parse EPM Event Logs  
6. EPM Feature Engineering  

---

## **PART C - Dataset Combination**
7. Feature Harmonisation  

---

## **PART D - Exploratory Data Analysis**
8. EDA  
   - 8.1 OULA - Target & Demographics  
   - 8.2 EPM - Target, Grades & Behaviour  
   - 8.3 Cross-Dataset Engagement Comparison  
   - 8.4 OULA Correlation Heatmap  
   - 8.5 EPM Correlation Heatmap  
   - 8.6 OULA Module-wise Analysis  

---

## **PART E - Predictive Modelling**

### **OULAD Models**
9.1 OULA Preprocessing  
9.2 OULA - Random Forest  
9.3 OULA - Gradient Boosting  
9.4 OULA - Feature Importances  

### **EPM Models**
10.1 EPM Preprocessing  
10.2 EPM - Random Forest  
10.3 EPM - Gradient Boosting  
10.4 EPM - Feature Importances  

### **Cross-Dataset Model Comparison**
11.1 Confusion Matrices  
11.2 ROC Curves  
11.3 Summary Table  

---

## **PART F - Unsupervised Learning**
12. K-Means Clustering on Combined Dataset  
   - 12.1 Elbow Method  
   - 12.2 Fit K-Means (k = 4)  
   - 12.3 PCA Visualisation  
   - 12.4 Cluster Heatmap  

---

## **PART G - Association Rule Mining**
13. Association Rule Mining  

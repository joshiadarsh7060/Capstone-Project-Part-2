# Capstone-Project-Part-2
Supervised Machine Learning Assignment – Part 2
Submitted By
Name: Adarsh Joshi
Project Overview
Is project ka main objective ek cleaned dataset par Supervised Machine Learning techniques ko implement karna tha. Is assignment me data preprocessing se lekar regression aur classification models banana, unhe evaluate karna aur unki performance compare karna shamil tha. Har task ko step-by-step implement kiya gaya taaki Machine Learning workflow ko practical roop se samjha ja sake.
Task 1 – Dataset Loading and Target Variable Creation
Sabse pehle cleaned_data.csv file ko Pandas ki madad se load kiya gaya. Dataset ki structure ko samajhne ke liye head(), info() aur shape check kiya gaya. Regression ke liye last numerical column ko target (y_reg) banaya gaya. Classification ke liye usi target ke median ke basis par binary target (y_clf) create kiya gaya jisme median se badi values ko 1 aur baaki ko 0 assign kiya gaya.
Conclusion
Is task ke baad dataset Machine Learning models ke liye completely ready ho gaya aur regression aur classification dono problems define ho gayi.
Task 2 – Categorical Data Encoding
Dataset ke categorical columns ko identify kiya gaya aur unhe numerical format me convert karne ke liye One-Hot Encoding ka use kiya gaya. drop_first=True use kiya gaya taaki Dummy Variable Trap ki problem na aaye.
Conclusion
Encoding ke baad pura dataset numerical format me convert ho gaya jo Machine Learning algorithms ke liye suitable hai.
Task 3 – Train-Test Split and Feature Scaling
Dataset ko 80% Training aur 20% Testing data me divide kiya gaya. Features ko StandardScaler se scale kiya gaya. Scaler ko sirf training data par fit kiya gaya aur test data par sirf transform apply kiya gaya taaki data leakage na ho.
Conclusion
Proper train-test split aur feature scaling ki wajah se model unbiased raha aur testing data ki information training ke time use nahi hui.
Task 4 – Linear Regression and Ridge Regression
Regression problem ko solve karne ke liye Linear Regression aur Ridge Regression models train kiye gaye. Dono models ko MAE, RMSE aur R² Score ki madad se evaluate kiya gaya. Ridge Regression me L2 Regularization ka use hua jisne overfitting ko reduce karne me help ki.
Conclusion
Regression models ki performance compare karke pata chala ki regularization model ki stability improve kar sakti hai aur correlated features ke case me better results de sakti hai.
Task 5 – Logistic Regression
Classification task ke liye Logistic Regression model train kiya gaya. Model ki performance ko Accuracy, Precision, Recall aur F1-Score se evaluate kiya gaya. Classification Report aur Confusion Matrix bhi generate ki gayi.
Conclusion
Logistic Regression ne binary classification problem ko effectively solve kiya aur multiple evaluation metrics ki madad se uski quality ko analyze kiya gaya.
Task 6 – Confusion Matrix, ROC Curve and AUC Score
Model ki prediction quality ko visualize karne ke liye Confusion Matrix banayi gayi. predict_proba() ki madad se probabilities nikali gayi aur ROC Curve plot ki gayi. AUC Score calculate karke model ki classification capability ko measure kiya gaya.
Conclusion
ROC Curve aur AUC Score se model ki overall discrimination power ka analysis hua. Higher AUC value better model performance ko indicate karti hai.
Task 7 – Decision Threshold Analysis
Logistic Regression ke default threshold 0.50 ke alawa 0.30 aur 0.70 thresholds par bhi predictions compare ki gayi. Har threshold ke liye Accuracy, Precision, Recall aur F1-Score calculate kiye gaye.
Conclusion
Threshold change karne se Precision aur Recall dono change hote hain. Lower threshold Recall improve karta hai jabki Higher threshold Precision improve karta hai.
Task 8 – Bootstrap Confidence Interval
Bootstrap Sampling technique ka use karke model Accuracy ka 95% Confidence Interval calculate kiya gaya. 1000 random bootstrap samples generate kiye gaye aur har sample par Accuracy calculate ki gayi.
Conclusion
Bootstrap Confidence Interval se model ki reliability aur stability ka statistical estimation mila. Isse pata chala ki model ki expected Accuracy kis range me reh sakti hai.
Task 9 – Model Comparison
Regression aur Classification models ke results ko compare kiya gaya. Linear Regression, Ridge Regression aur Logistic Regression ki performance ko unke respective evaluation metrics ke basis par analyze kiya gaya.
Conclusion
Har model ka use-case alag tha. Regression models continuous prediction ke liye aur Logistic Regression binary classification ke liye successful raha. Model comparison se best approach ko identify karna aasaan hua.
Task 10 – Final Summary and Learnings
Is project me Data Preprocessing, Feature Engineering, Regression, Classification, Model Evaluation aur Statistical Validation ke complete workflow ko implement kiya gaya. Machine Learning ki practical understanding ko improve karne ke liye har step ko systematically follow kiya gaya.
Key Learnings
Dataset ko load aur analyze karna.
Target Variable create karna.
One-Hot Encoding implement karna.
Train-Test Split aur Data Leakage se bachna.
Feature Scaling ka use.
Linear Regression aur Ridge Regression train karna.
Logistic Regression implement karna.
MAE, RMSE, R², Accuracy, Precision, Recall aur F1-Score ko samajhna.
Confusion Matrix aur ROC Curve analyze karna.
AUC Score ka importance samajhna.
Decision Threshold ka impact dekhna.
Bootstrap Sampling aur Confidence Interval calculate karna.
Overall Conclusion
Is assignment ke madhyam se Supervised Machine Learning ki complete pipeline ko successfully implement kiya gaya. Dataset preprocessing se lekar model training, evaluation, comparison aur statistical validation tak har step ko systematically execute kiya gaya. Regression aur Classification dono techniques ka practical implementation kiya gaya aur unke results ko compare karke model performance ko analyze kiya gaya. Is project ne Machine Learning ke concepts ko real-world dataset par apply karne ka practical experience diya aur data preprocessing, feature engineering, model evaluation aur result interpretation jaise important skills ko majboot banaya.
Submitted By
Adarsh Joshi
Supervised Machine Learning Assignment (Part 2)

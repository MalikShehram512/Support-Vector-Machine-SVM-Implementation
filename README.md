1. Objective
The goal of this assignment is to classify the Iris dataset using a Support Vector Machine (SVM) and analyze the impact of four different kernels: Linear, Polynomial, RBF, and Sigmoid.
2. Methodology
•	Preprocessing: The dataset was loaded, and features were normalized using StandardScaler. The data was split into training and testing sets.
•	Model Training: Four SVM models were trained using different kernels4.
•	Hyperparameter Tuning: GridSearchCV was used to optimize the parameters C and gamma
•	Evaluation: Performance was measured using Accuracy, Precision, Recall, and F1-Score.
3. Performance Comparison Table
Kernel	Accuracy	Precision	Recall	F1-Score
Linear	0.9667	0.9694	0.9667	0.9664
Poly	0.9667	0.9700	0.9667	0.9668
RBF	1.0000	1.0000	1.0000	1.0000
Sigmoid	0.9000	0.9014	0.9000	0.8992
4. Visualization of Decision Boundaries
Decision boundaries were plotted for two kernels to observe how they separate the classes in a 2D feature space.
5. Insights on Kernel Impact
The following observations were made regarding the kernels:
•	RBF Kernel: Achieved perfect accuracy (1.0). It is the most effective for this dataset because it can create flexible, non-linear boundaries.
•	Linear Kernel: Showed high performance (96.7%), proving the Iris dataset classes are mostly separable by a straight line.
•	Polynomial Kernel: Performed similarly to the linear kernel, capturing complex interactions between features.
•	Sigmoid Kernel: The weakest performer (90%), as its mathematical transformation is less suited for the specific distribution of flower measurements.
•	Hyperparameter Tuning: GridSearchCV identified that a high C value and a low \gamma optimized the RBF model's ability to generalize without overfitting.

1. Project Title
Spam Detection Using Naive Bayes & Logistic Regression


3. Overview
This project focuses on building a machine learning system that classifies Email messages as spam or ham.
two different pipelines were explored:
* Naive Bayes with Bag-of-Words representaion
* Logistic Regression with TF-IDF vectorization


3. Features
Preprocessing of raw messages
Features extraction with Bag-of-Words and TF-IDF
Model evaluation using accuracy, precision, recall, and f1 score
Search for the best F1 socre for binary classification


4. Technologies Used
Python
Scikit-learn
Pandas
Numpy
Matplotlib and Seaborn


5. Dataset
Source of the dataset: https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset
Size and format: spam.csv(503.66 kB)
Required cleaning due to inconsistent formatting and missing values
Largely unstructured, with no metadata such as timestamps — which limited feature engineering options


6. Approach / Methodology

Data Preprocessing
Text normalization (lowercasing, removing symbols)
Tokenization
Stopword removal
Lemmatization

Feature Engineering
Naive Bayes pipeline: Bag-of-Words
Logistic Regression pipeline: TF-IDF vectorization
Experimentation with parameters to maximize the F1 score for spam detection

Model Training
Trained Naive Bayes as a baseline
Trained Logistic Regression and tuned hyperparameters
Selected Logistic Regression as the best-performing model based on F1 score


7. Evaluation

Model: Logistic Regression with TF-IDF

Best F1 Score (spam): 0.44 during tuning
(Final full evaluation results shown below)

Final Test Set Results
Class	    Precision	    Recall	    F1 Score	    Support
ham	        0.95	        0.98	      0.97	        965
spam	      0.87	        0.68	      0.76	        150

Accuracy: 0.94
Macro Average F1: 0.87
Weighted Average F1: 0.94
The model performs strongly on non-spam messages and reasonably well on spam, though recall for spam leaves room for improvement — a common challenge in imbalanced datasets.


8. Lessons Learned

Importance of Choosing a High-Quality Dataset
The dataset used lacked structure and contained inconsistencies, which made feature engineering more difficult than expected. 
In future projects, I’ll evaluate datasets more thoroughly before committing to them, as dataset quality directly impacts model performance and workflow efficiency.

Be Explicit About Output Encoding
Some evaluation tools could not interpret text labels like “spam” and “ham.” Logistic Regression automatically encoded them as binary values, which created confusion during evaluation.
I learned that defining label encoding manually from the start prevents ambiguity and avoids unnecessary debugging.

Always Build a Clear Workflow Before Starting
Working without a detailed plan caused avoidable uncertainty about the next step in the pipeline.
I now see the importance of mapping out the full workflow — from preprocessing to evaluation — to maintain clarity and momentum throughout a project.

Guidance Accelerates Learning
Completing the entire project independently was valuable but slow.
I realized that having a mentor or instructor can significantly speed up progress by providing structure, feedback, and clarity. 
Moving forward, I’ll actively seek guidance, especially when exploring new techniques.


9. Future Improvements

Improve spam recall using class balancing techniques (oversampling, weighting, SMOTE)
Explore advanced NLP models (SVM, Random Forest, or transformers like BERT)
Try different datasets or combine multiple datasets
Tune regularization and TF-IDF parameters more extensively

Welcome to the stockbay-assignment wiki!

NOTES ON CLASSIFICATION ASSIGNMENT

Python 2.7
The output class is imbalanced in a ratio of 9:1 (1 vs 0). The first approach, therefore, was to use a balancing technique and appropriate scoring technique instead of vanilla accuracy. The balancing technique used was upsampling, and the scoring technique was precision/recall ( a tradeoff between the classes in this case, as we shall soon see ).

Data preprocessing
Once read into memory, columns with single value (circle) were dropped along with redundant columns (like msisdn and date). The remaining dependent columns (32 in total) were scaled to values between 0 and 1 for better convergence during training. The dataframe was shuffled before splitting into train (42k rows) and test (166k rows) sets

Models Trained

Logistic regression model with no upsampling - This model uses all dependent variables, and was trained for 250 epochs when loss (binary cross-entropy) stopped decreasing. The predictions on the test set were captured to sheet 1 of the ods (compare2.ods) file for further exploration. Since, accuracy can be easily made close to 90% by choosing a low enough cutoff due to the imbalanced nature of the dataset, we focus on trading precision and recall for best outcomes. The prediction showed a good cutoff around 0.83. The cutoff can be adjusted in the excel sheet according to business case. Suppose a delinquent transaction costs ‘a’, and a non-delinquent one gives returns amount ‘b’. Then we can adjust the cutoff to maximize the returns { (1-recall(1))*b - (1-recall(0))*a }

Logistic regression model with upsampling - This model also uses all dependent variables, but the label=0 cases (only in the train set) have been upsampled to match label=1. The predictions on the test set were captured to sheet 2 of the ods file. As expected, the  optimum cutoff has decreased to around 0.4 and the tradeoff between the two classes is more optimized. The treatment applied in the above case can be used to maximize returns.


XGBoost (best with gridsearch scoring logloss) - This model was selected on basis of gridsearch of XGBoost models, which output 600 trees with max_depth=6. The resultant model showed great improvement over the logistic regression models with very good coverage of both classes. When using a cutoff of 0.87, we get >80% recall for both classes. The cutoff can be further optimized by the procedure described in the preceding paragraphs.

XGBoost (best with gridsearch scoring auc_roc) -  This model was selected on basis of gridsearch of XGBoost models, with area under curve of ROC, which again yielded 600 trees with max_depth=6. 

The model chosen after the above experiments was XGBoost with 600 trees and max depth of 6. The trained model is attached and can be loaded by:
loaded_model = pickle.load(open("pima.pickle.dat", "rb"))
* requires pickle (sudo pip install pickle)



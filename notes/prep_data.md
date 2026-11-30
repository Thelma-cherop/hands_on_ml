## should write functions for this purpose, for several good reasons:
- This will allow you to reproduce these transformations easily on any dataset (e.g.,
the next time you get a fresh dataset).
- You will gradually build a library of transformation functions that you can reuse
in future projects.
- You can use these functions in your live system to transform the new data before
feeding it to your algorithms.

**steps**
-*separate the features and target*
- ## data cleaning
  - 1.missing features and missing values
    - approach 1\
       get rid of the the whole column-- when the missing values are many beyond repair and the attribute has low correlations
    - approach 2 \
       dropping all the rows withing the missing values including in other features
    - approach 3
      filling the missing values with median/mode or mean
     - approach 4 \
       using a Simpleimputer algorithm to study patters and fill it in    

## Scikit-learn Design API
**ESTIMATORS**
- Any object that can estimate some parameters based on a dataset is called an Estimator
- the estimation is performed by the fit() method
- it does not see any actual data nor does it perform any actual learning ,learning happens after initialising fit()
- any parameter that needs to guide the estimation process is called an **HYPERPARAMETER**

**TRANSFORMERS**
-some estimators can also transform a dataset / converting data(change it) called *transformers*
-transformation through transform() used to modify or filter data before feeding it to a learning algorithm
- X test and yieldsas output a transformed version of X test.
-  Preprocessing, feature selection,feature extraction and dimensionality reduction algorithms are all provided as transformers within the library
-  `from sklearn.preprocessing import StandardScaler 
    scaler= StandardScaler() 
    scaler.fit(X_train) 
    X_train = scaler.transform(X_train)`
 - combine estimator and transform through fit_transform()
**predictor**
- some estimators ,given a dataset are capable of making predictions are called predictors
- A predictor has a predict() method that takes adataset of new instances and returns a dataset of corresponding predictions.
- It also has a score() method that measures the quality of the predictions,given a test set
-  In the case of linear models, the decision function method returns the distance of samples to the separating hyperplane.
- Some predictors also provide a predict proba method which returns class probabilities.
## Advanced API
  **Meta Estimators**
  - require users to construct nested objects, the decisionto implement a meta-estimator 
  - Examples include ensemble methods 
  **pipeline and feature unions**
    - Scikit-Learn provides the Pipeline class to help withsuch sequences of transformations
    -  FeatureUnion takes as input a list of transformers. Calling fit on the union is the same as calling fit independenly on each of the transformers and then joining their outputs
  **Model selection**
 - to find, within some hyper-parameter space, the best combination of hyper-parameters, with respect to some user-specified criterion
 - meta estimators --gridSearchCV and RandomizedSearchCV
 - Randomized search is a smarter algorithm that avoids the combined explosion in grid search by sampling a fixed number of times from its parameter distributions



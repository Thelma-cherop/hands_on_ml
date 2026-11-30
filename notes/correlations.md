# Looking for Correlations
## steps
use of standard correlation coefficient /person's r
`corr_matrix = housing.corr()
- the correlations coefficient ranges from -1 to 1
    - when its close to 1 (strong positive correlation) and the relationship is linear
    - whens the coefficient is close to -1 ,strong negative correlation
    - coefficient close to 0 mean that there is no linear correlation 0
    - image of standard correlation coefficient of various datastes -wikipedia public domain image \

 
The correlation coefficient only measures linear correlations (“if x
goes up, then y generally goes up/down”). It may completely miss
out on nonlinear relationships (e.g., “if x is close to 0, then y gener‐
ally goes up”)   
**using pandas scatter_matrix()**

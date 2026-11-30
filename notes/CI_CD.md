**launch**
## Ways of launching
**1 st approach**
- save the model use of joblib
- -load trained model within your production environment
  
**2 nd approach**
- wrap the mode within a dedicated web services can query \
through a *REST API* 
- adv--
   - easier to upgrade to new versions
   - simplifies scaling
   - allow web application to use any language
** 3 rd approach **
- deploy the model on the cloud platform
- gives you simple web service takes care of load balancing


  ## MONITORING
  - check you system live performance at regular intervals and trigger alerts
  ** ways of monitoring**
    - models performance can be inferred from downstream metrics
    - human analysis

    - Collect fresh data regularly and label it (e.g., using human raters).
•   - Write a script to train the model and fine-tune the hyper parameters automatically \
     This script could run automatically, for example every day or every week,\
     depending on your needs.
    -Write another script that will evaluate both the new model and the previous\
      model on the updated test set, and deploy the model to production if the perfor‐
      mance has not decreased (if it did, make sure you investigate why).
##  keep backups of every model *datasets* you create and have the process
and tools in place to roll back to a previous model quickly, in case the new model
starts failing badly for some reason
## You may want to create several subsets of the test set in order to
evaluate how well your model performs on specific parts of the\
data. For example, you may want to have a subset containing only\
the most recent data, or a test set for specific kinds of inputs

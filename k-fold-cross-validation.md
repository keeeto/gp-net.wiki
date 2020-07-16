To use this feature for uncertainty quantification,

- The default active learning feature of `gp-net` has to be disabled by setting the noactive argument as shown below
  * `-noactive`

- The nsplit argument must be changed to the number of folds the training set has to be split into. For a five-fold cross-validation, the syntax is 
  * `-nsplit 5`

- The frac argument is used to define how the dataset is to be split for processing. frac takes two arguments: first is the fraction of the data for training, and second, the fraction of the data for validation. The fraction of the data to be used for testing is computed as 1 - fraction of data for training i.e 1 - first argument to frac. k-fold cross-validation requires a validation set to be drawn from the training set with the **nsplit** argument, so the second argument to frac must always remain 1. The syntax for requesting 20% of the data for training, and 80% for testing is 
  * `-frac 0.2 1`

- For hyperparameter estimation, **maxiters** requires two arguments. The following combinations are permissible
  * Both arguments are > 0: The first is used for optimising the hyperparameters to minimise the mean absolute error (MAE) on the validation set in each fold. The hyperparameters that produced the least MAE are then used as priors for the second hyperparameter optimisation, to minimise the MAE on the test set of a train-test split. An example syntax is `-maxiters 10 10`
  
  * Both arguments are = 0: In this case, the hyperparameters are already known, perhaps from an initial run of GP training, so no training is performed. Firstly, the provided hyperparameters are used to predict the validation set in each fold. With the same hyperparameters, the test set of a train-test split are then predicted. The syntax is `-maxiters 0 0`

  * First argument > 0 and second, = 0: The first is used for optimising the hyperparameters to minimise the MAE on the validation set in each fold. The hyperparameters that produced the least MAE are then used to predict the test set of a train-test split. An example syntax is `-maxiters 10 0`

  * First argument = 0 and second, > 0: The hyperparameters are already known, and passed to be used for predicting the validation sets in each fold. The passed hyperparameters are then used as priors for optimising the hyperparamaters to minimise the MAE on the test set of a train-test split. An example syntax is `-maxiters 0 10`

**NB:** The default syntax is `maxiters 0 0`. 1.0 is used as prior on both the amplitude and scale length for prediction. The MAE of a k-fold cross-validation is calculated as the average of the MAEs on each fold. 
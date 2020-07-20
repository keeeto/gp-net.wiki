To use this feature for uncertainty quantification,

- The default active learning feature of `gp-net` has to be disabled by setting the noactive argument as shown below
  * `-noactive`

- The nsplit argument must be changed to the number of folds the training set has to be split into. For a five-fold cross-validation, the syntax is 
  * `-nsplit 5`

- The frac argument is used to define how the dataset is to be split for processing. frac takes two arguments: first is the fraction of the data for training, and second, the fraction of the data for testing. In k-fold cross-validation, the validation set is drawn from the training set with the **nsplit** argument. The syntax for requesting 20% of the data for training, and 80% for testing is 
  * `-frac 0.2 0.8`

- For hyperparameter estimation, **maxiters** requires two arguments. The following combinations are permissible
  * Both arguments are > 0: The first is used for optimising the hyperparameters to minimise the mean absolute error (MAE) on the validation set in each fold. The hyperparameters that produced the least MAE are then used as priors for the second hyperparameter optimisation, to minimise the MAE on the test set of a train-test split. An example syntax is `-maxiters 10 10`
  
  * Both arguments are = 0: In this case, the hyperparameters are already known, perhaps from an initial run of GP training, so no training is performed. Firstly, the provided hyperparameters are used to predict the validation set in each fold. With the same hyperparameters, the test set of a train-test split are then predicted. The syntax is `-maxiters 0 0`

  * First argument > 0 and second argument = 0: The first is used for optimising the hyperparameters to minimise the MAE on the validation set in each fold. The hyperparameters that produced the least MAE are then used to predict the test set of a train-test split. An example syntax is `-maxiters 10 0`

  * First argument = 0 and second argument > 0: The hyperparameters are already known, and passed to be used for predicting the validation sets in each fold. The passed hyperparameters are then used as priors for optimising the hyperparamaters to minimise the MAE on the test set of a train-test split. An example syntax is `-maxiters 0 10`

**NB:** The default syntax is `maxiters 0 0`. 1.0 is used as prior on both the amplitude and scale length for prediction. The MAE of a k-fold cross-validation is calculated as the average of the MAEs on each fold. 

The following commands can be used to access the k-fold cross validation feature of `gp-net:
 - Quantify the uncertainty on a five-fold cross validation on the band gaps, including the zero values. Train the network on 30% of the data with 150 epochs, using a previous best model. Apply tSNE with embedded space of 3 to the extracted activations. The hyperparameters are already known to be 0.5 for the amplitude, and 1.2 for the length scale.
   * `python gp-net.py -data dataset.pkl -noactive -frac 0.3 0.7 -include -nsplit 5 -epochs 150 -prev -ndims 3 -maxiters 0 0 -amp 0.5 -length 1.2`

- Quantify the uncertainty on a ten-fold cross validation on the band gaps, excluding the zero values. Train the network on 40% of the data with 150 epochs, without using a previous best model. Apply tSNE with embedded space of 2 to the extracted activations. Use the default hyperparameters to train the GP with 300 iterations to obtain the best hyperparameters. Re-train the GP with 100 iterations using the best hyperparameters as priors on the hyperparameters to minimise the MAE on the test set.
   * `python gp-net.py -data dataset.pkl -noactive -frac 0.4 0.6 -nsplit 10 -epochs 150 -ndims 2 -maxiters 300 100`

Dataset available from [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3952542.svg)](https://doi.org/10.5281/zenodo.3952542)
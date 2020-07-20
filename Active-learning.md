`gp-net` performs active learning by either random or entropy sampling. By default, an entropy sampling is used. There are two forms of active learning in `gp-net`:

### No repeat active learning
In this type of experiment, the training of materials in [MEGNet](https://github.com/materialsvirtuallab/megnet), and transformation of the extracted activations are performed once. For the best hyperparameters, the GP is also trained once by minimising the MAE on the validation set. These best hyperparameters are used for predicting and quantifying the uncertainties on the test set, after each active learning cycle. For best results, [MEGNet](https://github.com/materialsvirtuallab/megnet) and the GP training should be longer. This setup is several orders of magnitude faster since the computationally expensive parts are performed once. 

### Repeat active learning
Similar to the no repeat active learning except that, [MEGNet](https://github.com/materialsvirtuallab/megnet), activation transformation, and GP training are performed at each cycle of the experiment. This setup is slower since each computationally expensive is performed at each active learning cycle. It did not produce significantly better results than the no repeat case, at least for our test cases. 

The main arguments for running an active learning experiment in `gp-net` are:
- **samp:** Selects the type of sampling for the experiment.
  * To select an entropy sampling approach, **samp** can be left unchanged since it is the default feature, or the syntax `-samp entropy` can be used.
  * To select a random sampling approach, the syntax is `-samp random`

- **cycle:** Accepts two arguments; first, is the number of samples to move from the test set into the training set, and second, the number of times to move those number of samples into the test set. To move three samples across five times, the syntax is 
  * `cycle 3 5`

- **stop:** It is a measure of the remaining test set size after performing the experiment. The product of the arguments in **cycle** should always be less than **stop** in order for the experiment to run. The default value is 10%. If a test set size of 20% of the dataset is needed for the experiment to run, the syntax is 
  * `stop 0.2`

- **frac:** The frac argument is used to define how the dataset is to be split for the active learning experiment. 
  * In the default no repeat experiment, **frac** takes one argument, which is the fraction of training set for validation. The size of the training set is defined by the **quan** or **q** argument, and the remainder is then the test set. **quan** is not a fraction, but the number of samples required for training. To request 3000 samples for training, and 40% of the same data for validation, the syntax is `-q 3000 -frac 0.4` or `--quan 3000 -frac 0.4`. If the dataset has 10 000 samples, the test set will be 7000 in size before the active learning experiment.

  * In a repeat experiment, **frac** takes two arguments: first is the fraction of the data for training, and second, the fraction of the training set for validation. The test set is computed as `1 - (fraction of data for training)`. To request 20% of the data for training, and 30% of the same data for validation, the syntax is `-frac 0.2 0.3`

The following commands can be run from the gp-net directory without issues, since data is available as a part of the package.
 - Perform a norepeat entropy-based active learning experiment with 4000 data samples, and 40% of these samples for validation. MEGNet train with 200 epochs, optimise the hyperparameters at learning rate 0.02 for 5000 iterations with amplitude and length scale set to 1.5 for both. Use an existing best [MEGNet](https://github.com/materialsvirtuallab/megnet) model  model during the training in [MEGNet](https://github.com/materialsvirtuallab/megnet) model . Move a sample for 3000 cycles/iterations. 
**NB:** Default values for other parameters will be used. 
   * `python gp-net -data dataset.pkl -q 4000 -frac 0.4 -epochs 200 -prev -cycle 1 3000 -maxiters 5000 -rate 0.02 -amp 1.5 -length 1.5`  OR 
   * `python gp-net -data dataset.pkl --quan 4000 -frac 0.4 -epochs 200 -prev -samp entropy -cycle 1 3000 -maxiters 5000 -rate 0.02 -amp 1.5 -length 1.5`

 - Perform a repeat random-based active learning experiment with 4000 data samples, and 40% of these samples for validation. MEGNet train with 200 epochs, optimise the hyperparameters at learning rate 0.02 for 5000 iterations with amplitude and length scale set to 1.5 for both. Include zero optical property values in the analysis. Move a sample for 3000 cycles/iterations. 
**NB:** Default values for other parameters will be used. 
   * `python gp-net -data dataset.pkl -q 4000 -include -frac 0.4 -epochs 200 -samp random -repeat -cycle 1 3000 -maxiters 5000 -rate 0.02 -amp 1.5 -length 1.5`  OR 
   * `python gp-net -data dataset.pkl --quan 4000 -include -frac 0.4 -epochs 200 -samp random -repeat -cycle 1 3000 -maxiters 5000 -rate 0.02 -amp 1.5 -length 1.5`

Datasets available from [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3952542.svg)](https://doi.org/10.5281/zenodo.3952542)
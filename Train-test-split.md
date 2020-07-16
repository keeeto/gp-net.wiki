To use this feature for uncertainty quantification, 

- The default active learning feature of `gp-net` has to be disabled by setting the **noactive** argument as shown below 
   * `-noactive`

- The default **nsplit = 1** argument must remain unchanged. This instructs `gp-net` not to split the training set. Users may still choose to set **nsplit** by using the syntax below
  * `-nsplit 1` 

- The **frac** argument is used to define how the dataset is to be split for processing. **frac** takes two arguments: first is the fraction of the data for training, and second, the fraction of the data for validation. The fraction of the data to be used for testing is computed as *1 - fraction of data for training i.e 1 - first argument to* **frac**.
Since no validation is required for a train-test split procedure, the second argument to **frac** must always remain 1. An example syntax to request 20% of the data for training, and 80% for testing is
  * `-frac 0.2 1` 

- To GP train for the best hyperparameters of the kernel, **maxiters** must be greater than 0. For prediction and uncertainty quantification, `gp-net` selects the best hyperparameters that produce the least mean absolute error (MAE) on the test set during training. If the best hyperparameters are known from a previous GP training run, then **maxiters** must be set to 0. 

The following commands can be run from the `gp-net` directory without issues, since data is available as a part of the package. 
* Quantify the uncertainties on 70% of the band gap data, including zero band gaps by MEGNet training for 200 epochs, and GP training with 5000 iterations. Scale the activations from the MEGNet model, and do not use an existing MEGNet model during training. Use 2.0 for both amplitude and length scale. 
   * `python gp-net.py -noactive -data examples/datafile/band_gap_data.pkl -frac 0.3 1 -include -epochs 200 -amp 2.0 -length 2.0 -maxiters 5000`

* Quantify the uncertainties on 40% of the band gap data, excluding zero band gaps by MEGNet training for 200 epochs. Do not GP train, but predict using amplitude 2.5 and length scale 4.1006. Reduce the dimensions of the activations to 2D using perplexity 120, and iterating 2000 times. Use an existing MEGNet model during training. 
   * `python gp-net.py -noactive -data examples/datafile/band_gap_data.pkl -frac 0.6 1 -epochs 200 -prev -ndims 2 -p 120 -niters 2000 -amp 2.5 -length 4.1006 -maxiters 0`

* Quantify the uncertainties on 50% of the band gap data, excluding zero band gaps. Do not MEGNet train, but GP train with 30 iterations at learning rate 0.02 using using amplitude 1.0 and length scale 1.5. Reduce the dimensions of the activations to 3D using perplexity 100, and iterating 5000 times. 
   * `python gp-net.py -noactive -data testdata/band_gap_data.pkl formation_energy_per_atom_data.pkl -frac 0.5 1 -epochs 0 -ndims 3 -p 100 -niters 5000 -rate 0.02 -amp 1.0 -length 1.5 -maxiters 30`
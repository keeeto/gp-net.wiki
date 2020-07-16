### Welcome to the gp-net wiki!

`gp-net` is a regression tool for predicting Density Functional Theory (DFT) calculated properties of materials, and estimating the uncertainties on these predictions. The prediction and uncertainties are obtained with a Matern One Half kernel Gaussian Process (GP), and active learning can be performed using these uncertainties. 

`gp-net` uses [MEGNet](https://github.com/materialsvirtuallab/megnet), a graph network for training optical properties of materials. `gp-net` has only been tested on data from the [Materials Project](https://www.materialsproject.org/) database, so there is no guarantee data from other material science databases might work with `gp-net`. 

`gp-net` replaces the 16 and 1 dense layers of the graph network with the GP. The activations of the 32 dense layer are extracted and either scaled to a range of 0 and 1, or reduced dimensionally using [tSNE](https://scikit-learn.org/stable/modules/generated/sklearn.manifold.TSNE.html). Setting **ndims** argument to 0 enables scaling and transforming the extracted activations to between 0 and 1. To use the tSNE algorithm for transforming the activations, **ndims** must be set to 2 or 3. 

These transformed activations are used as latent index points by the GP for prediction and uncertainty quantification. By default, The GP kernel has dimensions equal to the transformed activations. The optimised hyperparameters of the GP kernel are obtained, by minimising the negative log likelihood function with the Adam optimiser. `gp-net` uses mean of the GP as the predicted property, and the standard deviation on the predictions as the uncertainties. 

In the active learning process, the variance on the predictions are used as the uncertainties as recommended by [kdnuggets](https://www.kdnuggets.com/2018/10/introduction-active-learning.html).

### Downloading data 

A twenty-digit alphanumeric key and the optical property of interest are required. Data for multiple optical properties can be downloaded by passing these properties separated by white spaces. By default, `gp-net` downloads the data, and runs the requested feature on-the-fly. An example syntax to download band gap, formation energy per atom, and energy distance above hull datasets is shown below: 
 > `-key xxYYzzlo987x6mnt7Y10 band_gap formation_energy_per_atom e_above_hull` 

**NB:** The key used in the example above is fictitious, but a valid key can be obtained from the [Materials Project](https://www.materialsproject.org/) by first signing up to use their database.

### Passing already existing data 
Only pickle file formats are readable by `gp-net`. The filename(s) must be of the form **property_data.pkl**. Multiple pickle files can be passed by separating each filename with white spaces. An example syntax to pass band gap, formation energy per atom, and energy distance above hull datasets is shown below:
> `-data band_gap_data.pkl formation_energy_per_atom_data.pkl e_above_hull_data.pkl` 

### GP training: hyperparameter optimisation 
To obtain the best hyperparameters of the kernel, **maxiters** must be greater than 0. For prediction and uncertainty quantification, `gp-net` selects the best hyperparameters that produce the least mean absolute error (MAE) on the data set to be predicted. An exponential bijector is applied to the hyperparameters to avoid obtaining negative values during training. If the best hyperparameters are known from a previous GP training run, they **maxiters** must be set to 0, and no bijector is applied. 

### Limitations
- Prediction by the GP does not consider the uncertainties in the observations. This is primarily because `gp-net` has only been tested on DFT-calculated properties without uncertainties. 
- `gp-net` does not perform classification. There are plans to include classification in the next release. 
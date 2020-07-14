**Welcome to the gp-net wiki!**

`gp-net` is a tool for estimating the uncertainties on the Density Functional Theory (DFT) calculated properties of materials predicted by a Gaussian Process (GP). These uncertainties are used by `gp-net` for active learning. 

`gp-net` uses [MEGNet](https://github.com/materialsvirtuallab/megnet), a graph network for training hence `gp-net` has only been tested on dataset from the [Materials Project](https://www.materialsproject.org/). The 16 and 1 dense layers of the network have been replaced with a GP. The activations of the 32 dense layer are extracted by `gp-net` and either scaled to a range of 0 and 1, or reduced dimensionally using [tSNE](https://scikit-learn.org/stable/modules/generated/sklearn.manifold.TSNE.html). These transformed activations are used as latent index points by the Squared Exponential kernel GP for predicting the optical property of interest. `gp-net` uses the mean of the GP as the prediction, and the standard deviation as the uncertainty in the predictions. 

**Features of gp-net:**
- [Train-test split](https://github.com/keeeto/gp-net/wiki/Train-test-split)
- [k-fold cross validation](https://github.com/keeeto/gp-net/wiki/k-fold-cross-validation)
- [Active learning](https://github.com/keeeto/gp-net/wiki/Active-learning)

**Limitations of gp-net:**
- The prediction by the GP does not use the uncertainties in the observations. This is primarily because uncertainties on the observations were unavailable at the time of developing `gp-net`.
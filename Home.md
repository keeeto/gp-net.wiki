Welcome to the gp-net wiki!

gp-net is a tool for estimating the uncertainties on the predicted properties of materials by a Gaussian Process (GP). gp-net allows for these uncertainties to be used for active learning.

The 16 and 1 dense layers of the graph network, [MEGNet](https://github.com/materialsvirtuallab/megnet) are replaced with a Squared Exponential kernel Gaussian Process. The activations from the 32 dense layer are extracted and scaled or dimensions reduced with tSNE. The transformed activations are used as latent index points by the GP for predicting the optical properties of the materials. The GP also estimates the uncertainties on the predictions, which are used by gp-net for performing active learning. 

Features:
- [Train-test split](https://github.com/keeeto/gp-net/wiki/Train-test-split)
- [k-fold cross validation](https://github.com/keeeto/gp-net/wiki/k-fold-cross-validation)
- [Active learning](https://github.com/keeeto/gp-net/wiki/Active-learning)

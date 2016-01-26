We can test for non-linearity in the data by using the restricted likelihood ratio test. The restricted likelihood ratio test uses simulated values from the finite sample distribution to test whether the variance of a random effect is 0. In terms of generalized additive models, we need to either use the gamm4() or gamm() from the mgcv package in order to test for non-linearity using the restricted likelihood ratio test. 

This entry only addresses non-linearity in cross-sectional data, longitudinal data will be addresses at some other point. 

We can use the exactRLRT() function from the RLRsim package in R, the package will give us a p-value whether or not we accept or reject the null. In this case, the null will be that the variance of the random effect is equal to zero (or linearity of the model). 

The mechanism behind gamm() and gamm4() is to fit the linear regressor as a fixed effect using a linear mixed effects model and the non-linear term will be fitted using the random effects, so if the variance of the random effects equal zero then there's no non-linearity in the fit. 


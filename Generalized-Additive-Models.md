This entry addresses the use of Generalized Additive Models using gam() from the mgcv package in R. The tools shown in here  should only be used to analyze cross-sectional data, or datasets with no repeated measures. If you want to analyze a dataset containing repeated measures, please take a look at the entry for Generalized Additive Mixed Effects Models [here](https://github.com/PennBBL/groupAnalysis/wiki/Model-comparison-using-Parametric-Bootstrap). 

The gam() function is useful since it allows for non-linear predictor modeling by the use of splines and can be a powerful tool when analyzing a dataset that is not linear, if you want to learn about how to address whether your dataset is linear, please take a look at the entry on testing non-linearity. 

The best way to learn about using GAMs is by example, so I will provide the relevant code for the different tools within GAM. The following lines of code address the basic use of a generalized additive model. The notation is similar to fitting any type of generalized linear model, the only main difference is that we can specify the non-linear terms using the spline, or s(), function under the regression formula.  This is a good example of that:

### Create dummy data needed for these examples

    set.seed(1)
    x1 <- rnorm(100, 20, 3)
    x2 <- rnorm(100, 5, 2)
    x2.2 <- (x2)^2
    error <- rnorm(100, 0, 10)
    y <- 3*x1 + 10*x2.2 + error

### Specify the model:

    model <- gam(y ~ x1 + s(x2, m=3))
    summary(model)
    
    Family: gaussian 
    Link function: identity 
    
    Formula:
    y ~ x1 + s(x2, m = 3)
    
    Parametric coefficients:
            Estimate Std. Error t value Pr(>|t|)    
    (Intercept)  301.538      6.233  48.374  < 2e-16 ***
    x1             2.809      0.317   8.861 4.16e-14 ***
    ---
    Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
    
    Approximate significance of smooth terms:
      edf Ref.df     F p-value    
    s(x2)   2      2 22892  <2e-16 ***
    ---
    Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
    
    R-sq.(adj) =  0.998   Deviance explained = 99.8%
    GCV = 107.82  Scale est. = 103.51    n = 100
This entry addresses the analysis of repeated measures data (such as longitudinal data) by the use of the Generalized Additive Mixed Effect Model. We can do this in R using the gamm4() function. 

The implementation of gamm4 is virtually the same as the one for gam() so please go to the Generalized Additive Model entry if you want to learn more about it [here](https://github.com/PennBBL/groupAnalysis/wiki/Generalized-Additive-Models).

The biggest difference between using the gam and gamm4 is that you have to specify the random effects of the model by using the random argument in the gamm4 function. This is an example of the call 

    var.name <- "vol_wm"
    covariates  <- " ~ sex +dx_group  +s(age, fx=T) + s(age, by=matedu, fx=T)"
    m    <- as.formula(paste(var.name, covariates, sep=""))
    gam1 <- gamm4(m, data=data.analysis, random = ~ (1|bblid))

### Plotting gamm4 models using ggplot2 
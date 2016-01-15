This entry contains the necessary code to use the pbkrtest package for model comparison using Generalized Additive Mixed Effects Models in R.  

The code uses a toy dataset that can be found under the following path:
 > haha


    ################################################################################
    library(psych)
    library(ggplot2)
    library(base)
    library(reshape2)
    library(gamm4)
    library(stats)
    library(knitr)
    library(mgcv)
    library(visreg)
    library(plyr)
    library(pbkrtest)
    
    # Read Data
    ################################################################################
    data.analysis <- read.csv("TOY_CBF_DATA.csv")
    data.analysis <- data.analysis[, -1]
    
    # Create dataset that will hold p-values
    ################################################################################
    gamm4_pval.m1 <- as.data.frame(matrix(NA, nrow = 165, ncol = 16))
    modelid="m1"
    
    
    # Define index of dependent variable
    ################################################################################
    i=19
    data.analysis <- data.analysis[!is.na(data.analysis$matedu), ]
    var.name      <- names(data.analysis)[i]
      
    
    # Getting rid of outliers, anyone that has a change above 3SD of the mean
    # Getting rid of anyone that doesn't have the two timepoints
    ################################################################################
    temp.outlier      <- data.analysis[, c(1,2,i)]
    temp.outlier.wide <- reshape(direction="wide", temp.outlier, 
                                   timevar = "timepoint", idvar = "bblid")
    temp.outlier.wide$diff <- (temp.outlier.wide[, 2]- temp.outlier.wide[, 3])
      
    outliers          <- temp.outlier.wide[is.na(temp.outlier.wide$diff), 1]
    temp.outlier.wide <- temp.outlier.wide[!is.na(temp.outlier.wide$diff), ]
    outliers <- union(outliers, temp.outlier.wide[which(temp.outlier.wide$diff > mean(temp.outlier.wide$diff) + 3*sd(temp.outlier.wide$diff)), 1])
    outliers <- union(outliers, temp.outlier.wide[which(temp.outlier.wide$diff < mean(temp.outlier.wide$diff) - 3*sd(temp.outlier.wide$diff)), 1])
    outliers <- union(outliers, 117595) #massICV is less for t2 than t1
      
    for (j in 1:length(outliers)) {
      data.analysis <- data.analysis[-which(data.analysis$bblid == outliers[j]), ]
    }
      
      
    # Data Cleaning 
    ################################################################################
    
    # Passing sex and diagnosis as ordered, doing further data cleaning
    # Adjust day difference as 0 for t1
    # Pass race as only white/other
    # Female is higher here
    
    data.analysis$sex      <-ordered(as.character(data.analysis$sex), level=c("male", "female"))
    data.analysis$go2DaysFromGo1Scan <- as.numeric(as.character(data.analysis$go2DaysFromGo1Scan))
    data.analysis$go2DaysFromGo1Scan[which(data.analysis$time == 1)]  <-  0
    data.analysis$race[which(data.analysis$race == "black")]          <- "other"
    data.analysis$race     <- as.factor(as.character(data.analysis$race))
    data.analysis$dx_group <- as.factor(data.analysis$dx_group)
    data.analysis$dx_diag  <- ordered(as.character(data.analysis$dx_diag), 
                                        levels=c("CR","TD"))
    data.analysis$dx_sex=0
    data.analysis$dx_sex[which(data.analysis$sex == "male" & data.analysis$dx_diag == "TD")] <- 1
    
    
    # Define Covariates for model
    ################################################################################
    
    covariates=" ~ F1_Disorganized +F2_Social_Anxiety +F3_Social_Negative +F4_Cognitive_Perceptual +F5_Paranoid +sex +race +matedu +s(age) +s(age, by=Overall_SPQ_Bifactor_General) "
    covariates2=" ~ F1_Disorganized +F2_Social_Anxiety +F3_Social_Negative +F4_Cognitive_Perceptual +F5_Paranoid +Overall_SPQ_Bifactor_General +sex +race +matedu + s(age)"
    
    m    <- as.formula(paste(var.name, covariates, sep=""))
    m2   <- as.formula(paste(var.name, covariates2, sep=""))
    
    
    # Create design matrices for large and small models 
    ################################################################################
    matrix.big  <- model.matrix(gam(m , data=data.analysis))
    matrix.base <- model.matrix(gam(m2 , data=data.analysis))
    
    
    # Create Random Effects and Dependent Variable Vectors 
    ################################################################################
    ROI <- as.numeric(data.analysis$gm)
    fam.id<- as.factor(data.analysis$bblid)
    
    # Run the linear mixed effects model with the GAM design matrix 
    ################################################################################
    base.model <- lmer(ROI ~ -1 + matrix.base + (1|fam.id))
    big.model  <- lmer(ROI ~ -1 + matrix.big + (1|fam.id))
    
    # Model comparison using parametric bootstrap methods 
    ################################################################################
    pb.b <- PBmodcomp(big.model, base.model, nsim=500)
    pb.b

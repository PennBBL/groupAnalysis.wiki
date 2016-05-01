# Voxelwise GAMM4 Wrapper

This wiki expands on the use of the gamm4 voxelwise wrapper. This script is able to run a voxelwise analysis using the gamm4 analysis. The script currently takes in the path to a 4d image but will be able to generate it for you in the near future. The script has been developed for chead and will be explained in the context of chead only. 

## Required Flags

The script requires the following flags in order to run. You must include all of them in order to run it

**-c COVARIATES, --covariates=COVARIATES**
* Full path to RDS covariate file.  Please include bblid and scanid in this file as a column each

**-i INPUT, --input=INPUT**
*		Full path to directory with input images

**-o OUTPUT, --output=OUTPUT**
*		Full path to output directory

**-s OUTSUBFOLDER, --outsubfolder=OUTSUBFOLDER**
*		Name of subfolder to be created within output directory

**-a IMAGENAME, --imagename=IMAGENAME**
*		Name of the image to analyzed (should be located inside input directory)

**-d IMAGEIDS, --imageids=IMAGEIDS**
* Name of list of scanids in same order as the images and data. If this is not in the same order then the script will fail. Should be located on the input directory

**-m MASK, --mask=MASK**
* Name of mask to be used. Should be located on the input directory

**-f FORMULA, --formula=FORMULA**
* Formula for covariates to be used, should only include the right hand side of the formula.Example: ~ stai_stai_tr +sex +s(age) +s(age, by=sex)

**-n NUMBERCORES, --numbercores=NUMBERCORES**
* Number of cores to be used, default is 10

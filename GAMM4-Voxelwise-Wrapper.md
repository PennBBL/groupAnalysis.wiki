# Voxelwise GAMM4 Wrapper

This wiki expands on the use of the gamm4 voxelwise wrapper. This script is able to run a voxelwise analysis using the gamm4 analysis. The script currently takes in an .Rds file containing paths to each subject image and is able to create a 4D image based on it. The script works both on chead and monstrum but the wiki will only elaborate on running it on chead. 

### Required Flags

The script requires the following flags in order to run. You must include all of them in order to run the script

Options:

    -c COVARIATES, --covariates=COVARIATES
    Full path to RDS covariate file.  
    Please include bblid and scanid in this file as a column each

	-o OUTPUT, --output=OUTPUT
	Full path to output directory
    
    -p IMAGEPATHS, --imagepaths=IMAGEPATHS
    Name of the variable in the covariate file.
    Must  contains the path to the images to be analyzed

	-m MASK, --mask=MASK
	Name of mask to be used. Should be located on the input directory

	-s SMOOTHING, --smoothing=SMOOTHING
	The smoothing required for the fourd image. Default is NA

	-i INCLUSION, --inclusion=INCLUSION
	Inclusion variable on dataset. By default 1 should mean include

	-u SUBJID, --subjId=SUBJID
	subjID name on the covariates dataset

	-f FORMULA, --formula=FORMULA
	Formula for covariates to be used
    Should only include the right hand side of the formula.
    DO NOT INCLUDE SPACES IN THE FORMULA
    Example: ~ stai_stai_tr+sex+s(age)+s(age,by=sex)

	-r RANDOM, --random=RANDOM
	Formula for random effects to be used. 
    Should only include the right hand side of the formula.
    Example: ~(1|bblid)

	-n NUMBERCORES, --numbercores=NUMBERCORES
	Number of cores to be used, default is 10

	-h, --help
	Show this help message and exit

### Sample Call

This is the sample call for chead:  
    
    subjDataName="/home/agarza/voxelWise/testScript/n404_longitudinal_dataset_asl_chead.rds"
    OutDirRoot="/home/agarza/voxelWise/testScript/"
    namePaths="asl.paths"
    maskName="/home/agarza/masks/pnc_template_brain_2mm_MASK_ROI76.nii.gz"
    smooth=0
    inclusionName="categorical.include"
    subjID="bblid"
    covsFormula="~dx+sex+s(age)+s(age,by=sex)"
    randomFormula="~(1|bblid)"
    ncores=10
    logfile="/home/agarza/voxelWise/testScript/n230_asl.paths_categorical.include_smooth0/logs"
    errfile="/home/agarza/voxelWise/testScript/n230_asl.paths_categorical.include_smooth0/logs"
    
**qsub -V -S /share/apps/R/R-3.1.1/bin/Rscript -cwd -o ${logfile} -e ${errfile} -binding linear:10 -pe unihost 10 -l h_vmem=6.5G,s_vmem=6.0G /home/agarza/scripts/voxelWise/gamm4_voxelwise.R -c $subjDataName -o $OutDirRoot -p $namePaths -m $maskName -i $inclusionName -u $subjID -f $covsFormula -r $randomFormula -n 10 -s 0**

To expand on the last command, this is the command required to submit to the grid and take advantage of the multicore functionality of the script. You must edit the flags -n -binding and -pe depending on the number of cores you want, the default here is 10 and this is the recommended amount. The maximum cores you can used on chead is 16. More information on running jobs using multiple cores on the CFN wiki [here](https://cfn.upenn.edu/computing/wiki/doku.php?id=using_ogs_sge).

You must also edit v_mem and s_vmem based on the amount of memory you need for your analysis. The flags after the call to the script are all passed to the script and you should reference to the help menu from the script. 

### Output

The script outputs a first level folder that is named in the following way: n{number of observations}_{name of paths}_{inclusion criterion}_smooth{smoothing number}. For the example call the first level directory is called n230_asl.paths_categorical.include_smooth0. 

Inside the first level directory you will find a CSV with the paths that were used to create the 4d image. A list of subject ids for cross-reference. You will also include the 4d image and the mask used for the analysis. Inside this first level directory there will be a logs directory as well as a second directory named using the type of model you are running and the actual formula for the model. For example for the following call our directory is called "n230gamm_Cov_dx_sex_sage_sagebysex_Random_1bblid".

Inside this second level directory you will find p-maps, t-maps, and z-maps for all covariates named accordingly, as well as a logs text file with all the arguments that were passed to the script. 

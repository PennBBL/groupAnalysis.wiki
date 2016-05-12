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

This is the sample call for chead. 

    cov="/home/agarza/STAI_CBF_Voxelwise/input/final_voxelwise_cbf_stai_longitudinal.Rds"
    in="/home/agarza/STAI_CBF_Voxelwise/input"
    out="/home/agarza/STAI_CBF_Voxelwise/output"
    outs="fourth_test_script"
    covariates="~stai_stai_tr+sex+s(age)+s(age,by=sex)"
    imageName="allgolongitudinalcbf_4mm.nii.gz"
    imageIds="go_longitudinal_final_paths.csv"
    mask="n404_longitudinal_cbf_gm_mask_final2.nii.gz"
    
    logfile="/home/agarza/logs"
    errfile="/home/agarza/logs"
    
    
    qsub -V -S /share/apps/R/R-3.1.1/bin/Rscript -cwd -o ${logfile} -e ${errfile} -binding linear:10 -pe unihost 10 /home/agarza/gamm4_voxelwise.R -c $cov -i $in -o $out -s $outs -a $imageName -d $imageIds -m $mask -f $covariates -n 10

To expand on the last command, this is the command required to submit to the grid and take advantage of the multicore functionality of the script. You must edit the flags -n -binding and -pe depending on the number of cores you want, the default here is 10 and this is the recommended amount. The maximum cores you can used on chead is 16. More information on running jobs using multiple cores on the CFN wiki [here](https://cfn.upenn.edu/computing/wiki/doku.php?id=using_ogs_sge).
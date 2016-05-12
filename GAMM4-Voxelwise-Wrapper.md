# Voxelwise GAMM4 Wrapper

This wiki expands on the use of the gamm4 voxelwise wrapper. This script is able to run a voxelwise analysis using the gamm4 analysis. The script currently takes in an .Rds file containing paths to each subject image and is able to create a 4D image based on it. The script works both on chead and monstrum but the wiki will only elaborate on running it on monstrum. 

### Required Flags

The script requires the following flags in order to run. You must include all of them in order to run the script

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
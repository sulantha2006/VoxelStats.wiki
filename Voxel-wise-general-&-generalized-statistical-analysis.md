Running a Voxel-wise general/generalized regression analysis with VoxelStats can be done either by using the supplied GUI or using Matlab commands. 

This is an ongoing project. Please report errors in [https://github.com/sulantha2006/VoxelStats/issues](https://github.com/sulantha2006/VoxelStats/issues)

#### 1. Initial requirements. ####
* AT present, VoxelStats supports only 3D volumetric images. Also, requires a mask file within which the analysis is run. This mask file (should not be integer data type) and all the 3D volumetric variable used in the analysis need to share the same image resolution (number of voxels in each dimension).
* Requires a CSV file including all the information that will be used in the analysis. This MUST be comma separated and MUST contain the column headers. Also, this file MUST NOT contain quotation (") to indicate strings. Also, it is advised NOT TO USE spaces in column names or in variables. 
* Sample CSV file

 ![](https://github.com/sulantha2006/VoxelStats/blob/master/Wiki/Table.png)


#### 2. Steps with GUI ####
##### 2.1 Running the analysis #####
1. Adding the VoxelStats library to Matlab path. This can be done using the following command. 

    `addpath(genpath(<path to VoxelStats>));`
2. Running VoxelStats GUI. The following command will bring up the GUI for VoxelStats. 

    `VoxelStats`
3. Choose the CSV file containing all the data in the analysis. 
4. If you need to subset data based on a column variable(s) you can use this field. If not leave blank. To subset using an integer-based column (say with column name - E), you can use the following code. 

    `mdt.E == 1`

   Note, that the `mdt.<column name>` format must be used. If you need to subset using a string-based column (say with column name - D), you can use the following code. 

    `strcmp(mdt.D, 'A')`. 

   This will only use the rows where column D is equal to value 'A'. If you want to use multiple conditions you can use the binary operations as follows. 

    `strcmp(mdt.D, 'A') & mdt.E == 1`

   This will only select the rows where column D = 'A' and column E = 1. 

5. Choose the mask file. The analysis will only run in the brain regions where the mask value is > 0.9.
6. Choose the image type. minc - MINC V2, nifti - Nifti. For ANLAYZE image type, you should use nifti, however, this is not tested extensively. 
7. Choose LM tab or GLM tab based on you analysis type. LM - General linear model, GLM - Generalized linear model
8. Add the regression model. This is a R style model description. If you are using a mixed effects model design, you can include the random effects as well using the `|` notation. Sample model string will be as follows. 

    `A_nifti ~ B_nifti + C`
9. Specify variable names (column names) that are volumetric variables (ONLY the variable used in the analysis/model). In the above example, it will be, 

    `A_nifti, B_nifti`
10. If you have categorical variables include them here (ONLY the variable used in the analysis/model). This option does not work with  'Mixed effects models' and may cause errors if used. Please clear the contents if you are using a mixed effects design prior to running the analysis.
11. For GLM only. Select the distribution of the response (Y) variable. 
12. Tick if you are using a mixed effects model. 

##### 2.2 RFT-based multiple comparison correction #####
* When the analysis is completed, the Search Vol, Voxel Num, Degrees of freedom (DF) will be automatically filled based on the information extracted from the mask file used and the analysis design. However, the user can modify these values if need to be. **The Search Volume is calculated as Voxel Num * Step Size.**
* Enter the Full Width Half Maximum you used in the images. This should be calculated based on the scanner parameters and the additional blurring performed on the images prior to the analysis.  
   example:  
      # # raw image acquisition: 3x3x3 mm  
# #       smoothing kernel of images before stat: 4x4x4 mm  
# #       smoothing kernel of images after stat: 7x7x7 mm  
# #       FWHM_ind = sqrt(3^2 + 4^2) = 5  
# #       Final FWHM = sqrt(5^2 + 7^2) = 8.6  
# #       so enter 9 for the MCC 
* Cluster threshold is set at p < 0.05 after correction and initial cluster forming will be done with p < 0.001 at voxel level before correction.   **Currently, It is advised not to modify these values.** User will be given more ability to modify this value in a future release. 
* The RFT corrected result will also be available to view or save in the 'Write Results' section. 

##### 2.3 Saving and visualizing results #####
* Results visualization and saving to file can be done in the 'Write Results' section. 

###### 2.3.1 Steps ######

1. Select the type of result you would like to visualize or save. If you ran the RFT correction, you would see a new entry `tvalues_RFT`. `eValues` indicate the estimates for the variable. `tValues` are the uncorrected statistical significance. 
2. Select the variable. 
3. Only for glass brain visualization. Choose the template file you want to overlay the result on top of. This must share the same voxel dimensions as mentioned above. Not needed to save the result to the disk. 

#### 3. Steps with Matlab commands ####
##### 3.1 Running the analysis #####

1. Adding the VoxelStats library to Matlab path. This can be done using the following command. 

    `addpath(genpath(<path to VoxelStats>));`
2. To run general/generalized regression analysis VoxelStats provides 4 main functions. `VoxelStatsLM` - voxel-wise linear regression, `VoxelStatsLME` - voxel-wise mixed effects regression, `VoxelStatsGLM` - voxel-wise generalized linear regression, `VoxelStatsGLME` - voxel-wise generalized mixed effects linear regression. 

3. Set up arguments. 

* These functions need a number of arguments to be passed to them. To increase the readability we will define them before running the functions. 

* `image_type = 'nifti';` - This can be either `'nifti'` or `'minc'`

* `string_model = 'A_nifti ~ B_nifti + C + D';`

* `data_file = '/data/VS/VoxelStatsTestData/CSV/DataSet.csv';`

* `mask_file = '/data/VS/VoxelStatsTestData/Mask/BrainMask.nii';`

* `multi_value_variables = {'A_nifti', 'B_nifti'};`

* `categorical_vars = {'D'};` - List the categorical variable in the model. If you dont have any categorical variable, set it as `categorical_vars = {''};`. With mixed effects models, you cannot include this. So, for if you use either `VoxelStatsLME` or `VoxelStatsGLME`, caterogical values variable MUST be as follows. `categorical_vars = {''};`.

* `include_string = 'mdt.E == 1';` This is used to subset the data set used in the analysis. For more complex examples, see section 2.1 above. If you do not want to subset your data set, pass an empty string to it. `include_string = '';`. If you want to subset using a string column, the following format must be followed. `include_string = 'strcmp(mdt.D, ''A'')'`.

* `multi_var_operations = containers.Map('B_nifti','*(-1)');`. This can be used to perform any mathematical operation on the volumetric images in the analysis prior to the statistical analysis. This is useful when the desired relationship between the outcome and the variables are inverted and the interpretation of the results becomes challenging. If you do not want to perform any operations, you do not need to include this argument. 

* Only for `VoxelStatsGLM` and `VoxelStatsGLME`; `distribution = 'binomial';` This is used to specify the distribution of the response variable. 

###### Run the analysis ######

* All 4 commands have multiple outputs. Main output is the `c_struct` data structure which contains the statistical results from the analysis. 
* `c_struct` - Contains the statistical results from the analysis. At the moment, this contains two structures `tValues` and `eValues`, containing the t-statistical significance results and the variable estimates. Each of these two structures contain matrices for each of the resulting variables in the regression model. 
* `slices_p` - Total number of slices in the mask file. 
* `image_height_p` - Image height in voxels. 
* `image_width_p` - Image width in voxels. 
* `coeff_vars` - Variable names in the anlaysis. 
* `voxel_num` - Total number of voxels in the mask. 
* `df` - Degrees of freedom in the analysis. 
* `voxel_dims` - Image steps in the mask. 

Voxel-wise linear regression can be run as 
`[c_struct, slices_p, image_height_p, image_width_p, coeff_vars, voxel_num, df, voxel_dims] =  VoxelStatsLM(image_type, string_model, data_file, mask_file, multi_value_variables, categorical_vars, include_string, multi_var_operations);`

##### 3.2 Saving results #####

Depending on the file type two functions are available; `VoxelStatsWriteNifti` and `VoxelStatsWriteMinc`. 
Both of these functions need three main arguments. 
* `data` - This is the result output from the statistical analysis for ONE variable. If you need the t-statistics from variable `B_nifti`;
    `data = c_struct.tValues.B_nifti;`
* `filename` - This is the name of the file the result is written to. Must follow the file type extension. 
* `ref_file` - This is a volumetric file from where the image dimensions are taken. This MUST share the same voxel dimensions. To avoid problems, it is ADVISED to use the same mask file used in the analysis. 

##### 3.3 Visualizing results #####

Visualizing using the glass brain like plot can be done using the function `VoxelStatsShowOnTemplate`. 3 arguments need to be passed to this function. 
* The results matrix - which is the output from an analysis as above (`c_struct.tValues.B_nifti`) 
* The template file to be overlayed on - this MUST share the same voxel dimensions. 
* image type - which is either `nifti` or `minc`

##### 3.4 Multiple comparisons correction #####

You can perform cluster based multiple comparisons correction using the function `VoxelStatsDoRFT`. 8 arguments need to be passed to this function. However, most of them are outputs or can be calculated from the outputs of the analyses functions.

* `stats_mat` - Results matrix from the result (`c_struct.tValues.B_nifti`) 
* `image_dims` - Image dimensions. This is a array as `[n_slices, image_height, image_width]`. This can be constructed using the outputs from the analysis. 
* `search_vol` - Search volume in mm^3. 
* `num_voxels` - Number of voxels in the search area. 
* `fwhm` - Full Width Half Maximum you used in the images Y. 
* `df` - Degrees of freedom in the anlaysis. 
* `peak_pval` - This is the p value used to calculate the significant cluster size. 
* `clus_th` - The threshold which should be used to form the clusters (p at voxel level before correction). ADVISED to use 0.001. 

The resultant from the correction is similar in dimension to the input statistics matrix and can be directly fed into visualizing functions or saving to file functions. 
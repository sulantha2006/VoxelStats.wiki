Running a Voxel-wise general/generalized regression analysis with VoxelStats can be done either by using the supplied GUI or using Matlab commands. This is an ongoing project. Please report errors in [https://github.com/sulantha2006/VoxelStats/issues](https://github.com/sulantha2006/VoxelStats/issues)

##### Initial requirements. #####
* AT present, VoxelStats supports only 3D volumetric images. Also, requires a mask file within which the analysis is run. This mask file and all the 3D volumetric variable used in the analysis need to share the same image resolution (number of voxels in each dimension).
* Requires a CSV file including all the information that will be used in the analysis. This MUST be comma separated and MUST contain the column headers. Also, this file MUST NOT contain quotation (") to indicate strings. Also, it is advised NOT TO USE spaces in column names or in variables. 
* Sample CSV file

 ![](https://github.com/sulantha2006/VoxelStats/blob/master/Wiki/Table.png)


##### Steps with GUI #####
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
13. Click Run!!! (See Matlab command output for any errors.)



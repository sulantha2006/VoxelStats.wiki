Running a Voxel-wise general/generalized regression analysis with VoxelStats can be done either by using the supplied GUI or using Matlab commands. 

Initial requirements. 
* AT present, VoxelStats supports only 3D volumetric images. Also, requires a mask file within which the analysis is run. This mask file and all the 3D volumetric variable used in the analysis need to share the same image resolution (number of voxels in each dimension).
* Requires a CSV file including all the information that will be used in the analysis. This MUST be comma separated and MUST contain the column headers. Also, this file MUST NOT contain quotation (") to indicate strings. Also, it is advised NOT TO USE spaces in column names or in variables. 
* Sample CSV file<iframe src="https://drive.google.com/file/d/0B-TWCTRv7UM1Y1NCbGxIdXZhMlpDTHBWZnM5TU1kdXdSRU9N/preview" width="640" height="480"></iframe>
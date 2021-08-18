![image](https://user-images.githubusercontent.com/68697857/129316720-c47bd895-0027-4c32-9057-0c76cf007f81.png)
# Organization :
![N|CROSS](https://cross.ucsc.edu/images/cross-logo-wide.png) 
# Project: Proactive Data Containers - Ceph Rados Integration 
## Links To Work Done: I have worked Upon this Whole Project in my Forked   [Repository](https://github.com/Mikeflames/pdc) and Created A single Pull Request [#38](https://github.com/hpc-io/pdc/pull/38) which Consists of All my Commits made.
# Description : 
## The primary goal of the project was to extend PDC to store its objects in RADOS pools.PDC has pluggable storage mechanisms, and the RADOS object storage layer within Ceph is an ideal target for storing PDC objects.

![image](https://user-images.githubusercontent.com/68697857/129322189-2d61555e-69bb-4004-8fec-57dab3912aa3.png)
###
I have Used the Librados Library of Ceph to Make a connection between PDC_Server and Rados.
Firstly, In the Community Bonding Period, I learned to use Ceph Functionality and Use its Librados library to store data.
Also used Ceph Dashboard which helps us to know the overall status of the Cluster.

### ![image](https://user-images.githubusercontent.com/68697857/129323464-696c8724-75f6-457a-b210-19e53eee4c81.png)
## Features Description : 
### * For pdc_server data I have stored it in regions which Consists of Batches as objects ,where each batch object is of same size.So in rados data is stored in object id's starting from object name  like : " obj_id_reg_id_batch " . 
### * In pdc there are 3 dimensions so I have associated  'ndim 'as Extended attribute to object name with " obj_id_0_0 " with Batch : 0 .
## Main Features Which I have added to the Existing Codebase of PDC,links to the file will show the Changed files with my Commits :
1. Write the code for connection of Ceph_Rados to the PDC_Server with change in [pdc_server.c](https://github.com/hpc-io/pdc/pull/38/files#diff-877c02e3c8e3485b223030644b5c07ffbdd12bdbd3060b9aaadcd94088a03912)
2. Write the Read and Write Functions of pdc_server_rados_write() and pdc_server_rados_read() for pdc_data_calls with change in [pdc_server_data.c](https://github.com/hpc-io/pdc/pull/38/files#diff-f41964bfe9c76b6da8f033dd6b731a32b8938077aaf346f2c4c6c6710b0eff58)
3. Associate the metadata of pdc like region_id,ndim,offset and size as Extended Attributes to rados_objects.
4. Write the Read and Write function for pdc_metadata of Key- value Pairs in [pdc_server_metadata.c](https://github.com/hpc-io/pdc/pull/38/files#diff-00c3a3a57ea490bbc0ef8393749e5def1233e2cb319e758f61b0a7244075b5a4)
5. Modify my Read and Write call of pdc_server_data for Overlap_conditions in [pdc_server_data.c](https://github.com/Mikeflames/pdc/commit/78f8ac99aa1b0c241960cec5c873b135173a87b5#diff-f41964bfe9c76b6da8f033dd6b731a32b8938077aaf346f2c4c6c6710b0eff58)
## Regression Tests performed
### Basically in PDC there are 3 tpes of dimensions 1D,2D and 3D ,and based on dimension the main tests related to each dimension are : 
* [region_obj_map](https://github.com/Mikeflames/pdc/blob/stable/src/tests/region_obj_map.c)
* [region_obj_map_partial](https://github.com/Mikeflames/pdc/blob/stable/src/tests/region_obj_map_partial.c)
* [region_obj_map_overlap](https://github.com/Mikeflames/pdc/blob/stable/src/tests/region_obj_map_overlap.c)
### These are only for 1 Dimension , you can find similar tests for 2D and 3D [here](https://github.com/Mikeflames/pdc/tree/stable/src/tests)
### For Large size objects like 1GB data is breaked into 100 mb objects stored in rados : 
![image](https://user-images.githubusercontent.com/68697857/129504259-61a117b1-4ed0-410a-9d44-e54e30640fef.png)

The classification process requires a segmentation object created by the [Segmentation process](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Segmentation) and a file containing [Labelling Data](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Labelling). Furthermore, a predefined number of clusters needs to be provided (an ideal number can be found by using the [Num of Clusters](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Labelling#num_clusters_button) functionality). 

### Contents ###
1. [Classification Overview](#class_1)
2. [The Classification Panel](#class_2)

<a name='class_1'/>
### Classification Overview ###
As described in the [Labelling process](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Labelling), a semi-supervised clustering algorithm is used for the classification of the trajectories segments. This algorithm requires only a small amount of labelling data to be provided in order to classify the rest of the segments. Moreover, as with most clustering algorithms, a predefined number of target clusters needs to be provided. This number can be identified by using the [Num of Clusters](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Labelling#num_clusters_button) functionality).

<a name='class_2'/>
### The Classification Panel ###

 - **Number of Clusters:** Specifies the predefined number of target clusters. To identify an ideal number the [Num of Clusters](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Labelling#num_clusters_button) functionality) functionality should be used.
 
- **Classify (Button):** Runs the Classification proccess. In order to run this process a [Segmentation Configurations object](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Segmentation) and a labelling data CSV file needs to be provided (by default the program uses the ones specified in the [Segmentation Configurations Object Path](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Segmentation#seg_obj_path) and in the [Labelling Data Path](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Labelling#lab_data_path)). During this process, the program classifies all the segments and computes some common classification metrics (error, percentage of classified and unclassified segments, etc). When the process is finished the classification results and metrics are stored inside an object called *[classification\_configs\_#id](#note_id_class)* which is stored inside the specified [Output Folder](#https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Data-Input#panel_1).

<a name='class_path'/>
- **Classification Configuration Object Path** This textfield shows the full path of the *[classification\_configs\_#id](#note_id_class)* object created from the classification process. This will be the default object for the rest of the program. If the user wants to use another classification object then he needs to specify its path here.

<a name='note_id_class'/>
*Note: the generated id has the following format DATE (yyyy-mm-dd) & TIME (hh-mm), for example classification\_configs\_2016-07-13-17-45 means the classification object created on 13/July/2016 at 17:45*
 
 <a name='classification_pic'/>
 ![segmentation](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/gui_7.jpg)
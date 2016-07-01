The Results panel contains a series of buttons for the visualization of various results such as animal metrics and animal strategies.

### Contents ###
1. [Demo](#res_1)
2. [Metrics](#res_2)
3. [Strategies](#res_3)
4. [Transitions](#res_4)
5. [Confusion Matrix](#res_5)
6. [Trans Probabilities](#res_6)
7. [Manually Exclude Animals for Groups Equalizing](#tool_1)

<a name='res_1'/>
### Demo ###
This button is use to generate the published results. In the [publication](http://www.nature.com/articles/srep14562) three different setups have been used and relevant information can be found on Table 2, page 6. By pressing this button a dialog box pops-up asking which of the three setups the program will use to generate the respective results. 

*Important note: The setup 3 will generate figures very close to the ones shown in the paper but not exactly the same. The reason for this is because the final figures were produced by the combination of the three classification setups. This dissimilarity creates only quantitative differences and the conclusions remain qualitatively the same.*

<a name='res_2'/>
### Metrics ###
Generates three figures showing the (a) the escape latency; (b) the average movement speed and (c) the average path length of the animals over the trials for one or two animal groups. Requires a [Segmentation Configurations object](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Segmentation) and in case this object has more than one animal groups the user is asked to specify which one or two groups he wishes to plot. If two groups are given then the white lines will refer to the group 1 and the black lines to the group 2. Moreover, in this case, the p-values of the Friedman test will be computed. 

In case the user specifies two animal groups with uneven number of animals then he needs to select and exclude animals either from group A or group B to equalize them. For more information refer to section [7. Manually Exclude Animals to Equalize Groups](#tool_1).

Example:

![metrics](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/results_1.jpg)
```
Friedman p-value (latency [s]): 0.154238
Friedman p-value (speed [cm/s]): 1.9846e-08
Friedman p-value (path length [m]): 0.00171107
```

<a name='res_3'/>
### Strategies ###
Generates eight figures showing the average segment lengths for each strategy adopted by the animals. Requires a [Segmentation Configurations object](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Segmentation) and a [Classification Configurations object](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Classification) and in case these objects have more than one animal groups the user is asked to specify which one or two groups he wishes to plot. If two groups are given then the white lines will refer to the group 1 and the black lines to the group 2. Moreover, in this case, the p-values of the Friedman test will be computed.

In case the user specifies two animal groups with uneven number of animals then he needs to select and exclude animals either from group A or group B to equalize them. For more information refer to section [7. Manually Exclude Animals to Equalize Groups](#tool_1).

Example:

![metrics](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/results_2a.jpg)
![metrics](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/results_2b.jpg)
![metrics](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/results_2c.jpg)
```
Class: thigmotaxis	p_frdm: 0.0138572
Class: incursion	p_frdm: 0.00232876
Class: scanning	p_frdm: 0.030009
Class: focused search	p_frdm: 0.289729
Class: chaining response	p_frdm: 0.0413942
Class: self orienting	p_frdm: 0.757259
Class: scanning surroundings	p_frdm: 0.169372
Class: target scanning	p_frdm: 0.29054
```

<a name='res_4'/>
### Transitions ###
Generates a figure showing the number of transitions between strategies adopted by the animals. Requires a [Segmentation Configurations object](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Segmentation) and a [Classification Configurations object](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Classification) and in case these objects have more than one animal groups the user is asked to specify which one or two groups he wishes to plot. If two groups are given then the white lines will refer to the group 1 and the black lines to the group 2. Moreover, in this case, the p-values of the Friedman test will be computed.

Example:

![metrics](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/results_3.jpg)
```
p_frdm: 0.0471534
```

<a name='res_5'/>
### Confusion Matrix ###
Calculates the confusion matrix for the classification of the segments. Values are the total number of miss-classifications for a 10-fold cross validation of the clustering algorithm. Values in the diagonal show the number of correct classification for this class. This matrix can be used to identify classes that are not well separated in the classification process (non-diagonal values different than zero). Requires a [Segmentation Configurations object](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Segmentation) and a [Classification Configurations object](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Classification).

Example:

![metrics](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/results_4.jpg)

<a name='res_6'/>
### Transition Probabilities (Trans Probabilities) ###
Calculates the transition probabilities of strategies adopted by the animals within trials. Requires a [Segmentation Configurations object](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Segmentation) and a [Classification Configurations object](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Classification) and in case these objects have more than one animal groups the user is asked to specify which one or two groups he wishes to plot. If two groups are given then two matrices, one for each group, will be generated.

Example:

![metrics](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/results_5.jpg)

<a name='tool_1'/>
### Manually Exclude Animals for Groups Equalizing ###
In some cases the two specified animal groups may not contain the same number of animals. If this happens the user needs to select and exclude animals either from group A or group B to equalize them. This is achieved by an auto-generated GUI which appears only in case the two specified animal groups are not equalized.

#### The Equalize Groups GUI ####

![equalize_groups](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/equalize_animal_groups.jpg)

**1.** Information on how many animals exist in each of the two specified groups and how many animals need to be removed from one of them in order for both groups to have the same number of animals.

**2.** The left listbox lists all the animal ids of the group with the larger number of animals. Each of these ids can be selected and moved to the right listbox which will contain the excluded animals. The buttons **=>** and **<=** are used to move the animal ids between the two listboxes. If the button **=>** is greyed then no more animals may be excluded as the two groups are now having the same number of animals. If **<=** is greyed then the right listbox does not have any animal ids.

**3.** In order to ease the exclusion process four sort buttons are placed which sort the animal ids by animal speed (**Sort by Speed**), animal path length (**Sort by Path Length**), animal latency (**Sort by Latency**) and animal id value (**Sort by Value**). The animals are always sorted in ascending order.

**4.** After the appropriate number of animal ids has been reached the **OK** button will become clickable and pressing it would resume the program's result process. Clicking the **Cancel** button would lead back to the [Main GUI](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Getting-Started#GUI).

<br> <br>
*Note: The [Segmentation Configurations object](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Segmentation) and the [Classification Configurations object](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Classification) are automatically selected from the [Segmentation Configurations Object Path](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Segmentation#seg_obj_path) and the [Classification Configurations Object Path](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Classification#class_path) respectively. If the user wishes to use other objects he needs to change these two paths.*
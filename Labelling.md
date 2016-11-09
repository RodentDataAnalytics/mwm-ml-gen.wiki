The Labelling process requires a segmentation to be selected as the default 

### Contents ###
1. [Labelling Overview](#label_1)
2. [The Labelling Panel](#label_2)
3. [Browse Trajectories](#label_3)
4. [Labelling Quality](#label_4)

<a name='label_1'/>
### Labelling Overview ###
As described in the publication of [Gehring, Tiago V., et al.](http://www.nature.com/articles/srep14562), the segmentation process generates a large number of segments to be classified, labelling all of them manually becomes intractable. For this reason, in order to classify all the segments, a semi-supervised clustering algorithm is used which requires only a small number of manually labelled segments as an input in order to classify the rest.

<a name='label_2'/>
### The Classification Panel ###

[labelling overview](https://github.com/avouros/Wiki-Material/blob/master/roda/v3/labelling_1.jpg)

- **``Browse Trajectories``** Opens a new window in which the user can visualize the segments in order to label them (for more information refer to [Browse Trajectories](#label_3)).

- **``Default Labels``** will list all the different labelling of this project. In case a labelling is not shown press the **``Refresh``** button. The default labels specifies with which labelling the user wants to proceed and its name specifies the number of entered labels and in which segmentation it is applied (for example labels_1301_250_09-19OCT2016.mat means that 1301 were given to the segments of the segmentation with segment length of 250cm and overlap 90%, while the rest of the name followed by the ' - ' is a custom made note).

- **``Labelling Quality``** runs the classification procedure using [10-fold cross validation](https://en.wikipedia.org/wiki/Cross-validation_(statistics)) ten times and generates three graphs which indicates the labelling quality (for more information refer to [Labelling Quality](#label_4)).

<a name='label_3'/>
### The Classification Panel ###



<a name='label_4'/>
### Labelling Quality ###

In the publication of [Gehring, Tiago V., et al.](http://www.nature.com/articles/srep14562) in order to classify the segments the algorithm was needed a pre-defined [number of clusters](https://en.wikipedia.org/wiki/Determining_the_number_of_clusters_in_a_data_set). In order to find a number that would yield optimal results the classification procedure was running a couple of times (8 times, for number of clusters 30 to 120 with increment of 10) with different number of clusters and for each different number of clusters the [10-fold cross validation](https://en.wikipedia.org/wiki/Cross-validation_(statistics)) was used to generate three metrics for this specific classification.

1. **Classification Error(%):** The percentage of classification error.
2. **Undefined Segments (%):** The percentage of segments belonging to clusters that could not be mapped to a single class.
3. **Trajectory Coverage(%):** The percentage of the full swimming paths that are covered by at least one segment of a known class.

![quality metrics](https://github.com/avouros/Wiki-Material/blob/master/roda/v2/num_of_clusters_3.jpg)

Afterwards the number of clusters was chosen based on the classification with the lowest error and undefined segments and the maximum coverage. 

In this version the the program this procedure is used only as an indication of the labelling quality, meaning that in case of high error and low coverage the user may consider to provide more labels.
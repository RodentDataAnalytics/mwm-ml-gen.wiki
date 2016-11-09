This section describes in depth how to start a new project and load your exported from Ethovision data.

### Contents ###
1. [Create a new project](#newproject_1)
2. [Data format](#newproject_2)
3. [Assign animal groups](#newproject_3)
4. [Settings](#newproject_4)
5. [Properties and plotting](#newproject_5)

<a name='newproject_1'/>
### Create a new project ###

On the main menu press the button **``New Project``** and on the pop-up window specify a project name and the location in which your project will be created (the default path is the folder: My Documents > MWMGEN). Press **``OK``** to continue

![new project](https://github.com/avouros/Wiki-Material/blob/master/roda/v3/newproject_1.jpg)

<a name='newproject_1'/>
### Data format ###

 - **Trajectory Raw Data:** This field requires a valid path in which the exported data from Ethovision are located. Each subfolder inside the specified folder will be assumed that contains a different experiment session. Each session needs to have at least one file (thus if the specified folder or any subfolders are empty then no session will be created for them). The [picture](#settings_1) below shows accepted input folder arrangements.

 <a name='settings_1'/>
 ![data input](https://github.com/avouros/Wiki-Material/tree/master/roda/v3/input_1.jpg)

 - **Format Fields:** These fields require information from the exported files of Ethovision. Each one of these files should contain a cell specifying the animal id and a sequence of cells specifying the location of the animal over Time in X, Y coordinates. These cells needs to be provide in the same way as it is shown in the [picture](#settings_1) and has to be unique. There is also the option of providing multiple values by separating them with comma, such as _ID Field: rat,id_. The [picture](#settings_2) below shows how to fill the format fields.

 <a name='settings_1'/>
 ![format input](https://github.com/avouros/Wiki-Material/tree/master/roda/v3/input_2.jpg)

*Important note: the ID format cells need to be followed (horizontally) by a cell containing a numeric value. The Rec. Time, X and Y cells need to be followed (vertically) by numeric values any empty or non-numeric values (e.g. ' - ' will be excluded).* 

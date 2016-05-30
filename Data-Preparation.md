### Contents ###
1. [Setting up the data from Ethovision](#etho_export)
2. [The CSV data format](#data_format)
3. [Assign animals to groups manually](#group_format)

<a name='etho_export'/>
### Setting up the data from Ethovision ###

1. Open Ethovision and select File-->Open Workspace.

	![data_input_1](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/data_input_1.jpg)

2. On the dialogue box navigate to the folder containing the Ethovision's EWS file and open it.

	![data_input_2](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/data_input_2.jpg)

3. Each Workspace file differ. The one used for this example contains data from three separate days, learning day 1 to learning day 3 (with bold letters the selected 'active' dataset is indicated).

	![data_input_3](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/data_input_3.jpg)

4. To export the data first press the button 'Analyze Data' (the last button of the main tab). 

	![data_input_4](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/data_input_4.jpg)

5. Afterwards select File-->Export-->Parameters & Raw Data. 

	![data_input_5](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/data_input_5.jpg)

6. A dialogue box will appear. Fill it as below:
	- *File Prefix:* press 'Browse...' and navigate to a folder were you want the data to be extracted then give an appropriate  prefix name for example 'day1'.
	- *Save as Type:* select 'Comma Separated Values (*.csv)'.
	- *Include:* tick all the checkboxes

	![data_input_6](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/data_input_6.jpg)

7. Repeat steps 5 and 6 for the rest of the data but each time provide a different prefix name to avoid overwriting your previous exported data. Note, in order to select the next dataset for exporting right-click on its name and select 'Set as Active'.

8. Assuming that there are three datasets and the selected prefixes were 'day1', 'day2' and 'day3' the folder selected for exporting should contain CSV files with the prefix 'day1_', 'day2_' and 'day3_' followed by a unique numeric id.

	![data_input_7](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/data_input_7.jpg)

<a name='data_format'/>
### The CSV data format ###

The CSV data format differ between the experiments but each exported Workspace keeps the same format over all the exported CSV files. In general each set of CSVs should contain the following:

  - a cell indicating the animal id followed by a cell which contains a numeric value,
  - a series of cells recorded time, x, y. Cells that comes below them indicate the location of the animal over time.
  - Optional: some sets of CSV files may contain information about the animal group in the same way as they contain info about the animal id and trial number.

![data_format_1](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/data_format_1.jpg)

The user will need to provide the cells indicating the animal id, trial number, recorded time, x and y later on the main GUI.

If information about animal groups is not available inside the CSV files and the user wishes to use different animal groups then it should provide them manually (for more information refer to the next section).

<a name='group_format'/>
### Assign animals to groups manually ###

1. Create a CSV file.

2. On the first column insert (vertically) one-by-one the ids of the animals of the first session. 

3. On the next column insert the animal group in which each animal id belongs to. Note that each group must have a numeric value.

4. Repeat  2 and 3, horizontally, for each session.

Example: Assuming data from three sessions containing four animal groups, then the CSV file should have six columns.

![groups_format_1](https://github.com/RodentDataAnalytics/mwm-ml-gen/blob/master/pictures/groups_format_1.jpg)

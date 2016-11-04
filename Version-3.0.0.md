## Synopsis ##

**Will be online on Wednesday, November 9th **

###Major Changes###

- Redesigned software and code
- New graphical user interface which includes an updated way of parsing 
- Both Windows and MAC installer.

###Minor Changes###

###Bugs and issues fixed###

* The software generates a number of files during execution. These files are organized into folders into the output folder the user has specified ([issue](https://github.com/RodentDataAnalytics/mwm-ml-gen/issues/55)).
* Updated classification procedure  ([issue](https://github.com/RodentDataAnalytics/mwm-ml-gen/issues/54)).
* Partly addressed the issue of coordinates and calibration ([issue](https://github.com/RodentDataAnalytics/mwm-ml-gen/issues/47)).
* User has the option to exclude files or animal groups ([issue](https://github.com/RodentDataAnalytics/mwm-ml-gen/issues/43)).


## Details ##

###TXT file support###

Later versions of Ethovion do not have the option of exporting the trajectory data in CSV format, but only in Excel (.&#42;xlsx) and Text (.&#42;txt). For this reason the support of TXT format is also introduced.

###Figure Configurations###

The user now has the ability to specify the generated figures' properties (font, text size, line width) and the figures' export format. Available export formats: fig, jpeg, png, eps, svg, pdf, bmp, tif.

###About MAC Release###
- The MAC release does not include the console window. The user needs to see the generated text files for the numerical values (p-values, confusion matrix, transition probabilities).

- The MAC release cannot read and parse EXCEL files. Users are advised to use TXT and CSV file format on MACs.

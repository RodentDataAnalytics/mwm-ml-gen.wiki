Coming out soon!!

## Synopsis ##

### Major Changes ###

A number of new functionalities are available: 

- Ability to label whole trajectories
- Ability to turn non-segmented trajectories into segments
- Ability to add custom class tags
- Ability to load custom computed trajectory features
- More analysis results including confidence intervals and classification statistics.
- Raw classification results are now exported for further custom analysis (or in case the Friedman test cannot be performed).

### Minor Changes ###

- Fixed axes labels and file names.
- Better figure graphics.
- Some parts of the code have been re-written.
- Ability to read UTF16LE txt files.

### Bugs and issues fixed ###

* New more robust classification methodology (see [issue](https://github.com/RodentDataAnalytics/mwm-ml-gen/issues/61)).

### 3rd party code ###

- [detect_UTF_encoding.m](https://uk.mathworks.com/matlabcentral/answers/uploaded_files/45445/detect_UTF_encoding.m) written by [Walter Roberson](https://uk.mathworks.com/matlabcentral/profile/authors/434782-walter-roberson) is being used to read UTF16LE txt files. Original code has minor modifications.

- [This code chunk](https://uk.mathworks.com/help/matlab/matlab_external/read-special-system-folder-path.html) is being used to get special folder paths in Windows OS (for MAC OS java.lang.System.getProperty is being used).

- [WekaUT](http://www.cs.utexas.edu/users/ml/risc/code/) - WekaUT contains a modified version of Weka. Some of the modifications include classes to handle semi-supervised clustering of text data.

## Synopsis ##

### Major Changes ###

- Improved and more generalized formula for mapping segment classes to trajectories (see [Gehring, Tiago V., et al.](http://www.nature.com/articles/srep14562) supplementary material 1.6)

- More statistics can be computed about the classification quality and agreement of the classifiers after the majority voting merging (see wiki [Class Statistics](https://github.com/RodentDataAnalytics/mwm-ml-gen/wiki/Results#STATISTICS)).

### Minor Changes ###

- Browse Trajectory Data now contains a counter for the labels provided.

### Bugs and issues fixed ###

* Overwritten results ([issue](https://github.com/RodentDataAnalytics/mwm-ml-gen/issues/60)).
* Class weights are not defined but computed ([issue](https://github.com/RodentDataAnalytics/mwm-ml-gen/issues/56)).
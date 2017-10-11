## Some notes

There is definitely some room for improvement in how the Dashboard was coded. I use lots of reactive values and event observers--much of this seems inefficient and could probably be simplified by using reactive expressions. I would definitely like to try to implement `reactiveFileReader` to automatically reload datasets that have been changed. Currently, the Dashboard has to be rebooted to reflect any changes to data other than the Point Observation data (e.g., EOs, critical habitat, etc...)

It would be easier if the PointObs Database was in PostGIS or another relational database instead of a FileGDB. Working with FileGDBs requires some pretty complicated workarounds.

Stay tuned for changes to this repository as I continue to improve the code. I may end up using this Wiki to go more in depth about what the code actually does.

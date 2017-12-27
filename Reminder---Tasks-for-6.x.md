* Remove copy tasks for flash, bower_components
* Re-think copy and uglify tasks. They are not consistent right now. Either copy all files first and uglify them in /dist all at once or do combined pipe with/without uglify task in between.
* Re-think uglify ignore list. Better use full relative path to target ignore file (solution depends on uglify strategy chosen above)
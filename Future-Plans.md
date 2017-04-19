### Future Plans

In order to allow for scaling, running the VM on an AWS server would allow for parallelization.

Currently, the WAV and CSV files need to be manually provided.  Being able to scan a directory with WAV and corresponding CSV files would allow for quick scaling.

Currently, we denoise the file by creating a noise profile of the entire wav file, which takes quite a long time.

The 10 minute section chosen is hard coded for now, but selecting the densest noise range programatically would allow for better comparisons.

Allow user to specify whether they want to denoise their file or not (or do both)
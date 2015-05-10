# Data Preprocessing

In this page, I give the details on how to use my code processing the raw data.


## Input

The original data is downloaded from [SNAP](https://snap.stanford.edu/data/loc-gowalla.html). In my Java code, the path to the raw Gowalla files are:

* ../../dataset/gowalla/Gowalla_edges.txt
* ../../dataset/gowalla/Gowalla_totalCheckins.txt

where the first file stores the **friendship network of all Gowalla uses**, and the second file stores **time and locations of check-ins made by the users**.

One *issue* with the check-ins file is that the check-ins are not aggregated by user and the chronological order is not guaranteed. Therefore, the **main goal** of this data preprocessing step is split the check-ins by user and sort the check-ins chronologically.


## Process

The static function **probRela/User.addAllUser()** handles the preprocessing. 

1. First, it initializes all user objects from the **Gowalla_totalCheckins.txt** into memory. Each user has a list of check-ins stored in **User.records**. 
2. For each user, it sorts the records by the check-ins' time.

The static function **probRela/User.writeOutSortedResult()** outputs the preprocessing results. The results are stored under a new folder **sorteddata/**.

## Output

The sorted check-ins are stored in the following folder:

../../dataset/gowalla/sorteddata/

In the folder, there are 107,092 files. Each file corresponds to one user. File name is the user id, and file content is the check-ins information. The file size ranges from 1kb to 100kb. In total, the folder has a size of 311MB, and takes 601 MB of disk space.

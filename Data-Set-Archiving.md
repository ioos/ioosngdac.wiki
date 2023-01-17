# NCEI Archiving

Description of the DAC and NCEI data set archiving process and proposed fixes to existing infrastructure.

# Contents

- [Background](#background)
- [Archival Process Description](#ncei-archival-process)
- [Issues](#existing-issues)
- [Proposed Fixes to Existing Infrastructure](#proposed-fixes)

# Background

The [National Center for Environmental Information](https://www.ncei.noaa.gov/) archives real-time and delayed-mode DAC
glider data sets.  The archiving proces is described below:

- The data set must meet the following criteria

    - Marked as 'Complete' on the data set registration page
    - Marked as 'Submit to NCEI on Completion' on the data set registration page.
    - Pass compliance check

- Archival packages are __NOT__ created if the data set does not pass the compliance check.

- All individual profile-based NetCDF files submitted by the data provider are aggregated into a 
[TrajectoryProfile](https://www.ncei.noaa.gov/data/oceans/ncei/formats/netcdf/v2.0/index.html) discrete sampling
geometry NetCDF-3 file. An [md5 sum](https://en.wikipedia.org/wiki/Md5sum) is calculated and stored as an [extended file
attribute](https://en.wikipedia.org/wiki/Extended_file_attributes), _user.md5sum_,  on the NetCDF file.  The file naming
convention for this file is:
    
        DATASET_ID.ncCF.nc3.nc

    and are stored in the following location:

        /data/data/pub_erddap/USERNAME/DATASET_ID

    and symlinked to:

        /data/data/archive

- The md5 is also written to a file with the following naming convention:

        DATASET_ID.ncCF.nc3.nc.md5

    The .md5 files are written (no symlink) to:

        /data/data/archive

- NCEI picks up the archival packages from:

        /home/ncei/archive

    which is a symlink to:

        /data/data/archive

# NCEI Archival Process
    
ssh access to the DAC data server is provided to NCEI. The NCEI archiving process is as follows:

1. Look for the archival package described [above](#background).  The aggregated ncCF.nc3.nc file and the .md5 file must
be present.
2. If the package has not been previously archived by NCEI, the file pair is copied to NCEI servers and the md5 is
examined to ensure completeness. Assuming all is good, the data set is archived and assigned a permanent accession
number that identifies the NCEI data data set.
3. If a data set has been previously archived by NCEI, the md5 sum (DATASET.ncCF.nc3.nc.md5) is compared to the previous
md5 sum at NCEI.  If the md5 sums differ, it is assumed that changes have been made to the data set metadata and the new
archival package is archvied by NCEI under the same accession number, but the new package is added as a separate entry. 
This provides a versioning of the same data set that preserves the processing history of the data set.

# Existing Issues

1. __No archival packages have been created since July 20, 2022.__
2. Archival packages continue to be created by the DAC regardless of whether the data set metadata has changed or not.
It appears that the data sets is re-aggregated and a new md5 sum is created every 2 hours at 20 minutes past the hour.
Does this mean that NCEI will archive each of these new data sets since they appear to be different from the previous
data set md5?
3. If a data set fails the compliance check, there is no automated process for creating an archival package after the
data set has been corrected using extra_atts.json.

# Proposed Fixes

1. Split archiving into separate pipelines for real-time and delayed-mode data sets. 
2. Delayed-mode data set archiving is run once/week and, potentially, becomes a manual process to ensure that the data
set contains all necessary metadata. This requires DAC initiated communication with the data provider to ensure
compliance.
3. Real-time data set archiving is run once/day. Errors in the archiving process are written to formatted log files
listing all outstanding issues. Subsequent attempts at archiving the data set may require communication with the data
provider before proceeding with a new attempt.
4. Store information on archived data set packages in a database?
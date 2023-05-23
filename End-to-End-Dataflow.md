> [Wiki](https://github.com/ioos/ioosngdac/wiki/DAC-Documentation) ▸ **Data Flow Pathway**

Description of the end to end flow of data through the U.S. IOOS National Glider Data Assembly Center, potential pitfalls for data providers and DAC administration team members and suggestions for fixing issues with real-time and delayed-mode data sets.

# Steps

- [Data Flow Schematic](#data-flow-schematic)
- [User Registration](#user-registration)
- [WMO ID Acquisition](#wmo-id-acquisition)
- [Deployment Registration](#deployment-registration)
- [Data Provider NetCDF Uploads](#data-provider-netcdf-uploads)
- [Data Set Status](#data-set-status)
- [ERDDAP Synchronization](#erdapp-synchronization)
- [Compliance Checks](#compliance-checks)
- [Modifying Metadata](#modifying-metadata)
- [Data Set Completion](#data-set-completion)
- [Archiving](#archiving)

# Data Flow Schematic

The image below displays the end-to-end flow of data from the data provider to the DAC and resulting end points.

![Data Flow Schematic](https://github.com/ioos/ioosngdac/blob/master/doco/img/DAC_dataflow-alt.png)

# User Registration

All data providers must [request a user account](https://github.com/ioos/ioosngdac/wiki/Frequently-Asked-Questions#q-how-do-i-become-a-registered-data-provider-to-the-us-ioos-glider-data-assembly-center) in order to submit either/both real-time and delayed-mode data sets to the DAC.

This password-protected account allows the user to register deployments, modify and add data set metadata, push NetCDF files and delete data sets. Once you have received your temporary password, please log into the system and create your own secure password. Lost passwords will require the DAC administration team to reset the user account with a new temporary password.

Please [consult the FAQ](https://github.com/ioos/ioosngdac/wiki/Frequently-Asked-Questions#log-in-problems) for log in related issues.

# WMO ID Acquisition

All data sets released on the [Global Telecommunication System](https://public.wmo.int/en/programmes/global-telecommunication-system) must have a valid WMO id. The WMO id is used to identify the platform making the observations. Recent changes to the rules for WMO ids now allow for a single WMO id, regardless of the region for which it was assigned, to be used globally for the same platform. Check the [FAQ section](https://github.com/ioos/ioosngdac/wiki/Frequently-Asked-Questions) for information on [requesting a new WMO id](https://github.com/ioos/ioosngdac/wiki/Frequently-Asked-Questions#q-how-do-i-obtain-a-wmo-id-for-my-glider-so-that-my-data-set-can-be-released-to-the-global-telecommunication-system-gts).

# Deployment Registration

Data providers __*must*__ register a data set prior to submitting NetCDF files for a real-time or delayed-mode data set. Once the deployment has been registered and one or more NetCDF files have been submitted, the data set status can be tracked via the [data set status page](https://gliders.ioos.us/status/datasets/).

# Data Provider NetCDF Uploads

# Data Set Status

# ERDDAP Synchronization

# Compliance Checks

# Modifying Metadata

# Data Set Completion

# Archiving

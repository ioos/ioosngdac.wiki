> [Wiki](https://github.com/ioos/ioosngdac/wiki/DAC-Documentation) ▸ **Data Set Compliance**

Description of the compliance checking process at the DAC.

# Contents

- [Background](#background)
- [Description](#description)
- [Compliance Enforcement](#compliance-enforcement)
- [Existing Issues](#existing-issues)
- [Fixes](#fixes)

# Background

Data sets submitted to the DAC must comply with the [DAC NetCDF
specification](https://ioos.github.io/ioosngdac/ngdac-netcdf-file-format-version-2.html) before NCEI archiving. 
Compliance is checked using the [IOOS NetCDF compliance checker](https://github.com/ioos/compliance-checker). 

# Description

After registration of a new real-time or delayed mode data set by a data provider, the data provider submits one or more
individual NetCDF files via ftp.  These individual data files are then scanned and used to create a <dataset /> XML tag
that is used to aggregate and serve the data set via ERDDAP. While the <dataset /> tag can be used to add missing
metadata attributes and correct bad metadata attributes included in the source NetCDF files, it is expected that the
individual NetCDF files should meet some minimum level of compliance with the DAC specification.

# Compliance Enforcement

1. Should each user provided file be checked for compliance and excluded from the aggregation if they fail to meet an
acceptable level of compliance?
2. Should missing/incorrect metadata be corrected in the <dataset /> tag?
3. Results of compliance check should be stored in an easily accessible format (db, etc.) so that they may be reported to
both the DAC administration team and the data provider.

# Existing Issues

1. When is the compliance checker run for:
    - Real-time data sets
    - Delayed-mode data sets 
2. There are many data sets for which it appears that the compliance checker has never run
3. Where are the results stored?
4. What is the purpose of the _compliance_check_passed_ key in the [data set registration API](https://gliders.ioos.us/providers/api/deployment)?  There are 3 states of compliance:
    - compliance check never run
    - compliance check run and failed
    - compliance check run and passed

    How are these states stored?
5. If a data set does not meet compliance and is fixed via the extra_atts.json file, is the system aware of these changes and is the data set re-checked for compliance? If so, explain this process.

# Fixes

1. Run compliance check on each user provided NetCDF files
    - Lots of files means lots of proessing time
2. Run compliance on the aggregation
    - Allows for addition of missing data sets and correction of bad metadata without having to fix the individual user
    provided NetCDF files
    - Does not provide incentive to the data providers to ensure correct metadata
3. Hybrid approach
    - set <metadataFrom>last</metadataFrom> so that the data set metadata is read from the most recently modified user
    provided NetCDF file
    - fix missing/incorrect metadata via extra_atts.json
    - scheduled or event driven compliance check on the most recently modified user provided NetCDF file




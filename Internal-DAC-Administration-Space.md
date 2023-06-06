> [Wiki](https://github.com/ioos/ioosngdac/wiki/DAC-Documentation) ▸ **Internal DAC Administration**

# Contents

- [Determining Data Set QC Status](#determining-data-set-qc-status)
- [Catalog Description](#catalog-description)
- [Building the ERDDAP Catalog](#building-the-erddap-catalog)
- [Catalog Creation](#catalog-creation)

## Determining Data Set QC Status

    Added 2023-05-10 @benjwadams

Files are periodically inspected to see if they require QC.  This is determined by looking at the geophysical variables and referencing the variables (if any) in the ancillary_variables attributes.  These variables are then checked to see if there is an Linux extended attribute (referred to as an xattr hereafter) set for `user.qc_run`.  If this xattr exists, the file is considered to be already checked for QC and is omitted.  If the xattr does not exist, a standard name to see if there are any standard names ending with “status_flag” OR “quality_flag”.  If there are no variables matching these criteria, automatic QC is scheduled.  The xattr method is much quicker at checking whether a file has been QCed instead of opening and inspecting the netCDF files individually.  The current process could be improved even more by determining if existing completed deployments have already been QCed (e.g. at the folder level)
 
 
If automatic QC is run, QARTOD is run on flat line, gross range, spike test, and rate of change test.  Of these, only the gross range test has configuration per geophysical variable, contained in the data/qc_config.yml file.  The flat line test is also defined in the qc_config.yml file listed below, but is set to a constant value across the various geophysical variables.  The rate of change and spike test are derived per profile based upon computed stastical measure such as mean and standard deviation.  Note that these values are computed per profile rather than across the entire deployment. Xattr for qc_run is then set
 
If automatic QC is not run due to already existing QC flags, the xattr for user_qc is set since the QC has already been run.
 
The script to generate the ERDDAP catalog adds in the QC variables.  If there are no or few QC variables present, none are added, or a reduced subset are added, respectively.  Unlike the QARTOD application scripts, the ERDDAP QC variables are determined by the name of the variable.  In particular, if a variable starts with “qartod”, or ends with “_qc”, it is considered to be a QC variable.   It may be desirable to unify the behavior of the QC variable detection between the QARTOD code and the script to generate datasets.xml.
 
There is also a variable ending in `_qc` that does not adhere to QARTOD flag conventions and is not generated as part of the QARTOD QC process.  This should likely be retired in favor of the `qartod_<geophysical_variable>_primary_flag` which corresponds to the aggregate flag or standard name of `aggregate_quality_flag` in CF.

## Catalog Description

ERDDAP serves data sets, which are aggregations of individual files, that are described in the datasets.xml catalog file. The datasets.xml file is an XML file that describes the contents and metadata of a glider data set in a format that ERDDAP can understand. In addition to new data sets, XML descriptions of existing data sets may need to be modified to reflect the addition of missing or incorrect metadata associated with the data set.

The datasets.xml file consists of 3 parts:

1. Header
    - \<erddapDatasets> opening tag
    - Tags specifying IP blacklists, the maximum number of simultaneous connections allowed from a single IP, etc.
2. Body
    - Individual data set descriptions enclosed in \<dataset /> tags
        - \<reloadEveryNMinutes />
            - high reload frequency for real-time incomplete data sets
            - low reload frequency for real-time incomplete (active) data sets
            - low reload frequency for delayed-mode data sets regardless of complete/incomplete status
        - METADATA
            - use of extra_atts.json file to correct metadata and add missing metadata
        - \<metadataFrom>__first|last__\</metadata>
            - Tells ERDDAP to read all data set metadata, not specifically defined in the \<dataset /> tag, from either the earliest (first) or latest (last) data provider submitted NetCDF file.
        - Attributes, not present in the source files, can be added to an ERDDAP dataset via the \<addAttributes /> element.
        - Variable descriptions are provided through one or more \<dataVariable > elements that describe the variable name, type and attribute.
3. Footer
    - Closing \</erddapDatasets\> tag

## Building the ERDDAP Catalog

Creation of the individual \<dataset /> elements must be performed on demand in order to reflect changes in the source files submitted by the data provider.  For example, one or more new variables can be included in a file submitted by the data provider during the course of a real-time deployment.  If these new variables are not described in the \<dataset /> element, they will not be displayed in the resulting aggregation.

Typically, only a small fraction of data sets are classified as real-time active data sets.  The rest of the data sets fall into the following classifications:

- __Delayed mode__: typically submitted in a single large batch upload
- __Real-Time Completed__: data sets for which files are no longer being submitted

The following process is followed in order to create an ERDDAP catalog that accurately reflects the contents of all submitted data sets.

## Catalog Creation



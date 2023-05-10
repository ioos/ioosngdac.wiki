> [Wiki](https://github.com/ioos/ioosngdac/wiki/DAC-Documentation) ▸ **Data Set Quality Control**

Description of the quality control philosophies, methodologies and algorithms applied by the U.S. IOOS Glider Data Assembly Center.

# Contents
- [Overview and Background](#overview-and-background)
- [Community Standards and Conventions](#community-standards-and-conventions)
- [Determining QC Status of Data Provider Submitted Files](#determining-qc-status-of-submitted-data-sets)
- [QC Flag Variable Conventions](#qc-flag-variable-conventions)
    1. [Flag Conventions and Meanings](#flag-conventions-and-meanings)
    2. [Variable Names](#variable-names)
    3. [Attributes](#attributes)
- [QARTOD Tests](#qartod-tests)
    1. [Syntax Test](#syntax-test)
    2. [Geophysical Parameters](#Geophysical-parameters)
        - [Temperature](#temperature)

## Overview and Background

Application of appropriate and meaningful quality control checks on real-time data sets is critical for ensuring the accuracy of profile observations available for assimilation by predictive ocean models and the resulting forecasts. All DAC data sets currently include profile observations of __temperature__ and __salinity__ (__T/S__). Our current focus is to provide a consistent and documented mechanism for providing accurate, scientific quality __T/S__ profile observations for downstream clients and data users.

The following documentation describes the vision of the DAC to provide scientific quality T/S observations for both real-time and delayed mode data sets. The rationale and basis for these tests is described in detail in the [Manual for Quality Control of Temperature and Salinity Data
Observations from Gliders](https://gliders.ioos.us/files/Manual-for-QC-of-Glider-Data_05_09_16.pdf). Tests describe in [the manual](https://gliders.ioos.us/files/Manual-for-QC-of-Glider-Data_05_09_16.pdf) are categorized as follows:

- Required
- Strongly Recommended
- Suggested

The DAC is focused on the implementation of the __Required__ and __Strongly Recommended__ suite of tests.

## Community Standards and Conventions

The DAC strives, where applicable, to adhere to the following specifications in our application of the tests defined in the [IOOS Glider QARTOD manual](https://gliders.ioos.us/files/Manual-for-QC-of-Glider-Data_05_09_16.pdf):

- [Current CF Conventions (1.10)](https://cfconventions.org/)
- [IOOS Metadata Profile](https://ioos.github.io/ioos-metadata/ioos-metadata-profile-v1-2.html#quality-controlqartod)

__This is a working document that will likely change as these standards and the internal DAC QC code base evolves.__

## Determining QC Status of Submitted Data Sets

The [NetCDF specification](https://github.com/ioos/ioosngdac/blob/master/nc/template/IOOS_Glider_NetCDF_v3.0-qartod.cdl) for data sets submitted to the IOOS Glider Data Assembly Center was developed with the understanding that glider operators and data managers have a unique knowledge of the local waters in which the gliders are deployed. As such, the specification does not explicitly specify definitions of variables used to store the result of user provided QC tests.

As the DAC has evolved, it has become apparent that a standardized set of QC flag variables, separate from any user-supplied QC variables, must be present in the data sets to provide criteria used to determine if the observations should be released to the [Global Telecommunication System](https://public.wmo.int/en/programmes/global-telecommunication-system). For this reason, our approach is to define a series of variables that will store the results of the DAC provided QC tests as well as __aggregated__ flags which sum up the overall quality of the observations.

## QC Flag Variable Conventions

Variable naming conventions and associated metadata (attributes) conform to [CF](https://cfconventions.org/Data/cf-conventions/cf-conventions-1.10/cf-conventions.html#ancillary-data) and [IOOS Metadata Profile](https://ioos.github.io/ioos-metadata/ioos-metadata-profile-v1-2.html#quality-controlqartod) conventions.

### Flag Conventions and Meanings

The [IOC 54:V3 Primary Level flagging standard](http://www.ioccp.org/images/D4standards/IOC-OceanDataStandards54-3-2013.pdf) is shown in the table below:

|Value|Primary-Level Flag|Short Name Definition|
|-----|------------------|---------------------|
|1    |GOOD              |Passed documented required QC tests|
|2    |NOT_EVALUATED     |Used for data when no QC test performed or the information on quality is not available|
|3    |SUSPECT           |Failed non-critical documented metric or subjective test(s)|
|4    |BAD               |Failed critical documented QC test(s) or as assigned by the data provider|
|9    |MISSING           |Used as place holder when data are missing|

The [IOOS Metadata Profile]() specification uses some slightly modified Primary-Level Flag names:

|Value|Primary-Level Flag|Short Name Definition|
|-----|------------------|---------------------|
|1    |PASS              |Passed documented required QC tests|
|2    |NOT_EVALUATED     |Used for data when no QC test performed or the information on quality is not available|
|3    |SUSPECT           |Failed non-critical documented metric or subjective test(s)|
|4    |FAIL              |Failed critical documented QC test(s) or as assigned by the data provider|
|9    |MISSING           |Used as place holder when data are missing|

and is the convention is used by the Glider DAC in order to align with the IOOS program.


### Variable Names

Variables storing results of DAC applied QC tests use the following convention:

    qartod_GEOPHYSICAL-VARIABLE_TEST_flag

where __GEOPHYISCIAL-VARIABLE__ is the name of the variable tested and __TEST__ refers to the type of test run. For example, the results of the flat line test on the temperature variable would be:

    qartod_temperature_flat_line_flag 

### Attributes

[CF Conventions](https://cfconventions.org/Data/cf-conventions/cf-conventions-1.10/cf-conventions.html#ancillary-data) provide [generic standard names](http://cfconventions.org/Data/cf-standard-names/72/build/cf-standard-name-table.html) (Enter 'quality_flag' in the search box) used to identify the type of test.

Building on the example above, the standard name for __qartod_temperature_flat_line_flag__ is:

    qartod_temperature_flat_line_flag:standard_name = "flat_line_test_quality_flag";

Putting all of this together, QC test result variables are defined as follows:

    byte qartod_temperature_flat_line_flag:
        qartod_temperature_flat_line_flag:_FillValue = 9b ;
        qartod_temperature_flat_line_flag:flag_meanings = "PASS NOT_EVALUATED SUSPECT FAIL MISSING" ;
        qartod_temperature_flat_line_flag:flag_values = 1b, 2b, 3b, 4b, 9b ;
        qartod_temperature_flat_line_flag:long_name = "Seawater Temperature QARTOD Flat Line Test Quality Flag" ;
        qartod_temperature_flat_line_flag:references = "http://gliders.ioos.us/static/pdf/Manual-for-QC-of-Glider-Data_05_09_16.pdf" ;
        qartod_temperature_flat_line_flag:standard_name = "flat_line_test_quality_flag" ;
        qartod_temperature_flat_line_flag:units = "1" ;

Additionally, all QC variables relating to the quality of the geophysical variable (__temperature__) are linked to the geophysical variable through the use of the __ancillary_variables__ attribute containing a comma separated list of all tests applied to the variable. It follows that this attribute is added to the __temperature__ variable as:

    temperature:ancillary_variables = "qartod_temperature_flat_line_flag,qartod_temperature_gross_range_flag";

## QARTOD Tests

### Syntax Test

### Location Test

### Geophysical Parameters

#### Temperature
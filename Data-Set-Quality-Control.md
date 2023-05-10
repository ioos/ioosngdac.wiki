> [Wiki](https://github.com/ioos/ioosngdac/wiki/DAC-Documentation) ▸ **Data Set Quality Control**

Description of the quality control philosophies, methodologies and algorithms applied by the U.S. IOOS Glider Data Assembly Center.

# Contents
- [Overview and Background](#overview-and-background)
- [Community Standards and Conventions](#community-standards-and-conventions)
- [Determining QC Status of Data Provider Submitted Files](#determining-qc-status-of-submitted-data-sets)
- [QC Scope](#qc-scope)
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

## QC Scope

### Syntax Test

### Location Test

### Geophysical Parameters

#### Temperature
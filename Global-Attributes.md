> [Wiki](https://github.com/ioos/ioosngdac/wiki/DAC-Documentation) ▸ [NetCDF Format Specification](https://github.com/ioos/ioosngdac/wiki/NetCDF-Specification) ▸ **Global Attributes**


The following is the list of global attributes required and recommended in the NetCDF specification. The goal of the NetCDF specification is to align with and adhere to the following conventions where possible:

- [CF](https://cfconventions.org/)
- [ACDD](https://wiki.esipfed.org/Category:Attribute_Conventions_Dataset_Discovery)
- [IOOS Metadata Profile](https://ioos.github.io/ioos-metadata/)

Where applicable, the specfication relies on the of use controlled vocabularies to standardize attribute values. This standardization allows cataloging services to harvest data set metadata, which improves data set discovery and archiving:

- [NERC Vocabulary Server Controlled Vocabularies](https://vocab.nerc.ac.uk/)
- [CF Standard Names](https://cfconventions.org/Data/cf-standard-names/current/build/cf-standard-name-table.html)
- [CF Standardized Regions](https://cfconventions.org/Data/standardized-region-list/standardized-region-list.current.html)
- [GCMD Keywords](https://www.earthdata.nasa.gov/learn/find-data/idn/gcmd-keywords)

Descriptions of required and recommended global attributes are found below.

## Global Attributes

### _acknowledgment_ 

Acknowledgement of funding agencies and sources used to produce the data
- **Example**: _"Funding provided by NOAA"_
- **Role**: **required**
- **Conventions/References**:

### _comment_ ###

Additional information about the deployment not captured elsewhere. Typically includes deployment information including, but not limited to the deployment team, shoreside support, deploying boat, marine, etc.
- **Example**: _"Glider deployed by Bill Graham aboard the R/V Furthr out of San Francisco, CA. Shoreline support provided by Dick Latvala"_
- **Role**: **required**
- **Conventions/References**:

### _Conventions_ ###

Comma separated list of conventions followed in creation of the file.
- **Example**: _"ACDD-1.3, CF-1.6"_
- **Role**: **required**
- **Conventions/References**: [ACDD Conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3), [CF Conventions](https://cfconventions.org/Data/cf-conventions/cf-conventions-1.10/cf-conventions.html)

### _contributor_name_

First and last names of all persons contributing the production of the data set. Multiple contributor names are separated by commas
- **Example**: _"Jerry Garcia,Bob Weir,Phil Lesh,Mickey Hart,Bill Kreutzmann,Keith Godchaux,Ron McKernan,Dick Latvala"_
- **Role**: **required**
- **Conventions/References**:

### _contributor_role_

The roles of all individuals or institutions that contributed to the creation of the data set, including glider preparation, deployment, shoreside support, data processing, etc. Multiple contributors are separated by commas. We recommend using the contributor roles provided in the [NERC Vocabulary Server Contributor Roles G04 Collection](https://vocab.nerc.ac.uk/collection/G04/current/) as this controlled vocabulary provides standardized contributor roles.

- **Example**: _"principalInvestigator,collaborator,collaborator,collaborator,collaborator,collaborator,processor"_
- **Role**: **required**
- **Conventions/References**: [NERC contributor roles](https://vocab.nerc.ac.uk/collection/G04/current/)

### _contributor_role_vocabulary_

URL for the vocabulary used to describe _contributor_role_. Multiple vocabularies are separated by commas.

- **Example**: _"https://vocab.nerc.ac.uk/collection/G04/current/"_
- **Role**: **recommended**
- **Conventions/References**: [NERC contributor roles](https://vocab.nerc.ac.uk/collection/G04/current/)

### _creator_email_

Email address(es) of the person or institution that collected the data. Multiple email addresses are separated by commas.

- **Role**: **required**
- **Conventions/References**: [ACDD Conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery)

### _creator_institution_

Institution(s) responsible for the collection and processing of the data. Multiple institutions are separated by commas. Current approved institution names can be found in the [NCEI/GDAC Approved Institutions Authority Table](https://gliders.ioos.us/ncei_authority_tables/institutions.txt). You may request adding a new/missing institution by [Contacting the Glider DAC administration team](https://github.com/ioos/ioosngdac/wiki/Frequently-Asked-Questions#q-howto-whom-should-i-ask-questions-that-are-not-answered-here).

- **Role**: **required**
- **Conventions/References**: [ACDD Conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery)

### _creator_institution_url_

URL of the institution responsible for the collection and processing of the data. Multiple URLs are separated by commas.

- **Role**: **recommended**
- **Conventions/References**: [IOOS Metadata Profile](https://ioos.github.io/ioos-metadata/)

### _creator_name_

Name(s) of the individuals responsible for the collection and processing of the data.  Multiple names are separated by commas.

- **Role**: **required**
- **Conventions/References**: [ACDD Conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery)

### _date_created_

ISO-8601 formatted date and time at which the file was created.

- **Example**: _"1977-05-08T20:00:00UTC"_
- **Role**: **required**
- **Conventions/References**: [ISO-8601 dates/times](https://en.wikipedia.org/wiki/ISO_8601)

### _date_issued_

ISO-8601 formatted date and time at which the file was issued

- **Example**: _"1977-05-08T20:00:00UTC"_
- **Role**: **required**
- **Conventions/References**: [ISO-8601 dates/times](https://en.wikipedia.org/wiki/ISO_8601)

### _date_modified_

ISO-8601 formatted date and time at which the file was modified.

- **Example**: _"1977-05-09T08:00:00UTC"_
- **Role**: **recommended if applicable**
- **Conventions/References**: [ISO-8601 dates/times](https://en.wikipedia.org/wiki/ISO_8601)|

### _geospatial_bounds_

Describes the data's 2D or 3D geospatial extent in OGC's Well-Known Text (WKT) Geometry format. The meaning and order of values for each point's coordinates depends on the coordinate reference system (CRS). The ACDD default is 2D geometry in the EPSG:4326 coordinate reference system. The default may be overridden with _**geospatial_bounds_crs**_ and _**geospatial_bounds_vertical_crs**_. EPSG:4326 coordinate values are latitude (decimal degrees_north) and longitude (decimal degrees_east), in that order. Longitude values in the default case are limited to the [-180, 180) range.

- **Example**: _"POLYGON ((38.0536703048957 -74.20166862308227, 38.0536703048957 -74.20081956220787, 38.05331211493323 -74.20081956220787, 38.05331211493323 -74.20166862308227, 38.0536703048957 -74.20166862308227))"_
- **Role**: **recommended**
- **Conventions/References**: [Well-Know Text Representation of Coordinate Reference Systems](https://www.ogc.org/standards/wkt-crs), [ACDD geospatial_bound](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3#geospatial_bounds)

### _geospatial_bounds_crs_

Coordinate reference system for the _**geospatial_bound**_.

- **Example**: _"EPSG:4326"_
- **Role**: **required**
- **Conventions/References**: [Coordinate Reference Systems](https://en.wikipedia.org/wiki/Spatial_reference_system), [ACDD geospatial_bounds](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3#geospatial_bounds_crs)

### _geospatial_bounds_vertical_crs_

Coordinate reference system for the _**geospatial_vertical***_ attributes.

- **Example**: _"EPSG:5831"_
- **Role**: **required**
- **Conventions/References**: [Coordinate Reference Systems](https://en.wikipedia.org/wiki/Spatial_reference_system), [ACDD geospatial_bounds_vertical_crs](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3#geospatial_bounds_vertical_crs)

### _geospatial_lat_max_

String containing the northernmost latitude of the profile.

- **Example**: _"39.44806115541661"_
- **Role**: **required**

### _geospatial_lat_min_

String containing the southernmost latitude of the profile.

- **Example**: _"38.053496217125875"_
- **Role**: **required**

### _geospatial_lat_resolution_

- **Example**: _"0.00001 degree"_
- **Role**: **required**

### _geospatial_lat_units_

Latitude units.

- **Example**: _"degrees_north"_
- **Role**: **required**

### _geospatial_lon_max_

String containing the easternmost longitude of the profile.

- **Example**: _"-73.04047803782304"_
- **Role**: **required**

### _geospatial_lon_min_

String containing the westernmost longitude of the profile.

- **Example**: _"-74.76908104289834"_
- **Role**: **required**

### _geospatial_lon_resolution_

Approximate longitude resolution.

- **Example**: _"0.00001 degree"_
- **Role**: **required**

### _geospatial_lon_units_

Longitude units.

- **Example**: _"degrees_east"_
- **Role**: **required**

### _geospatial_vertical_max_

Maximum depth of the profile.

- **Example**: _"97.8563"_
- **Role**: **required**

### _geospatial_vertical_min_

Minimum depth of the profile.

- **Example**: _"0.01984897_"
- **Role**: **required**

### _geospatial_vertical_positive_

Direction of increasing positive depth.

- **Example**: _"down"_
- **Role**: **required**

### _geospatial_vertical_resolution_

Approximate resolution of the profiled depth measurements.

- **Example**: _"1"_
- **Role**: **required**

### _geospatial_vertical_units_

Profile depth units

- **Example**: _"m"_
- **Role**: **required**

### _gts_ingest_

Specifies whether the data is intended to be harvested by [NDBC](https://www.ndbc.noaa.gov/) for release on the [Global Telecommuncation System](https://public.wmo.int/en/programmes/global-telecommunication-system). Data released to the GTS are available for assimilation into local, regional and global ocean models to increase the accuracy of the forecasts and hindcast validation. In order for NDBC to harvest the dataset, this attribute must have a value of _"True"_. If not included, the Glider DAC will automatically set this attribute to _"True"_, indicating that the data is available for GTS release.

- **Example**: _"True"_ or _"False"_
- **Role**: **required**
- **Conventions/References**: [Global Telecommuncation System](https://public.wmo.int/en/programmes/global-telecommunication-system), [IOOS Metadata Profile](https://ioos.github.io/ioos-metadata/)

### _history_

A string containing the processing and modification history for the data set. Each entry should begin with the [ISO 8601:2004](http://en.wikipedia.org/wiki/ISO_8601) Extended Date/Time Format (EDTF) and the name and command line parameters of the program used to create or change the data and/or other information about the change.

- **Example**: _“1977-05-08T20:00:00Z: Raw data processed to NetCDF with /bin/writeIoosNc.py<br />1977-05-10T00:00:00Z: conductivity corrected for thermal lag with /bin/correct_thermal_lag.py”_
- **Role**: **required**
- **Conventions/References**: [CF Conventions](https://cfconventions.org/)

### _id_

A unique identifier for data set. We recommend using the trajectory variable string name, which must have the following format:

      glider-YYYYmmddTHHMM-mode

Where glider is the name of the glider and YYYYmmddTHHMM is the deployment date/time and the mode is either _"rt"_ or _"delayed"_. The combination of the [_naming_authority_](#naming_authority) and the id should be globally unique, but the id can be globally unique by itself also. IDs can be URLs, URNs, DOIs, meaningful text strings, a local key, or any other unique string of characters. The id should not include blanks.

- **Example**: _“ru30-20140101T0000-rt”_
- **Role**: **required**
- **Conventions/References**: [ACDD Conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery), [IOOS Metadata Profile](https://ioos.github.io/ioos-metadata/)

### _institution_

Institution(s) responsible for the collection and processing of the data. Multiple institutions are separated by commas. Current approved institution names can be found in the [NCEI/GDAC Approved Institutions Authority Table](https://gliders.ioos.us/ncei_authority_tables/institutions.txt). You may request adding a new/missing institution by [Contacting the Glider DAC administration team](https://github.com/ioos/ioosngdac/wiki/Frequently-Asked-Questions#q-howto-whom-should-i-ask-questions-that-are-not-answered-here).

- **Example**: _“Rutgers University”_
- **Role**: **required**
- **Conventions/References**: [ACDD Conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery), [IOOS Metadata Profile](https://ioos.github.io/ioos-metadata/)

### _ioos_regional_association_

Acronym or full name of the IOOS regional association under which the deployment was funded, if applicable. This attribute may be omitted if the deployments is not IOOS funded.

- **Example**: _"MARACOOS"_ or _"Mid-Atlantic Regional Association of Coastal Ocean Observing Systems"_
- **Role**: **optional**
- **Conventions/References**: [IOOS Regional Associations](https://ioos.noaa.gov/about/regional-associations/)

### _keywords_

A comma separated list of keywords in a keyword vocabulary collection. We do not require a specific [_keyword_vocabulary_](#keyword_vocabulary), but do suggest using one of the vocabularies contained in the **Conventions/References**.  If no keywords are specified, the DAC will attempt to add pertinent keywords, but we cannot guarantee the accuracy or inclusion of all relevant keywords.

- **Example**: _“AUVS > Autonomous Underwater Vehicles, Oceans > Ocean Pressure > Water Pressure, Oceans > Ocean Temperature > Water Temperature, Oceans > Salinity/Density > Conductivity, Oceans > Salinity/Density > Density, Oceans > Salinity/Density > Salinity”_
- **Role**: **required**
- **Conventions/References**: [GCMD Keywords](https://www.earthdata.nasa.gov/learn/find-data/idn/gcmd-keywords), [NERC Vocabulary Service](http://vocab.nerc.ac.uk/collection/)

### _keywords_vocabulary_

The unique name or identifier of the vocabulary from which keywords are taken. If more than one keyword vocabulary is used, each may be presented with a prefix and a following comma, so that keywords may optionally be prefixed with the controlled vocabulary key. If no keywords are specified, the DAC will attempt to add pertinent keywords, but we cannot guarantee the accuracy or inclusion of all relevant keywords.

- **Example**: _"GCMD:GCMD Keywords, CF:NetCDF COARDS Climate and Forecast Standard Names"_
- **Role**: **required**
- **Conventions/References**: [GCMD Keywords](https://www.earthdata.nasa.gov/learn/find-data/idn/gcmd-keywords), [NERC Vocabulary Service](http://vocab.nerc.ac.uk/collection/), [CF standard names](https://cfconventions.org/Data/cf-standard-names/current/build/cf-standard-name-table.html)

### _license_

Description of the restrictions to data access, distribution and citation.

- **Example**: _"This data may be redistributed and used without restriction.  Data provided as is with no expressed or implied assurance of quality assurance or quality control."_
- **Role**: **required**
- **Conventions/References**: [ACDD Conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery), [IOOS Metadata Profile](https://ioos.github.io/ioos-metadata/)

### _mode_

Identifies the data set as realtime (_"rt"_) or delayed (_"delayed"_). Real-time data sets are typically decimated, lower resolution as compared to a delayed mode data set which is undecimated and high resolution.  If omitted, the mode is set by the type of the data set specified on the [data set registration page](https://gliders.ioos.us/providers/).

- **Example**: "_rt_"
- **Role**: **required**

### _naming_authority_

The organization that provides the _**id**_ for the dataset. The combination of the _**naming_authority**_ and the _**id**_ should be a globally unique identifier for the dataset. A reverse-DNS naming is recommended; URIs are also acceptable.

- **Example**: _"edu.rutgers.marine"_
- **Role**: **required**
- **Conventions/References**: [ACDD Conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery), [IOOS Metadata Profile](https://ioos.github.io/ioos-metadata/)

### _platform_type_

Glider make and model.

- **Example**: _"Teledyne Webb Research Slocum G1 glider"_
- **Role:**: **required**
- **Conventions/References**: The list of available platforms can be found in the [NVS BODC Platform Models B76 Collection](http://vocab.nerc.ac.uk/collection/B76/current/)

### _processing_level_

Description of the processing and quality control level of the data.

- **Example**: _"Level 0 data extracted from raw Slocum glider data files with QARTOD quality control algorithms applied."_
- **Role**: **required**
- **Conventions/References**: [ACDD Conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery)

### _project_

The name of the project(s) principally responsible for originating this data.  Multiple projects are separated by commas.

- **Example**: _"LTER,CONVERGE"_
- **Role**: **required**
- **Conventions/References**: [ACDD Conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery)

### _publisher_email_

Email address of the publisher of the data. Multiple values are separated by commas. Individuals or group email addresses are allowed.

- **Role**: **required**

### _publisher_name_

Name of the publisher of the data. Multiple values are separated by commas. Individual or group names are allowed.

- **Role**: **required**

### _publisher_url_

A URL for the publisher of the data.

- **Role**: **recommended, if available. Multiple values are separated by commas.

### _references_

Published or web-based references that describe the data or methods used to produce it. Recommend URIs (such as a URLs, DOIs or Accession Records) for papers, references or archived records. Multiple references are be separated by commas.

- **Role**: **recommended if available**
- **Conventions/References**: [CF Conventions](https://cfconventions.org/), [ACDD Conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery), [IOOS Metadata Profile](https://ioos.github.io/ioos-metadata/)

### _sea_name_

The names of the water body(s) in which the data were collected.

- **Example**: _"North Atlantic Ocean"_
- **Role**: **required**
- **Conventions/References**: [NCEI Sea Names Vocabulary](https://www.ncei.noaa.gov/data/oceans/ncei/vocabulary/seanames.xml), [CF Standardized Regions List](https://cfconventions.org/Data/standardized-region-list/standardized-region-list.current.html)

### _sea_name_vocabulary_

URL of the vocabulary containing the _**sea_name**_

- **Example**: _"https://www.ncei.noaa.gov/data/oceans/ncei/vocabulary/seanames.xml"_
- **Role**: **required**
- **Conventions/References**: [NCEI Sea Names Vocabulary](https://www.ncei.noaa.gov/data/oceans/ncei/vocabulary/seanames.xml), [CF Standardized Regions List](https://cfconventions.org/Data/standardized-region-list/standardized-region-list.current.html), [CF Conventions](https://cfconventions.org/), [ACDD Conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery)

### _source_

The input data sources regardless of the method of production method used.

- **Example**: _“Observational data from a profiling glider.”_
- **Role**: **required**
- **Conventions/References**:


### _standard_name_vocabulary_

Version of CF standard names used for variables. The vocabulary can be named or contain a url. If a variables does not have an existing standard name in the CF-managed list, the variable should not include a standard_name attribute. In these cases, a standard name can be proposed to the CF community for consideration.

- **Example**: _“Standard Name Table Version 79, 19 March 2022”_
- **Role**: **required**
- **Conventions/References**: [CF Standard Names Table](https://cfconventions.org/Data/cf-standard-names/current/build/cf-standard-name-table.html),[CF Conventions](https://cfconventions.org/), [ACDD Conventions](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery), [IOOS Metadata Profile](https://ioos.github.io/ioos-metadata/)

### _summary_
Provide a useful summary or abstract for the data in the file. This summary is used as the primary piece of information describing the data set for discovery and archiving purposes. As such, careful thought should be put into constructing the summary. The summary should contain the goals of the project, the planned track of the glider and the parameters measured and contained in the data set.

- **Example**: _“Slocum glider dataset gathered as part of the TEMPESTS (The Experiment to Measure and Predict East coast STorm Strength), funded by NOAA through CINAR (Cooperative Institute for the North Atlantic Region). The glider will be deployed in the coastal waters of New Jersey and perform onshore to offshore transects from the shelf across the shelf slope. This dataset contains physical oceanographic measurements of temperature, conductivity, salinity, density and estimates of depth-average currents.”_

The following addendum is added to this attribute prior to archiving by NCEI:

_“Addendum: The Integrated Ocean Observing System’s National Glider Data Assembly Center receives sets of individual NetCDF files comprising an individual glider deployment from data operators and providers around the world. These files are checked for compliance and then aggregated into a single data set representing the entire deployment and made available via ERRDAP and THREDDS end points, making the data sets available to the public. Currently, the data sets provide measurements of physical oceanographic properties (temperature, salinity, conductivity and density). Future plans, currently under development, include providing access to biological and chemical properties. Once the deployment has been completed, as specified by the glider operator or data provider, the data set is marked for archiving, at which point it is added to the National Centers for Environmental Information (NCEI, formerly NODC) data archive to create a permanent archive of the data set.”_

### _time_coverage_duration_

Duration/length of the profile specified in the ISO 8601:2004 duration format

- **Example**: _"PT02M55S"_ 
- **Conventions/References**: [ACDD time_coverage_duration](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3#time_coverage_duration), [ACDD Attribute Content Guidance](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3#Attribute_Content_Guidance), [ISO 8601:2004 duration format](https://en.wikipedia.org/wiki/ISO_8601#Durations)

### _time_coverage_end_

ISO-8601 formatted timestamp specifying the end time of the profile.

- **Example**: _"2023-02-03T18:06:59Z"_
- **Conventions/References**: [ACDD time_coverage_end](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3#time_coverage_end), [ACDD Attribute Content Guidance](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3#Attribute_Content_Guidance)

### _time_coverage_resolution_

Describes the targeted or approximate time period between each measurement in the profile specified in the ISO 8601:2004 duration format.

- **Example**: _"PT04S"_
- **Conventions/References**: [ACDD time_coverage_resolution](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3#time_coverage_resolution), [ACDD Attribute Content Guidance](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3#Attribute_Content_Guidance), [ISO 8601:2004 duration format](https://en.wikipedia.org/wiki/ISO_8601#Durations)

### _time_coverage_start_

ISO-8601 formatted timestamp specifying the start time of the profile.

- **Example**: _"2023-01-18T17:25:26Z"_
- **Conventions/References**: [ACDD time_coverage_start](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3#time_coverage_start), [ACDD Attribute Content Guidance](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3#Attribute_Content_Guidance)

### _title_

Title of the data set. We recommend using the same value as that used for the [_**id**_](#id) attribute.

### _wmo_platform_code_

**Important Update: for previous versions of the Glider DAC NetCDF specification, this attribute was previously called _wmo_id_.  Please update your processing code to change the attribute name.**

The unique WMO ID code for the glider platform, specified as a string.  This code must be [requested](https://github.com/ioos/ioosngdac/wiki/Frequently-Asked-Questions#wmo-ids-and-gts) for the specific platform and this code must only be used to identify the specific platform for which it was requested. Inclusion of a value for this attribute, combined with [_**gts_ingest**_](gts_ingest), enables the harvest and distribution of profiles from this data set to GTS. See the [IOOS Metadata Profile documentation on GTS distribution](https://ioos.github.io/ioos-metadata/ioos-metadata-profile-v1-2.html#for-ndbc-to-pull-data-for-a-dataset-to-the-gts) for more information.

- **Example**: _"4801500"_
- **Role**: **recommended for GTS distribution**
- **Conventions/References**: [U.S. IOOS Glider DAC GTS Distribution](https://github.com/ioos/ioosngdac/wiki/Frequently-Asked-Questions#q-how-can-i-have-profiles-from-my-data-set-released-to-the-global-telecommunication-system-gts)

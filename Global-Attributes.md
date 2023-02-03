# Global Attributes

The following is the list of global attributes required and recommended in the NetCDF specification. The goal of the NetCDF specification is to align with and adhere to the following conventions where possible:

- [CF](https://cfconventions.org/)
- [ACDD](https://wiki.esipfed.org/Category:Attribute_Conventions_Dataset_Discovery)
- [IOOS Metadata Profile](https://ioos.github.io/ioos-metadata/)

Where applicable, we use [NERC Vocabulary Server Controlled Vocabularies](https://vocab.nerc.ac.uk/) to standardize attribute values used by cataloging services to harvest data set metadata, which improves data set discovery and archiving.

### _acknowledgement_ 

Acknowledgement of funding agencies and sources used to produce the data
- **Example**: _"Funding provided by NOAA"_
- **Role**: **required**
- **Conventions/References**:

### _comment_ ###

Additional information about the deployment not captured elsewhere. Typically includes deployment information including, but not limited to the deployment team, shoreside support, deploying boat, marine, etc.
- **Example**: _"Glider deployed by Jerry Garcia, Bob Weir, Phil Lesh aboard the R/V Furthr out of San Francisco, CA. Shoreside support provided by Dick Latvala"_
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


|Attribute|Description|Example|Role|References|
|---------|-----------|-------|----|----------|
|`acknowledgment`|Acknowledgement of funding agencies and sources used to produce the data|Funding provided by NOAA|**required**|
|`comment`|Additional information about the deployment not captured elsewhere. Typically includes deployment information including, but not limited to the deployment team, shoreside support, deploying boat, marine, etc.|Glider deployed by Jerry Garcia, Bob Weir, Phil Lesh aboard the R/V Furthr out of San Francisco, CA. Shoreside support provided by Dick Latvala|**required**|
|Conventions|Comma separated list of conventions followed in creation of the file|ACDD-1.3, CF-1.6|**required**|[ACDD](https://wiki.esipfed.org/Attribute_Convention_for_Data_Discovery_1-3)<br />[CF](https://cfconventions.org/Data/cf-conventions/cf-conventions-1.10/cf-conventions.html)|
|contributor_name|First and last names of all persons contributing the production of the data set. Multiple contributor names may be specified with comma-separated list syntax|Jerry Garcia,Bob Weir,Phil Lesh,Mickey Hart,Bill Kreutzmann,Keith Godchaux,Ron McKernan,Dick Latvala|**required**||
|contributor_role|The role of any individuals or institutions that contributed to the creation of this data. Multiple contributors may be specified with comma-separated list syntax.|principalInvestigator,collaborator|**required**|[NERC contributor roles](https://vocab.nerc.ac.uk/collection/G04/current/)|
|contributor_role_vocabulary|URL for the vocabulary used to describe _contributor_role_. Multiple contributors may be specified with comma-separated list syntax|https://vocab.nerc.ac.uk/collection/G04/current/|**recommended**|[NERC contributor roles](https://vocab.nerc.ac.uk/collection/G04/current/)|
|creator_email|
|creator_institution|
|creator_name|
|date_created|ISO-8601 formatted date and time at which the file was created|1977-05-08T20:00:00UTC|**required**|[ISO-8601 dates/times](https://en.wikipedia.org/wiki/ISO_8601)|
|date_issued|ISO-8601 formatted date and time at which the file was issued|1977-05-08T20:00:00UTC|**recommended**|[ISO-8601 dates/times](https://en.wikipedia.org/wiki/ISO_8601)|
|date_modified|ISO-8601 formatted date and time at which the file was modified|1977-05-09T08:00:00UTC|**recommended**|[ISO-8601 dates/times](https://en.wikipedia.org/wiki/ISO_8601)|
|history|Provides an audit trail for modifications to the original data. This is a string with one or more lines, each of which has an ISO-8601 formatted date/time and the name and command line parameters of the program used to create or change the data and/or other information about the change.|2014-07-21T00:00:00Z: /bin/writeIoosNc.py|**required**||
|id|A human readable unique identifier for data set. We recommend using the trajectory variable string name, which must have the following format:<br />**glider-YYYYmmddTHHMM**<br />where glider is the name of the glider and YYYYmmddTHHMM is the deployment date/time.|ru30-20140101T0000|**required**||
|institution|Institution(s) responsible for collecting the data. Multiple institutions may be specified with comma-separated syntax|Rutgers University,University of Delaware|**required**||
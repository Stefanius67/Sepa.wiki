<a name="scldirectory"></a>
Full name:     **\SKien\Sepa\SclDirectory**    

---

### This class represents the SCL directory provided by the 'Deutsche Bundesbank'.

The SCL directory contains all business identifier codes (BICs) that can be reached
within the SEPA payment area.
(https://www.bundesbank.de/en/tasks/payment-systems/rps/sepa-clearer/scl-directory/scl-directory-626672)

With this class, the data made available as a CSV file can be loaded from the
Internet and saved in a XML file on the own server. The XML file contains
a timestamp of the latest download that can be retrieved - so its on the user to
decide, in which timespan he will update the informations. Optionally, this update
process can be automated by specifying a time period.

The clas contains functionality to:
- check, if a given BIC is valid
- get the service provider name (bankname) to a given BIC
- get a list of the payment service providers (all or filtered by country)






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create SCL directory.|
| [getError](#geterror) |Return last error occured.|
| [getNameFromBIC](#getnamefrombic) |Get the name of the provider to the given BIC.|
| [getProviderList](#getproviderlist) |Get the list of provider names.|
| [init](#init) |Init the object.|
| [isValidBIC](#isvalidbic) |Check, if the requested BIC exists.|
| [lastUpdated](#lastupdated) |Get the date the data has been updated last.|
| [loadFromInternet](#loadfrominternet) |Load the actual list from the internet.|

## Methods

### __construct
Create SCL directory.

```php
public SclDirectory::__construct(string $strDataPath = '')
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDataPath` | **string**  | path to the XML data file |


[[go to top]](#scldirectory)

---
### getError
Return last error occured.

```php
public SclDirectory::getError() : string

```



**Return Type:** *string*



[[go to top]](#scldirectory)

---
### getNameFromBIC
Get the name of the provider to the given BIC.

```php
public SclDirectory::getNameFromBIC(string $strBIC, bool $bToUCWords = false) : string

```
Since the provider names in the supported directory all  in uppercase, this
can be converted to upper case words by setting the `$bToUCWords`parameter to true.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBIC` | **string**  | BIC to get the name for |
| `bToUCWords` | **bool**  | convert the provider names to Uppercase Words |

**Return Type:** *string*

name or empty string, if not exist

[[go to top]](#scldirectory)

---
### getProviderList
Get the list of provider names.

```php
public SclDirectory::getProviderList(string $strCC = '', bool $bToUCWords = false) : string[]

```
Since the provider names in the supported directory all  in uppercase, this
can be converted to upper case words by setting the `$bToUCWords`parameter to true.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCC` | **string**  | country code the list should be generated for (leave empty for full list) |
| `bToUCWords` | **bool**  | convert the provider names to Uppercase Words |

**Return Type:** *string[]*



[[go to top]](#scldirectory)

---
### init
Init the object.

```php
public SclDirectory::init() : bool

```
If the XML data file already exist, it is checked if writable.
If not, the datapath is checked if writable


**Return Type:** *bool*

false, if any error occur

[[go to top]](#scldirectory)

---
### isValidBIC
Check, if the requested BIC exists.

```php
public SclDirectory::isValidBIC(string $strBIC) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBIC` | **string**  |  |

**Return Type:** *bool*



[[go to top]](#scldirectory)

---
### lastUpdated
Get the date the data has been updated last.

```php
public SclDirectory::lastUpdated() : int

```



**Return Type:** *int*

date as unix timestamp

[[go to top]](#scldirectory)

---
### loadFromInternet
Load the actual list from the internet.

```php
public SclDirectory::loadFromInternet(int|string|null $interval = null) : bool

```
Since downloading and saving the data takes a certain amount of time and this
list does not change constantly, an interval can be specified so that the data
only is downloaded again after it has expired.
The intervall can be specified as integer in seconds (according to a unix timestamp)
or as string representing any `dateinterval´.
> recommended values are 1..4 weeks (e.g. `'P2W'` for 2 weeks).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `interval` | **int &#124; string &#124; null**  |  |

**Return Type:** *bool*



**See Also:**
- <a target="_blank" href="https://www.php.net/manual/dateinterval.construct.php">https://www.php.net/manual/dateinterval.construct.php</a> 

[[go to top]](#scldirectory)

---


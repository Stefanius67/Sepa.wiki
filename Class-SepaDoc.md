<a name="sepadoc"></a>
Full name:     **\SKien\Sepa\SepaDoc**    

---

**Main class representing Sepa-Document**

uses helpers and const from trait SepaHelper


**See Also:**
- [#### History:
- *2020-02-18*   initial version.
- *2020-05-21*   renamed namespace to fit PSR-4 recommendations for autoloading.
- *2020-07-22*   added missing PHP 7.4 type hints / docBlock changes](Class-SepaHelper)





## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |creating SEPA document|
| [addPaymentInstructionInfo](#addpaymentinstructioninfo) |add payment instruction info (PII) to SEPAdocument.|
| [calc](#calc) |calculate overall transactioncount and controlsum|
| [calcCollectionDate](#calccollectiondate) |calculates valid collectiondate from given date considering businessdays|
| [createGroupHeader](#creategroupheader) |creating group header and required elements|
| [createUID](#createuid) |create unique ID.|
| [getCtrlSum](#getctrlsum) |Total value of valid transactions|
| [getId](#getid) |Return the ID (may be internal generated).|
| [getInvalidCount](#getinvalidcount) |count of invalid transactions|
| [getTxCount](#gettxcount) |Count of valid transactions|
| [getType](#gettype) |Return the type.|
| [incInvalidCount](#incinvalidcount) |increments count of invalid transactions|
| [isTarget2Day](#istarget2day) |checks for target2-Day (Sepa-Businessday)|
| [output](#output) |Outputs generated SEPA document (XML - File).|
| [replaceSpecialChars](#replacespecialchars) |replace some special chars with nearest equivalent.|
| [validString](#validstring) |<b>make valid SEPA string.</b> <ol>      <li>replacement of special chars</li>      <li>limitation to supported chars dependend on validation type</li>      <li>restriction to max length dependend on validation type</li> </ol>|

## Methods

### __construct
creating SEPA document

```php
public SepaDoc::__construct(string $type)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | **string** | type of transaction: Credit Transfer Transaction (SepaHelper::CCT) or Direct Debit Transaction (SepaHelper::CDD) |


[[go to top]](#sepadoc)

---
### addPaymentInstructionInfo
add payment instruction info (PII) to SEPAdocument.

```php
public SepaDoc::addPaymentInstructionInfo(\SKien\Sepa\SepaPmtInf $oPmtInf) : int

```
PII is the base element to add transactions to SEPA document.
one SEPA document may contains multiple PII

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPmtInf` | **\SKien\Sepa\SepaPmtInf** |  |

**Return Type:** *int*



[[go to top]](#sepadoc)

---
### calc
calculate overall transactioncount and controlsum

```php
public SepaDoc::calc(float $dblValue) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dblValue` | **float** |  |


[[go to top]](#sepadoc)

---
### createGroupHeader
creating group header and required elements

```php
public SepaDoc::createGroupHeader(string $strName) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** | name to use in header |

**Return Type:** *string*

created unique id for document

[[go to top]](#sepadoc)

---
### getCtrlSum
Total value of valid transactions

```php
public SepaDoc::getCtrlSum() : float

```



**Return Type:** *float*



[[go to top]](#sepadoc)

---
### getId
Return the ID (may be internal generated).

```php
public SepaDoc::getId() : string

```



**Return Type:** *string*



[[go to top]](#sepadoc)

---
### getInvalidCount
count of invalid transactions

```php
public SepaDoc::getInvalidCount() : int

```



**Return Type:** *int*



[[go to top]](#sepadoc)

---
### getTxCount
Count of valid transactions

```php
public SepaDoc::getTxCount() : int

```



**Return Type:** *int*



[[go to top]](#sepadoc)

---
### getType
Return the type.

```php
public SepaDoc::getType() : string

```



**Return Type:** *string*



[[go to top]](#sepadoc)

---
### incInvalidCount
increments count of invalid transactions

```php
public SepaDoc::incInvalidCount() : void

```




[[go to top]](#sepadoc)

---
### output
Outputs generated SEPA document (XML - File).

```php
public SepaDoc::output(string $strName, string $strTarget = 'attachment') : void

```
Set the HTTP header and echo the generated content.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** | output filename |
| `strTarget` | **string** | target (default: 'attachment') |


[[go to top]](#sepadoc)

---


## Inherited methods

### calcCollectionDate
calculates valid collectiondate from given date considering businessdays

```php
public static SepaHelper::calcCollectionDate(int $iDays, int $dtStart = null) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iDays` | **int** |  |
| `dtStart` | **int** | unix timestamp start date (if null, current date is used) |

**Return Type:** *int*

unix timestamp

[[go to top]](#sepadoc)

---
### createUID
create unique ID.

```php
public static SepaHelper::createUID() : string

```
format: 99999999-9999-9999-999999999999


**Return Type:** *string*



[[go to top]](#sepadoc)

---
### isTarget2Day
checks for target2-Day (Sepa-Businessday)

```php
public static SepaHelper::isTarget2Day(int $dt) : bool

```
Mo...Fr and NOT TARGET1-Day

TARGET1 Days:
 » New Year
 » Good Day
 » Easter Monday
 » 1'st May
 » 1.Christmas
 » 2.Christmas

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dt` | **int** | unix timestamp to check |

**Return Type:** *bool*



[[go to top]](#sepadoc)

---
### replaceSpecialChars
replace some special chars with nearest equivalent.

```php
public static SepaHelper::replaceSpecialChars(string $str) : string

```
- umlauts, acute, circumflex, ...
- square/curly brackets
- underscore, at

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `str` | **string** | text to process |

**Return Type:** *string*



[[go to top]](#sepadoc)

---
### validString
<b>make valid SEPA string.</b>
<ol>
     <li>replacement of special chars</li>
     <li>limitation to supported chars dependend on validation type</li>
     <li>restriction to max length dependend on validation type</li>
</ol>

```php
public static SepaHelper::validString(string $str, int $iType) : string

```
<ul>
     <li>SepaHelper::MAX35:</li>
     <li>SepaHelper::MAX70:</li>
     <li>SepaHelper::MAX140:</li>
     <li>SepaHelper::MAX1025:
         <ul>
             <li>max length = MAX[xxx]</li>
             <li>supported chars: A...Z, a...z, 0...9, blank, dot, comma plus, minus, slash, questionmark, colon, open/closing bracket</li>
         </ul></li>
     <li>SepaHelper::ID1:
         <ul>
             <li>max length = 35</li>
             <li>supported chars: A...Z, a...z, 0...9, blank, dot, comma plus, minus, slash</li>
         </ul></li>
     <li>SepaHelper::ID2:
         <ul>
             <li>max length = 35</li>
             <li>supported chars: ID1 without blank</li>
         </ul></li>
</ul>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `str` | **string** | string to validate |
| `iType` | **int** | type of validation: one of SepaHelper::MAX35, SepaHelper::MAX70, SepaHelper::MAX140, SepaHelper::MAX1025, SepaHelper::ID1, SepaHelper::ID2 |

**Return Type:** *string*



[[go to top]](#sepadoc)

---


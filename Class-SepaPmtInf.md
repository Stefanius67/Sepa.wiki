<a name="sepapmtinf"></a>
Full name:     **\SKien\Sepa\SepaPmtInf**    

---

**Class representing Payment Instruction Info (PII)**

uses helpers and const from trait SepaHelper


**See Also:**
- [#### History
- *2020-02-18*   initial version.
- *2020-05-21*   added multi country validation.
- *2020-05-21*   renamed namespace to fit PSR-4 recommendations for autoloading.
- *2020-07-22*   added missing PHP 7.4 type hints / docBlock changes
- *2020-09-23*   splited validate() into validateXXX()-Methods](Class-SepaHelper)





## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |creating SEPA Payment Instruction Info (PII)|
| [addTransaction](#addtransaction) |create transaction|
| [calc](#calc) |calculate transactioncount and controlsum for PII and update overall in parent doc|
| [calcCollectionDate](#calccollectiondate) |calculates valid collectiondate from given date considering businessdays|
| [createUID](#createuid) |create unique ID.|
| [errorMsg](#errormsg) |get error message for error code|
| [getBIC](#getbic) |get BIC|
| [getCI](#getci) |get CI (Creditor Scheme Identification)|
| [getCollectionDate](#getcollectiondate) |get collectiondate.|
| [getIBAN](#getiban) |get IBAN|
| [getId](#getid) |Return the ID|
| [getName](#getname) |get full name (lastname, firstname; company name; ...)|
| [getSeqType](#getseqtype) |get sequence type (Sepa::FRST, Sepa::SEQ_RECURRENT, Sepa::SEQ_ONE_OFF, Sepa::SEQ_FINAL)|
| [isTarget2Day](#istarget2day) |checks for target2-Day (Sepa-Businessday)|
| [replaceSpecialChars](#replacespecialchars) |replace some special chars with nearest equivalent.|
| [setBIC](#setbic) |set BIC|
| [setCI](#setci) |set CI (Creditor Scheme Identification)|
| [setCtrlSumNode](#setctrlsumnode) |Set the xml node containing control sum.|
| [setIBAN](#setiban) |set IBAN|
| [setName](#setname) |set full name (lastname, firstname; company name; ...)|
| [setSeqType](#setseqtype) |set sequence type (Sepa::FRST, Sepa::SEQ_RECURRENT, Sepa::SEQ_ONE_OFF, Sepa::SEQ_FINAL)|
| [setTxCountNode](#settxcountnode) |Set the xml node containing transactions count.|
| [validate](#validate) |validate object|
| [validString](#validstring) |<b>make valid SEPA string.</b> <ol>      <li>replacement of special chars</li>      <li>limitation to supported chars dependend on validation type</li>      <li>restriction to max length dependend on validation type</li> </ol>|

## Methods

### __construct
creating SEPA Payment Instruction Info (PII)

```php
public SepaPmtInf::__construct(\SKien\Sepa\SepaDoc $sepaDoc)
```
store parent doc and generate unique id

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `sepaDoc` | **\SKien\Sepa\SepaDoc** |  |


[[go to top]](#sepapmtinf)

---
### addTransaction
create transaction

```php
public SepaPmtInf::addTransaction(\SKien\Sepa\SepaTxInf $oTxInf) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oTxInf` | **\SKien\Sepa\SepaTxInf** |  |

**Return Type:** *int*



[[go to top]](#sepapmtinf)

---
### calc
calculate transactioncount and controlsum for PII and update overall in parent doc

```php
public SepaPmtInf::calc(float $dblValue) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dblValue` | **float** |  |


[[go to top]](#sepapmtinf)

---
### errorMsg
get error message for error code

```php
public SepaPmtInf::errorMsg(int $iError, string $strLF = PHP_EOL) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int** |  |
| `strLF` | **string** | Separator for multi errors (default: PHP_EOL; posible values: '<br />', '; ', ...) |

**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getBIC
get BIC

```php
public SepaPmtInf::getBIC() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getCI
get CI (Creditor Scheme Identification)

```php
public SepaPmtInf::getCI() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getCollectionDate
get collectiondate.

```php
public SepaPmtInf::getCollectionDate() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getIBAN
get IBAN

```php
public SepaPmtInf::getIBAN() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getId
Return the ID

```php
public SepaPmtInf::getId() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getName
get full name (lastname, firstname; company name; ...)

```php
public SepaPmtInf::getName() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getSeqType
get sequence type (Sepa::FRST, Sepa::SEQ_RECURRENT, Sepa::SEQ_ONE_OFF, Sepa::SEQ_FINAL)

```php
public SepaPmtInf::getSeqType() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### setBIC
set BIC

```php
public SepaPmtInf::setBIC(string $strBIC) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBIC` | **string** |  |


[[go to top]](#sepapmtinf)

---
### setCI
set CI (Creditor Scheme Identification)

```php
public SepaPmtInf::setCI(string $strCI) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCI` | **string** |  |


[[go to top]](#sepapmtinf)

---
### setCtrlSumNode
Set the xml node containing control sum.

```php
public SepaPmtInf::setCtrlSumNode(\DOMElement $xmlNode) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `xmlNode` | **\DOMElement** |  |


[[go to top]](#sepapmtinf)

---
### setIBAN
set IBAN

```php
public SepaPmtInf::setIBAN(string $strIBAN) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strIBAN` | **string** |  |


[[go to top]](#sepapmtinf)

---
### setName
set full name (lastname, firstname; company name; ...)

```php
public SepaPmtInf::setName(string $strName) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** |  |


[[go to top]](#sepapmtinf)

---
### setSeqType
set sequence type (Sepa::FRST, Sepa::SEQ_RECURRENT, Sepa::SEQ_ONE_OFF, Sepa::SEQ_FINAL)

```php
public SepaPmtInf::setSeqType(string $strSeqType) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSeqType` | **string** |  |


[[go to top]](#sepapmtinf)

---
### setTxCountNode
Set the xml node containing transactions count.

```php
public SepaPmtInf::setTxCountNode(\DOMElement $xmlNode) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `xmlNode` | **\DOMElement** |  |


[[go to top]](#sepapmtinf)

---
### validate
validate object

```php
public SepaPmtInf::validate() : int

```



**Return Type:** *int*

errorcode (call errorMsg() to get coresponding text message)

[[go to top]](#sepapmtinf)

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

[[go to top]](#sepapmtinf)

---
### createUID
create unique ID.

```php
public static SepaHelper::createUID() : string

```
format: 99999999-9999-9999-999999999999


**Return Type:** *string*



[[go to top]](#sepapmtinf)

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



[[go to top]](#sepapmtinf)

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



[[go to top]](#sepapmtinf)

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



[[go to top]](#sepapmtinf)

---


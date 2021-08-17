<a name="sepatxinf"></a>
Full name:     **\SKien\Sepa\SepaTxInf**    

---

**Class representing transaction (used for CreditTransferTx and DirectDebitTx)**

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
| [__construct](#__construct) |Create transaction info.|
| [calcCollectionDate](#calccollectiondate) |calculates valid collectiondate from given date considering businessdays|
| [createUID](#createuid) |create unique ID.|
| [errorMsg](#errormsg) |Get error message for error code.|
| [fromArray](#fromarray) |Set properties through associative array|
| [getBIC](#getbic) |Get BIC|
| [getDateOfSignature](#getdateofsignature) |Return the date when the mandate identification signed (only debit)|
| [getDescription](#getdescription) |Get description|
| [getIBAN](#getiban) |Get IBAN|
| [getMandateId](#getmandateid) |Get mandate mdentification (only debit)|
| [getName](#getname) |Get full name (lastname, firstname; company name; ...)|
| [getPaymentId](#getpaymentid) |Get payment id|
| [getType](#gettype) |Return type|
| [getUltimateName](#getultimatename) |Get ultimate debitor name (information purpose only)|
| [getValue](#getvalue) |Get value of the transaction|
| [isTarget2Day](#istarget2day) |checks for target2-Day (Sepa-Businessday)|
| [replaceSpecialChars](#replacespecialchars) |replace some special chars with nearest equivalent.|
| [setBIC](#setbic) |Set BIC|
| [setDateOfSignature](#setdateofsignature) |Set the date when the mandate identification signed (only debit)|
| [setDescription](#setdescription) |Set description|
| [setIBAN](#setiban) |Set IBAN|
| [setMandateId](#setmandateid) |Set mandate identification (only debit)|
| [setName](#setname) |Set full name (lastname, firstname; company name; ...)|
| [setPaymentId](#setpaymentid) |Set payment id|
| [setUltimateName](#setultimatename) |Set ultimate debitor name (information purpose only)|
| [setValue](#setvalue) |Set value of the transaction|
| [validate](#validate) |Validate object|
| [validString](#validstring) |<b>make valid SEPA string.</b> <ol>      <li>replacement of special chars</li>      <li>limitation to supported chars dependend on validation type</li>      <li>restriction to max length dependend on validation type</li> </ol>|

## Methods

### __construct
Create transaction info.

```php
public SepaTxInf::__construct(string $type)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | **string** | (Sepa::CDD or Sepa::CCT) |


[[go to top]](#sepatxinf)

---
### errorMsg
Get error message for error code.

```php
public SepaTxInf::errorMsg(int $iError, string $strLF = PHP_EOL) : string

```
There can be multiple errors on one single transaction.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int** |  |
| `strLF` | **string** | Separator for multi errors (default: PHP_EOL; posible values: '<br />', '; ', ...) |

**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### fromArray
Set properties through associative array

```php
public SepaTxInf::fromArray(string[] $aProperties) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aProperties` | **string[]** |  |


[[go to top]](#sepatxinf)

---
### getBIC
Get BIC

```php
public SepaTxInf::getBIC() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getDateOfSignature
Return the date when the mandate identification signed (only debit)

```php
public SepaTxInf::getDateOfSignature() : string

```



**Return Type:** *string*

(format YYYY-MM-DD)

[[go to top]](#sepatxinf)

---
### getDescription
Get description

```php
public SepaTxInf::getDescription() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getIBAN
Get IBAN

```php
public SepaTxInf::getIBAN() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getMandateId
Get mandate mdentification (only debit)

```php
public SepaTxInf::getMandateId() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getName
Get full name (lastname, firstname; company name; ...)

```php
public SepaTxInf::getName() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getPaymentId
Get payment id

```php
public SepaTxInf::getPaymentId() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getType
Return type

```php
public SepaTxInf::getType() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getUltimateName
Get ultimate debitor name (information purpose only)

```php
public SepaTxInf::getUltimateName() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getValue
Get value of the transaction

```php
public SepaTxInf::getValue() : float

```



**Return Type:** *float*



[[go to top]](#sepatxinf)

---
### setBIC
Set BIC

```php
public SepaTxInf::setBIC(string $strBIC) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBIC` | **string** |  |


[[go to top]](#sepatxinf)

---
### setDateOfSignature
Set the date when the mandate identification signed (only debit)

```php
public SepaTxInf::setDateOfSignature(mixed $DateOfSignature) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `DateOfSignature` | **mixed** | may be string (format YYYY-MM-DD), int (unixtimestamp) or DateTime - object |


[[go to top]](#sepatxinf)

---
### setDescription
Set description

```php
public SepaTxInf::setDescription(string $strDescription) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDescription` | **string** |  |


[[go to top]](#sepatxinf)

---
### setIBAN
Set IBAN

```php
public SepaTxInf::setIBAN(string $strIBAN) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strIBAN` | **string** |  |


[[go to top]](#sepatxinf)

---
### setMandateId
Set mandate identification (only debit)

```php
public SepaTxInf::setMandateId(string $strMandateId) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strMandateId` | **string** |  |


[[go to top]](#sepatxinf)

---
### setName
Set full name (lastname, firstname; company name; ...)

```php
public SepaTxInf::setName(string $strName) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** |  |


[[go to top]](#sepatxinf)

---
### setPaymentId
Set payment id

```php
public SepaTxInf::setPaymentId(string $strPaymentId) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPaymentId` | **string** |  |


[[go to top]](#sepatxinf)

---
### setUltimateName
Set ultimate debitor name (information purpose only)

```php
public SepaTxInf::setUltimateName(string $strUltimateName) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strUltimateName` | **string** |  |


[[go to top]](#sepatxinf)

---
### setValue
Set value of the transaction

```php
public SepaTxInf::setValue(float $dblValue) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dblValue` | **float** |  |


[[go to top]](#sepatxinf)

---
### validate
Validate object

```php
public SepaTxInf::validate() : int

```



**Return Type:** *int*



[[go to top]](#sepatxinf)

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

[[go to top]](#sepatxinf)

---
### createUID
create unique ID.

```php
public static SepaHelper::createUID() : string

```
format: 99999999-9999-9999-999999999999


**Return Type:** *string*



[[go to top]](#sepatxinf)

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



[[go to top]](#sepatxinf)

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



[[go to top]](#sepatxinf)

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



[[go to top]](#sepatxinf)

---


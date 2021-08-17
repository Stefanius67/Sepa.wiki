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
| [createGroupHeader](#creategroupheader) |creating group header and required elements|
| [getCtrlSum](#getctrlsum) |Total value of valid transactions|
| [getId](#getid) |Return the ID (may be internal generated).|
| [getInvalidCount](#getinvalidcount) |count of invalid transactions|
| [getTxCount](#gettxcount) |Count of valid transactions|
| [getType](#gettype) |Return the type.|
| [incInvalidCount](#incinvalidcount) |increments count of invalid transactions|
| [output](#output) |Outputs generated SEPA document (XML - File).|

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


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
| [errorMsg](#errormsg) |get error message for error code|
| [getBIC](#getbic) |get BIC|
| [getCI](#getci) |get CI (Creditor Scheme Identification)|
| [getCollectionDate](#getcollectiondate) |get collectiondate.|
| [getIBAN](#getiban) |get IBAN|
| [getId](#getid) |Return the ID|
| [getName](#getname) |get full name (lastname, firstname; company name; ...)|
| [getSeqType](#getseqtype) |get sequence type (Sepa::FRST, Sepa::SEQ_RECURRENT, Sepa::SEQ_ONE_OFF, Sepa::SEQ_FINAL)|
| [setBIC](#setbic) |set BIC|
| [setCI](#setci) |set CI (Creditor Scheme Identification)|
| [setCtrlSumNode](#setctrlsumnode) |Set the xml node containing control sum.|
| [setIBAN](#setiban) |set IBAN|
| [setName](#setname) |set full name (lastname, firstname; company name; ...)|
| [setSeqType](#setseqtype) |set sequence type (Sepa::FRST, Sepa::SEQ_RECURRENT, Sepa::SEQ_ONE_OFF, Sepa::SEQ_FINAL)|
| [setTxCountNode](#settxcountnode) |Set the xml node containing transactions count.|
| [validate](#validate) |validate object|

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


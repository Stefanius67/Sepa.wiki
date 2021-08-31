<a name="sepapmtinf"></a>
Full name:     **\SKien\Sepa\SepaPmtInf**    

---

### Class representing Payment Instruction Info (PII).

#### Usage:
1. Create a instance of this class and set all properties using the `SepaPmtInf::setXXX()` methods
   or `SepaPmtInf::fromArray()`.
2. Attach the instance to the `SepaDoc` using the `SepaDoc::addPaymentInstructionInfo()` method.
3. Generate the desired transactions (`new SepaTxInf()`) and assign them to this payment info instance.






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Creating SEPA Payment Instruction Info (PII).|
| [addTransaction](#addtransaction) |Add a transaction.|
| [errorMsg](#errormsg) |Get the error message for given error code.|
| [fromArray](#fromarray) |Set properties through associative array.|
| [getBIC](#getbic) |Get BIC.|
| [getCategoryPurpose](#getcategorypurpose) |Get the payment instruction category purpose|
| [getCI](#getci) |Get CI (Creditor Scheme Identification).|
| [getCollExecDate](#getcollexecdate) |Get the collection date.|
| [getIBAN](#getiban) |Get IBAN.|
| [getId](#getid) |Return the internal unique ID.|
| [getName](#getname) |Get full name (lastname, firstname; company name; ...).|
| [getSeqType](#getseqtype) |Get sequence type (Sepa::FRST, Sepa::SEQ_RECURRENT, Sepa::SEQ_ONE_OFF, Sepa::SEQ_FINAL).|
| [setBIC](#setbic) |Set BIC.|
| [setCategoryPurpose](#setcategorypurpose) |Set the payment instruction category purpose.|
| [setCI](#setci) |Set CI (Creditor Scheme Identification).|
| [setCollExecDate](#setcollexecdate) |Set the requested collection/execution date.|
| [setCtrlSumNode](#setctrlsumnode) |Set the xml node containing control sum.|
| [setIBAN](#setiban) |Set IBAN.|
| [setName](#setname) |Set full name (lastname, firstname; company name; ...).|
| [setSeqType](#setseqtype) |Set sequence type (Sepa::FRST, Sepa::SEQ_RECURRENT, Sepa::SEQ_ONE_OFF, Sepa::SEQ_FINAL).|
| [setTxCountNode](#settxcountnode) |Set the xml node containing transactions count.|

## Methods

### __construct
Creating SEPA Payment Instruction Info (PII).

```php
public SepaPmtInf::__construct(\SKien\Sepa\SepaDoc $sepaDoc)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `sepaDoc` | **\SKien\Sepa\SepaDoc**  |  |


[[go to top]](#sepapmtinf)

---
### addTransaction
Add a transaction.

```php
public SepaPmtInf::addTransaction(\SKien\Sepa\SepaTxInf $oTxInf) : int

```
<b>Important:</b><br/>
The PPI <b>must</b> be attached to the SepaDoc <b>before</b> the first transaktion is added!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oTxInf` | **\SKien\Sepa\SepaTxInf**  |  |

**Return Type:** *int*

Sepa::OK or error code from SepaTxInf::validate()

[[go to top]](#sepapmtinf)

---
### errorMsg
Get the error message for given error code.

```php
public SepaPmtInf::errorMsg(int $iError, string $strLF = PHP_EOL) : string

```
Since a payment info can contain multiple errors, the result may contain more than
one message separated by a separator. <br/>
The separator can be specified to meet the needs of different output destinations.
Default value is a linefeed.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int**  | the errorcode |
| `strLF` | **string**  | Separator for multiple errors (default: PHP_EOL; posible values: '&lt;br/&gt;', ';', ...) |

**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### fromArray
Set properties through associative array.

```php
public SepaPmtInf::fromArray(string[] $aProperties) : void

```
Example array:
```php
  $aPPI = [
      'strName' => '<name>',
      'strCI' => '<CI>',
      'strIBAN' => '<IBAN>',
      'strBIC' => '<BIC>',
      'strSeqType' => Sepa::SEQ_xxx,
      'strCollExecDate' => 'setCollExecDate',
  ];
```
The array does not have to contain all of the properties. The missing properties
can be set later using the respective `setXXX()` method.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aProperties` | **string[]**  | see description |


[[go to top]](#sepapmtinf)

---
### getBIC
Get BIC.

```php
public SepaPmtInf::getBIC() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getCategoryPurpose
Get the payment instruction category purpose

```php
public SepaPmtInf::getCategoryPurpose() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getCI
Get CI (Creditor Scheme Identification).

```php
public SepaPmtInf::getCI() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getCollExecDate
Get the collection date.

```php
public SepaPmtInf::getCollExecDate(string $type) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | **string**  |  |

**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getIBAN
Get IBAN.

```php
public SepaPmtInf::getIBAN() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getId
Return the internal unique ID.

```php
public SepaPmtInf::getId() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getName
Get full name (lastname, firstname; company name; ...).

```php
public SepaPmtInf::getName() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### getSeqType
Get sequence type (Sepa::FRST, Sepa::SEQ_RECURRENT, Sepa::SEQ_ONE_OFF, Sepa::SEQ_FINAL).

```php
public SepaPmtInf::getSeqType() : string

```



**Return Type:** *string*



[[go to top]](#sepapmtinf)

---
### setBIC
Set BIC.

```php
public SepaPmtInf::setBIC(string $strBIC) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBIC` | **string**  |  |


[[go to top]](#sepapmtinf)

---
### setCategoryPurpose
Set the payment instruction category purpose.

```php
public SepaPmtInf::setCategoryPurpose(string $strCategoryPurpose) : void

```
This is an optional value!
If set, only ISO 20022 codes of the ExternalCategoryPurpose1Code list are allowed.
Referr to the actual list that is available in worksheet '4-CategoryPurpose 'of the Excel
file provided in the download at
[www.iso20022.org](https://www.iso20022.org/catalogue-messages/additional-content-messages/external-code-sets)
> <b>Attention:</b>
> There is no validation whether in this module nor through the provided XSD schemas for
this value. To avoid rejection of your data, you have to take care for valid values on your own.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCategoryPurpose` | **string**  |  |


**See Also:**
- <a target="_blank" href="./Category-Purpose-Codes">./Category-Purpose-Codes</a> 

[[go to top]](#sepapmtinf)

---
### setCI
Set CI (Creditor Scheme Identification).

```php
public SepaPmtInf::setCI(string $strCI) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCI` | **string**  |  |


[[go to top]](#sepapmtinf)

---
### setCollExecDate
Set the requested collection/execution date.

```php
public SepaPmtInf::setCollExecDate(mixed $date) : void

```
If no date set, the next possible date for execution/collection is calculated.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `date` | **mixed**  | may be string (format YYYY-MM-DD), int (unixtimestamp) or DateTime - object |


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
| `xmlNode` | **\DOMElement**  |  |


[[go to top]](#sepapmtinf)

---
### setIBAN
Set IBAN.

```php
public SepaPmtInf::setIBAN(string $strIBAN) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strIBAN` | **string**  |  |


[[go to top]](#sepapmtinf)

---
### setName
Set full name (lastname, firstname; company name; ...).

```php
public SepaPmtInf::setName(string $strName) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |


[[go to top]](#sepapmtinf)

---
### setSeqType
Set sequence type (Sepa::FRST, Sepa::SEQ_RECURRENT, Sepa::SEQ_ONE_OFF, Sepa::SEQ_FINAL).

```php
public SepaPmtInf::setSeqType(string $strSeqType) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSeqType` | **string**  |  |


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
| `xmlNode` | **\DOMElement**  |  |


[[go to top]](#sepapmtinf)

---


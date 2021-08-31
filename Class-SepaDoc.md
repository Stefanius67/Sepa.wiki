<a name="sepadoc"></a>
Full name:     **\SKien\Sepa\SepaDoc**    

---

### Main class to create a Sepa-Document.








## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Creating a SEPA document.|
| [addPaymentInstructionInfo](#addpaymentinstructioninfo) |Add payment instruction info (PII) to the document.|
| [createGroupHeader](#creategroupheader) |Creating group header and required elements.|
| [getCtrlSum](#getctrlsum) |Total value of valid transactions.|
| [getId](#getid) |Return the internal generated ID.|
| [getInvalidCount](#getinvalidcount) |Get the count of invalid transactions passed.|
| [getTxCount](#gettxcount) |Count of valid transactions.|
| [getType](#gettype) |Return the type.|
| [output](#output) |Outputs the generated SEPA document as XML-File through the browser.|

## Methods

### __construct
Creating a SEPA document.

```php
public SepaDoc::__construct(string $type, string $strSepaVersion = Sepa::V30)
```
A single SEPA document can only hold one type of transactions: <ul>
<li> Credit Transfer Transaction (Sepa::CCT) </li>
<li> Direct Debit Transaction (Sepa::CDD) </li></ul>
The Sepa version in which the file is to be created depends primarily on the
requirements of the bank to which the created file is to be submitted. It is
recommended to use the latest version supported by the institute.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | **string**  | type of transaction |
| `strSepaVersion` | **string**  | Sepa version to use (Sepa::V26, Sepa::V29, Sepa::V30) |


[[go to top]](#sepadoc)

---
### addPaymentInstructionInfo
Add payment instruction info (PII) to the document.

```php
public SepaDoc::addPaymentInstructionInfo(\SKien\Sepa\SepaPmtInf $oPmtInf) : int

```
PII is the base element to add transactions to the SEPA document.
> One SEPA document may contains multiple PII.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPmtInf` | **\SKien\Sepa\SepaPmtInf**  |  |

**Return Type:** *int*

Sepa::OK or error code from SepaPmtInf::validate()

**See Also:**
- [\SKien\Sepa\SepaPmtInf](Class-SepaPmtInf)

[[go to top]](#sepadoc)

---
### createGroupHeader
Creating group header and required elements.

```php
public SepaDoc::createGroupHeader(string $strName, string $id = null) : string

```
If no `id` i spassed, a unique identifier is internaly generated. This id
can be used to assign it to the data elements that were used to generate the
transactions contained in this file.
This ID is used by the receiving bank institute to avoid double processing.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | name (initiator of the transactions) |
| `id` | **string**  | unique id for the document (if null, id will be generated) |

**Return Type:** *string*

the (possibly created) id for the document

[[go to top]](#sepadoc)

---
### getCtrlSum
Total value of valid transactions.

```php
public SepaDoc::getCtrlSum() : float

```



**Return Type:** *float*



[[go to top]](#sepadoc)

---
### getId
Return the internal generated ID.

```php
public SepaDoc::getId() : string

```



**Return Type:** *string*



[[go to top]](#sepadoc)

---
### getInvalidCount
Get the count of invalid transactions passed.

```php
public SepaDoc::getInvalidCount() : int

```



**Return Type:** *int*



[[go to top]](#sepadoc)

---
### getTxCount
Count of valid transactions.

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
### output
Outputs the generated SEPA document as XML-File through the browser.

```php
public SepaDoc::output(string $strName, string $strTarget = 'attachment') : void

```
> - To save the XML file direct anywhere on the server, use the `DOMDocument::save()` method.<br/>
> - To save the XML file in a database use the `DOMDocument::saveXML()` method.<br/>

The target should always be 'attachment' (<i>indicating it should be downloaded; most browsers
presenting a 'Save as' dialog, prefilled with the value of the filename parameter</i>). <br/>
For test purposes you can change it to 'inline' to display the XML inside of the browser
rather than save it to a file.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | output filename |
| `strTarget` | **string**  | target (default: 'attachment') |


[[go to top]](#sepadoc)

---


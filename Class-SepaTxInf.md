<a name="sepatxinf"></a>
Full name:     **\SKien\Sepa\SepaTxInf**    

---

### Class representing a transaction.

The class can be used for both transaction types - Sepa::CDD or Sepa::CCT.

Mandatory properties:
- Name
- IBAN
- BIC
- ammount
- Description

only mandatory for CDD:
- Mandate ID
- Mandate date of signature
- If no payment ID is set, an unique ID is created internaly

> <b>Note:</b><br/>
> The return values of the `getXXX()` methods can differ from the passed values
(`setXXX() / fromArray()`) since they  may have been converted and limited to a max. length.






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create transaction info.|
| [errorMsg](#errormsg) |Get the error message for given error code.|
| [fromArray](#fromarray) |Set properties through associative array.|
| [getBIC](#getbic) |Get the BIC.|
| [getDateOfSignature](#getdateofsignature) |Return the date when the mandate identification signed.|
| [getDescription](#getdescription) |Get the description.|
| [getIBAN](#getiban) |Get the IBAN.|
| [getMandateId](#getmandateid) |Get the mandate identification.|
| [getName](#getname) |Get the full name (lastname, firstname; company name; ...).|
| [getPaymentId](#getpaymentid) |Get the payment id.|
| [getPurpose](#getpurpose) |Get the purpose.|
| [getType](#gettype) |Return the transaction type.|
| [getUltimateName](#getultimatename) |Get the ultimate debitor name.|
| [getValue](#getvalue) |Get the value of the transaction.|
| [setBIC](#setbic) |Set the BIC.|
| [setDateOfSignature](#setdateofsignature) |Set the date when the mandate identification signed (only CDD).|
| [setDescription](#setdescription) |Set the description.|
| [setIBAN](#setiban) |Set the IBAN.|
| [setMandateId](#setmandateid) |Set the mandate identification (only CDD).|
| [setName](#setname) |Set full name (lastname, firstname; company name; ...).|
| [setPaymentId](#setpaymentid) |Set the payment id (only CDD).|
| [setPurpose](#setpurpose) |Set the purpose.|
| [setUltimateName](#setultimatename) |Set ultimate debitor name (optional - information purpose only)|
| [setValue](#setvalue) |Set the value (amount) of the transaction.|

## Methods

### __construct
Create transaction info.

```php
public SepaTxInf::__construct(string $type)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | **string**  | (Sepa::CDD or Sepa::CCT) |


[[go to top]](#sepatxinf)

---
### errorMsg
Get the error message for given error code.

```php
public SepaTxInf::errorMsg(int $iError, string $strLF = PHP_EOL) : string

```
Since a transaction info can contain multiple errors, the result may contain more than
one message separated by a separator. <br/>
The separator can be specified to meet the needs of different output destinations.
Default value is a linefeed.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int**  | the errorcode |
| `strLF` | **string**  | Separator for multiple errors (default: PHP_EOL; posible values: '&lt;br/&gt;', ';', ...) |

**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### fromArray
Set properties through associative array.

```php
public SepaTxInf::fromArray(string[] $aProperties) : void

```
Example array:
```php
  $aPPI = [
      'strName' => '<name>',
      'strIBAN' => '<IBAN>',
      'strBIC' => '<BIC>',
      'strMandateId' => '<MandateId>',
      'strDateOfSignature' => '<DateOfSignature>',
      'strDescription' => '<Description>',
      'strUltimateName' => '<UltimateName>',
      'strPaymentId' => '<PaymentId>',
      'strPurpose' => 'setPurpose',
      'dblValue' => 123.4,
  ];
```
The array does not have to contain all of the properties. Mandatory properties
can be set later using the respective `setXXX()` method, optional ones can be left out.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aProperties` | **string[]**  | see description |


[[go to top]](#sepatxinf)

---
### getBIC
Get the BIC.

```php
public SepaTxInf::getBIC() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getDateOfSignature
Return the date when the mandate identification signed.

```php
public SepaTxInf::getDateOfSignature() : string

```



**Return Type:** *string*

(format YYYY-MM-DD)

[[go to top]](#sepatxinf)

---
### getDescription
Get the description.

```php
public SepaTxInf::getDescription() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getIBAN
Get the IBAN.

```php
public SepaTxInf::getIBAN() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getMandateId
Get the mandate identification.

```php
public SepaTxInf::getMandateId() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getName
Get the full name (lastname, firstname; company name; ...).

```php
public SepaTxInf::getName() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getPaymentId
Get the payment id.

```php
public SepaTxInf::getPaymentId() : string

```
This ID can be created internaly.


**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getPurpose
Get the purpose.

```php
public SepaTxInf::getPurpose() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getType
Return the transaction type.

```php
public SepaTxInf::getType() : string

```



**Return Type:** *string*

(Sepa::CDD or Sepa::CCT)

[[go to top]](#sepatxinf)

---
### getUltimateName
Get the ultimate debitor name.

```php
public SepaTxInf::getUltimateName() : string

```



**Return Type:** *string*



[[go to top]](#sepatxinf)

---
### getValue
Get the value of the transaction.

```php
public SepaTxInf::getValue() : float

```



**Return Type:** *float*



[[go to top]](#sepatxinf)

---
### setBIC
Set the BIC.

```php
public SepaTxInf::setBIC(string $strBIC) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBIC` | **string**  |  |


[[go to top]](#sepatxinf)

---
### setDateOfSignature
Set the date when the mandate identification signed (only CDD).

```php
public SepaTxInf::setDateOfSignature(mixed $DateOfSignature) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `DateOfSignature` | **mixed**  | may be string (format YYYY-MM-DD), int (unixtimestamp) or DateTime - object |


[[go to top]](#sepatxinf)

---
### setDescription
Set the description.

```php
public SepaTxInf::setDescription(string $strDescription) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strDescription` | **string**  |  |


[[go to top]](#sepatxinf)

---
### setIBAN
Set the IBAN.

```php
public SepaTxInf::setIBAN(string $strIBAN) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strIBAN` | **string**  |  |


[[go to top]](#sepatxinf)

---
### setMandateId
Set the mandate identification (only CDD).

```php
public SepaTxInf::setMandateId(string $strMandateId) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strMandateId` | **string**  |  |


[[go to top]](#sepatxinf)

---
### setName
Set full name (lastname, firstname; company name; ...).

```php
public SepaTxInf::setName(string $strName) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |


[[go to top]](#sepatxinf)

---
### setPaymentId
Set the payment id (only CDD).

```php
public SepaTxInf::setPaymentId(string $strPaymentId) : void

```
If no payment ID set, an unique ID is created internaly.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPaymentId` | **string**  |  |


[[go to top]](#sepatxinf)

---
### setPurpose
Set the purpose.

```php
public SepaTxInf::setPurpose(string $strPurpose) : void

```
The purpose is an optional value!
If set, only ISO 20022 codes of the ExternalPurpose1Code list are allowed.
Referr to the actual list that is available in worksheet '11-Purpose 'of the Excel
file provided in the download at
[www.iso20022.org](https://www.iso20022.org/catalogue-messages/additional-content-messages/external-code-sets)
> <b>Attention:</b>
> There is no validation whether in this module nor through the provided XSD schemas for
this value. To avoid rejection of your data, you have to take care for valid values on your own.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPurpose` | **string**  |  |


**See Also:**
- <a target="_blank" href="./Transaction-Purpose-Codes">./Transaction-Purpose-Codes</a> 

[[go to top]](#sepatxinf)

---
### setUltimateName
Set ultimate debitor name (optional - information purpose only)

```php
public SepaTxInf::setUltimateName(string $strUltimateName) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strUltimateName` | **string**  |  |


[[go to top]](#sepatxinf)

---
### setValue
Set the value (amount) of the transaction.

```php
public SepaTxInf::setValue(float $dblValue) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dblValue` | **float**  |  |


[[go to top]](#sepatxinf)

---


<a name="sepacntryvalidation"></a>
Full name:     **\SKien\Sepa\CntryValidation\SepaCntryValidation**    

---

**Interface for the country specific validation classes.**

Classes to define the country specific validation of IBAN, BIC and
CI must implement this interfaace.

#### History:
- *2020-05-21*   initial version.
- *2020-07-22*   added missing PHP 7.4 type hints / docBlock changes






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |create instance of validation.|
| [validateBIC](#validatebic) |validates given BIC.|
| [validateCI](#validateci) |validates given CI (Creditor Scheme Identification).|
| [validateIBAN](#validateiban) |validates given IBAN.|

## Methods

### __construct
create instance of validation.

```php
public SepaCntryValidation::__construct(string $strCntry)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCntry` | **string** | 2 sign country code (ISO 3166-1) |


[[go to top]](#sepacntryvalidation)

---
### validateBIC
validates given BIC.

```php
public SepaCntryValidation::validateBIC(string $strBIC) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBIC` | **string** |  |

**Return Type:** *int*

OK ( 0 ) or errorcode

[[go to top]](#sepacntryvalidation)

---
### validateCI
validates given CI (Creditor Scheme Identification).

```php
public SepaCntryValidation::validateCI(string $strCI) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCI` | **string** |  |

**Return Type:** *int*

OK ( 0 ) or errorcode

[[go to top]](#sepacntryvalidation)

---
### validateIBAN
validates given IBAN.

```php
public SepaCntryValidation::validateIBAN(string $strIBAN) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strIBAN` | **string** |  |

**Return Type:** *int*

OK ( 0 ) or errorcode

[[go to top]](#sepacntryvalidation)

---


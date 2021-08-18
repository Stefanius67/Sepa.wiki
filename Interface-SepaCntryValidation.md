<a name="sepacntryvalidation"></a>
Full name:     **\SKien\Sepa\CntryValidation\SepaCntryValidation**    

---

### Interface for the country specific validation classes.

All classes to define the country specific validation of IBAN, BIC and
CI must implement this interface.






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create instance of validation.|
| [validateBIC](#validatebic) |Validates given BIC.|
| [validateCI](#validateci) |Validates given CI (Creditor Scheme Identification).|
| [validateIBAN](#validateiban) |Validates given IBAN.|

## Methods

### __construct
Create instance of validation.

```php
public SepaCntryValidation::__construct(string $strCntry)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCntry` | **string**  | 2 sign country code (ISO 3166-1) |


[[go to top]](#sepacntryvalidation)

---
### validateBIC
Validates given BIC.

```php
public SepaCntryValidation::validateBIC(string $strBIC) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBIC` | **string**  | BIC to validate |

**Return Type:** *int*

OK ( 0 ) or errorcode

[[go to top]](#sepacntryvalidation)

---
### validateCI
Validates given CI (Creditor Scheme Identification).

```php
public SepaCntryValidation::validateCI(string $strCI) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCI` | **string**  | CI to validate |

**Return Type:** *int*

OK ( 0 ) or errorcode

[[go to top]](#sepacntryvalidation)

---
### validateIBAN
Validates given IBAN.

```php
public SepaCntryValidation::validateIBAN(string $strIBAN) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strIBAN` | **string**  | IBAN to validate |

**Return Type:** *int*

OK ( 0 ) or errorcode

[[go to top]](#sepacntryvalidation)

---


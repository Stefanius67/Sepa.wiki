<a name="sepacntryvalidationbe"></a>
Full name:     **\SKien\Sepa\CntryValidation\SepaCntryValidationBE**    
Parent class:    **[\SKien\Sepa\CntryValidation\SepaCntryValidationBase](./Class-SepaCntryValidationBase)**  

---

**Validation class for belgian IBAN and CI**

### Valid testvalues
 - IBAN:   BE68 5390 0754 7034
 - BIC:    JCAEBE9AXXX
 - CI:     BE69 ZZZ 050 D 000000008 / BE68 ZZZ 0123456789

### IBAN format
** CCpp bbbk kkkk kkPP **
 - CC:    ISO Country Code
 - pp:    2 digits IBAN checksum
 - b:     3 digits numeric banking code
 - k:     7 digits numeric account number
 - PP:    2 digits numeric national check code

Length: 16

### CI format
See method SepaCntryValidationBE::validateCI()

#### History:
- *2020-05-21*   initial version.
- *2020-07-22*   added missing PHP 7.4 type hints / docBlock changes






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |create instance of validation.|
| [getLastCheckSum](#getlastchecksum) |Return last calculated checksum.|
| [validateBIC](#validatebic) |Validates given BIC.|
| [validateCI](#validateci) |Validates given CI for belgium.|
| [validateIBAN](#validateiban) |validates given IBAN.|

## Methods

### __construct
create instance of validation.

```php
public SepaCntryValidationBE::__construct(string $strCntry)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCntry` | **string** | 2 sign country code |


[[go to top]](#sepacntryvalidationbe)

---
### validateCI
Validates given CI for belgium.

```php
public SepaCntryValidationBE::validateCI(string $strCI) : int

```
When the Creditor has an 'Enterprise Number'
--------------------------------------------
 CCpp ZZZ nnnnnnnnnn
     C:    ISO Country Code
     p:    2 digits IBAN checksum
     Z:    3 digits alphanum creditor business code (CBC)
     n:    10 digits numeric 'Enterprise Number'
 Length: 17

For the national identifier 10 numeric positions fixed length are used.
It is called the 'Enterprise Number' (this number is also used as the VAT
Number by the company).

When the Creditor does not have an 'Enterprise Number'
------------------------------------------------------
 CCpp ZZZ bbbDnnnnnnnnn
     C:    ISO Country Code
     p:    2 digits IBAN checksum
     Z:    3 digits alphanum creditor business code (CBC)
     b:    3 digits numeric internal bank code (specific for Belgium)
     D:    1 digit fixed 'D' character
     n:    9 digits numeric increasing number issued by the Creditor Bank
 Length: 20

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCI` | **string** |  |

**Return Type:** *int*

OK ( 0 ) or errorcode

[[go to top]](#sepacntryvalidationbe)

---


## Inherited methods

### getLastCheckSum
Return last calculated checksum.

```php
public SepaCntryValidationBase::getLastCheckSum() : string

```



**Return Type:** *string*



[[go to top]](#sepacntryvalidationbe)

---
### validateBIC
Validates given BIC.

```php
public SepaCntryValidationBase::validateBIC(string $strBIC) : int

```
ISO 9362
as far as I have determined, the format of the BIC is uniform within
the participating countries.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBIC` | **string** |  |

**Return Type:** *int*

OK ( 0 ) or errorcode

[[go to top]](#sepacntryvalidationbe)

---
### validateCI
Validates given CI (Creditor Scheme Identification).

```php
public SepaCntryValidationBase::validateCI(string $strCI) : int

```
The general structure for the CI is the following:
- Position 1-2 filled with the ISO country code
- Position 3-4 filled with the check digit according to ISO 7064 Mod 97-10
- Position 5-7 filled with the Creditor Business Code, if not used then filled with ZZZ
- Position 8 onwards filled with the country specific part of the identifier being
  a national identifier of the Creditor as defined by the concerned national community.

NOTE: the CBC is not taken into account when calculating the checksum!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCI` | **string** |  |

**Return Type:** *int*

OK ( 0 ) or errorcode<ul>
<li><b> Sepa::ERR_CI_INVALID_CNTRY   </b>  invalid country code </li>
<li><b> Sepa::ERR_CI_INVALID_LENGTH  </b>  invalid length </li>
<li><b> Sepa::ERR_CI_INVALID_SIGN    </b>  C contains invalid sign(s) </li>
<li><b> Sepa::ERR_CI_CHECKSUM        </b>  wrong checksum </li></ul>

**See Also:**
- <a target="_blank" href="https://www.sepaforcorporates.com/sepa-direct-debits/sepa-creditor-identifier/">https://www.sepaforcorporates.com/sepa-direct-debits/sepa-creditor-identifier/</a> 
- <a target="_blank" href="https://www.europeanpaymentscouncil.eu/sites/default/files/kb/file/2019-09/EPC262-08%20v7.0%20Creditor%20Identifier%20Overview_0.pdf">https://www.europeanpaymentscouncil.eu/sites/default/files/kb/file/2019-09/EPC262-08%20v7.0%20Creditor%20Identifier%20Overview_0.pdf</a> 
- <a target="_blank" href="https://www.europeanpaymentscouncil.eu/sites/default/files/KB/files/EPC114-06%20SDD%20Core%20Interbank%20IG%20V9.0%20Approved.pdf#page=10">online CI Validator</a> 
- <a target="_blank" href="http://www.maric.info/fin/SEPA/ddchkden.htm">http://www.maric.info/fin/SEPA/ddchkden.htm</a> 

[[go to top]](#sepacntryvalidationbe)

---
### validateIBAN
validates given IBAN.

```php
public SepaCntryValidationBase::validateIBAN(string $strIBAN) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strIBAN` | **string** |  |

**Return Type:** *int*

OK ( 0 ) or errorcode <ul>
<li><b> Sepa::ERR_IBAN_INVALID_CNTRY   </b>  invalid country code </li>
<li><b> Sepa::ERR_IBAN_INVALID_LENGTH  </b>  invalid length </li>
<li><b> Sepa::ERR_IBAN_INVALID_SIGN    </b>  IBAN contains invalid sign(s) </li>
<li><b> Sepa::ERR_IBAN_CHECKSUM        </b>  wrong checksum </li></ul>

**See Also:**
- <a target="_blank" href="https://www.ecbs.org/iban.htm">https://www.ecbs.org/iban.htm</a> 
- <a target="_blank" href="http://www.pruefziffernberechnung.de/I/IBAN.shtml">http://www.pruefziffernberechnung.de/I/IBAN.shtml</a> 

[[go to top]](#sepacntryvalidationbe)

---


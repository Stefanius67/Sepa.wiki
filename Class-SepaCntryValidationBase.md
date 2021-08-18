<a name="sepacntryvalidationbase"></a>
Full name:     **\SKien\Sepa\CntryValidation\SepaCntryValidationBase**    
Implements:    **\SKien\Sepa\CntryValidation\SepaCntryValidation**  

---

**Base class for country specific validation for IBAN, BIC and CI.**

Needed methods to calculate checksum and check the format of
the values.
Format check is made with regular expressions that can be set to
the country specific rules.

Create for each country to support a class extending this class.
For most of the participating countries, it is sufficient to
specify in the constructor the respective length, the formatting
rule (RegEx) and the information whether alphanumeric characters
are allowed.

If more complicated rules apply in a country, the respective
method for validation can be redefined in the extended class in
order to map this rule.


**See Also:**
- [class](Class-SepaCntryValidationBE)





## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create instance of validation.|
| [getLastCheckSum](#getlastchecksum) |Return last calculated checksum.|
| [validateBIC](#validatebic) |Validates given BIC.|
| [validateCI](#validateci) |Validates given CI (Creditor Scheme Identification).|
| [validateIBAN](#validateiban) |Validates given IBAN.|

## Methods

### __construct
Create instance of validation.

```php
public SepaCntryValidationBase::__construct(string $strCntry)
```
This constructor checks, if the country code from the parameter equals to the
code defined in the extension class. This prevents the wrong class from being used
for validation for a given country.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCntry` | **string** | 2 sign country code |


[[go to top]](#sepacntryvalidationbase)

---
### getLastCheckSum
Return last calculated checksum.

```php
public SepaCntryValidationBase::getLastCheckSum() : string

```
This method is only for test purposes.


**Return Type:** *string*



[[go to top]](#sepacntryvalidationbase)

---
### validateBIC
Validates given BIC.

```php
public SepaCntryValidationBase::validateBIC(string $strBIC) : int

```
<b> ISO 9362 </b></br>
as far as I have determined, the format of the BIC is uniform within
the participating countries for SEPA.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBIC` | **string** |  |

**Return Type:** *int*

OK ( 0 ) or errorcode

[[go to top]](#sepacntryvalidationbase)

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
<li><b> Sepa::ERR_CI_INVALID_SIGN    </b>  CI contains invalid sign(s) </li>
<li><b> Sepa::ERR_CI_CHECKSUM        </b>  wrong checksum </li></ul>

**See Also:**
- <a target="_blank" href="https://www.sepaforcorporates.com/sepa-direct-debits/sepa-creditor-identifier/">https://www.sepaforcorporates.com/sepa-direct-debits/sepa-creditor-identifier/</a> 
- <a target="_blank" href="https://www.europeanpaymentscouncil.eu/sites/default/files/kb/file/2019-09/EPC262-08%20v7.0%20Creditor%20Identifier%20Overview_0.pdf">https://www.europeanpaymentscouncil.eu/sites/default/files/kb/file/2019-09/EPC262-08%20v7.0%20Creditor%20Identifier%20Overview_0.pdf</a> 
- <a target="_blank" href="https://www.europeanpaymentscouncil.eu/sites/default/files/KB/files/EPC114-06%20SDD%20Core%20Interbank%20IG%20V9.0%20Approved.pdf#page=10">online CI Validator</a> 
- <a target="_blank" href="http://www.maric.info/fin/SEPA/ddchkden.htm">http://www.maric.info/fin/SEPA/ddchkden.htm</a> 

[[go to top]](#sepacntryvalidationbase)

---
### validateIBAN
Validates given IBAN.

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

[[go to top]](#sepacntryvalidationbase)

---


<a name="sepacntryvalidationgb"></a>
Full name:     **\SKien\Sepa\CntryValidation\SepaCntryValidationGB**    
Parent class:    **[\SKien\Sepa\CntryValidation\SepaCntryValidationBase](./Class-SepaCntryValidationBase)**  

---

**Validation class for great britain IBAN and CI**

<h4> Valid testvalues </h4>
<table><tbody>
<tr><td>   IBAN   </td><td> GB29 NWBK 6016 1331 9268 19 </td></tr>
<tr><td>   BIC    </td><td> BKENGB54XXX </td></tr>
<tr><td>   CI     </td><td> GB26 ZZZ SDD BKEN 000000012345678901234 </td></tr>
</tbody></table>

<h4> IBAN format </h4>
<b> CCpp bbbb bsss sskk kkkk kkkk kPP </b>
<table><tbody>
<tr><td>   CC     </td><td> ISO Country Code </td></tr>
<tr><td>   pp     </td><td> 2 digits IBAN checksum </td></tr>
<tr><td>   b      </td><td> 4 digits alpha banking code </td></tr>
<tr><td>   s      </td><td> 6 digits numeric branch code </td></tr>
<tr><td>   k      </td><td> 8 digits numeric account number </td></tr>
</tbody></table>

Length: 22

<h4> CI format </h4>
 The UK has chosen to develop a Creditor Identifier specifically for
 the SDD Schemes, based on the format set out in the SDD Scheme Rulebooks
 and Implementation Guides. Called the UK SEPA CI it is structured as follows:

<b> CCpp ZZZ sssbbbbuuuuuuccccccccccccccc </b>
<table><tbody>
<tr><td>   C      </td><td> ISO Country Code </td></tr>
<tr><td>   p      </td><td> 2 digits IBAN checksum </td></tr>
<tr><td>   Z      </td><td> digits alphanum creditor business code (CBC) </td></tr>
<tr><td>   s      </td><td> 3 digits alpha scheme code i.e. SDD </td></tr>
<tr><td>   b      </td><td> 4 digits alpha participant code i.e. the first four characters of the issuing Creditor Bank’s BIC </td></tr>
<tr><td>   u      </td><td> 6 digits numeric bacs service user number (SUN) if one exists or six zeros in the absence of a bacs SUN </td></tr>
<tr><td>   c      </td><td> 15 digits alphanum determined by the issuing Creditor Bank </td></tr>
</tbody></table>

Length: 35

<b>All validation can be done with specification of length and regex to match format! </b>






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create instance of validation for great britain.|
| [getLastCheckSum](#getlastchecksum) |Return last calculated checksum.|
| [validateBIC](#validatebic) |Validates given BIC.|
| [validateCI](#validateci) |Validates given CI (Creditor Scheme Identification).|
| [validateIBAN](#validateiban) |Validates given IBAN.|

## Methods

### __construct
Create instance of validation for great britain.

```php
public SepaCntryValidationGB::__construct(string $strCntry)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCntry` | **string** | 2 sign country code |


[[go to top]](#sepacntryvalidationgb)

---


## Inherited methods

### getLastCheckSum
Return last calculated checksum.

```php
public SepaCntryValidationBase::getLastCheckSum() : string

```
This method is only for test purposes.


**Return Type:** *string*



[[go to top]](#sepacntryvalidationgb)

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

[[go to top]](#sepacntryvalidationgb)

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

[[go to top]](#sepacntryvalidationgb)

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

[[go to top]](#sepacntryvalidationgb)

---


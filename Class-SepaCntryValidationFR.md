<a name="sepacntryvalidationfr"></a>
Full name:     **\SKien\Sepa\CntryValidation\SepaCntryValidationFR**    
Parent class:    **[\SKien\Sepa\CntryValidation\SepaCntryValidationBase](./Class-SepaCntryValidationBase)**  

---

**Validation class for french IBAN and CI**

<h4> Valid testvalues </h4>
<table><tbody>
<tr><td>   IBAN   </td><td> FR14 2004 1010 0505 0001 3M02 606 </td></tr>
<tr><td>   BIC    </td><td> PARBFRPP757 </td></tr>
<tr><td>   CI     </td><td> FR72 ZZZ 123456 </td></tr>
</tbody></table>

<h4> IBAN format </h4>
<b> CCpp bbbb bsss sskk kkkk kkkk kPP </b>
<table><tbody>
<tr><td>   CC     </td><td> ISO Country Code </td></tr>
<tr><td>   pp     </td><td> 2 digits IBAN checksum </td></tr>
<tr><td>   b      </td><td> 5 digits numeric banking code </td></tr>
<tr><td>   s      </td><td> 5 digits numeric branch code </td></tr>
<tr><td>   k      </td><td> 11 digits alphanumeric account number </td></tr>
<tr><td>   PP     </td><td> 2 digits numeric national check code </td></tr>
</tbody></table>

Length: 27

<h4> CI format </h4>
 The SEPA Identifier for creditors located in France is called
 'Identifiant Créancier SEPA' or 'ICS'. The Creditor Identifier
 (CI) has a total length of 13 characters. The country specific
 part of CI consists of 6 alphanumeric characters, based on
 hexadecimal classification.

<b> CCpp ZZZ xxxxxx </b>
<table><tbody>
<tr><td>   C      </td><td> ISO Country Code </td></tr>
<tr><td>   p      </td><td> 2 digits IBAN checksum </td></tr>
<tr><td>   Z      </td><td> 3 digits alphanum creditor business code (CBC) </td></tr>
<tr><td>   x      </td><td> 6 digits hexadecimal national identification code </td></tr>
</tbody></table>

Length: 13

<b>All validation can be done with specification of length and regex to match format! </b>






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create instance of french validation.|
| [getLastCheckSum](#getlastchecksum) |Return last calculated checksum.|
| [validateBIC](#validatebic) |Validates given BIC.|
| [validateCI](#validateci) |Validates given CI (Creditor Scheme Identification).|
| [validateIBAN](#validateiban) |Validates given IBAN.|

## Methods

### __construct
Create instance of french validation.

```php
public SepaCntryValidationFR::__construct(string $strCntry)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCntry` | **string** | 2 sign country code |


[[go to top]](#sepacntryvalidationfr)

---


## Inherited methods

### getLastCheckSum
Return last calculated checksum.

```php
public SepaCntryValidationBase::getLastCheckSum() : string

```
This method is only for test purposes.


**Return Type:** *string*



[[go to top]](#sepacntryvalidationfr)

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

[[go to top]](#sepacntryvalidationfr)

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

[[go to top]](#sepacntryvalidationfr)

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

[[go to top]](#sepacntryvalidationfr)

---


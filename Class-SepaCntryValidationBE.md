<a name="sepacntryvalidationbe"></a>
Full name:     **\SKien\Sepa\CntryValidation\SepaCntryValidationBE**    
Parent class:    **[\SKien\Sepa\CntryValidation\SepaCntryValidationBase](./Class-SepaCntryValidationBase)**  

---

### Validation class for belgian IBAN and CI

#### Valid testvalues
<table><tbody>
<tr><td>   IBAN   </td><td> BE68 5390 0754 7034 </td></tr>
<tr><td>   BIC    </td><td> JCAEBE9AXXX </td></tr>
<tr><td>   CI     </td><td> BE69 ZZZ 050 D 000000008 / BE68 ZZZ 0123456789 </td></tr>
</tbody></table>

#### IBAN format
#### ` CCpp bbbk kkkk kkPP `
<table><tbody>
<tr><td>   CC     </td><td> ISO Country Code </td></tr>
<tr><td>   pp     </td><td> 2 digits IBAN checksum </td></tr>
<tr><td>   b      </td><td> 3 digits numeric banking code </td></tr>
<tr><td>   k      </td><td> 7 digits numeric account number </td></tr>
<tr><td>   PP     </td><td> 2 digits numeric national check code </td></tr>
</tbody></table>

Length: 16

#### CI format
Belgium has a more complex format for the CI. For more information
see method SepaCntryValidationBE::validateCI()






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create instance of belgian validation.|
| [validateBIC](#validatebic) |Validates given BIC.|
| [validateCI](#validateci) |Validates given CI for belgium.|
| [validateIBAN](#validateiban) |Validates given IBAN.|

## Methods

### __construct
Create instance of belgian validation.

```php
public SepaCntryValidationBE::__construct(string $strCntry)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCntry` | **string**  | 2 sign country code |


[[go to top]](#sepacntryvalidationbe)

---
### validateCI
Validates given CI for belgium.

```php
public SepaCntryValidationBE::validateCI(string $strCI) : int

```
In Belgium there are two different formats for the CI, depending on whether the holder
has an 'Enterprise' number or not

#### 1. When the Creditor has an 'Enterprise Number'
#### ` CCpp ZZZ nnnnnnnnnn `
<table><tbody>
<tr><td>   C     </td><td> ISO Country Code </td></tr>
<tr><td>   p     </td><td> 2 digits IBAN checksum </td></tr>
<tr><td>   Z     </td><td> 3 digits alphanum creditor business code (CBC) </td></tr>
<tr><td>   n     </td><td> 10 digits numeric 'Enterprise Number' </td></tr>
</tbody></table>

Length: 17

<i>
For the national identifier 10 numeric positions fixed length are used.
It is called the 'Enterprise Number' (this number is also used as the VAT
number by the company).
</i>

#### 2. When the Creditor does not have an 'Enterprise Number'
#### ` CCpp ZZZ bbbDnnnnnnnnn `
<table><tbody>
<tr><td>   C     </td><td> ISO Country Code </td></tr>
<tr><td>   p     </td><td> 2 digits IBAN checksum </td></tr>
<tr><td>   Z     </td><td> 3 digits alphanum creditor business code (CBC) </td></tr>
<tr><td>   b     </td><td> 3 digits numeric internal bank code (specific for Belgium) </td></tr>
<tr><td>   D     </td><td> 1 digit fixed 'D' character </td></tr>
<tr><td>   n     </td><td> 9 digits numeric increasing number issued by the Creditor Bank </td></tr>
</tbody></table>

Length: 20

<b>
The differentiation between the two formats is done through the length!
</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCI` | **string**  |  |

**Return Type:** *int*

OK ( 0 ) or errorcode

[[go to top]](#sepacntryvalidationbe)

---


## Inherited methods

### validateBIC
Validates given BIC.

```php
public SepaCntryValidationBase::validateBIC(string $strBIC) : int

```
Follows <b> ISO 9362 </b><br/>
as far as I have determined, the format of the BIC is uniform within
the participating countries for SEPA.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBIC` | **string**  | BIC to validate |

**Return Type:** *int*

Sepa::OK or errorcode<ul>
<li><b> Sepa::ERR_BIC_INVALID        </b>  invalid BIC </li>
<li><b> Sepa::ERR_BIC_INVALID_CNTRY  </b>  invalid country code </li></ul>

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
| `strCI` | **string**  | CI to validate |

**Return Type:** *int*

Sepa::OK or errorcode<ul>
<li><b> Sepa::ERR_CI_INVALID_CNTRY   </b>  invalid country code </li>
<li><b> Sepa::ERR_CI_INVALID_LENGTH  </b>  invalid length </li>
<li><b> Sepa::ERR_CI_INVALID_SIGN    </b>  CI contains invalid sign(s) </li>
<li><b> Sepa::ERR_CI_CHECKSUM        </b>  wrong checksum </li></ul>

**See Also:**
- <a target="_blank" href="https://www.sepaforcorporates.com/sepa-direct-debits/sepa-creditor-identifier/">https://www.sepaforcorporates.com/sepa-direct-debits/sepa-creditor-identifier/</a> 
- <a target="_blank" href="https://www.europeanpaymentscouncil.eu/sites/default/files/kb/file/2019-09/EPC262-08%20v7.0%20Creditor%20Identifier%20Overview_0.pdf">https://www.europeanpaymentscouncil.eu/sites/default/files/kb/file/2019-09/EPC262-08%20v7.0%20Creditor%20Identifier%20Overview_0.pdf</a> 
- <a target="_blank" href="https://www.europeanpaymentscouncil.eu/sites/default/files/KB/files/EPC114-06%20SDD%20Core%20Interbank%20IG%20V9.0%20Approved.pdf#page=10">online CI Validator</a> 
- <a target="_blank" href="http://www.maric.info/fin/SEPA/ddchkden.htm">http://www.maric.info/fin/SEPA/ddchkden.htm</a> 

[[go to top]](#sepacntryvalidationbe)

---
### validateIBAN
Validates given IBAN.

```php
public SepaCntryValidationBase::validateIBAN(string $strIBAN) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strIBAN` | **string**  | IBAN to validate |

**Return Type:** *int*

Sepa::OK or errorcode <ul>
<li><b> Sepa::ERR_IBAN_INVALID_CNTRY   </b>  invalid country code </li>
<li><b> Sepa::ERR_IBAN_INVALID_LENGTH  </b>  invalid length </li>
<li><b> Sepa::ERR_IBAN_INVALID_SIGN    </b>  IBAN contains invalid sign(s) </li>
<li><b> Sepa::ERR_IBAN_CHECKSUM        </b>  wrong checksum </li></ul>

**See Also:**
- <a target="_blank" href="https://www.ecbs.org/iban.htm">https://www.ecbs.org/iban.htm</a> 
- <a target="_blank" href="http://www.pruefziffernberechnung.de/I/IBAN.shtml">http://www.pruefziffernberechnung.de/I/IBAN.shtml</a> 

[[go to top]](#sepacntryvalidationbe)

---


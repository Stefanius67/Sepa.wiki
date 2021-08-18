<a name="sepa"></a>
Full name:     **\SKien\Sepa\Sepa**    

---

**Package to create sepa-xml File.**

#### Providing
<ul>
<li> Credit Transfer Initiation (CCT; pain.001.002.03.xsd) </li>
<li> Direct Debit Initiation (CDD; pain.008.002.02.xsd) </li>
</ul>

#### Main class of the package
This class containins some global constants, support for country specific
validation of IBAN / BIC / CI and language support for the generated
error messages.




## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="cct">`CCT`|Credit Transfer Transaction|
|<a name="cdd">`CDD`|Direct Debit Transaction|
|<a name="id1">`ID1`|ID1 validation|
|<a name="id2">`ID2`|ID2 validation|
|<a name="max35">`MAX35`|MAX35 validation|
|<a name="max70">`MAX70`|MAX70 validation|
|<a name="max140">`MAX140`|MAX140 validation|
|<a name="max1025">`MAX1025`|MAX1025 validation|
|<a name="seq_first">`SEQ_FIRST`|sequence type first dd sequence|
|<a name="seq_recurrent">`SEQ_RECURRENT`|sequence type recurrent dd sequence|
|<a name="seq_one_off">`SEQ_ONE_OFF`|sequence type one-off dd sequence|
|<a name="seq_final">`SEQ_FINAL`|sequence type final dd sequence|
|<a name="v_full_validation">`V_FULL_VALIDATION`|full validation|
|<a name="v_no_validation">`V_NO_VALIDATION`|no validation at all|
|<a name="v_no_iban_validation">`V_NO_IBAN_VALIDATION`|no validation of IBAN|
|<a name="v_no_bic_validation">`V_NO_BIC_VALIDATION`|no validation of the BIC|
|<a name="v_no_ci_validation">`V_NO_CI_VALIDATION`|no validation of the CI|
|<a name="v_ignore_missing_cntry">`V_IGNORE_MISSING_CNTRY`|no validation if no class set for country|
|<a name="v_ignore_missing_value">`V_IGNORE_MISSING_VALUE`|ignore missing mandatory value|
|<a name="ok">`OK`|validation succeeded|
|<a name="err_iban_invalid_cntry">`ERR_IBAN_INVALID_CNTRY`|invalid country code|
|<a name="err_iban_invalid_length">`ERR_IBAN_INVALID_LENGTH`|invalid length|
|<a name="err_iban_invalid_sign">`ERR_IBAN_INVALID_SIGN`|iban contains invalid sign(s)|
|<a name="err_iban_checksum">`ERR_IBAN_CHECKSUM`|wrong checksum|
|<a name="err_bic_invalid">`ERR_BIC_INVALID`|invalid BIC|
|<a name="err_bic_invalid_cntry">`ERR_BIC_INVALID_CNTRY`|invalid country code|
|<a name="err_ci_invalid_cntry">`ERR_CI_INVALID_CNTRY`|invalid country code|
|<a name="err_ci_invalid_length">`ERR_CI_INVALID_LENGTH`|invalid length|
|<a name="err_ci_invalid_sign">`ERR_CI_INVALID_SIGN`|iban contains invalid sign(s)|
|<a name="err_ci_checksum">`ERR_CI_CHECKSUM`|wrong checksum|
|<a name="err_pmt_name_missing">`ERR_PMT_NAME_MISSING`||
|<a name="err_pmt_iban_missing">`ERR_PMT_IBAN_MISSING`||
|<a name="err_pmt_bic_missing">`ERR_PMT_BIC_MISSING`||
|<a name="err_pmt_ci_missing">`ERR_PMT_CI_MISSING`||
|<a name="err_pmt_invalid_iban">`ERR_PMT_INVALID_IBAN`||
|<a name="err_pmt_invalid_bic">`ERR_PMT_INVALID_BIC`||
|<a name="err_pmt_invalid_ci">`ERR_PMT_INVALID_CI`||
|<a name="err_pmt_seq_type_missing">`ERR_PMT_SEQ_TYPE_MISSING`||
|<a name="err_pmt_invalid_seq_type">`ERR_PMT_INVALID_SEQ_TYPE`||
|<a name="err_pmt_max">`ERR_PMT_MAX`||
|<a name="err_tx_name_missing">`ERR_TX_NAME_MISSING`||
|<a name="err_tx_iban_missing">`ERR_TX_IBAN_MISSING`||
|<a name="err_tx_bic_missing">`ERR_TX_BIC_MISSING`||
|<a name="err_tx_invalid_iban">`ERR_TX_INVALID_IBAN`||
|<a name="err_tx_invalid_bic">`ERR_TX_INVALID_BIC`||
|<a name="err_tx_mand_id_missing">`ERR_TX_MAND_ID_MISSING`||
|<a name="err_tx_mand_dos_missing">`ERR_TX_MAND_DOS_MISSING`||
|<a name="err_tx_descr_missing">`ERR_TX_DESCR_MISSING`||
|<a name="err_tx_zero_value">`ERR_TX_ZERO_VALUE`||
|<a name="err_tx_invalid_type">`ERR_TX_INVALID_TYPE`||
|<a name="err_tx_invalid_mand_dos">`ERR_TX_INVALID_MAND_DOS`||
|<a name="err_tx_max">`ERR_TX_MAX`||



## Overview
| Method | Description |
|:---  |:---         |
| [addValidation](#addvalidation) |Add validation to the package.|
| [errorMsg](#errormsg) |Message to given errorcode for IBAN / BIC / CI validation errors.|
| [errorMsgBIC](#errormsgbic) |Message to given BIC errorcode.|
| [errorMsgCI](#errormsgci) |Message to given CI errorcode.|
| [errorMsgIBAN](#errormsgiban) |Message to given IBAN errorcode.|
| [errorMsgPmtInf](#errormsgpmtinf) |Message to given payment info errorcode.|
| [errorMsgTxInf](#errormsgtxinf) |Message to given transaction info errorcode.|
| [init](#init) |Initializition of package.|
| [loadErrorMsg](#loaderrormsg) |Load error messages from JSON file.|
| [setValidationLevel](#setvalidationlevel) |Set the validation level.|
| [validateBIC](#validatebic) |validates given BIC.|
| [validateCI](#validateci) |validates given CI (Creditor Scheme Identification).|
| [validateIBAN](#validateiban) |Validates given IBAN.|

## Methods

### addValidation
Add validation to the package.

```php
public static Sepa::addValidation(string $strCntry, string $strValidationClass) : void

```
The PHP class `$strValidationClass` must implement the `SepaCntryValidation` interface.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCntry` | **string**  | the 2 digit country code |
| `strValidationClass` | **string**  | name of the PHP class for validation |


[[go to top]](#sepa)

---
### errorMsg
Message to given errorcode for IBAN / BIC / CI validation errors.

```php
public static Sepa::errorMsg(int $iError) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int**  | the errorcode |

**Return Type:** *string*



[[go to top]](#sepa)

---
### errorMsgBIC
Message to given BIC errorcode.

```php
public static Sepa::errorMsgBIC(int $iError) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int**  | the errorcode |

**Return Type:** *string*



[[go to top]](#sepa)

---
### errorMsgCI
Message to given CI errorcode.

```php
public static Sepa::errorMsgCI(int $iError) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int**  | the errorcode |

**Return Type:** *string*



[[go to top]](#sepa)

---
### errorMsgIBAN
Message to given IBAN errorcode.

```php
public static Sepa::errorMsgIBAN(int $iError) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int**  | the errorcode |

**Return Type:** *string*



[[go to top]](#sepa)

---
### errorMsgPmtInf
Message to given payment info errorcode.

```php
public static Sepa::errorMsgPmtInf(int $iError, string $strLF = PHP_EOL) : string

```
Since a payment info can contain multiple errors, the result may contain more than
one message separated by a separator. <br/>
The separator can be specified  to fullfill different output targets. Default value is a linefeed.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int**  | the errorcode |
| `strLF` | **string**  | Separator for multiple errors (default: PHP_EOL; posible values: '&lt;br/&gt;', ';', ...) |

**Return Type:** *string*



[[go to top]](#sepa)

---
### errorMsgTxInf
Message to given transaction info errorcode.

```php
public static Sepa::errorMsgTxInf(int $iError, string $strLF = PHP_EOL) : string

```
Since a transaction info can contain multiple errors, the result may contain more than
one message separated by a separator. <br/>
The separator can be specified  to fullfill different output targets. Default value is a linefeed.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int**  | the errorcode |
| `strLF` | **string**  | Separator for multiple errors (default: PHP_EOL; posible values: '&lt;br/&gt;', ';', ...) |

**Return Type:** *string*



[[go to top]](#sepa)

---
### init
Initializition of package.

```php
public static Sepa::init() : void

```
This static method must be called before using the package. <br/>
All available country validations are added and the errormessages are
initialized in english language.



[[go to top]](#sepa)

---
### loadErrorMsg
Load error messages from JSON file.

```php
public static Sepa::loadErrorMsg(string $strFilename = 'sepa_error.json') : void

```
For different language support, all messages can be loaded from a JSON file.
> Use the `sepa_errormsg_en.json` or `sepa_errormsg_de.json` contained in the
package as a starting point for your own translation .

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string**  |  |


[[go to top]](#sepa)

---
### setValidationLevel
Set the validation level.

```php
public static Sepa::setValidationLevel(int $wValidation) : void

```
This method can be used to disable some or complete validation. <br/>
> It is recommended to deactivate the validations only for test purposes or if you can
guarantee the validity of all values based on previous checks. <br/>
A partial deactivation with `Sepa::V_IGNORE_MISSING_CNTRY` may be useful if you sometimes
have to process data from a country for which there is (still) no validation in the package.
Supported is any (|) combination of:
<table><tbody>
<tr><td>  Sepa::V_NO_VALIDATION         </td><td>  no validation at all (not recommended!) </td></tr>
<tr><td>  Sepa::V_NO_IBAN_VALIDATION    </td><td>  no validation of IBAN </td></tr>
<tr><td>  Sepa::V_NO_BIC_VALIDATION     </td><td>  no validation of the BIC </td></tr>
<tr><td>  Sepa::V_NO_CI_VALIDATION      </td><td>  no validation of the CI </td></tr>
<tr><td>  Sepa::V_IGNORE_MISSING_CNTRY  </td><td>  no validation if no class set for country </td></tr>
<tr><td>  Sepa::V_IGNORE_MISSING_VALUE  </td><td>  no error on missing mandatory value </td></tr>
</tbody></tbody>

| Flag                           | Description                               |
|--------------------------------|-------------------------------------------|
| `Sepa::V_NO_VALIDATION`        | no validation at all (not recommended!)   |
| `Sepa::V_NO_IBAN_VALIDATION`   | no validation of IBAN                     |
| `Sepa::V_NO_BIC_VALIDATION`    | no validation of the BIC                  |
| `Sepa::V_NO_CI_VALIDATION`     | no validation of the CI                   |
| `Sepa::V_IGNORE_MISSING_CNTRY` | no validation if no class set for country |
| `Sepa::V_IGNORE_MISSING_VALUE` | no error on missing mandatory value       |

Default value is full validation:  `Sepa::V_FULL_VALIDATION`

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wValidation` | **int**  |  |


[[go to top]](#sepa)

---
### validateBIC
validates given BIC.

```php
public static Sepa::validateBIC(string& $strBIC) : int

```
If the passed value contains any leading/trailing or formating spaces, they all
will be removed.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBIC` | **string**  *(Ref.)*  | BIC to validate |

**Return Type:** *int*

Sepa::OK or errorcode

[[go to top]](#sepa)

---
### validateCI
validates given CI (Creditor Scheme Identification).

```php
public static Sepa::validateCI(string& $strCI) : int

```
If the passed value contains any leading/trailing or formating spaces, they all
will be removed.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCI` | **string**  *(Ref.)*  | CI to validate |

**Return Type:** *int*

Sepa::OK or errorcode

[[go to top]](#sepa)

---
### validateIBAN
Validates given IBAN.

```php
public static Sepa::validateIBAN(string& $strIBAN) : int

```
If the passed value contains any leading/trailing or formating spaces, they all
will be removed.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strIBAN` | **string**  *(Ref.)*  | IBAN to validate |

**Return Type:** *int*

Sepa::OK or errorcode

[[go to top]](#sepa)

---


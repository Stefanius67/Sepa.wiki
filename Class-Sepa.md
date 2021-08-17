<a name="sepa"></a>
Full name:     **\SKien\Sepa\Sepa**    

---

**package to create sepa-xml File**

## Providing
- Credit Transfer Initiation (CCT; pain.001.002.03.xsd)
- Direct Debit Initiation (CDD; pain.008.002.02.xsd)

### Main class of the package
class containing some global constants, support for country specific
validation of IBAN, BIC and CI, language support for the generated
error messages and to make methods of trait SepaHelper available.

#### History
- *2020-02-18*   initial version.
- *2020-05-21*   new static method init() have to be called first before any use of the package!
- *2020-05-21*   added multi country validation.
- *2020-05-21*   added language support for error messages.
- *2020-05-21*   renamed namespace to fit PSR-4 recommendations for autoloading.
- *2020-07-22*   added missing PHP 7.4 type hints / docBlock changes
- *2020-07-22*   added validation class for italy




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
| [calcCollectionDate](#calccollectiondate) |calculates valid collectiondate from given date considering businessdays|
| [checkValidation](#checkvalidation) |Check, if validation level is set.|
| [createUID](#createuid) |create unique ID.|
| [errorMsg](#errormsg) |Message to given BIC errorcode|
| [errorMsgBIC](#errormsgbic) |Message to given BIC errorcode|
| [errorMsgCI](#errormsgci) |Message to given CI errorcode|
| [errorMsgIBAN](#errormsgiban) |Message to given IBAN errorcode|
| [errorMsgPmtInf](#errormsgpmtinf) |Message to given payment info errorcode|
| [errorMsgTxInf](#errormsgtxinf) |Message to given transaction info errorcode|
| [init](#init) |initializition of package|
| [isTarget2Day](#istarget2day) |checks for target2-Day (Sepa-Businessday)|
| [loadErrorMsg](#loaderrormsg) |Load error messages from JSON file|
| [replaceSpecialChars](#replacespecialchars) |replace some special chars with nearest equivalent.|
| [reset](#reset) |Destroing the static arrays.|
| [setValidationLevel](#setvalidationlevel) |Set the validation level.|
| [validateBIC](#validatebic) |validates given BIC.|
| [validateCI](#validateci) |validates given CI (Creditor Scheme Identification).|
| [validateIBAN](#validateiban) |validates given IBAN.|
| [validString](#validstring) |<b>make valid SEPA string.</b> <ol>      <li>replacement of special chars</li>      <li>limitation to supported chars dependend on validation type</li>      <li>restriction to max length dependend on validation type</li> </ol>|

## Methods

### addValidation
Add validation to the package.

```php
public static Sepa::addValidation(string $strCntry, string $strValidationClass) : void

```
PHP class $strValidationClass must inmplement the SepaCntryValidation interface.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCntry` | **string** |  |
| `strValidationClass` | **string** |  |


[[go to top]](#sepa)

---
### checkValidation
Check, if validation level is set.

```php
public static Sepa::checkValidation(int $wValidation) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wValidation` | **int** |  |

**Return Type:** *bool*



[[go to top]](#sepa)

---
### errorMsg
Message to given BIC errorcode

```php
public static Sepa::errorMsg(int $iError) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int** |  |

**Return Type:** *string*



[[go to top]](#sepa)

---
### errorMsgBIC
Message to given BIC errorcode

```php
public static Sepa::errorMsgBIC(int $iError) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int** |  |

**Return Type:** *string*



[[go to top]](#sepa)

---
### errorMsgCI
Message to given CI errorcode

```php
public static Sepa::errorMsgCI(int $iError) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int** |  |

**Return Type:** *string*



[[go to top]](#sepa)

---
### errorMsgIBAN
Message to given IBAN errorcode

```php
public static Sepa::errorMsgIBAN(int $iError) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int** |  |

**Return Type:** *string*



[[go to top]](#sepa)

---
### errorMsgPmtInf
Message to given payment info errorcode

```php
public static Sepa::errorMsgPmtInf(int $iError, string $strLF = PHP_EOL) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int** |  |
| `strLF` | **string** | Separator for multi errors (default: PHP_EOL; posible values: '<br />', '; ', ...) |

**Return Type:** *string*



[[go to top]](#sepa)

---
### errorMsgTxInf
Message to given transaction info errorcode

```php
public static Sepa::errorMsgTxInf(int $iError, string $strLF = PHP_EOL) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iError` | **int** |  |
| `strLF` | **string** | Separator for multi errors (default: PHP_EOL; posible values: '<br />', '; ', ...) |

**Return Type:** *string*



[[go to top]](#sepa)

---
### init
initializition of package

```php
public static Sepa::init() : void

```




[[go to top]](#sepa)

---
### loadErrorMsg
Load error messages from JSON file

```php
public static Sepa::loadErrorMsg(string $strFilename = 'sepa_error.json') : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string** |  |


[[go to top]](#sepa)

---
### reset
Destroing the static arrays.

```php
public static Sepa::reset() : void

```
This method mainly is provided for use in the PHPUnit TestCases to reset the static object!



[[go to top]](#sepa)

---
### setValidationLevel
Set the validation level.

```php
public static Sepa::setValidationLevel(int $wValidation) : void

```
Any combination of:
 Sepa::V_NO_VALIDATION         no validation at all (not recommended!)
 Sepa::V_NO_IBAN_VALIDATION    no validation of IBAN
 Sepa::V_NO_BIC_VALIDATION     no validation of the BIC
 Sepa::V_NO_CI_VALIDATION      no validation of the CI
 Sepa::V_IGNORE_MISSING_CNTRY  no validation if no class sdet for country
 Sepa::V_IGNORE_MISSING_VALUE  no error on missing mandatory value

or:
 Sepa::V_FULL_VALIDATION       full validation (default)

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `wValidation` | **int** |  |


[[go to top]](#sepa)

---
### validateBIC
validates given BIC.

```php
public static Sepa::validateBIC(string& $strBIC) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strBIC` | **string** |  |

**Return Type:** *int*

OK ( 0 ) or errorcode

[[go to top]](#sepa)

---
### validateCI
validates given CI (Creditor Scheme Identification).

```php
public static Sepa::validateCI(string& $strCI) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCI` | **string** |  |

**Return Type:** *int*

OK ( 0 ) or errorcode

[[go to top]](#sepa)

---
### validateIBAN
validates given IBAN.

```php
public static Sepa::validateIBAN(string& $strIBAN) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strIBAN` | **string** |  |

**Return Type:** *int*

OK ( 0 ) or errorcode

[[go to top]](#sepa)

---


## Inherited methods

### calcCollectionDate
calculates valid collectiondate from given date considering businessdays

```php
public static SepaHelper::calcCollectionDate(int $iDays, int $dtStart = null) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iDays` | **int** |  |
| `dtStart` | **int** | unix timestamp start date (if null, current date is used) |

**Return Type:** *int*

unix timestamp

[[go to top]](#sepa)

---
### createUID
create unique ID.

```php
public static SepaHelper::createUID() : string

```
format: 99999999-9999-9999-999999999999


**Return Type:** *string*



[[go to top]](#sepa)

---
### isTarget2Day
checks for target2-Day (Sepa-Businessday)

```php
public static SepaHelper::isTarget2Day(int $dt) : bool

```
Mo...Fr and NOT TARGET1-Day

TARGET1 Days:
 » New Year
 » Good Day
 » Easter Monday
 » 1'st May
 » 1.Christmas
 » 2.Christmas

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dt` | **int** | unix timestamp to check |

**Return Type:** *bool*



[[go to top]](#sepa)

---
### replaceSpecialChars
replace some special chars with nearest equivalent.

```php
public static SepaHelper::replaceSpecialChars(string $str) : string

```
- umlauts, acute, circumflex, ...
- square/curly brackets
- underscore, at

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `str` | **string** | text to process |

**Return Type:** *string*



[[go to top]](#sepa)

---
### validString
<b>make valid SEPA string.</b>
<ol>
     <li>replacement of special chars</li>
     <li>limitation to supported chars dependend on validation type</li>
     <li>restriction to max length dependend on validation type</li>
</ol>

```php
public static SepaHelper::validString(string $str, int $iType) : string

```
<ul>
     <li>SepaHelper::MAX35:</li>
     <li>SepaHelper::MAX70:</li>
     <li>SepaHelper::MAX140:</li>
     <li>SepaHelper::MAX1025:
         <ul>
             <li>max length = MAX[xxx]</li>
             <li>supported chars: A...Z, a...z, 0...9, blank, dot, comma plus, minus, slash, questionmark, colon, open/closing bracket</li>
         </ul></li>
     <li>SepaHelper::ID1:
         <ul>
             <li>max length = 35</li>
             <li>supported chars: A...Z, a...z, 0...9, blank, dot, comma plus, minus, slash</li>
         </ul></li>
     <li>SepaHelper::ID2:
         <ul>
             <li>max length = 35</li>
             <li>supported chars: ID1 without blank</li>
         </ul></li>
</ul>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `str` | **string** | string to validate |
| `iType` | **int** | type of validation: one of SepaHelper::MAX35, SepaHelper::MAX70, SepaHelper::MAX140, SepaHelper::MAX1025, SepaHelper::ID1, SepaHelper::ID2 |

**Return Type:** *string*



[[go to top]](#sepa)

---


<a name="sepahelper"></a>
Full name:     **\SKien\Sepa\SepaHelper**    

---

**Helper trait containing some methods used by multiple classes in package**

#### History
- *2020-02-18*   initial version.
- *2020-05-21*   renamed namespace to fit PSR-4 recommendations for autoloading.
- *2020-07-22*   added missing PHP 7.4 type hints / docBlock changes






## Overview
| Method | Description |
|:---  |:---         |
| [calcCollectionDate](#calccollectiondate) |calculates valid collectiondate from given date considering businessdays|
| [createUID](#createuid) |create unique ID.|
| [isTarget2Day](#istarget2day) |checks for target2-Day (Sepa-Businessday)|
| [replaceSpecialChars](#replacespecialchars) |replace some special chars with nearest equivalent.|
| [validString](#validstring) |<b>make valid SEPA string.</b> <ol>      <li>replacement of special chars</li>      <li>limitation to supported chars dependend on validation type</li>      <li>restriction to max length dependend on validation type</li> </ol>|

## Methods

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

[[go to top]](#sepahelper)

---
### createUID
create unique ID.

```php
public static SepaHelper::createUID() : string

```
format: 99999999-9999-9999-999999999999


**Return Type:** *string*



[[go to top]](#sepahelper)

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



[[go to top]](#sepahelper)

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



[[go to top]](#sepahelper)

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



[[go to top]](#sepahelper)

---


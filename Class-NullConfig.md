<a name="nullconfig"></a>
Full name:     **\SKien\Config\NullConfig**    
Parent class:    **[\SKien\Config\AbstractConfig](./Class-AbstractConfig)**  

---

**Class for empty config.**

All calls to getXXX() allways returns the passed default value.
This class can be used as default instance for any module that uses
an Configuration imlementing the ConfigInterface.






## Overview
| Method | Description |
|:---  |:---         |
| [getArray](#getarray) |Get the array specified by path.|
| [getBool](#getbool) |Get the boolean value specified by path.|
| [getConfig](#getconfig) |Returns the internal array.|
| [getDate](#getdate) |Get the date value specified by path.|
| [getDateTime](#getdatetime) |Get the date and time value specified by path as unix timestamp.|
| [getFloat](#getfloat) |Get the integer value specified by path.|
| [getInt](#getint) |Get the integer value specified by path.|
| [getString](#getstring) |Get the string value specified by path.|
| [getValue](#getvalue) |Allways retun the specified default value.|
| [mergeWith](#mergewith) |Merge this instance with values from onather config.|
| [setDateFormat](#setdateformat) |Set the format for date parameters.|
| [setDateTimeFormat](#setdatetimeformat) |Set the format for datetime parameters.|

## Methods

### getValue
Allways retun the specified default value.

```php
public NullConfig::getValue(string $strPath, mixed $default = null) : mixed

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `default` | **mixed** |  |

**Return Type:** *mixed*



[[go to top]](#nullconfig)

---


## Inherited methods

### getArray
Get the array specified by path.

```php
public AbstractConfig::getArray(string $strPath, array $aDefault = []) : array

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `aDefault` | **array** |  |

**Return Type:** *array*



[[go to top]](#nullconfig)

---
### getBool
Get the boolean value specified by path.

```php
public AbstractConfig::getBool(string $strPath, bool $bDefault = false) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `bDefault` | **bool** |  |

**Return Type:** *bool*



[[go to top]](#nullconfig)

---
### getConfig
Returns the internal array.

```php
public AbstractConfig::getConfig() : array

```



**Return Type:** *array*



[[go to top]](#nullconfig)

---
### getDate
Get the date value specified by path.

```php
public AbstractConfig::getDate(string $strPath, mixed $default) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `default` | **mixed** | default value (unix timestamp, DateTime object or date string) |

**Return Type:** *int*

date as unix timestamp

[[go to top]](#nullconfig)

---
### getDateTime
Get the date and time value specified by path as unix timestamp.

```php
public AbstractConfig::getDateTime(string $strPath, int $default) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `default` | **int** | default value (unix timestamp) |

**Return Type:** *int*

unix timestamp

[[go to top]](#nullconfig)

---
### getFloat
Get the integer value specified by path.

```php
public AbstractConfig::getFloat(string $strPath, float $fltDefault = 0.0) : float

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `fltDefault` | **float** |  |

**Return Type:** *float*



[[go to top]](#nullconfig)

---
### getInt
Get the integer value specified by path.

```php
public AbstractConfig::getInt(string $strPath, int $iDefault) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `iDefault` | **int** |  |

**Return Type:** *int*



[[go to top]](#nullconfig)

---
### getString
Get the string value specified by path.

```php
public AbstractConfig::getString(string $strPath, string $strDefault = '') : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `strDefault` | **string** |  |

**Return Type:** *string*



[[go to top]](#nullconfig)

---
### getValue
Get the value specified by path.

```php
public AbstractConfig::getValue(string $strPath, mixed $default = null) : mixed

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `default` | **mixed** |  |

**Return Type:** *mixed*



[[go to top]](#nullconfig)

---
### mergeWith
Merge this instance with values from onather config.

```php
public AbstractConfig::mergeWith(\SKien\Config\AbstractConfig $oMerge) : void

```
Note that the elemenst of the config to merge with has allways higher priority than
the elements of this instance. <br/>
If both config contains elements with the same key, the value of this instance will be
replaced with the value of the config we merge with. <br/>
<b>So keep allways the order in wich you merge several configs together in mind.</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oMerge` | **\SKien\Config\AbstractConfig** |  |


[[go to top]](#nullconfig)

---
### setDateFormat
Set the format for date parameters.

```php
public AbstractConfig::setDateFormat(string $strFormat) : void

```
See the formatting options DateTime::createFromFormat.
In most cases, the same letters as for the date() can be used.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFormat` | **string** |  |


**See Also:**
- <a target="_blank" href="https://www.php.net/manual/en/datetime.createfromformat.php">https://www.php.net/manual/en/datetime.createfromformat.php</a> 

[[go to top]](#nullconfig)

---
### setDateTimeFormat
Set the format for datetime parameters.

```php
public AbstractConfig::setDateTimeFormat(string $strFormat) : void

```
See the formatting options DateTime::createFromFormat.
In most cases, the same letters as for the date() can be used.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFormat` | **string** |  |


**See Also:**
- <a target="_blank" href="https://www.php.net/manual/en/datetime.createfromformat.php">https://www.php.net/manual/en/datetime.createfromformat.php</a> 

[[go to top]](#nullconfig)

---


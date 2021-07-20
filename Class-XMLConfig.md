<a name="xmlconfig"></a>
Full name:     **\SKien\Config\XMLConfig**    
Parent class:    **[\SKien\Config\AbstractConfig](./Class-AbstractConfig)**  

---

**Class for config component getting data from XML file.**








## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |The constructor expects an valid filename/path to the XML file.|
| [getArray](#getarray) |Get the array specified by path.|
| [getBool](#getbool) |Get the boolean value specified by path.|
| [getConfig](#getconfig) |Returns the internal array.|
| [getDate](#getdate) |Get the date value specified by path.|
| [getDateTime](#getdatetime) |Get the date and time value specified by path as unix timestamp.|
| [getFloat](#getfloat) |Get the integer value specified by path.|
| [getInt](#getint) |Get the integer value specified by path.|
| [getString](#getstring) |Get the string value specified by path.|
| [getValue](#getvalue) |Get the value specified by path.|
| [mergeWith](#mergewith) |Merge this instance with values from onather config.|
| [setDateFormat](#setdateformat) |Set the format for date parameters.|
| [setDateTimeFormat](#setdatetimeformat) |Set the format for datetime parameters.|

## Methods

### __construct
The constructor expects an valid filename/path to the XML file.

```php
public XMLConfig::__construct(string $strConfigFile)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strConfigFile` | **string** |  |


[[go to top]](#xmlconfig)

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



[[go to top]](#xmlconfig)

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



[[go to top]](#xmlconfig)

---
### getConfig
Returns the internal array.

```php
public AbstractConfig::getConfig() : array

```



**Return Type:** *array*



[[go to top]](#xmlconfig)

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

[[go to top]](#xmlconfig)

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

[[go to top]](#xmlconfig)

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



[[go to top]](#xmlconfig)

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



[[go to top]](#xmlconfig)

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



[[go to top]](#xmlconfig)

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



[[go to top]](#xmlconfig)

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


[[go to top]](#xmlconfig)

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

[[go to top]](#xmlconfig)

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

[[go to top]](#xmlconfig)

---


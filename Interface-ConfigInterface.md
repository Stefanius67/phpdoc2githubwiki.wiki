<a name="configinterface"></a>
Full name:     **\SKien\Config\ConfigInterface**    

---

**Interface for config components.**








## Overview
| Method | Description |
|:---  |:---         |
| [getArray](#getarray) |Get the array specified by path.|
| [getBool](#getbool) |Get the boolean value specified by path.|
| [getDate](#getdate) |Get the date value specified by path as unix timestamp.|
| [getDateTime](#getdatetime) |Get the date and time value specified by path as unix timestamp.|
| [getFloat](#getfloat) |Get the integer value specified by path.|
| [getInt](#getint) |Get the integer value specified by path.|
| [getString](#getstring) |Get the string value specified by path.|
| [getValue](#getvalue) |Get the value specified by path.|

## Methods

### getArray
Get the array specified by path.

```php
public ConfigInterface::getArray(string $strPath, array $aDefault = []) : array

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `aDefault` | **array** |  |

**Return Type:** *array*



[[go to top]](#configinterface)

---
### getBool
Get the boolean value specified by path.

```php
public ConfigInterface::getBool(string $strPath, bool $bDefault = false) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `bDefault` | **bool** |  |

**Return Type:** *bool*



[[go to top]](#configinterface)

---
### getDate
Get the date value specified by path as unix timestamp.

```php
public ConfigInterface::getDate(string $strPath, int $default) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `default` | **int** | default value (unix timestamp) |

**Return Type:** *int*

unix timestamp

[[go to top]](#configinterface)

---
### getDateTime
Get the date and time value specified by path as unix timestamp.

```php
public ConfigInterface::getDateTime(string $strPath, int $default) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `default` | **int** | default value (unix timestamp) |

**Return Type:** *int*

unix timestamp

[[go to top]](#configinterface)

---
### getFloat
Get the integer value specified by path.

```php
public ConfigInterface::getFloat(string $strPath, float $fltDefault = 0.0) : float

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `fltDefault` | **float** |  |

**Return Type:** *float*



[[go to top]](#configinterface)

---
### getInt
Get the integer value specified by path.

```php
public ConfigInterface::getInt(string $strPath, int $iDefault) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `iDefault` | **int** |  |

**Return Type:** *int*



[[go to top]](#configinterface)

---
### getString
Get the string value specified by path.

```php
public ConfigInterface::getString(string $strPath, string $strDefault = '') : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `strDefault` | **string** |  |

**Return Type:** *string*



[[go to top]](#configinterface)

---
### getValue
Get the value specified by path.

```php
public ConfigInterface::getValue(string $strPath, mixed $default = null) : mixed

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |
| `default` | **mixed** |  |

**Return Type:** *mixed*



[[go to top]](#configinterface)

---


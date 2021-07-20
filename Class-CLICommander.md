<a name="clicommander"></a>
Full name:     **\lordgnu\CLICommander\CLICommander**    

---

**CLICommander is a set of advanced tools for working with PHP scripts on the linux/unix command line.**

It offers features such as colored output,
options handling, and a whole lot more.  CLICommander implements most
ANSI escape sequences and offers support for basic 16-color, and xterm
256-color output.

If you like CLICommander, please consider donating
 - BTC: 1K2tvdYzdDDd8w6vNHQgvbNQnhcHqLEadx
 - LTC: LfceD3QH2n1FqH8inqHdKxjBFV55QvuESv


**See Also:**
- <a target="_blank" href="https://github.com/lordgnu/CLICommander">https://github.com/lordgnu/CLICommander</a> 





## Overview
| Method | Description |
|:---  |:---         |
|version|The version of CLICommander|
| [__construct](#__construct) |CLICommander constructor.|
| [__destruct](#__destruct) |CLICommander destructor.|
| [ArgumentPassed](#argumentpassed) |Check whether an argument was passed to the PHP script|
| [Bell](#bell) |Ding the terminal bell|
| [Clear](#clear) |Clear the terminal and reset the cursor to 1,1|
| [DisableAutoReset](#disableautoreset) |Disable automatic resetting the terminal to default after writing output to the terminal|
| [EnableAutoReset](#enableautoreset) |Enable automatic resetting of the terminal to default after writing output to the terminal|
| [GetArguments](#getarguments) |Get an array of the arguments passed and their associated values (if there are any)|
| [GetArgumentValue](#getargumentvalue) |Get the value of an argument passed to the script|
| [GetChar](#getchar) |Get a single character from input.|
| [GetLine](#getline) |Returns a line of text entered without the newline chacter|
| [HasXtermSupport](#hasxtermsupport) |Determine whether the current terminal has support for xterm colors|
| [MaskedGetLine](#maskedgetline) |Request input from the user, but hide the characters as they are entered|
| [MaskedPrompt](#maskedprompt) |Writes some text (i.e. a question) and waits for user input.|
| [Prompt](#prompt) |Writes some text (i.e. a question) and waits for user input.|
| [Reset](#reset) |Resets the terminal to the current default format|
| [SetDefaultBackgroundColor](#setdefaultbackgroundcolor) |Changes the default background color for the session|
| [SetDefaultForegroundColor](#setdefaultforegroundcolor) |Changes the default foreground color for the session|
| [SetDefaultStyle](#setdefaultstyle) |Changes the default style for the session|
| [SetTerminalTitle](#setterminaltitle) |Changes the terminal title for the session|
| [SetXY](#setxy) |Change the cursor position to a new x,y coordinate|
| [Write](#write) |Write a string to the terminal with defined formatting|
| [WriteError](#writeerror) |Write output to the error socket|
| [WriteLine](#writeline) |Write a string to the terminal with defined formatting and auto append a newline character|
| [WriteTemplate](#writetemplate) |Write output from a block of templated text.|

## Methods

### __construct
CLICommander constructor.

```php
public CLICommander::__construct()
```
Returns an instanced CLICommander object



[[go to top]](#clicommander)

---
### __destruct
CLICommander destructor.

```php
public CLICommander::__destruct() : mixed

```
Reset the terminal and closes open sockets


**Return Type:** *mixed*



[[go to top]](#clicommander)

---
### ArgumentPassed
Check whether an argument was passed to the PHP script

```php
public CLICommander::ArgumentPassed(string $argument) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `argument` | **string** | The argument to check |

**Return Type:** *bool*



[[go to top]](#clicommander)

---
### Bell
Ding the terminal bell

```php
public CLICommander::Bell() : void

```




[[go to top]](#clicommander)

---
### Clear
Clear the terminal and reset the cursor to 1,1

```php
public CLICommander::Clear() : void

```




[[go to top]](#clicommander)

---
### DisableAutoReset
Disable automatic resetting the terminal to default after writing output to the terminal

```php
public CLICommander::DisableAutoReset() : void

```
This causes changes in formatting to persist until a new format is set or
the reset method is called manually



[[go to top]](#clicommander)

---
### EnableAutoReset
Enable automatic resetting of the terminal to default after writing output to the terminal

```php
public CLICommander::EnableAutoReset() : void

```




[[go to top]](#clicommander)

---
### GetArguments
Get an array of the arguments passed and their associated values (if there are any)

```php
public CLICommander::GetArguments() : array

```
Any arguments passed to the script without a preceeding "-" or "--" will show up in
this array with numbered indexes.  All arguments passed with a preceeding "-" or "--"
will show up with named indexes

<code>
./myScript.php -vad --file myFile.php
<?php
print_r($cli->GetArguments());
?>
OUTPUT:
array(
	'v'	=>	1,
	'a'	=>	1,
	'd'	=>	1,
	'file'	=>	'myFile.php',
	0	=>	'myFile.php'
)
</code>


**Return Type:** *array*



[[go to top]](#clicommander)

---
### GetArgumentValue
Get the value of an argument passed to the script

```php
public CLICommander::GetArgumentValue(string $argument) : mixed

```
Returns the value of an argument passed to the php script or true of the
argument was passed but there was no associated value.  Returns false if
the argument was not passed.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `argument` | **string** | The argument to get the value of |

**Return Type:** *mixed*



[[go to top]](#clicommander)

---
### GetChar
Get a single character from input.

```php
public CLICommander::GetChar() : string

```
This method is not very reliable on
most PHP installations because it is a blocking call.  If bash is found
on the system, it will use bash to get a single character from the input,
otherwise this function will wait until the enter key has been pressed
and will return the first character the was entered prior to pressing enter


**Return Type:** *string*



[[go to top]](#clicommander)

---
### GetLine
Returns a line of text entered without the newline chacter

```php
public CLICommander::GetLine() : string

```



**Return Type:** *string*



[[go to top]](#clicommander)

---
### HasXtermSupport
Determine whether the current terminal has support for xterm colors

```php
public CLICommander::HasXtermSupport() : bool

```



**Return Type:** *bool*



[[go to top]](#clicommander)

---
### MaskedGetLine
Request input from the user, but hide the characters as they are entered

```php
public CLICommander::MaskedGetLine() : string

```
This is very useful for passwords


**Return Type:** *string*



[[go to top]](#clicommander)

---
### MaskedPrompt
Writes some text (i.e. a question) and waits for user input.

```php
public CLICommander::MaskedPrompt(string $text, string|int|array $fgColor = null, string|int $bgColor = null, string $style = null) : string

```
Returns the string entered by the user.  This is a masked prompt, so text is not
echoed as the user types characters.  Very useful for passwords.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | **string** | The text to display |
| `fgColor` | **string &#124; int &#124; array** | The color to use for the text displayed or a style array to use for all the formatting |
| `bgColor` | **string &#124; int** | The color to use for the background |
| `style` | **string** | The style to use for the text displayed |

**Return Type:** *string*



[[go to top]](#clicommander)

---
### Prompt
Writes some text (i.e. a question) and waits for user input.

```php
public CLICommander::Prompt(string $text, string|int|array $fgColor = null, string|int $bgColor = null, string $style = null) : string

```
Returns the string entered by the user.  Input is not masked.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | **string** | The text to display |
| `fgColor` | **string &#124; int &#124; array** | The color to use for the text displayed or a style array to use for all the formatting |
| `bgColor` | **string &#124; int** | The color to use for the background |
| `style` | **string** | The style to use for the text displayed |

**Return Type:** *string*



[[go to top]](#clicommander)

---
### Reset
Resets the terminal to the current default format

```php
public CLICommander::Reset(bool $return = false) : string|void

```
If requested, this method will return the format string that would have been
written to the output socket, rather than writing it.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `return` | **bool** | When true, just returns the escape sequence of the reset |

**Return Type:** *string|void*



[[go to top]](#clicommander)

---
### SetDefaultBackgroundColor
Changes the default background color for the session

```php
public CLICommander::SetDefaultBackgroundColor(string|int $bgColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bgColor` | **string &#124; int** | The background color to set as default |


[[go to top]](#clicommander)

---
### SetDefaultForegroundColor
Changes the default foreground color for the session

```php
public CLICommander::SetDefaultForegroundColor(string|int $fgColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `fgColor` | **string &#124; int** | The foreground color to set as default |


[[go to top]](#clicommander)

---
### SetDefaultStyle
Changes the default style for the session

```php
public CLICommander::SetDefaultStyle(string $style) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `style` | **string** | The style to set as default |


[[go to top]](#clicommander)

---
### SetTerminalTitle
Changes the terminal title for the session

```php
public CLICommander::SetTerminalTitle(string $title = "CLICommander Terminal") : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `title` | **string** | The title to set for this terminal |


[[go to top]](#clicommander)

---
### SetXY
Change the cursor position to a new x,y coordinate

```php
public CLICommander::SetXY(int $x = 1, int $y = 1) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **int** | The x coordinate to set the cursor to |
| `y` | **int** | The y coordinate to set the cursor to |


[[go to top]](#clicommander)

---
### Write
Write a string to the terminal with defined formatting

```php
public CLICommander::Write(string $text, string|int|array $fgColor = null, string|int $bgColor = null, string $style = null) : void

```
Please note that Write() does not append newline characters to the text entered.
If you need a newline character, use WriteLine()

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | **string** | The text to display |
| `fgColor` | **string &#124; int &#124; array** | The color to use for the text displayed or a style array to use for all the formatting |
| `bgColor` | **string &#124; int** | The color to use for the background |
| `style` | **string** | The style to use for the text displayed |


[[go to top]](#clicommander)

---
### WriteError
Write output to the error socket

```php
public CLICommander::WriteError(string $text = 'A fatal error has occured!') : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | **string** | The text to write to the error socket |


[[go to top]](#clicommander)

---
### WriteLine
Write a string to the terminal with defined formatting and auto append a newline character

```php
public CLICommander::WriteLine(string $text = '', string|int|array $fgColor = null, string|int $bgColor = null, string $style = null) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | **string** | The text to display |
| `fgColor` | **string &#124; int &#124; array** | The color to use for the text displayed or a style array to use for all the formatting |
| `bgColor` | **string &#124; int** | The color to use for the background |
| `style` | **string** | The style to use for the text displayed |


[[go to top]](#clicommander)

---
### WriteTemplate
Write output from a block of templated text.

```php
public CLICommander::WriteTemplate(string $text) : void

```
See the example for more information on using templates

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `text` | **string** | The text with template markup to display |


[[go to top]](#clicommander)

---


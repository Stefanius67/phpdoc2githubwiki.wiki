<a name="githubwikicreator"></a>
Full name:     **\SKien\GitHubWiki\GitHubWikiCreator**    

---

**Creator to build a github wiki class reference based on phpDoc comments
using phpDocumentor 3.**

<ul>
<li> Get all config values (cmdlineargs - config file - default value) </li>
<li> Check the configuration and the environment </li></ul>






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create instance and initialize CLI-commander property.|
| [build](#build) |Build the github wiki.|
| [displayVersion](#displayversion) |Only display current version.|
| [init](#init) |Initialize the creator.|
| [isValid](#isvalid) |Check the configuration and the environment.|

## Methods

### __construct
Create instance and initialize CLI-commander property.

```php
public GitHubWikiCreator::__construct(\lordgnu\CLICommander\CLICommander $oCli)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oCli` | **\lordgnu\CLICommander\CLICommander** |  |


[[go to top]](#githubwikicreator)

---
### build
Build the github wiki.

```php
public GitHubWikiCreator::build() : void

```
Steps to perform: <ul>
<li> sync local and remote repo <ul>
    <li> commit local changes made manually (and added images) </li>
    <li> pull current version from remote </li></ul></li>
<li> generate the wiki using phpDocumentor </li>
<li> commit and push generated wiki </li>
</ul>



[[go to top]](#githubwikicreator)

---
### displayVersion
Only display current version.

```php
public GitHubWikiCreator::displayVersion() : void

```




[[go to top]](#githubwikicreator)

---
### init
Initialize the creator.

```php
public GitHubWikiCreator::init() : void

```
Get all config values with following priority: <ol>
<li> command line arguments </li>
<li> specified config file </li>
<li> config githubwiki.xml in current working directory, if no config specified or
     the specified config did not exist </li>
<li> default values (if defined) </li></ol>



[[go to top]](#githubwikicreator)

---
### isValid
Check the configuration and the environment.

```php
public GitHubWikiCreator::isValid() : bool

```
To run the creator: <ul>
<li> the output path for the wiki must <ul>
    <li> be specified </li>
    <li> exist </li>
    <li> is a directory (not a file!) </li>
    <li> contain a git repository </ul></li>
<li> git must be installed </li>
<li> phpDocumentor <ul>
    <li>must be installed </li>
    <li>must be at least version 3 </li></ul></li>
</ul>


**Return Type:** *bool*



[[go to top]](#githubwikicreator)

---


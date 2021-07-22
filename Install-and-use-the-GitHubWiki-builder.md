> **It should be noted:**  
> When using the CLI GitHubWiki builder it is highly recommended to [Store or the github credentials](./Store-or-cache-the-github-credentials) to prevent the github access data from being queried interactively by the user during the creation process! 

## Install the builder
1. Download the latest version of the [githubwiki.phar](https://github.com/Stefanius67/phpdoc2githubwiki/releases/download/v1.0.0/githubwiki.phar)
2. Make the phar accessible from anywhere:
   - On a linux machine (suggested path for Ubuntu - other distributions may differ in the path):
     - Move the PHAR file to a system wide accessible directory (a directory contained in the system path - e.g. `/usr/local/bin`):  
       `sudo mv githubwiki.phar /usr/local/bin/githubwiki`
     - Ensure, the file is executable:  
       `sudo chmod +x githubwiki`
   - On a Windows machine:
     - Move the file to any decided folder.
     - Create the batch file `githubwiki.bat` in that folder with following content:
       ```bat
       @echo off
       php %~dp0githubwiki.phar %*  
       ```
     - [Add the folder to the system path](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10).
3. The builder is now available in the command line from anywhere in the system via `githubwiki [options]`.

## Using the builder
The builder can be executet from the root of your project by calling `githubwiki [options]`:
| Option               | Description |
|:---                  |:---  |
|`--config [path]`     | [Alternative configuration file](#alternative-configuration-file) |
|`--title [text]`      | [Title of the wiki](#title-of-the-wiki) |
|`--phpdoc [command]`  | [The command to launch phpDocumentor](#the-command-to-launch-phpDocumentor) |
|`--wiki [path]`       | [The path to the wik](#the-path-to-the-wiki) |
|`--help     -h`       | Display this help message |
|`--quiet    -q`       | Do not output any message |
|`--verbose  -v`       | More detailed output |

> **Note:**  
> All command line options can also be specified in [the configuration file](#the-configuration-file).  
> Command line arguments overwrite settings from the configuration file!

### Alternative configuration file
If no config file is specified, the builder searches for githubwiki.xmml in the current working directory. If 
that file dosn't exist, only command line arguments and default values are used.

### Title of the wiki
Specify the title that is used inside the generated class reference. If the title contain blanks you have to 
set it into double quotes.

### The command to launch phpDocumentor
If the `phpDocumentor.phar` was renamed [during the installation](./Install-phpDocumentor-3), this changed name 
must be set here.

(default value: `phpDocumentor.phar`)

### The path to the wiki
The path where the wiki is located. (see [Create a github wiki for your repository](./Create-a-github-wiki-for-your-repository)).
This path can be absolute or relative to the current working directory.

## The configuration file
Within the XML configuration file for the builder all options (including the configuration for phpDocumentor) can be specified.
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<githubwiki>
	<!-- Title of the wiki to create -->
    <title>Title of my wiki</title>

	<!-- some options for the builder -->
	<options>
		<quiet>false</quiet>
		<verbose>true</verbose>
		<debug>false</debug>
		<norun>false</norun>
	</options>
	
	<!-- general settings for phpDocumentor -->
	<phpdoc>
		<command>phpdoc30</command>
		<config>MyPhpDoc.xml</config>
		<template>Path-to-my-template</template>
	</phpdoc>

	<!-- path settings -->
    <paths>
        <output>Path-to-my-template</output>
        <cache>Path-to-create-cache</cache>
        <project>Path-to-the-project-files</project>
    </paths>
	
	<!-- source files to be scaned -->
	<source>
		<path>SKien/GitHubWiki</path>
		<path>SKien/Config</path>
		<path>lordgnu/CLICommander</path>
	</source>

	<!-- Content/scope of the wiki to be generated -->
	<visibilities>
		<visibility>public</visibility>
	</visibilities>            
	
	<!-- docblock tags to be ignored -->
	<ignore-tags>
		<ignore-tag>author</ignore-tag>
		<ignore-tag>version</ignore-tag>
		<ignore-tag>copyright</ignore-tag>
		<ignore-tag>codeCoverageIgnore</ignore-tag>
	</ignore-tags>
</githubwiki>
```


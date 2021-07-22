1. [Download the latest version](https://github.com/Stefanius67/phpdoc2githubwiki/archive/refs/tags/v1.0.0.zip) of 
   this repository and extract it to any folder on your system.
2. Copy the bash script `githubwiki` and the phpDocumentor config file `phpdoc.xml` from `bash` to the folder
   where you have cloned the wiki-repository (here: `<mypath>/phpdoc2githubwiki/wiki`)  
   **do NOT** the files to the root of the wiki-repository!
3. [Adapt the phpdoc.xml configuration file](#phpdocumentor-configuration).  
4. [Adapt the githubwiki bash script](#script-configuration).  


## phpDocumentor configuration

Th `phpdoc.xml` is the phpDocumentor configuration file to generate the documentation. 
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<phpdocumentor
        configVersion="3"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns="https://www.phpdoc.org"
        xsi:noNamespaceSchemaLocation="https://docs.phpdoc.org/latest/phpdoc.xsd">
        
    <!-- title of your wiki/package -->
    <title>Formgenerator</title>
    <paths>
        <!-- root of the wiki repository -->
        <output>./[Projectname].wiki</output>
        <cache>./cache</cache>
    </paths>
    <version number="latest">
        <api>
            <!-- all source files to scan -->
            <source dsn="[Base path to the project]">
				<path>[First File or directory to scan]</path>
				<path>[Second File or directory to scan]</path>
				<path>[...]</path>
				<path>[N-th File or directory to scan]</path>
            </source>
            
            <!-- 
                Setup the visibility level you want your documentation for 
                 - multiple levels can be specified
            -->
            <visibility>public</visibility>
            <!-- <visibility>api</visibility> -->
            <!-- <visibility>protected</visibility> -->
            <!-- <visibility>private</visibility> -->
            <!-- <visibility>internal</visibility> -->
            <!-- <visibility>hidden</visibility> -->
            
            <!-- 
                Setup the tags that shoud be ignored while scaning source code
                - multiple tags can be specified
            -->
            <ignore-tags>
                <ignore-tag>author</ignore-tag>
                <ignore-tag>version</ignore-tag>
                <ignore-tag>copyright</ignore-tag>
                <ignore-tag>codeCoverageIgnore</ignore-tag>
            </ignore-tags>
        </api>
    </version>
    <!-- the path to the template from the phpdoc2githubwiki repository -->
    <template name="[path-to-phpdoc2githubwiki-repository]/template"/>
</phpdocumentor>
```
It must be supplemented as follows:
1. `<title>`  
   The title for the wiki
2. `<paths><output>`  
   Replace [Projectname] with the name of your repository.
3. `<paths><cache>`  
   The setting for the cache directory can be retained. In this case, however, it is strongly 
   recommended to include this directory (/ wiki / cache /) in the .gitignore of the main 
   repository as well. Alternatively, a path outside of the repository can be specified here.
4. `<version><api><source>`  
   In the `<source>` tag you must specify the base path of the source code to scan with the `dsn` 
   attribute. This Path can be absolute (recommended) or relative to the directory, the config 
   file is located.
5. `<version><api><source><path>`  
   Inside of the `<source>` tag you can specify any number of `<path>` tags that contain
   either a directory or a filepath to catch all sourcefiles that should be scaned for
   the documentation. This entries are relative to the specified base path.
6. `<version><api><visibility>`  
   Multiple visibility levels can be specified, depending on the target group for which this 
   documentation is intended. 
7. `<version><api><ignore-tags>`  
   Any number of tags can be specified that should be ignored during scanning.
8. `<template>`  
   The full path to the template (path where you have extracted this repository followed
   by `/template`) have to be specified in the `name` attribute of this element.

A more detailed explanation of this xml based file can be found at 
[docs.phpdoc.org](https://docs.phpdoc.org/3.0/guide/references/configuration.html).  

## Script configuration

The bash script `githubwiki` can be used to build the wiki calling phpDocumentor and to 
publish the builded files on www.github.com using the git command line tools

To do so, there also have to been made some supplementations:
```bash
#!/bin/bash
# The command to call phpDocumentor 3 (see readme.md / wiki for more information)
phpdoccmd='[Name of the phpDocumentor command]'
# the path to the git wiki repository
wikidir='[path to the local git wiki repository]'

...
```
1. `phpdoccmd='[Name of the phpDocumentor command]'`  
   Specify the command to run the phpDocumentor. (See [Setup phpDocumentor 3](./Setup-phpDocumentor-3))
2. `wikidir='[path to the local git wiki repository]'`  
   The root directory of the wiki repository is required to call the Git command 
   line tools. This can be specified either relative to the current path or absolutely. 

### Usage of the script
The script can either be called with following parameter:
- `bash githubwiki -s` (or `-sync`) to sync the local repo with the remote bofore build
- `bash githubwiki -b` (or `-build`) build the wiki markdown using phpDocumentor
- `bash githubwiki -p` (or `-publish`) publish the wiki
- `bash githubwiki -a` (or `-all`) perform the sync, build and publish steps in one call

> **Important:**  
> A pull request is carried out before publishing, but if manual changes have been made 
> in the wiki direct on www.github.com since the last publication with the script, it 
> is advisable to use github desktop to synchronize the local repository and the wiki 
> repository in order to avoid problems when merging.

For more information about using the git command line tools can be found on 
**[getting started with git](https://docs.github.com/en/get-started/getting-started-with-git)**
and **[using git](https://docs.github.com/en/get-started/using-git)**

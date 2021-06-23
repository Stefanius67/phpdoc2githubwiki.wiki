1. Download the [ZIP](https://github.com/Stefanius67/phpdoc2githubwiki/archive/refs/heads/main.zip) of 
   this repository and extract it to any folder on your system.
2. Copy the bash script `githubwiki` and the phpDocumentor config file `githubwiki.xml` to the folder
   where you have cloned the wiki-repository (here: `<mypath>/phpdoc2githubwiki/wiki/phpdoc2githubwiki.wiki`)
3. Adapt the githubwiki.xml configuration file according to [this description](#phpdocumentor-configuration).  
4. Adapt the githubwiki bash script according to [this description](#script-configuration).  


## phpDocumentor configuration

This is the phpDocumentor configuration file to generate the documentation. 
The configuration file `githubwiki.xml` must be supplemented as follows:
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

1. `<title>`  
   The title for the wiki
2. `<paths><output>`  
   replace [Projectname] with the name of your repository.
3. `<paths><cache>`  
   the setting for the cache directory can be retained. In this case, however, it is strongly 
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
   The full path to the template from this repository have to be specified in the `name`
   attribute of this element.

A detailed explanation of this xml based file can be found at 
[docs.phpdoc.org](https://docs.phpdoc.org/3.0/guide/references/configuration.html).  

## Script configuration

The bash script `githubwiki` can be used to build the wiki (... it calls phpDocumentor) and to 
publish the builded files on www.github.com using the git command line tools

To do so, there also have to been made some supplementations:
```bash
#!/bin/bash
# The command to call phpDocumentor 3 (see readme.md / wiki for more information)
phpdoccmd='[Name of the phpDocumentor command]'
# the path to the git wiki repository
wikidir='[path to the local git wiki repository]'

if [ $1 = '-b' ] || [ $1 = '-build' ]; then
    echo Build github wiki
    $phpdoccmd run -c githubwiki.xml
fi

if [ $1 = '-p' ] || [ $1 = '-publish' ]; then
    echo commit all changes and push to wiki master
    curdir=$PWD
    cd $wikidir
    git pull origin master
    git add --all
    git commit -a -m "phpDoc build $(date)"
    git push origin master
    cd $curdir
fi
```


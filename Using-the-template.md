1. Download the [ZIP](https://github.com/Stefanius67/phpdoc2githubwiki/archive/refs/heads/main.zip) of 
   this repository and extract it to any folder on your system.
2. Copy the bash script `githubwiki` and the phpDocumentor config file `githubwiki.xml` to the folder
   where you have cloned the wiki-repository (here: `<mypath>/phpdoc2githubwiki/wiki/phpdoc2githubwiki.wiki`)
3. Adapt the githubwiki.xml configuration file according to [this description](#phpdocumentor-configuration).  
4. Adapt the githubwiki bash script according to [this description](#script-configuration).  


## phpDocumentor configuration

This is the phpDocumentor configuration file to generate the reference. A detailed explanation of
this xml based file can be found at [docs.phpdoc.org](https://docs.phpdoc.org/3.0/guide/references/configuration.html).
For a basic configuration, the template must be adapted or supplemented as follows:
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<phpdocumentor
        configVersion="3"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns="https://www.phpdoc.org"
        xsi:noNamespaceSchemaLocation="https://docs.phpdoc.org/latest/phpdoc.xsd">
    <paths>
        <output>./[Projectname].wiki</output>
        <cache>./cache</cache>
    </paths>
    <version number="latest">
        <api>
            <source dsn="[Base path to the project]">
                <path>[First File or directory to scan]</path>
                <path>[Second File or directory to scan]</path>
                <path>[...]</path>
                <path>[N-th File or directory to scan]</path>
            </source>
        </api>
    </version>
</phpdocumentor>
```

1. `<paths><output>`  
   replace [Projectname] with the name of your repository.
2. `<paths><cache>`  
   the setting for the cache directory can be retained. In this case, however, it is strongly 
   recommended to include this directory (/ wiki / cache /) in the .gitignore of the main 
   repository as well. Alternatively, a path outside of the repository can be specified here.
3. `<version><api><source>`  
   In the `<source>` tag you must specify the base path of the source code to scan with the `dsn` 
   attribute. This Path can be absolute (recommended) or relative to the directory, the config 
   file is located.
4. `<version><api><source><path>`  
   Inside of the `<source>` tag you can specify any number of `<path>` tags that contain
   either a directory or a filepath to catch all sourcefiles that should be scaned for
   the documentation. This entries are relative to the specified base path.

## Script configuration

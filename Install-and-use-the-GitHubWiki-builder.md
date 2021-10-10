> **Note:**  
> When using the CLI GitHubWiki builder it is highly recommended to [Store or cache the github credentials](./Store-or-cache-the-github-credentials) to prevent the github access data from being queried interactively by the user during the creation process! 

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
    </options>
    
    <!-- general settings for phpDocumentor -->
    <phpdoc>
        <command>phpdoc30</command>
        <config>MyPhpDoc.xml</config>
        <template>Path-to-my-template</template>
    </phpdoc>

    <!-- path settings -->
    <paths>
        <output>Path-to-my-wiki</output>
        <cache>Path-to-create-cache</cache>
        <project>Path-to-the-project-files</project>
    </paths>
    
    <!-- source files to be scaned -->
    <source>
        <path>[First File or directory to scan]</path>
        <path>[Second File or directory to scan]</path>
        <path>[...]</path>
        <path>[n-th File or directory to scan]</path>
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

### Title of the wiki
Specify the title that is used inside the generated class reference. If the title is specified in the
command line and contain blanks you have to set it into double quotes.

### General settings for phpDocumentor

#### The command to launch phpDocumentor
If the `phpDocumentor.phar` was renamed [during the installation](./Install-phpDocumentor-3), this changed name 
must be set here.

(default value: `phpDocumentor.phar`)

#### External phpDocumentor configuration
In normal use (config is empty or missing), the builder creates a configuration file for the phpDocumentor 
based on its own configuration settings in the cache path. If special settings are required for the 
phpDocumentor, an external file can be specified here, which will be used instead of the automatically 
generated file. All further information on the project source files to scan, the visibility and the tags 
to be ignored that are specified in the configuration for the builder are thus ignored!

The value can contain any path absolute or relative to the working directory.

#### External phpDocumentor template
In normal use (this setting is empty or missing), the builder creates the latest template in the cache path. 
If you have made some modifications to this template an external can be specified here. The path can be 
absolute or relative to the working directory.

### Path settings

#### The path to the wiki
The path where the wiki is located. (see [Create a github wiki for your repository](./Create-a-github-wiki-for-your-repository)).
This path can be absolute or relative to the current working directory.

#### Cache path
Both phpDocumentor and the GitHubWiki builder create some temporary files wherefore a path must be specified. 
Default value is 'cache' in the current working directory. If the folder doesn't exist, the builder try to create it.

> **Keep in mind:**  
> If this path is located inside your project directory, don't forget to add it to your `.gitignore` file!

#### Project path
The base path where all PHP source files to scan are located. If the builder is run from the root of your 
project just leave this path empty!

The following information in the `source` section relates to this path. 

### Source files to be scaned
Any number of directories or files either with absolute path information or relative to the 
[project path](#project-path). This list is passed to the phpDocumentor. If an 
[external configuration file](#external-phpdocumentor-configuration) was specified for the phpDocumentor, 
these settings will be ignored! 

### Content/scope of the wiki to be generated
In this section you can control which phpDoc elements should be included in the wiki. This generally 
depends on the target group the wiki is aimed at.

For users of the project the settings `public` and/or `api` are most useful, is it aimed to other 
programmers, it usually make sense to in addition to include `protected` or further levels (`private`, `internal`, `hidden`).

### Docblock tags to be ignored
Speccify the docBlock tags that should be ignored. This can be any number of tags.

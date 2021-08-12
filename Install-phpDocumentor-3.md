The template needs **[phpDocumentor Version 3](https://docs.phpdoc.org/3.0/)**, which has been completly 
redesigned and now uses the [TWIG template engine](https://twig.symfony.com/). This engine allows 
users to write their own templates much easier than the version(s) before.

## Install the version
1. Download `phpDocumentor.phar` file from https://github.com/phpDocumentor/phpDocumentor/releases/tag/v3.0.0.
(scroll to the end of the section and open the 'assets'). A newer version may can be used but isn't tested with 
this template so far.
2. Make the phar accessible from anywhere:
   - On a linux machine (suggested path for Ubuntu - other distributions may differ in the path):  
     - Move the PHAR file to a system wide accessible directory (a directory contained in the system path - e.g. `/usr/local/bin`):  
       `sudo mv phpDocumentor.phar /usr/local/bin/phpDocumentor`
     - Ensure, the file is executable:  
       `sudo chmod +x phpDocumentor`
     - If necessary, you can rename the file in order to shorten the call or to be able to run different versions on the same machine (e.g. phpdoc30). 
   - On a windows machine:  
     - Move the file to any decided folder.
     - Create the batch file `phpDocumentor.bat` in that folder with following content:
       ```bat
       @echo off
       php %~dp0phpDocumentor.phar %*  
       ```
     - [Add the folder to the system path](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10).
3. Now you should be able to call the phpDocumentor from any directory on your system.
   

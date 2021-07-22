> **It should be noted:**  
> When using the CLI GitHubWiki builder it is highly recommended to [Store or the github credentials](./Store-or-cache-the-github-credentials) to prevent the github access data from being queried interactively by the user during the creation process! 

**The use of the PHAR requires PHP CLI to be installed and configured correctly on the system.**

## Install the builder
1. Download the latest version of the [githubwiki.phar](https://github.com/Stefanius67/phpdoc2githubwiki/releases/download/v1.0.0/githubwiki.phar)
2. Make the phar accessible from anywhere:
   - on a linux machine (suggested path for Ubuntu - other distributions may differ in the path):
     - Move the PHAR file to a system wide accessible directory (a directory contained in the system path - e.g. `/usr/local/bin`):  
       `sudo mv githubwiki.phar /usr/local/bin/githubwiki`
     - Ensure, the file is executable:  
       `sudo chmod +x githubwiki`
   - on a Windows machine:
     - Move the file to any decided folder.
     - Create the batch file `githubwiki.bat` in that folder with following content:
       ```bat
       @echo off
       php %~dp0githubwiki.phar %*  
       ```
     - [Add the folder to the system path](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10).
3. The builder is now available in the commandline from anywhere in the system via `githubwiki [options]`.

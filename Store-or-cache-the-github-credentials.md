When using the builder or the script to publish the wiki, Git will need the GitHub credentials from the user in order to perform the **push** operation. 

> **Important:**  
> For security reasons, GitHub is deprecating the username and password authentication method in November 2020. [Read more from GitHub about deprecating password authentication](https://developer.github.com/changes/2020-02-14-deprecating-password-auth/).

Since the login with access token in the command line is very cumbersome (the token is a long complex string of characters ...) I recommend using the ['Git-Credential-Manager-Core'](https://github.com/microsoft/Git-Credential-Manager-Core) component to log in simplify. 

## On windows systems
[Download the lates version  from here](https://github.com/microsoft/Git-Credential-Manager-Core/releases/latest) and just install it. You will be asked once to login (you can do this using the webbrowser and your 'normal' login credentials or directly using your username and your access token).

## On Linux systems
[Download the gcmcore-linux_amd64.x.x.xxxx.deb from here](https://github.com/microsoft/Git-Credential-Manager-Core/releases/latest) and execute following commands from the directory the file is located:
```bat
sudo apt install ./<filename>.deb
git-credential-manager-core configure
git config --global credential.credentialStore cache
```
When calling a git command that requires a login, the GitHub login is requested by the Credential Manager. Here, too, you can choose between the two variants (via the web browser or using an access token).

The third line instructs the Credential Manager to temporarily store the access data in the gib internal cache. After the set time (default 900 sec.) has elapsed, the cache is cleared automatically and you have to log in again.
To change the timeout use (XXX: seconds for the timeout):
```bat
git config --global credential.cacheOptions --timeout XXX
```
Alternatively, the credentials can be saved permanently if the option `plaintext` is selected instead of` cache`
```bat
git config --global credential.credentialStore plaintext
```
Since the access data is stored as readable text on the system with this method, everyone should decide for themselves whether they want this or not (this should primarily depend on who has access to the system ...)

[List of possible memory types under Linux and more detailed explanations.](https://github.com/microsoft/Git-Credential-Manager-Core/blob/main/docs/linuxcredstores.md)

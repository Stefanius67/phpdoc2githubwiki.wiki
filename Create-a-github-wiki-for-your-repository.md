Open the repository you want to create a wiki for on https://github.com and navigate to the wiki page:

![wiki1](./images/createwiki1.png)

To set up the wiki we have to create the first page inside our repository:

![wiki2](./images/createwiki2.png)

A github wiki for a repository is nothing other than a special repository that can be accessed with desktop tools as well. The name of this repository 
corresponds to the name of the main repository with the extension `.wiki`
```
Repository: https://github.com/Stefanius67/phpdoc2githubwiki
Wiki:       https://github.com/Stefanius67/phpdoc2githubwiki.wiki
```
Unfortunately, the current ***github desktop app*** comes up with the error *'Sorry, I can't find any repository matching ...'* when trying to clone a github wiki. So we have to clone it from the command line:

1. create a subdirectory 'wiki' (or any other prefered name...) on your local machine
    ```bat
    mkdir wiki
    ```
2. If this directory is inside the local path of the repository, the wiki is for, **don't forget** to add the created wiki-repository directory (here 
   `<mypath>/phpdoc2githubwiki/wiki/phpdoc2githubwiki.wiki`) to the .gitignore file.
3. change to the directory
    ```bat
    cd wiki
    ```
4. clone the wiki with following command: 
    ```bat
    git clone https://github.com/Stefanius67/phpdoc2githubwiki.wiki`
    ```
    
After cloned it once, we can open the ***github desktop app*** and add the repository with `File - add local repository`. From now we can perform any operations (fetch, commit, pull, push,...) within the App.

> **github desktop app**  
> - A description, how to install on linux can be found on [https://meshworld.in](https://meshworld.in/install-github-desktop-on-ubuntu-20-04-or-ubuntu-based-distributions)
> - For windows or MacOS the download can be found at [https://docs.github.com](https://docs.github.com/en/desktop/installing-and-configuring-github-desktop/installing-and-authenticating-to-github-desktop/installing-github-desktop)

## The structure of a github wiki

Although github-wiki supports other formats, I will only deal with the Markdwon format at this point, as this format is generated with the template presented here. 

All pages displayed in the wiki are located in the root of the wiki-repository!

> **Note:**  
> Although github-wiki also finds documents in subdirectories, it is not recommended to work with a directory structure because github-wiki resolves internal links both within the documents and in the sidebar directly to the root directory. In addition, documents with the same name in different folders are always brought to the first document found (also in the 'Pages' list)

the file name of a document is also the heading of the respective page, whereby spaces in the title are represented by '-' characters in the file name and the file-extension is supressed.  

A wiki can contain three special files:
1. `Home.md`:  the Starting Page of the wiki.  
   This is the page created, when setup a wiki. 
2. `_Sidebar.md`: a user defined sidebar.  
   Can be created manualy in the wiki-repository or from the wiki page on https://github.com: (`[+ Add a custom sidebar]` on the right of the wiki-page.
3. `_Footer.md`: a user defined footer.  
   Can be created manualy in the wiki-repository or from the wiki page on https://github.com: (`[+ Add a custom footer]` on the bottom of the wiki-page.

All files in the root directory of the wiki repository in a supported format are listed in alphabetical order in the * Pages * area to the right of the text area. As soon as a user-specific sidebar has been defined, the *Pages* pane is collapsed by default. 

## References inside the wiki

To build a references inside a document to another page in the wiki just use the title of that page ('-' instead of spaces but **don't use** any extension):
To create a Link to the page with the title *'A Special description'*:
```markdown
[A Special description](./A-Special-description)
```
will output a link with the text *'A Special description'* and the href `A-Special-description.md`. This referencing can also be used in the `_Sidebar.md`.

### Reference to an anchor
The github Markdown parser automatically creates an anchor for each heading (independent from the level) consists of the header text in lowercase where spaces replaced by a '-' sign. Thus, it is possible to insert a link to a header in the same document like following:
```markdown
[Header on the same page](#header-on-the-same-page)
```
This will result in a link to the header 'Header on the same page' in the current Document.

The same mechanism works to link to an anchor on another page of the wiki:
```markdown
[Header on the other page](./The-other-page#header-on-the-other-page)
```
Note that the file extension must also be omitted here!

> **Keep always in mind:**  
> Changing the title of a wiki page or a heading within a page can lead to broken links, 
> but unfortunately there is no automatic method to search the wiki for broken links. 

## Embedding of graphics in a wiki page

In principle, graphics from any absolute source can be included, but it is more 
interesting to include graphics that are part of the documentation.

Best praactice to do so will be, to create any subfolder (e.g. 'images') inside 
of the wiki-repository and put all images in this location.
The associated markdown should then look like this:
```markdown
![image1](./images/MyFirstImage.png)
```

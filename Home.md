### Guided by the motto of phpDocumentor

> ***'Because code and documentation are meant to be together'***

github goes one step further with its wiki concept and gives developers the ability to manage code and documentation at one central location. Based on easily editable formats (among others, Markdown), it offers a platform to create clear documentation with simple means.

To support this approach and to automate it where it is possible (and also makes sense) this package containing following parts:
- aa template for phpDocumentor 3 that can be used to generate the class reference for a project as github -wiki conform markdown files..
- a PHP CLI script that covers all steps to build and publish the wiki using this template (also available as PHAR).
- bash scripts (In the case, for any reason, you want to complete the required steps separately...)
  - to make the needed calls to phpDocumentor
  - to perform git actions to the underlaying repository

When a Github wiki is used in conjunction with phpDocumentor, you can write manual documentation that cannot be generated from source code (e.g. a description of a configuration file, a tutorial, a more detailed explanation of an example, and much more) and to combine this with little effort with the technical reference that was created with the help of phpDocumentor. 

In this way, detailed and complete documentation can be managed and made available in a common location with the automatically generated class reference. 

> **Note:**  
> Both phpDocumentor and the GitHubWiki builder require a correctly installed and configured PHP CLI environment. 

An extensive example for such a combined wiki can be found at the project
[FormGenerator](https://github.com/Stefanius67/Formgenerator/wiki) repository.


**[&gt;&gt; continue with 'Create a wiki'](./Create-a-github-wiki-for-your-repository)**
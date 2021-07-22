### Guided by the motto of phpDocumentor

> ***'Because code and documentation are meant to be together'***

github goes one step further with its wiki and provides code and documentation 
to keep at one central location. It gives the possibility of creating a clear 
documentation with simple means.

To support this approach and to automate it where it is possible (and also makes sense) this package containing following parts:
- a template for phpDocumentor 3 that can be used to generate the class reference for a project as markdown files in the format, a github wiki  (...such as this one) use it.
- a PHP CLI script that covers all steps to build and publish the wiki using this template (also available as PHAR).
- bash scripts (In the case, for any reason, you want to complete the required steps separately...)
  - to make the needed calls to phpDocumentor
  - to perform git actions to the underlaying repository

When a Github wiki is used in conjunction with phpDocumentor, you can write manual 
documentation that cannot be generated from source code (e.g. a description of a 
configuration file, a tutorial, a more detailed explanation of an example, and 
much more) and to combine this with little effort with the technical reference 
that was created with the help of phpDocumentor. 

In this way, detailed and complete documentation can be managed and made available 
at a common location.

An extensive example for such a combined wiki can be found at 
[FormGenerator](https://github.com/Stefanius67/Formgenerator/wiki) repository.

> **Note:**  
> Both phpDocumentor and the GitHubWiki builder require a correctly installed and configured PHP CLI environment. 


* continue with **[Create a wiki](./Create-a-github-wiki-for-your-repository)**
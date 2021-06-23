Here are some additional hints to help you create, edit and maintain your wiki.

## Files created by phpDocumentor
As already explained under 
['The structure of a github wiki'](./Create-a-github-wiki-for-your-repository#the-structure-of-a-github-wiki), 
all wiki pages should be located in the root of the repository. In accordance with 
this specification, all files that are created using this template are placed there.

**The following files are created:**
- `Class--Reference.md`  
  The Overview page for the class reference. It contains the overview of all classes, 
  traits and interfaces with the respective short description broken down according 
  to the existing namespaces.
- `Class--Reference-Sidebar.md`  
  A template containing a short version of the overview that can be used in the custom
  sidebar of your wiki.  
  The _Sidebar.md file is deliberately not created, as it may already contain manual 
  extensions to possibly existing, supplementary wiki pages.   
  (see [Create a custom sidebar](#create-a-custom-sidebar) for more information)
- `Class-*.md`, `Trait-*.md`, `Interface-*.md`  
  For each class, trait and interface a document is created with its own name and the 
  corresponding prefix. Within a wiki, a class with the same name must not appear in 
  different namespaces, as these would overwrite each other (the namespace is not part 
  of the file name).
- `_Footer.md`  
  The custom footer. If you have defined a own custom footer, you can prevent the generation 
  of this file by deleting ... **TODO**

> **Recommendation:**  
> To avoid confusion or overlap between automatically generated and manually generated pages, 
> do not manually create a page with a title that begins with "Class ", "Trait ", or "Interface ". 

## Create a custom sidebar
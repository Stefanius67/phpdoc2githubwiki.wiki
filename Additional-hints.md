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
In order to be able to navigate comfortably and clearly within the wiki, it is advisable 
to create a custom sidebar. In contrast to the standard 'Pages' pane at the top right (in 
which all pages are listed alphabetically), a custom sidebar allows you to determine the 
structure, order and content yourself. To avoid overwriting an existing sidebar, only a 
template (`Class--Reference-Sidebar.md`) is created that contains the overview in a nested 
list. To use this, the part you want can simply be copied from the template file to the 
`_Sidebar.md` file (Or just rename the template, if no custom sidebar has been created so far).

Any links to other pages (or to certain anchors there) can be inserted in the manually created 
part of the sidebar. See 
[References inside the wiki](./Create-a-github-wiki-for-your-repository#references-inside-the-wiki) 
for more information.

## Images from the source code docBlock
A description can often be made much more understandable or clearer by adding an image.

As an extension of the phpDoc standard, this template supports the insertion of images
within a class docBlock using an custom tag.
```php
/**
 * This is the summary of myClass.
 *
 * Followed by a more detailed description
 * of multiple lines...
 *
 * @SKienImage myClassImage.png
 */
class myClass
{
}
```
Using the tag `@SkienImage` followed by the filename (without directory) will insert
the specified image after the class description. The image must be in the subdirectory 
`images` of the wiki repository.

(see [Embedding of graphics in a wiki-page](./Create-a-github-wiki-for-your-repository#embedding-of-graphics-in-a-wiki-page))

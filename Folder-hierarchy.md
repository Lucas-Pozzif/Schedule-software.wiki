Letting the code grow without any boundaries could lead to some bad organization problems, because of this a nomenclature and hierarchy of folders turned out to be a good decision.

# Nomenclature
## Folders

the name of the folders need to be on lower case and using hyphen for spacing (no camelCase is allowed)

### First level

the first level of folders will be divided in 6 specific folders:

* assets - all the images and files that are image-like (.png .jpeg .svg)
* components - components that appear in more than one page
* data - all database related files, the backend code must be here as well
* functions - functions that appear in more than one page
* pages - the pages that the user will see, it will keep all the variables
* styles - the global styles, that will be used in multiple pages (if not in all of them) at the same time

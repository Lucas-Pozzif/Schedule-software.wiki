Letting the code grow without any boundaries could lead to some bad organization problems, because of this a nomenclature and hierarchy of folders turned out to be a good decision.

# Folder nomenclature

the name of the folders need to be on lower case, using hyphen for spacing (no camelCase is allowed) and, if possible, using the plural

## First level

The first level of folders will be divided in 6 specific folders:

* assets - all the images and files that are image-like (.png .jpeg .svg) that do not worth to become a cloud file
* components - components that appear in more than one page
* data - all database related files, the backend code must be here as well
* functions - functions that appear in more than one page
* pages - the pages that the user will see, it will keep all the variables
* styles - the global styles, that will be used in multiple pages (if not in all of them) at the same time

### Assets

All the images and files that are image-like (.png .jpeg .svg) that do not worth to become a cloud file

If a file is too big, or will possible be changed, then it will fit better on the database. So if it is possible, try to upload everything that is not an icon

The assets folder will be subdivided in some smaller folders, based on its uses and formats:

* logos - all the logo versions and colors, regardless of the file format (if possible, upload these to the database)
* icons - all the icons that will be used, if they have a license, add the name of the file and the following license after it (check license file)
* animations - small videos that stands for transition related things

### Components

Components that appear in more than one page

The components are the most essencial part of a website or app, and also de biggest.

There are two main reasons for creating this folder:
* Keep the site/app consistent, since reused components looks identical all the time
* Facilitate possible changes and optimizations, the code will get more organized if it is smaller

Because of this the components folder exists, and it also have its own subfolders but this is beyond this wiki explanations, since every case is different. But we can have some general rules:

* Every component must have a folder for individual organization. the main file is inside the first level folder, but specific parts of the code, as header or sidebar for example will need to have its individual folders that will be organized the same way as it is
* The code functions will go above the main function on the main file, functions inside specific parts of the code, as header or sidebar can be used but must be avoided
* it should be no functions declared inside the main function. this structure is forbidden
* if a anonymous function has more than one single line, it must be converted into a real function
* the main function must return a defined code, and there must be no conditions or javascript methods on it, but other functions are allowed to use this structure.

wrong:
```
return(
   <div>
      {
         //this is not allowed, the list.map() should be a separated element
         list.map((item)=>{
            return (<p> {item} </p>)
         }
      }
   </div>
)
```

correct:
```
return(
   <div>
      <ItemList list={list} />
   </div>
)
```

***

Folder structure example
- components
   - buttons
      - item-button
         - header
            - item-button-header.css
            - item-button-header.jsx > The header name is `IBHeader `(check component naming for more information)
         - footer
            - item-button-header.css
            - item-button-footer.jsx > The footer name is `IBFooter`
         - item-button.css
         - item-button.jsx > The item button name is `ItemButton`

### Data

All database related files, the backend code must be here as well

not decided yet

### Functions

functions that appear in more than one page
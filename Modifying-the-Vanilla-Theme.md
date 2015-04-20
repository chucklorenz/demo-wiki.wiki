### Overview

In Adapt themes are plug-ins. To add and deploy a new theme, you create a zip file that includes all the files required by an Adapt plug-in, and upload it to the authoring tool using Plugin Management. Once uploaded, you can select and apply your new theme. 

While there are a variety of ways to create a theme, perhaps the most straightforward method is to modify the bundled Vanilla theme as outlined below.

### Creating a New Theme  

#### 1. Make a copy of Vanilla.  
In a typical installation of the authoring tool, the root folder of Vanilla can be found at this location:  
`adapt_authoring\adapt_framework\src\theme\adapt-contrib-vanilla`  
Copy the adapt-contrib-vanilla folder to another convenient location. Change the name of the folder to reflect your new theme. Two files must be updated: bower.json and package.json. At a minimum, the displayName (bower.json) and the name (package.json) must be changed to reflect your theme. However, it is a good time to update as much of these files as you can (e.g., "version": "0.0.1"). More about this below in [Updating Your Theme](#Updating Your Theme).  
#### 2. Make your changes.  
Adapt uses the [Less CSS preprocessor](http://lesscss.org/). One of the big advantages is that Less allows us to use variables within CSS. You don't have to install it, but you have to work in it. When you publish your course, the `.less` files will be processed and converted into `.css` files.  

The `.less` files are located in the less folder. The files names make it easy to locate style rules that you want to change. Several files deserve comments. The variables in *variables.less* are referenced by many of the other files. The file is worth reviewing before undertaking your modifications. *theme.less* provides a home for bespoke classes that might extend the use of your theme. *icons.less* identifies the [font icons](https://icomoon.io/#docs) located in `fonts/vanilla.eot`, etc. , save everything and zip up the folder.  (where different elements reside in files) icons refer to the icons in the font (fonts/vanilla.eot)
#### 3. Use Plugin Management > Upload Plugins menu option to upload this zip file.  
#### 4. If your new theme has uploaded successfully go to your course and select your new menu from Menu Picker when editing.  
#### 5. Hit Preview/Publish.  

### Updating Your Theme  
The version needs to be updated
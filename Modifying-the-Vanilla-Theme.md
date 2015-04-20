### Overview

In Adapt themes are plug-ins. To add and deploy a new theme, you create a zip file that includes all the files required by an Adapt plug-in, and upload it to the authoring tool using Plugin Management. Once uploaded, you can select and apply your new theme. 

While there are a variety of ways to create a theme, perhaps the most straightforward method is to modify the bundled Vanilla theme as outlined below.

### Creating a New Theme  

#### 1. Make a copy of Vanilla.  
In a typical installation of the authoring tool, the root folder of Vanilla can be found at this location:  
`adapt_authoring\adapt_framework\src\theme\adapt-contrib-vanilla`  
Copy the adapt-contrib-vanilla folder to another convenient location. Change the name of the folder to reflect your new theme. Two files must be updated: bower.json and package.json. At a minimum, the displayName (bower.json) and the name (package.json) must be changed to reflect your theme. However, it is a good time to update as much of these files as you can (e.g., "version": "0.0.1"). More about this below in [Updating Your Theme](#Updating Your Theme).
2. Make your LESS variable change, save everything and zip up the folder.  (where different elements reside in files)
3. Use Plugin Management > Upload Plugins menu option to upload this zip file.  
4. If your new theme has uploaded successfully go to your course and select your new menu from Menu Picker when editing.  
5. Hit Preview/Publish.  

### Updating Your Theme  
The version needs to be updated
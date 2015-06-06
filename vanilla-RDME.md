# adapt-contrib-vanilla  

**Vanilla** is a *theme* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
It provides specific values to styles, including colors, padding, margins, and assets such as fonts and background images.

[Visit the **Vanilla** Wiki](vanilla-wiki) for more information about its functionality and for explanations of key properties. 

<img src="" alt="Vanilla in action">

##Installation

As Adapt's *[core theme](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#theme),* **Vanilla** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Vanilla** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-vanilla`

    Alternatively, this component can also be installed by adding the following line of code to the adapt.json file:  
    `"adapt-contrib-vanilla": "*"`  
    Then running the command:  
    `adapt install`  
    (This second method will reinstall all plug-ins listed in adapt.json.)  

* If **Vanilla** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).

## Settings overview

Unlike most Adapt plug-ins, the **Vanilla** theme has no attributes that are configured in the course JSON files.  

Visit the [**Vanilla** wiki](vanilla/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki).  

## Structure  

As with any Adapt compatible theme, the structure of the theme is as follows:

| Folder/File   | Purpose|
| ------------- |:-------------|
| theme.json    | _Pixel values for_ `screenSize`(`small`, `medium`, and `large`)|
| selection.json| _File used for selecting icons at [IcoMoon.io](https://icomoon.io/)_ |
| assets        | _Holds any static assets (for example: images, etc.)_|
| fonts         | _Any fonts which might be referenced in the associated .less files_      |   
| js            | _JavaScript/JQuery files on which the theme depends go here_      |
| less          | _Location for any [LESS](http://lesscss.org/) based CSS files_ |
| less/variables.less| _dfdasd_   |
| templates     | _Location for any snippets of pre-defined HTML templates (see below)_ |


## Templates  

Adapt themes support customisation for the rendering of various Adapt elements via the following [Handlebars](http://handlebarsjs.com/) templates.  Note that the filenames match the templates to which they refer:
* article.hbs
* block.hbs
* loading.hbs 
* navigation.hbs
* page.hbs  

## Limitations
 
No known limitations.  


## Browser spec

This theme has been tested to the standard Adapt browser specification.

----------------------------
**Version number:**  2.0  
**Framework versions:**  2.0     
**Author / maintainer:** Adapt Core Team  
**Accessibility support:** WAI AA   
**RTL support:** yes  
**Cross-platform coverage:** Chrome, Chrome for Android, Firefox (ESR + latest version), IE 11, IE10, IE9, IE8, IE Mobile 11, iPhone (iOS 7+8), Safari iPad (iOS 7+8), Safari 8, Opera    

# adapt-contrib-vanilla  

**Vanilla** is a *theme* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
It provides specific values to styles, including colors, padding, margins, and assets such as fonts and background images.

[Visit the **Vanilla** Wiki](vanilla-wiki) for more information about its functionality and for explanations of key properties. 

<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/vanilla02.jpg" alt="sample colors from the vanilla theme">

##Installation

As Adapt's *[core theme](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#theme),* **Vanilla** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Vanilla** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-vanilla`

    Alternatively, this component can also be installed by adding the following line of code to the *adapt.json* file:  
    `"adapt-contrib-vanilla": "*"`  
    Then running the command:  
    `adapt install`  
    (This second method will reinstall all plug-ins listed in *adapt.json*.)  

* If **Vanilla** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).  

##Uninstallation  
The Adapt framework does not allow the installation of more than one theme at a time. In order to replace **Vanilla** it must be uninstalled. With the root of your framework installation as your current working directory, run the following command:  
`adapt uninstall adapt-contrib-vanilla`  

## Settings overview

Unlike most Adapt plug-ins, the **Vanilla** theme has no attributes that are configured in the course JSON files.  

Visit the [**Vanilla** wiki](vanilla/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki).  

## Structure  

| Folder/File         | Description  |
| :-------------      |:-------------|
| theme.json          | _Pixel values for_ `screenSize`(`small`, `medium`, and `large`)|
| selection.json      | _File used for selecting icons at [IcoMoon.io](https://icomoon.io/) that are packaged in fonts/vanilla.*_ |
| assets              | _Holds any static assets (for example: images, loading gif, etc.)_|
| fonts/vanilla.*     | _Icon font referenced in the associated *.less* files_      |   
| js                  | _JavaScript file on which the theme depends_      |
| less                | _Location of any [LESS](http://lesscss.org/) based CSS files_ |
| less/variables.less | _Significant values that are referenced in the associated *.less* files_   |
| less/theme.less     | _Bespoke styles for the articles_   |
| templates           | _Location of pre-defined HTML templates_ |
| templates/partials  | _Location of pre-defined HTML templates required by other templates, specifically buttons.hbs and component.hbs_ |  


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

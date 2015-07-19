#adapt-contrib-vanilla

**Vanilla** is a *theme* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  

<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/vanilla01.jpg" alt="sample colors from the vanilla theme">  

Link to [Usage and Tips](https://github.com/chucklorenz/demo-wiki/wiki/vanilla-usage)

##Installation

As Adapt's *[core theme](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#components),* **Vanilla** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Vanilla** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-vanilla`

* If **Vanilla** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).  

##Uninstallation  
The Adapt framework and authoring tool do not allow the installation of more than one theme at a time. In order to replace **Vanilla**, it must be uninstalled.   
* To uninstall **Vanilla** from the Adapt authoring tool, use the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).   

* To uninstall **Vanilla** when working with the framework standalone, make the root of your framework installation your current working directory and run the following command:  
`adapt uninstall adapt-contrib-vanilla`  

 

<div float align=right><a href="#top">Back to Top</a></div>


## Settings overview

Unlike most Adapt plug-ins, the **Vanilla** theme has no attributes that are required to be configured in the course JSON files. There is, however, an option to alter the background color of blocks as desired. Configure the attributes highlighted below in *blocks.json*. These attributes are properly formatted as JSON in [*example.json*](https://github.com/adaptlearning/adapt-contrib-vanilla/blob/master/example.json).

The relationship between **Vanilla's** properties and the way they are presented in the authoring tool’s interface is governed by [properties.schema](https://github.com/adaptlearning/adapt-contrib-vanilla/blob/develop/properties.schema).  

[To Do: Translate the following attributes to the labels used within the authoring tool.]
#### **blocks.json**
**_theme** (object): The theme attributes group contains attributes that override those set in **Vanilla**. These include **_backgroundColor**, **_minimumHeights**, and **_isDividerBlock**.

>**_backgroundColor** (string): This value is the name of a color variable that has been defined in  *less/colors.less*. Omit the initial `@` that is a part of the variable declaration. For example, an acceptable value is `"background-color-inverted"`.  

>**_minimumHeights** (object): The minimum heights attribute group specifies the minimum height of the block at different device widths (`_large`, `_medium`, and `_small`).   

>>**_large** (number): This value specifies the CSS minimum height when `Adapt.device.screenSize'` evaluates to `"_large"`.  
        
>>**_medium** (number): This value specifies the CSS minimum height when `Adapt.device.screenSize'` evaluates to `"_medium"`.   
        
>>**_small** (number): This value specifies the CSS minimum height when `Adapt.device.screenSize'` evaluates to `"_small"`.   
 
>**_isDividerBlock** (boolean): - Determines whether the CSS class `divider-block` *(less/src/theme-extras.less)* will be applied. Acceptable values are `true` and `false`.


Further settings for this component are:

*more blah blah*  
 
<div float align=right><a href="#top">Back to Top</a></div>


##Usage  

###Misc:    

####Loading####
less/theme.less, templates/loading.hbs, assets/ajax-loader.gif  

####Fonts####
less/variables.less, less/fonts.less, 

####Icons####
less/variables.less, selection.json, fonts/vanilla.*

##Limitations
 
No known limitations. 
<div float align=right><a href="#top">Back to Top</a></div>


##Browser spec

This component has been tested to the standard Adapt browser specification.   
<div float align=right><a href="#top">Back to Top</a></div>
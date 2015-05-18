# adapt-contrib-triggered  

**Triggered** is an *extension* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
When a learner clicks on a hot spot within the image, a popup is displayed that consists of text with an image.

[Visit the **Triggered** Wiki](triggered-wiki) for more information about its functionality and for explanations of key properties. 

<img src="" alt="Triggered in action">

##Installation

As one of Adapt's *[core extensions](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#extensions),* **Triggered** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Triggered** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-triggered`

    Alternatively, this component can also be installed by adding the following line of code to the adapt.json file:  
    `"adapt-contrib-triggered": "*"`  
    Then running the command:  
    `adapt install`  
    (This second method will reinstall all plug-ins listed in adapt.json.)  

* If **Triggered** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).

## Settings overview

The attributes listed below are used in components.json to configure **Triggered**, and are properly formatted as JSON in [example.json](https://github.com/adaptlearning/adapt-contrib-triggered/blob/master/example.json). Visit the [**Triggered** wiki](triggered/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki). 

### Attributes

````
"_triggered": {
	"_isEnabled":true,
	"_top": 30,
	"_left": 30,
	"showButtonText": "Click me to show",
	"hideButtonText": "Click me to hide"
}
````

[**core model attributes**](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes): These are inherited by every Adapt component. [Read more](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes).

**_component** (string): This value must be: `triggered`.

**_classes** (string): CSS class name to be applied to [core plug-in]’s containing div. The class must be predefined in one of the Less files. Separate multiple classes with a space.

**_layout** (string): This defines the horizontal position of the component in the block. Values can be `full`, `left` or `right`. 



## Limitations
 


## Browser spec

This component has been tested to the standard Adapt browser specification.

----------------------------
**Version number:**  
**Framework versions:**   
**Author / maintainer:** Adapt Core Team  
**Accessibility support:** WAI AA   
**RTL support:** yes  
**Cross-platform coverage:**    

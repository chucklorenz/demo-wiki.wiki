# adapt-contrib-triggered  

**Triggered** is an *extension* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
**Triggered** is attached to a component. It hides the component while displaying a button in its stead. When the learner clicks on the button the component is displayed and the button hidden.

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

The attributes listed below are used to configure **Triggered**. They are appended to a component model in components.json and are properly formatted as JSON in [example.json](https://github.com/adaptlearning/adapt-contrib-triggered/blob/master/example.json).  Visit the [**Triggered** wiki](triggered/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki).  
```
  "_triggered": {
      "_isEnabled":true,
      "_top": 30,
      "_left": 30,
      "showButtonText": "Click me to show",
      "hideButtonText": "Click me to hide"
  }
```

### Attributes  

**_isEnabled** (boolean): The extension can be deactivated by setting this attribute to `false`. This attribute is most useful during development. It should be set to `true` before publishing.

**_top** (number): This attribute positions the top edge of the button to this number of pixels below the top edge of the component's containing element. Positive numbers position the button below the top edge; negative numbers position it above.  

**_left** (number): This attribute positions the left edge of the button to this number of pixels from the left edge of the component's containing element. Positive numbers position the button to the right of the left edge; negative numbers position it to the left.  

**showButtonText** (string):  Text on the button that shows the component.

**hideButtonText** (string):  Text on the button that hides the component.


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

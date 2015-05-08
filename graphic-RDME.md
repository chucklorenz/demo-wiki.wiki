# adapt-contrib-graphic  

**Graphic** is a *presentation component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
It displays graphic content that has been optimized for various devices. The **Graphic** component swaps out images based upon the devices's screen size. These device widths are specified in `variables.less` provided by the theme.

[Visit the **Graphic** Wiki](graphic-wiki) for more information about its functionality and for explanations of key properties. 

<img src="" alt="Graphic in action">

##Installation

As one of Adapt's *[core components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#components),* **Graphic** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Graphic** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-graphic`

    Alternatively, this component can also be installed by adding the following line of code to the adapt.json file:  
    `"adapt-contrib-graphic": "*"`  
    Then running the command:  
    `adapt install`  
    (This second method will reinstall all plug-ins listed in adapt.json.)  

* If **Graphic** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).

## Settings overview

The attributes listed below are used in components.json to configure **Graphic**, and are properly formatted as JSON in [example.json](https://github.com/adaptlearning/adapt-contrib-graphic/blob/master/example.json). Visit the [**Graphic** wiki](graphic/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki). 

### Attributes

[**core model attributes**](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes): These are inherited by every Adapt component. [Read more](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes).

**_component** (string): This value must be: `graphic`.

**_classes** (string): CSS class name to be applied to **Graphic**’s containing `div`. The class must be predefined in one of the Less files. Separate multiple classes with a space.

**_layout** (string): This defines the horizontal position of the component in the block. Values can be `full`, `left` or `right`.  

**instruction** (string): This optional text appears above the component. It is frequently used to
guide the learner’s interaction with the component.  

**_graphic** (object): The image that constitutes the component. It contains values for `alt`, `title`, `large`, and `small`.

>**alt** (string): This text becomes the image’s `alt` attribute.  

>**title** (string): This text becomes the image’s `title` attribute. 

>**large** (string): File name (including path) of the image used with large device width. Path should be relative to the `src` folder (e.g., `course/en/images/origami-menu-two.jpg`).  

>**small** (string): File name (including path) of the image used with small device width. Path should be relative to the `src` folder (e.g., `course/en/images/origami-menu-two.jpg`).  

## Note for Developers  

`_graphic.src` is not set in _components.json_. Instead _adapt-contrib-graphic.js_ stores the various image sources (`large` and `small`) in `data-`width attributes of the `<img>` tag. When the device size is queried, _adapt-contrib-graphic.js_ sets the `src` from the appropriate `data-`width attribute.    

From _graphic.hbs_: 
````
<img src="{{_graphic.src}}" aria-label="{{_graphic.alt}}" data-large="{{_graphic.large}}" data-small="{{_graphic.small}}"  tabindex="0"/>
````  

From _adapt-contrib-graphic.js_:  
````
var src = this.$('.graphic-widget img').attr('data-' + width);
this.$('.graphic-widget img').attr('src', src);  
````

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

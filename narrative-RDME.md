# adapt-contrib-narrative  

**Narrative** is a *presentation component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
It displays items (or slides) that present an image and text side-by-side. Left and right navigation controls allow the learner to progress horizontally through the items.

[Visit the **Narrative** Wiki](narrative-wiki) for more information about its functionality and for explanations of key properties. 

<img src="" alt="Narrative in action">

##Installation

As one of Adapt's *[core components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#components),* **Narrative** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Narrative** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-narrative`

    Alternatively, this component can also be installed by adding the following line of code to the adapt.json file:  
    `"adapt-contrib-narrative": "*"`  
    Then running the command:  
    `adapt install`  
    (This second method will reinstall all plug-ins listed in adapt.json.)  

* If **Narrative** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).

## Settings overview

The attributes listed below are used in components.json to configure **Narrative**, and are properly formatted as JSON in [example.json](https://github.com/adaptlearning/adapt-contrib-narrative/blob/master/example.json). Visit the [**Narrative** wiki](narrative/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki). 

### Attributes

[**core model attributes**](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes): These are inherited by every Adapt component. [Read more](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes).

**_component** (string): This value must be: `narrative`.

**_classes** (string): CSS class name to be applied to **Narrative**’s containing div. The class must be predefined in one of the Less files. Separate multiple classes with a space.

**_layout** (string): This defines the horizontal position of the component in the block. Values can be `full`, `left` or `right`.  

**instruction** (string): This optional text appears above the component. It is frequently used to guide the learner’s interaction with the component.   

**mobileInstruction** (string): This is optional instruction text that will be shown when viewed on mobile. It may be used to guide the learner’s interaction with the component.   

**_items** (array): Multiple items may be created. Each item represents one slide and contains values for `text` (the narrative), `_graphic` (the image), and `_strapLine` (the slide's header when viewed on a mobile device).

>**title** (string): This value is the title for this narrative element.

>**body** (string): This is the main text for this narrative element.

>**_graphic** (object): The image for this narrative element is defined within this element. This element should contain only one value for `src`, `alt`, `title` and `strapline`.

>>**src** (string): Enter a path to the image. Paths should be relative to the src folder, e.g., `course/en/images/image-slider-1.jpg`

>>**alt** (string): A value for images alternative text can be entered here.

>>**title** (string): This setting is for the title attribute on the image.

>>**strapline** (string): A strapline should be entered. This is displayed when Adapt.device.screenSize is 'small' and is shown as a title above the image.



## Limitations
 
"body": "This is display text 1. If viewing on desktop or tablet, this text will appear to the right of the image. On mobile, you’ll need to select the plus icon to reveal this text.",

## Browser spec

This component has been tested to the standard Adapt browser specification.

----------------------------
**Version number:**  
**Framework versions:**   
**Author / maintainer:** Adapt Core Team  
**Accessibility support:** WAI AA   
**RTL support:** yes  
**Cross-platform coverage:**    

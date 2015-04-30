# adapt-contrib-hotgraphic  

**Hotgraphic** is a *presentation component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
When a learner clicks on a hot spot within the image, a popup is displayed that consists of text with an image.

[Visit the **Hotgraphic** Wiki](hotgraphic-wiki) for more information about its functionality and for explanations of key properties. 

<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/hotgraphic01.gif" alt="Hot Graphic in action">

##Installation

As one of Adapt's *[core components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#components),* **Hotgraphic** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Hotgraphic** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-hotgraphic`

    Alternatively, this component can also be installed by adding the following line of code to the adapt.json file:  
    `"adapt-contrib-hotgraphic": "*"`  
    Then running the command:  
    `adapt install`  
    (This second method will reinstall all plug-ins listed in adapt.json.)  

* If **Hotgraphic** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).

## Settings overview

The attributes listed below are used in components.json to configure **Hotgraphic**, and are properly formatted as JSON in [example.json](https://github.com/adaptlearning/adapt-contrib-hotgraphic/blob/master/example.json). Visit the [**Hotgraphic** wiki](hotgraphic/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki). 

### Attributes

[**core model attributes**](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes): These are inherited by every Adapt component. [Read more](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes).

**_component** (string): This value must be: `hotgraphic`.

**_classes** (string): CSS class name to be applied to [core plug-in]’s containing div. The class must be predefined in one of the Less files. Separate multiple classes with a space.

**_layout** (string): This defines the horizontal position of the component in the block. Values can be `full`, `left` or `right`.  

**_attempts** (integer): This specifies the number of times a learner is allowed to submit an answer. The default is `1`.  

**_isRandom** (boolean): Setting this value to `true` will cause the **_items** to appear in a random order each time the component is loaded. The default is `false`.

**mobileBody** (string): This is optional text that will be substituted for **body** when viewed on mobile.

**mobileInstruction** (string): This is optional text that will be substituted for **instruction** when viewed on mobile.

**_graphic** (string): The main image that appears below the hot spots. It contains values for **src**, **alt** and **title**.

>**src** (string): File name (including path) of the image. Path should be relative to the src folder (e.g.,
`course/en/images/origami-menu-two.jpg`).

>**alt** (string): This text becomes the image’s `alt` attribute.

>**title** (string): This text becomes the image’s `title` attribute.

**_items** (string): Multiple items may be created. Each item represents one hot spot for this component and contains values for **title**, **body** and **_graphic**.

>**title** (string): This is the title text for a hot spot popup.

>**body** (string): This is the main text for a hot spot popup.

>**_graphic** (string): The image that appears as a hot spot. Its location is controlled by **_top** and **_left**. It contains values for **src**, **alt**, and **title**.

>>**src** (string): File name (including path) of the image. Path should be relative to the src folder (e.g.,
`course/en/images/origami-menu-two.jpg`).

>>**alt** (string): This text becomes the image’s `alt` attribute.

>>**title** (string): This text becomes the image’s `title` attribute.

>**strapline** (string): Enter text for a strapline. This will be displayed when viewport size changes to the smallest range and is shown as a title above the image.

>**_top** (integer): Each hot spot must contain **_top** and **_left** coordinates to position them on the hot graphic. Enter the number of pixels this hot spot should be from the top border of the main graphic.

>**_left** (integer): Enter the number of pixels this hot spot should be from the left border of the main graphic.  

_buttons (object): Multiple button objects and properties that govern their use.  

_submit (object): A button object that triggers the evaluation of a response. Contains values for
buttonText and ariaLabel.  

_reset (object): A button object that clears the learner’s selection or input. Contains values for buttonText and ariaLabel.  

_showCorrectAnswer (object): A button object that displays the correct answer. Contains values for
buttonText and ariaLabel.  

_hideCorrectAnswer (object): A button object that removes the correct answer from view. The opposite
behavior of _showCorrectAnswer. Contains values for buttonText and ariaLabel.  

_showFeedback (object): A button object that displays the current feedback text. Contains values for
buttonText and ariaLabel.  

## Limitations
 
When viewport size changes to the smallest range, this component will behave like a [**Narrative** component](https://github.com/adaptlearning/adapt-contrib-narrative). All information will remain available but formatted as a narrative rather than as hot spots on a graphic.  

## Browser spec

This component has been tested to the standard Adapt browser specification.

----------------------------
**Version number:**  
**Framework versions:**   
**Author / maintainer:** Adapt Core Team  
**Accessibility support:** WAI AA   
**RTL support:** yes  
**Cross-platform coverage:**    

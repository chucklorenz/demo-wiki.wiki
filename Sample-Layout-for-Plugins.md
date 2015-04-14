[Proposed layout for README.md including link to wiki for more detailed information. Because README.md is downloaded with source code, it should retain information about installation, usage, and key properties.]  

#adapt-contrib-hotgraphic  

**Hot Graphic** is a *content presentation component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
When a learner clicks on a hot spot within the image, a popup is displayed that consists of text with an image.

[Visit the Hot Graphic Wiki](Sample Layout's Wiki Page) for more information about its functionality and for explanations of key properties. 

<img src="./images/hotgraphic01.gif" alt="Hot Graphic in action">

##Installation

As one of Adapt's *core components,* **Hot Graphic** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

If **Hot Graphic** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt Command Line Interface](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-hotgraphic`

Alternatively, this component can also be installed by adding the following line of code to the adapt.json file:  
`"adapt-contrib-hotgraphic": "*"`  
Then running the command:  
`adapt install`  
(This second method will reinstall all plug-ins listed in adapt.json.)  

If **Hot Graphic** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).

##Settings overview

For example JSON format, see [example.json](https://github.com/adaptlearning/adapt-contrib-hotgraphic/blob/master/example.json). A description of the core settings can be found at: [Core model attributes](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes)

Further settings for this component are:

####_component

This value must be: `hotgraphic`

####_classes

You can use this setting to add custom classes to your template and LESS file.

####_layout

This defines the position of the component in the block. Values can be `full`, `left` or `right`. 

####mobileBody

This is optional body text that will be shown when viewed on mobile.

####mobileInstruction

This is optional instruction text that will be shown when viewed on mobile.

####_graphic

The main hot graphic image is defined within this element. This element should contain only one value for `src`, `alt` and `title`.

####src

Enter a path to the image. Paths should be relative to the src folder, e.g.

course/en/images/gqcq-1-large.gif

####alt

A value for alternative text can be entered here.

####title

Title text can be entered here for the image.

####_items

Multiple items can be entered. Each item represents one hot spot for this component and contains values for `title`, `body` and `_graphic`.

####title

This is the title text for a hot spot popup.

####body

This is the main text for a hot spot popup.

####_graphic

Each hotspot can contain an image. Details for the image are entered within this setting.

####src

Enter a path to the image. Paths should be relative to the src folder, e.g.

course/en/images/gqcq-1-large.gif

####alt

A value for alternative text can be entered here.

####title

This setting is for the title attribute on the image.

####strapline

Enter text for a strapline. This will be displayed when viewport size changes to the smallest range and is shown as a title above the image.

####_top

Each hot spot must contain `_top` and `_left` coordinates to position them on the hot graphic. 

Enter the number of pixels this hot spot should be from the top border of the main graphic.

####_left

Enter the number of pixels this hot spot should be from the left border of the main graphic.


##Limitations
 
When viewport size changes to the smallest range this component will behave like a narrative component. All information will be available but as a narrative rather than hot spots on a graphic.

##Browser spec

This component has been tested to the standard Adapt browser specification.

**Version number:** 1.1.6  
**Framework versions:** 1.1.1, 1.1.0, 1.0.0  
**Author / maintainer:** Adapt Core Team  
**Accessibility support:** WAI AA   
**RTL support:** yes  
**Cross-platform coverage:**    
#adapt-contrib-hotgraphic

**Hot Graphic** is a *presentation component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
When a user clicks on a hot spot within the image, a popup is displayed that consists of text with an image.  Controls are provided to move between the next and previous hot spots within the pop-up window.

<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/hotgraphic01.gif" alt="Hot Graphic in action" alt="Hot Graphic in action">

When the viewport size changes to the smallest range (e.g, smart phone), this component behaves like Adapt's [**Narrative** component (adapt-contrib-narrative)](https://github.com/adaptlearning/adapt-contrib-narrative). All information remains available but is formatted as a narrative rather than triggered by hot spots.

<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/hotgraphic02.gif" alt="Hot Graphic operating as a Narrative component" alt="Hot Graphic operating as a Narrative component">  
<div float align=right><a href="#top">Back to Top</a></div>


##Installation

As one of Adapt's *[core components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#components),* **Hot Graphic** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Hot Graphic** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-hotgraphic`

* If **Hot Graphic** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).  
<div float align=right><a href="#top">Back to Top</a></div>


##Settings  

The settings listed below are the properties that may be configured within the authoring tool. Listed first is the name of the property as it is presented in the authoring tool. It is followed in parentheses by the property as it is used in the **Hot Graphic** source code. Finally, an explanation is provided to help the course author better utilize the property.

The relationship between **Hot Graphic's** properties and the way they are presented in the authoring tool’s interface is governed by [properties.schema](https://github.com/adaptlearning/adapt-contrib-hotgraphic/blob/develop/properties.schema).


**Title** (`title`): A reference title for the component. Title is distinct from the Display Title which, if present, appears above the component. If Display Title is rather long, Title provides the opportunity to use a
shortened form in tighter spaces, such as in a menu or in the drawer.

**Display Title** (`displayTitle`): Optional text that will display as a title above the component. It can be
used as a headline. In the authoring tool, Title and Display Title may be linked for easy input. Click the
chain icon to toggle linking.

**Body** (`body`): Optional text that appears above the component. It can be used in a variety of ways,
including as an introduction to the content in the component. HTML is permitted.

**Instruction** (`instruction`): This optional text appears above the component. It is frequently used to
guide the learner’s interaction with the component.

**Classes** (`_classes`): Custom classes predefined in the theme's Less files may be applied to this
component. To do this, enter the name of the CSS class. If using more than one class, separate each with a
space.

**Layout** (`_layout`): This defines the horizontal position of the component in the block that contains it.
Choose from `left`, `right`, or `full`. When `left` or `right` is selected, another component can occupy
the space next to it. If `full` is selected, the component spans the width of the containing block.

Further settings for this component are:

**Mobile only body text** (`mobileBody`): This body text is displayed on mobile devices when this component turns into a Narrative. It replaces Body.

<div float align=right><a href="#top">Back to Top</a></div>


##Limitations
 
No known limitations.   
<div float align=right><a href="#top">Back to Top</a></div>


##Browser spec

This component has been tested to the standard Adapt browser specification.   
<div float align=right><a href="#top">Back to Top</a></div>

#adapt-contrib-gmcq

**Graphical Multiple Choice Qusetion** is a *question component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  

<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/gmcq01.gif" alt="GMCQ in action" alt="GMCQ in action">

The **Graphical Multiple Choice Question (GMCQ)** is a component that lets learners select the correct answer or answers by selecting one or more images. There is no limit to the number of options but presentation of images must be configured to display as a row containing either 2,3 or 4 images for spanned or 1 or 2 for single width. If there are more images that that specified in the config they will wrap onto a new row and should this second row contain less images than the first you can chose whether the images are centre, left or right aligned.  

Each option not only contains an image but also option title and an option indicator, these cannot be disabled. There is also the option to offer multiple attempts, provide feedback and display an indication of whether the answers given we correct, incorrect or partially correct. 

<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/gmcq02.gif" alt="GMCQ operating as a Narrative component" alt="GMCQ operating as a Narrative component">  
<div float align=right><a href="#top">Back to Top</a></div>

Link to [Usage and Tips](https://github.com/chucklorenz/demo-wiki/wiki/gmcq-usage)

##Installation

As one of Adapt's *[core components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#components),* **GMCQ** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **GMCQ** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-gmcq`

* If **GMCQ** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).  
<div float align=right><a href="#top">Back to Top</a></div>


##Settings  

The settings listed below are the properties that may be configured within the authoring tool. Listed first is the name of the property as it is presented in the authoring tool. It is followed in parentheses by the property as it is used in the **GMCQ** source code. Finally, an explanation is provided to help the course author better utilize the property.

The relationship between **GMCQ's** properties and the way they are presented in the authoring tool’s interface is governed by [properties.schema](https://github.com/adaptlearning/adapt-contrib-gmcq/blob/develop/properties.schema).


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

**Layout** (`_layout`): This defines the horizontal position of the component in the block that contains it. This property is set when the component is being added to the block. When `Add to left` or `Add to right` is selected, another component can occupy the space next to it. If `Add` is selected, the component spans the width of the containing block.

Further settings for this component are:

**Mobile only body text** (`mobileBody`): This body text is displayed on mobile devices when this component turns into a Narrative. It replaces Body.

 
<div float align=right><a href="#top">Back to Top</a></div>


##Limitations
 
No known limitations. 
<div float align=right><a href="#top">Back to Top</a></div>


##Browser spec

This component has been tested to the standard Adapt browser specification.   
<div float align=right><a href="#top">Back to Top</a></div>
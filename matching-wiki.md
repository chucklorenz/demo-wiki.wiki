#adapt-contrib-matching

**Matching** is a *question component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  

<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/matching01.gif" alt="Matching in action" alt="Matching in action">

**Matching** presents the learner with a question stem followed one or more statements, each accompanied by a drop down. The dropdown contains a list of options for the learner to select. Once the learner selects all their answers, the question may be submitted.

Upon submission, feedback is provided via the [tutor extension](https://github.com/adaptlearning/adapt-contrib-tutor), if installed. Feedback can be provided for correct, incorrect and partially correct answers.

If all answers are correct, no further learner interaction is available.

If one or more answers are incorrect, the user may reset their submission, and try again. The amount of times they can do this is determined by the `_attempts` setting. Subsequent submissions are treated as before, until the maximum number of attempts is reached. At this point, the user is presented with the opportunity to view the model answer, and compare this with their own submission. Further submission is not available.  

Secondary description.

<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/matching02.gif" alt="Matching operating as a Narrative component" alt="Matching operating as a Narrative component">  
<div float align=right><a href="#top">Back to Top</a></div>

Link to [Usage and Tips](https://github.com/chucklorenz/demo-wiki/wiki/matching-usage)

##Installation

As one of Adapt's *[core components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#components),* **Matching** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Matching** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-matching`

* If **Matching** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).  
<div float align=right><a href="#top">Back to Top</a></div>


##Settings  

The settings listed below are the properties that may be configured within the authoring tool. Listed first is the name of the property as it is presented in the authoring tool. It is followed in parentheses by the property as it is used in the **Matching** source code. Finally, an explanation is provided to help the course author better utilize the property.

The relationship between **Matching's** properties and the way they are presented in the authoring tool’s interface is governed by [properties.schema](https://github.com/adaptlearning/adapt-contrib-matching/blob/develop/properties.schema).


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
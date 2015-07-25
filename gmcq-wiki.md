#adapt-contrib-gmcq

**Graphical Multiple Choice Question** is a *question component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  

<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/gmcq01.gif" alt="GMCQ in action" alt="GMCQ in action">

The **Graphical Multiple Choice Question (GMCQ)** is a component that lets learners select the correct answer or answers by selecting one or more images. There is no limit to the number of options but presentation of images must be configured to display as a row containing either 2,3 or 4 images for spanned or 1 or 2 for single width. If there are more images that that specified in the config they will wrap onto a new row and should this second row contain less images than the first you can chose whether the images are centre, left or right aligned.  

Each option not only contains an image but also option title and an option indicator, these cannot be disabled. There is also the option to offer multiple attempts, provide feedback and display an indication of whether the answers given we correct, incorrect or partially correct.   
<div float align=right><a href="#top">Back to Top</a></div>

[Visit the page dedicated to Usage and Tips.](https://github.com/adaptlearning/adapt-contrib-gmcq/wiki/Usage-and-Tips)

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

**Attempts** (`_attempts`): This specifies the number of times a learner is allowed to submit an answer. The default is `1`.    

**Display Attempts** (`_shouldDisplayAttempts`): Determines whether or not the text set in **remainingAttemptText** and **remainingAttemptsText** will be displayed. These two attributes are part of the [core buttons](https://github.com/chucklorenz/demo-wiki/wiki/Core-Buttons) attribute group. The default is `false`.  

**Randomised Items** (`_isRandom): Setting this value to `true` will cause the **_items** to appear in a random order each time the component is loaded. The default is `true`.   

**Question Weight** (`_questionWeight`): A number which reflects the significance of the question in relation to the other questions in the course. This number is used in calculations of the final score reported to the LMS.

**Selectable Items** (`_selectable`): Defines the number of **_items**, or answers, that can be selected. If the value of **_selectable** is `1`, **_items** will be presented with HTML radio buttons. If the value is greater than `1`, they will be presented with HTML checkboxes. This number must match the number of **_items** whose **_shouldBeSelected** is set to `true`. The default is `1`.

**Items** (`_items`): Each *item* represents one choice for the multiple choice question and contains values for **_graphic**, **text**, and **_shouldBeSelected**.  

>**Item Text** (`text`): Optional text that is displayed as part of the multiple choice option.  

>**Should Be Selected** (`_shouldBeSelected`): Value can be `true` or `false`. Use `true` for items that must be selected for a correct answer. The value of **_selectable** must correspond to the number of **_items** where **_shouldBeSelected** is set to `true`. 

>**Graphic** (`_graphic`): The image that appears as a possible answer. It contains values for **large**, **small**, **alt**, and **title**. 

>>**large** (`large`): File name (including path) of the image used with large device width. Path should be relative to the *src* folder (e.g., *course/en/images/origami-menu-two.jpg*).  

>>**small** (`small`): File name (including path) of the image used with small device width. Path should be relative to the *src* folder (e.g., *course/en/images/origami-menu-two.jpg*).

>>**alt** (`alt`): This text becomes the image’s `alt` attribute.  

**Feedback** (`_feedback`): If the [**Tutor** extension](https://github.com/adaptlearning/adapt-contrib-tutor) is enabled, these various texts will be displayed depending on the submitted answer. **_feedback**
contains values for three types of answers: **correct**, **_incorrect**, and **_partlyCorrect**.

>**Correct** (`correct`): Text that will be displayed when the submitted answer is correct.  

>**Incorrect Feedback** (`_incorrect`): Texts that will be displayed when the submitted answer is incorrect. It contains values that are displayed under differing conditions: **final** and **notFinal**. 

>>**Incorrect Final** (`final`): Text that will be displayed when the submitted answer is incorrect and no more attempts are permitted. 

>>**Incorrect Not Final** (`notFinal`): Text that will be displayed when the submitted answer is incorrect while more attempts are permitted.  

>**Partly Correct Feedback** (`_partlyCorrect`): Texts that will be displayed when the submitted answer is partially correct. It contains values that are displayed under differing conditions: **final** and **notFinal**.  

>>**Partly Correct Final** (`final`): Text that will be displayed when the submitted answer is partly correct and no more attempts are permitted. 

>>**Partly Correct Not Final** (`notFinal`): Text that will be displayed when the submitted answer is partly correct while more attempts are permitted.   
 
<div float align=right><a href="#top">Back to Top</a></div>

##Limitations
 
No known limitations. 
<div float align=right><a href="#top">Back to Top</a></div>


##Browser spec

This component has been tested to the standard Adapt browser specification.   
<div float align=right><a href="#top">Back to Top</a></div>
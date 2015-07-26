#adapt-contrib-slider

**Slider** is a *presentation component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  

<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/slider01.gif" alt="Slider in action" align="right">

This component allows learners to position a slider on a scale from 1 to 10. The correct answer can be a single point on the scale or any point on a given range, for example any number between 5-7 could be marked as a correct option or you could be more accurate and require just a single number be chosen.   

<div float align=right><a href="#top">Back to Top</a></div>

[Visit the page dedicated to Usage and Tips.](https://github.com/adaptlearning/adapt-contrib-slider/wiki/Usage-and-Tips)

##Installation

As one of Adapt's *[core components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#components),* **Slider** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Slider** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-slider`

* If **Slider** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).  
<div float align=right><a href="#top">Back to Top</a></div>


##Settings  

The settings listed below are the properties that may be configured within the authoring tool. Listed first is the name of the property as it is presented in the authoring tool. It is followed in parentheses by the property as it is used in the **Slider** source code. Finally, an explanation is provided to help the course author better utilize the property.

The relationship between **Slider's** properties and the way they are presented in the authoring tool’s interface is governed by [*properties.schema*](https://github.com/adaptlearning/adapt-contrib-blank/blob/develop/properties.schema).


**Title** (`title`): A reference title for the component. **Title** is distinct from the **Display Title** which, if present, appears above the component. If **Display Title** is rather long, **Title** provides the opportunity to use a
shortened form in tighter spaces, such as in a menu or in the drawer.

**Display Title** (`displayTitle`): Optional text that will display as a title above the component. It can be
used as a headline. In the authoring tool, **Title** and **Display Title** may be linked for easy input. Click the
chain icon to toggle linking.

**Body** (`body`): Optional text that appears above the component. It can be used in a variety of ways,
including as an introduction to the content in the component. HTML is permitted.

**Instruction** (`instruction`): This optional text appears above the component. It is frequently used to
guide the learner’s interaction with the component.

**Classes** (`_classes`): Custom classes predefined in the theme's Less files may be applied to this
component. To do this, enter the name of the CSS class. If using more than one class, separate each with a
space.

**Layout** (`_layout`): This defines the horizontal position of the component in the block that contains it. This property is set when the component is being added to the block. When `Add to left` or `Add to right` is selected, another component can occupy the space next to it. If `Add` is selected, the component spans the width of the containing block.

**Attempts** (`_attempts`): This specifies the number of times a learner is allowed to submit an answer. 

**Display Attempts** (`_shouldDisplayAttempts`): Determines whether or not the text set in **Final Attempt Text** and **Attempts Remaining Text** will be displayed. These two attributes are part of the [core buttons](https://github.com/chucklorenz/demo-wiki/wiki/Core-Buttons) attribute group. The default is `false`.  

**_questionWeight** (`_questionWeight`): A number which reflects the significance of the question in relation to the other questions in the course. This number is used in calculations of the final score reported to the LMS.

**labelStart** (`labelStart`): Text/characters that appear at the start of the slider scale.    

**labelEnd** (`labelEnd`): Text/characters that appear at the end of the slider scale.   

**_scaleStart** (`_scaleStart`): This value is the numeric start of the scale. It is used to calculate the slider's position on the scale.  

**_scaleEnd** (`_scaleEnd`): This value is the numeric end of the scale. It is used to calculate the slider's position on the scale.  

**_correctAnswer** (`_correctAnswer`): Used to set a single value on the slider scale as the correct answer. (Since the attribute expects a string, numeric values must appear in JSON within quotes.)

**_correctRange** (`_correctRange`):  Used to set a range of values on the slider scale as the correct answer. The range is determined by **_bottom** and **_top**.  

>**_bottom** (`_bottom`): This number is the start value for the correct range.  

>**_top** (`_top`): This number is the end value for the correct range.  

**_showNumber** (`_showNumber`): When set to `true`, a numeric value appears above the scale when the slider is moved. The value indicates the slider's position on the scale. The default is `true`.  

**_showScaleIndicator** (`_showScaleIndicator`): When set to `true`, a marker for the position of the slider along the scale is shown. If **_showNumber** is `true` this marker will contain a numeric value. If **_showNumber** is `false` a blank marker is shown.  

**_feedback** (`_feedback`): If the [**Tutor** extension](https://github.com/adaptlearning/adapt-contrib-tutor) is enabled, these various texts will be displayed depending on the submitted answer. **_feedback**
contains values for three types of answers: **correct**, **_incorrect**, and **_partlyCorrect**.

>**correct** (`correct`): Text that will be displayed when the submitted answer is correct.  

>**_incorrect** (`_incorrect`): Texts that will be displayed when the submitted answer is incorrect. It contains values that are displayed under differing conditions: **final** and **notFinal**. 

>>**final** (`final`): Text that will be displayed when the submitted answer is incorrect and no more attempts are permitted. 

>>**notFinal** (`notFinal`): Text that will be displayed when the submitted answer is incorrect while more attempts are permitted.  

>**_partlyCorrect** (`_partlyCorrect`): Texts that will be displayed when the submitted answer is partially correct. It contains values that are displayed under differing conditions: **final** and **notFinal**.    

>>**final** (`final`): Text that will be displayed when the submitted answer is partly correct and no more attempts are permitted. 

>>**notFinal** (`notFinal`): Text that will be displayed when the submitted answer is partly correct while more attempts are permitted.  
<div float align=right><a href="#top">Back to Top</a></div>

##Limitations
 
No known limitations. 
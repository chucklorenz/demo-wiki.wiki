# adapt-contrib-assessmentResults  

**Assessment Results** is a *presentation component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
It is used to display a single assessment's results. It can be used only in conjunction with [adapt-contrib-assessment](https://github.com/adaptlearning/adapt-contrib-assessment). Feedback and the opportunity to reattempt the assessement may be coordinated with range of scores, and most importantly, the `_scoreToPass` variable from **Assessment**. 

[Visit the **Assessment Results** Wiki](assessmentResults-wiki) for more information about its functionality and for explanations of key properties. 

<img src="" alt="assessmentResults in action">

##Installation

As one of Adapt's *[core components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#components),* **Assessment Results** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Assessment Results** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-assessmentResults`

    Alternatively, this component can also be installed by adding the following line of code to the adapt.json file:  
    `"adapt-contrib-assessmentResults": "*"`  
    Then running the command:  
    `adapt install`  
    (This second method will reinstall all plug-ins listed in adapt.json.)  

* If **Assessment Results** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).

## Settings overview

The attributes listed below are used in components.json to configure **Assessment Results**, and are properly formatted as JSON in [example.json](https://github.com/adaptlearning/adapt-contrib-assessmentResults/blob/master/example.json). Visit the [**Assessment Results** wiki](assessmentResults/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki). 

### Attributes

[**core model attributes**](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes): These are inherited by every Adapt component. [Read more](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes).

**_component** (string): This value must be: `assessmentResults`.

**_classes** (string): CSS class name to be applied to **Assessment Results**’ containing div. The class must be predefined in one of the Less files. Separate multiple classes with a space.

**_layout** (string): This defines the horizontal position of the component in the block. Values can be `full`, `left` or `right`.  

**instruction** (string): This optional text appears above the component. It is frequently used to
guide the learner’s interaction with the component.  

**_assessmentId** (string):  

**_retry** (object): Contains values for `button` and `feedback`. 

>**button** (string):  

>**feedback** (string):  

>**_completionBody** (string):  

**_bands** (object array):  

>**_score** (number):  

>**feedback** (string):  

>**_allowRetry** (boolean):  

>**feedback** (string): This attribute is used only when the value for `_selectable` is set to `1` (i.e., radio button style questions). This text will be shown if the learner selects this item, and it is an incorrect answer. 

**_feedback** (object): If the [**Tutor** extension](https://github.com/adaptlearning/adapt-contrib-tutor) is enabled, these various texts will be displayed depending on the submitted answer. `_feedback`
contains values for three types of answers: `correct`, `_incorrect`, and `_partlyCorrect`.

>**correct** (string): Text that will be displayed when the submitted answer is correct.  

>**_incorrect** (object): Texts that will be displayed when the submitted answer is incorrect. It contains values that are displayed under differing conditions: `final` and `notFinal`. 

>>**final** (string): Text that will be displayed when the submitted answer is incorrect and no more attempts are permitted. 

>>**notFinal** (string): Text that will be displayed when the submitted answer is incorrect while more attempts are permitted.  

>**_partlyCorrect** (object): Texts that will be displayed when the submitted answer is partially correct. It contains values that are displayed under differing conditions: `final` and `notFinal`.  

>>**final** (string): Text that will be displayed when the submitted answer is partly correct and no more attempts are permitted. 

>>**notFinal** (string): Text that will be displayed when the submitted answer is partly correct while more attempts are permitted.  

**_buttons** (object): Multiple button objects and the properties that govern their use. Find the template for buttons in `theme/templates/partials/buttons.hbs`.

>**_submit** (object): A button object that triggers the evaluation of a response. Contains values for
`buttonText` and `ariaLabel`.  

>>**buttonText** (string): Text that is used to label the button.  

>>**ariaLabel** (string): This text labels an element that has no visible text label. The text is read aloud by screen readers.  

>**_reset** (object): A button object that clears the learner’s selection or input. Contains values for `buttonText` and `ariaLabel`.  

>>**buttonText** (string): Text that is used to label the button.  

>>**ariaLabel** (string): This text labels an element that has no visible text label. The text is read aloud by screen readers.  

>**_showCorrectAnswer** (object): A button object that displays the correct answer. Contains values for
`buttonText` and `ariaLabel`.  

>>**buttonText** (string): Text that is used to label the button.  

>>**ariaLabel** (string): This text labels an element that has no visible text label. The text is read aloud by screen readers.  
  
>**_hideCorrectAnswer** (object): A button object that removes the correct answer from view. The opposite
behavior of _showCorrectAnswer. Contains values for `buttonText` and `ariaLabel`.  

>>**buttonText** (string): Text that is used to label the button.  

>>**ariaLabel** (string): This text labels an element that has no visible text label. The text is read aloud by screen readers.  

>**_showFeedback** (object): A button object that displays the current feedback text. Contains values for
`buttonText` and `ariaLabel`.  

>>**buttonText** (string): Text that is used to label the button.  

>>**ariaLabel** (string): This text labels an element that has no visible text label. The text is read aloud by screen readers.  

>**disabledAriaLabel** (string): This text labels a disabled (“greyed-out”) element that has no visible text label. The text is read aloud by screen readers.  

>**remainingAttemptsText** (string): This text is concatenated to the number of times a learner may submit an answer.  

>**remainingAttemptText** (string): This text is displayed when the learner is permitted to submit an answer once.  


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
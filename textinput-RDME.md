# adapt-contrib-textInput  

**Text Input** is a *question component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
It allows the user to input a free-form answer in response to an initial question. The author may supply multiple correct answers to accommodate, for example, variations in spelling. The author may also supply a suffix and prefix to be added to the text field.

[Visit the **Text Input** Wiki](textInput-wiki) for more information about its functionality and for explanations of key properties. 

<img src="" alt="Text Input in action">

##Installation

As one of Adapt's *[core components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#question-components),* **Text Input** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Text Input** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-textInput`

    Alternatively, this component can also be installed by adding the following line of code to the *adapt.json* file:  
    `"adapt-contrib-textInput": "*"`  
    Then running the command:  
    `adapt install`  
    (This second method will reinstall all plug-ins listed in *adapt.json*.)  

* If **Text Input** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).

## Settings overview

The attributes listed below are used in *components.json* to configure **Text Input**, and are properly formatted as JSON in [*example.json*](https://github.com/adaptlearning/adapt-contrib-textInput/blob/master/example.json). Visit the [**TextInput** wiki](textInput/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki). 

### Attributes

In addition to the attributes specifically listed below, [*question components*](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#question-components) can implement the following sets of attributes:   
+ [**core model attributes**](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes): These are inherited by every Adapt component. They have no default values. Like the attributes below, their values are assigned in *components.json*. 
+ [**core buttons**](https://github.com/chucklorenz/demo-wiki/wiki/Core-Buttons): Default values are found in *course.json*, but may be overridden by **Text Input's** model in *components.json*.  

**_component** (string): This value must be: `textInput`. (One word, with uppercase "I".)

**_classes** (string): CSS class name to be applied to [core plug-in]’s containing `div`. The class must be predefined in one of the Less files. Separate multiple classes with a space.

**_layout** (string): This defines the horizontal position of the component in the block. Acceptable values are `full`, `left` or `right`.  

**instruction** (string): This optional text appears above the component. It is frequently used to
guide the learner’s interaction with the component.  

**_attempts** (integer): This specifies the number of times a learner is allowed to submit an answer. The default is `1`.    

**_isRandom** (boolean): Setting this value to `true` will cause the `_items` to appear in a random order each time the component is loaded. The default is `true`.   

**_allowsAnyCase** (boolean): This setting determines whether or not the learner's input must match the uppercase and lowercase letters of the supplied answer/s. Set to `false` if case-sensitivity is required for a correct answer. The default is `true`.  

**_allowsPunctuation** (boolean): This setting determines whether the learner's input may include punctuation characters listed below. The default is `true`.  
`) ( ~ _ - = } { : ; * & ^ % £ $ ! # - / , . ` `

**_items** (object array): Each item represents one one text input box for this question and contains values for **_answers**, **prefix**, **suffix**, and **placeholder**.  

>**_answers** (string array): Text value/s that must be matched by the learner's input. Multiple answers can be created to accommodate, for example, variations in spelling.  Example:  
````
    "_answers": [  
        "2",
        "two"
    ]
````
>**prefix**  (string): Text entered in this setting will appear before the input area.  

>**suffix** (string): Text entered in this setting will appear after the input area.  

>**placeholder** (string): This text supplies a short hint describing the expected value of the input field.  

**_feedback** (object): If the [**Tutor** extension](https://github.com/adaptlearning/adapt-contrib-tutor) is enabled, these various texts will be displayed depending on the submitted answer. **_feedback**
contains values for three types of answers: **correct**, **_incorrect**, and **_partlyCorrect**.

>**correct** (string): Text that will be displayed when the submitted answer is correct.  

>**_incorrect** (object): Texts that will be displayed when the submitted answer is incorrect. It contains values that are displayed under differing conditions: **final** and **notFinal**. 

>>**final** (string): Text that will be displayed when the submitted answer is incorrect and no more attempts are permitted. 

>>**notFinal** (string): Text that will be displayed when the submitted answer is incorrect while more attempts are permitted.  

>**_partlyCorrect** (object): Texts that will be displayed when the submitted answer is partially correct. It contains values that are displayed under differing conditions: **final** and **notFinal**.  

>>**final** (string): Text that will be displayed when the submitted answer is partly correct and no more attempts are permitted. 

>>**notFinal** (string): Text that will be displayed when the submitted answer is partly correct while more attempts are permitted.  

**_buttons** (object): Multiple button objects and the properties that govern their use. Find the template for buttons in *theme/templates/partials/buttons.hbs*.

>**_submit** (object): A button object that triggers the evaluation of a response. Contains values for
**buttonText** and **ariaLabel**.  

>>**buttonText** (string): Text that is used to label the button.  

>>**ariaLabel** (string): This text labels an element that has no visible text label. The text is read aloud by screen readers.  

>**_reset** (object): A button object that clears the learner’s selection or input. Contains values for **buttonText** and **ariaLabel**.  

>>**buttonText** (string): Text that is used to label the button.  

>>**ariaLabel** (string): This text labels an element that has no visible text label. The text is read aloud by screen readers.  

>**_showCorrectAnswer** (object): A button object that displays the correct answer. Contains values for
**buttonText** and **ariaLabel**.  

>>**buttonText** (string): Text that is used to label the button.  

>>**ariaLabel** (string): This text labels an element that has no visible text label. The text is read aloud by screen readers.  
  
>**_hideCorrectAnswer** (object): A button object that removes the correct answer from view. The opposite
behavior of **_showCorrectAnswer**. Contains values for **buttonText** and **ariaLabel**.  

>>**buttonText** (string): Text that is used to label the button.  

>>**ariaLabel** (string): This text labels an element that has no visible text label. The text is read aloud by screen readers.  

>**_showFeedback** (object): A button object that displays the current feedback text. Contains values for
**buttonText** and **ariaLabel**.  

**Note to developers:**    
**Text Input** varies slightly from other Adapt *question components* in that the answer object does not have a **_isCorrect**. Only one answer object is supplied and its values determine which responses are correct.

## Limitations
 
No known limitations.  


## Browser spec

This component has been tested to the standard Adapt browser specification.

----------------------------
**Version number:** 2.0   
**Framework versions:** 2.0  
**Author / maintainer:** Adapt Core Team  
**Accessibility support:** WAI AA   
**RTL support:** yes  
**Cross-platform coverage:** Chrome, Chrome for Android, Firefox (ESR + latest version), IE 11, IE10, IE9, IE8, IE Mobile 11, iPhone (iOS 7+8), Safari iPad (iOS 7+8), Safari 8, Opera    
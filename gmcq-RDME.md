# adapt-contrib-gmcq  

**GMCQ** is a *question component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
It is a **g**raphic **m**ultiple **c**hoice **q**uestion which presents possible answers in the form of graphics or images. **GMCQ** is a variation on [**MCQ**](https://github.com/adaptlearning/mcq/wiki). It can be configured with a single correct answer or multiple correct answers. Upon submission, feedback is provided via the [**Tutor** extension](https://github.com/adaptlearning/adapt-contrib-tutor), if installed. Feedback can be provided for correct, incorrect and partially correct answers. The number of attempts allowed may be configured.

[Visit the **GMCQ** Wiki](gmcq-wiki) for more information about its functionality and for explanations of key properties. 

<img src="" alt="GMCQ in action">

##Installation

As one of Adapt's *[core components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#components),* **GMCQ** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **GMCQ** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-gmcq`

    Alternatively, this component can also be installed by adding the following line of code to the adapt.json file:  
    `"adapt-contrib-gmcq": "*"`  
    Then running the command:  
    `adapt install`  
    (This second method will reinstall all plug-ins listed in adapt.json.)  

* If **GMCQ** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).

## Settings overview

The attributes listed below are used in components.json to configure **GMCQ**, and are properly formatted as JSON in [example.json](https://github.com/adaptlearning/adapt-contrib-gmcq/blob/master/example.json). Visit the [**GMCQ** wiki](gmcq/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki). 

### Attributes

[**core model attributes**](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes): These are inherited by every Adapt component. [Read more](https://github.com/adaptlearning/adapt_framework/wiki/Core-model-attributes).

**_component** (string): This value must be: `gmcq`.

**_classes** (string): CSS class name to be applied to **GMCQ**’s containing div. The class must be predefined in one of the Less files. Separate multiple classes with a space.

**_layout** (string): This defines the horizontal position of the component in the block. Acceptable values are `full`, `left` or `right`.  

**instruction** (string): This optional text appears above the component. It is frequently used to
guide the learner’s interaction with the component.  

**_attempts** (integer): This specifies the number of times a learner is allowed to submit an answer. The default is `1`.    

**_isRandom** (boolean): Setting this value to `true` will cause the `_items` to appear in a random order each time the component is loaded. The default is `true`.   

**_selectable** (integer): Defines the number of `_items`, or answers, that can be selected. If the value of `selectable` is `1`, `_items` will be presented with HTML radio buttons. If the value is greater than `1`, they will be presented with HTML checkboxes. This number must match the number of `_items` whose `_shouldBeSelected` is set to `true`. The default is `1`.

**_items** (array): Each *item* represents one choice for the multiple choice question and contains values for `_graphic`, `text`, and `_shouldBeSelected`.

>**_graphic** (object): The image that appears as a possible answer. It contains values for `large`, `small`, `alt`, and `title`. 

>>**large** (string): File name (including path) of the image used with large device width. Path should be relative to the `src` folder (e.g., `course/en/images/origami-menu-two.jpg`).  

>>**small** (string): File name (including path) of the image used with small device width. Path should be relative to the `src` folder (e.g., `course/en/images/origami-menu-two.jpg`).

>>**alt** (string): This text becomes the image’s `alt` attribute.

>>**title** (string): This text becomes the image’s `title` attribute.

>**text** (string): Optional text that is displayed as part of the multiple choice option.  

>**_shouldBeSelected** (boolean): Value can be `true` or `false`. Use `true` for items that must be selected for a correct answer. The value of `_selectable` must correspond to the number of `_items` where `_shouldBeSelected` is set to `true`. 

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
# adapt-contrib-assessment  

**Assessment** is an *extension* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
A basic assessment for the Adapt Framework which attaches to an 'article' object to group various question components (such as [adapt-contrib-mcq](https://github.com/adaptlearning/adapt-contrib-mcq), [adapt-contrib-textInput](https://github.com/adaptlearning/adapt-contrib-textInput) and [adapt-contrib-matching](https://github.com/adaptlearning/adapt-contrib-matching)) and provide a score with feedback.

[Visit the **Assessment** Wiki](assessment-wiki) for more information about its functionality and for explanations of key properties. 

<img src="" alt="Assessment in action">

##Installation

As one of Adapt's *[core extensions](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#extensions),* **Assessment** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Assessment** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-assessment`

    Alternatively, this component can also be installed by adding the following line of code to the adapt.json file:  
    `"adapt-contrib-assessment": "*"`  
    Then running the command:  
    `adapt install`  
    (This second method will reinstall all plug-ins listed in adapt.json.)  

* If **Assessment** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).

## Settings overview

The attributes listed below are used to configure **Assessment**. They are appended to a single article model in articles.json and are properly formatted as JSON in [example.json](https://github.com/adaptlearning/adapt-contrib-assessment/blob/master/example.json). Visit the [**Assessment** wiki](assessment/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki).  

### Attributes

**_assessment** (object): The Assessment object that contains values for `_isEnabled`, `_id`, `_isPercentageBased`, `_scoreToPass`, `_banks`, `_randomisation`,  `_questions`, `_postScoreToLms`, `_assessmentWeight`, `_isResetOnRevisit`, and `_attempts`.  

>**_isEnabled** (boolean):  

>**_id** (string): "Assessment 1"  

>**_isPercentageBased** (boolean) : true,  

>**_scoreToPass** (number) : 75,  

>**_banks** (object):  

>>**_isEnabled** (boolean): true,  

>>**_split** (string): "2,1",  

>>**_randomisation** (boolean): true  

>**_randomisation** (object):  

>>**_isEnabled** (boolean): false,  

>>**_blockCount** (number): 1  

>**_questions** (object):  

>>**_resetType** (string): "hard",  

>>**_canShowFeedback** (boolean): false  

>**_postScoreToLms** (boolean): true,  

>**_assessmentWeight** (number): 1,  

>**_isResetOnRevisit** (boolean): false,  

>**_attempts** (number):  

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

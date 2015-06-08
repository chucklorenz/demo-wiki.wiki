# adapt-contrib-spoor  

**Spoor** is an *extension* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
Its purpose is to maintain a blank area among other visible components.

[Visit the **Spoor** Wiki](spoor-wiki) for more information about its functionality and for explanations of key properties.  

##Installation

As one of Adapt's *[core extensions](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#extensions),* **Spoor** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Spoor** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-spoor`

    Alternatively, this component can also be installed by adding the following line of code to the adapt.json file:  
    `"adapt-contrib-spoor": "*"`  
    Then running the command:  
    `adapt install`  
    (This second method will reinstall all plug-ins listed in adapt.json.)  

* If **Spoor** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).  
<div float align=right><a href="#top">Back to Top</a></div>

## Settings overview

The attributes listed below are used in components.json to configure **Spoor**, and are properly formatted as JSON in [example.json](https://github.com/adaptlearning/adapt-contrib-blank/blob/master/example.json). Visit the [**Spoor** wiki](spoor/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki). 

### Attributes

**_spoor**: (object): The Spoor object that contains values for **_isEnabled**, **_tracking**, and **_reporting**.
 
>**_isEnabled** (boolean): true,  

>**_tracking** (object): Contains values for **_requireCourseCompleted**, **_requireAssessmentPassed**, **_shouldSubmitScore**.  

>>**_requireCourseCompleted** (boolean): true,  

>>**_requireAssessmentPassed** (boolean): false,  

>>**_shouldSubmitScore** (boolean): false  
		
>**_reporting** (object): Contains values for **_comment**, **_onTrackingCriteriaMet**, **_onAssessmentFailure**.  

>>**_comment** (string): Acceptable values are `"completed"`, `"passed"`, `"failed"`, and `"incomplete"`.  

>>**_onTrackingCriteriaMet** (string): "completed"  

>>**_onAssessmentFailure** (string): "incomplete"  


<div float align=right><a href="#top">Back to Top</a></div>

## Limitations
 
Currently (officially) only supports SCORM 1.2


## Browser spec

This extension has been tested to the standard Adapt browser specification.

----------------------------
**Version number:**  2.0  
**Framework versions:**  2.0     
**Author / maintainer:** Adapt Core Team  
**Accessibility support:** WAI AA   
**RTL support:** yes  
**Cross-platform coverage:** Chrome, Chrome for Android, Firefox (ESR + latest version), IE 11, IE10, IE9, IE8, IE Mobile 11, iPhone (iOS 7+8), Safari iPad (iOS 7+8), Safari 8, Opera    
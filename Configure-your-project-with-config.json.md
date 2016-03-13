# _config.json_   

_config.json_ is located at [_/src/course/config.json_](https://github.com/adaptlearning/adapt_framework/blob/master/src/course/config.json). This required file is included with the installation of the Adapt framework and the Adapt authoring tool. 

>**Note**: What's the difference between _config.json_ and _course.json_? _config.json_ contains settings that determines how your Adapt project **functions**. Whereas _course.json_ is focused on **content** that is used throughout your course, oftentimes being reused by various components and other plug-ins.  
 
## Settings Overview

The properties listed below and their values are used to configure an Adapt project. Reference [_config.json_](https://github.com/adaptlearning/adapt_framework/blob/master/src/course/config.json) on GitHub to see them properly formatted as JSON. [_Configuring General Settings_](https://github.com/adaptlearning/adapt_authoring/wiki) provides information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki).

### Attributes  

**_trickle** (object): The Trickle attributes group contains values for **_isEnabled**, **_scrollDuration**, **_autoScroll**, **_scrollTo**, **_onChildren**, **_button**, and **_stepLocking**.

>**_isEnabled** (boolean):  Turns on and off the **Trickle** extension. Can be set in *course.json*, *articles.json* and *blocks.json* to disable **Trickle** where not required. Also useful during course development. 

**_defaultLanguage** (string): This value represents the primary language in which course content will appear. A subfolder of _/course_ is created using this value (e.g., _/course/en_). Its value is assigned to the "lang" attribute of the HTML tag (e.g., &lt;html lang='en'&gt;). It is recommended to choose values from the [IANA language tag registry](http://www.iana.org/assignments/language-tags).  

**_defaultDirection** (string): This value is used to set the base direction of text for display. Adapt's default direction is left-to-right (`ltr`). To enable HTML for such right-to-left scripts as Arabic and Hebrew, use the value `rtl`. This will add the 'dir-rtl' class to the html tag. (No similar class is added for `ltr`.) 

**_questionWeight** (number): 

    "_accessibility": {
        "_isEnabled": true,
        "_shouldSupportLegacyBrowsers": true,
        "_isTextProcessorEnabled": true
    },
    "_drawer": {
        "_showEasing": "easeOutQuart",
        "_hideEasing": "easeInQuart",
        "_duration": 400
    },
    "_spoor": {
        "_isEnabled": true,
        "_tracking": {
            "_requireCourseCompleted": true,
            "_requireAssessmentPassed": true,
            "_shouldSubmitScore": false,
            "_shouldStoreResponses": false,
            "_shouldRecordInteractions": true
        },
        "_reporting": {
            "_comment": "Your options here are 'completed', 'passed', 'failed', and 'incomplete'",
            "_onTrackingCriteriaMet": "completed",
            "_onAssessmentFailure": "incomplete"
        }
    },
    "_disableAnimationFor": [".ie8", ".iPhone.version-7\\.0"],
    "build": {
    }
# *course.json*  

_course.json_ is located at [_/src/course/en/course.json_](https://github.com/adaptlearning/adapt_framework/blob/master/src/course/en/course.json). This required file is included with the installation of the Adapt framework and the Adapt authoring tool. 

>**Note**: What's the difference between _config.json_ and _course.json_? _config.json_ contains settings that determines how your Adapt project **functions**. Whereas _course.json_ is focused on **content** that is used throughout your course, oftentimes being reused by various components and other plug-ins.  

## Settings Overview  

Adapt employs a hierarchy of web elements to provide structure to course content: pages, articles, blocks, and components. The structure finds its root, the originating ID, in *course.json*. It supplies content that is used throughout the course and that is not specific to any particular structural element.

*course.json* begins with a group of attributes that are common to the structural elements. You'll see them often: **_id**, **_type**, **title**, **displayTitle**, **description**, and **body**. They are followed by defaults for button labels, values of [aria](http://webaim.org/techniques/aria/) regions and labels, and values for plug-ins that cross structural elements.

The properties and their values explained below found in _course.json_. Reference [_course.json_](https://github.com/adaptlearning/adapt_framework/blob/master/src/course/en/course.json) on GitHub to see them properly formatted as JSON. [_Configuring General Settings_](https://github.com/adaptlearning/adapt_authoring/wiki) provides information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki). 

The order in which the properties appear in *course.json* is unimportant. And whether a group is required is often determined by whether the plug-in is being used.

### Attributes  

**_id** (string): Any value is acceptable, though `"course"` or a course code is often used.   

**_type** (string): Only one value is acceptable: `"course"`.  

**title** (string): This is the value assigned to the web document title.  

**displayTitle** (string):  Refer to your chosen menu (*example.json*, */templates/*menu*.hbs*) to see if this value is required.  

**description** (string):  Refer to your chosen menu (*example.json*, */templates/*menu*.hbs*) to see if this value is required.  

**body** (string):  Refer to your chosen menu (*example.json*, */templates/*menu*.hbs*) to see if this value is required.  

**_buttons** (object): The **buttons** group supplies label texts for the buttons used by questions. The five buttons labels (**_submit**, **_reset**, **_showCorrectAnswer**, **_hideCorrectAnswer**, **_showFeedback**) are applied to two buttons used by the core Question components. The use is governed by the configuration of the component that uses them. **_showCorrectAnswer** is enabled when **_canShowModelAnswer** is `true`. **_reset** is enabled when the value of **_attempts** is greater than 1. A third element, a text label, becomes visible when **_shouldDisplayAttempts** is `true`. It displays the values of **remainingAttemptsText** and **remainingAttemptText**. ARIA labels are not visible. They are used by assistive technology such as a screen reader when accessibility is enabled.  

**_globals** (object): The **globals** group provides ARIA labels for all of Adapt's core modules and installed plug-ins. It is divided into subgroups, organizing labels for **_components**, **_extensions**, **_menu**, and **_accessibility**.  When installing a component or extension that has followed Adapt's plug-in design standards, it is recommended to add an entry to **_globals**.  

**screenSize** (object): The **screen size** group allows pixel widths to be assigned to three device widths: **small**, **medium**, and **large**. Values assigned must be numbers only; include no measurement unit. Note: The screen sizes set the Adapt.device.width that is used within the application code. They are not referenced by the CSS theme for media queries. Set screen sizes for CSS media queries in *theme.json* located in the theme folder.  

**_latestTrackingId** (number): This value is maintained by Adapt's build process and by Grunt's `--tracking-reset` task. It is used to number the blocks that are tracked by a learning management system (LMS). Under normal conditions, there is no reason to change this.  

**_start** (object): When enabled, the optional **start** group provides a way of controlling which page of the course is viewed first. 

"_start": {
        "_isEnabled": true,
        "_startIds": [
            {
                "_className": ".size-small.touch, .size-medium.touch",
                "_id": "co-05",
                "_skipIfComplete": false
            },
            {
                "_className": ".size-small.no-touch, .size-medium.no-touch",
                "_id": "co-10",
                "_skipIfComplete": false
            }
        ],
        "_id": "course",
        "_force": true
    },

# *course.json*  

_course.json_ is located at [_/src/course/en/course.json_](https://github.com/adaptlearning/adapt_framework/blob/master/src/course/en/course.json). This required file is included with the installation of the Adapt framework and the Adapt authoring tool. 

>**Note**: What's the difference between _config.json_ and _course.json_? _config.json_ contains settings that determines how your Adapt project **functions**. Whereas _course.json_ is focused on **content** that is used throughout your course, oftentimes being reused by various components and other plug-ins.  

## Settings Overview  

Adapt employs a hierarchy of web elements to provide structure to course content: pages, articles, blocks, and components. The structure finds its root, the originating ID, in *course.json*. It supplies content that is used throughout the course and is not specific to any one of the structural elements.

The properties listed below and their values are used to configure an Adapt project. Reference [_config.json_](https://github.com/adaptlearning/adapt_framework/blob/master/src/course/config.json) on GitHub to see them properly formatted as JSON. [_Configuring General Settings_](https://github.com/adaptlearning/adapt_authoring/wiki) provides information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki).

### Attributes  

**_defaultLanguage** (string): This value repr

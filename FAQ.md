####<a name="afat"></a>What's the difference between the Adapt framework and the Adapt authoring tool?  
The Adapt framework contains in its code all the functionality needed to construct a responsive e-learning course. It is not dependent on the authoring tool at all.    

The Adapt authoring tool cannot function without the framework. When the tool is installed, the framework is installed with it. So why was the authoring tool developed? Since the framework has no graphic user interface, some find it a little intimidating to use. The authoring tool tries to bridge the gap between users who are comfortable working with command lines and the precision required by JSON and all that and users who are more confident when they are supported by an interface with text fields, menu selections, and buttons. These kinds of interfaces can really cut down on the number of errors.  

So courses can be built in either, but doing so in the stand-alone framework requires a little more technical prowess.  

-----------------------------

####<a name="aoab"></a>What's the difference between Adapt Origin and Adapt Builder?  
The Adapt authoring tool hasn't been released yet. While in development, it has been known by different names; but they both refer to the same thing: the Adapt authoring tool.  

-----------------------------

####<a name="cetp"></a>What's the difference between a component, an extension, a theme, a menu, and a plugin?    
The Adapt framework was designed to use a system of code modules. By encapsulating certain functionality in these modules, the developers provided a way to customize courses. If your course doesn't need SCORM reporting, you can take it out. If you need a question type that isn't bundled with Adapt, you can load it up.

**Plugins** are code modules that follow standards that allow them to be "plugged into" the Adapt framework. Components, extensions, themes, and menus work on this principle. 

**Components** are the visual blocks of content most often associated with the course content. They fall into two main categories: presentation and question. Some examples include text, graphic, accordion, multi-choice question, and matching.  

**Extensions** are characterized typically by functionality that extends across the course and may be applied to multiple items. Examples include trigger, assessment, and trickle.  

**Themes** contain the "look and feel" that is applied to a course. They typically provide the fonts, icons, styles, and perhaps some images, that establish the graphic design of the course. A theme can be "tweaked" while loaded, so one theme can serve as the foundation for many different looks. Adapt's bundled theme is called Vanilla.

**Menus** are types of gateways into pages of content. They present options to the learner. Sometimes they reflect sections of a topic. Boxmenu comes bundled with the Adapt framework. As one might infer, it displays content options in a grid of boxes. 

[[include:Test-Insert.md]]
# adapt-contrib-trickle  

**Trickle** is an *extension* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
It determines what portion of a page is presented to a learner and when the learner may advance to the next section. Using **Trickle** a course author may lock page elements (article or block), effectively hiding the portion of the page that follows. Clicking a button releases the lock and scrolls the page to the next portion. Properties that can be configured include requiring completion of components before advancing, style of button and the text that labels it, and step-locking behavior upon revisit.

[Visit the **Trickle** Wiki](trickle-wiki) for more information about its functionality and for explanations of key properties. 

<img src="" alt="Trickle in action">

##Installation

As one of Adapt's *[core extensions](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#extensions),* **Trickle** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Trickle** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-trickle`

    Alternatively, this extension can also be installed by adding the following line of code to the *adapt.json* file:  
    `"adapt-contrib-trickle": "*"`  
    Then running the command:  
    `adapt install`  
    (This second method will reinstall all plug-ins listed in *adapt.json*.)  

* If **Trickle** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).

## Settings overview

**Trickle** may be configured on two levels of the [content structure](https://github.com/adaptlearning/adapt_framework/wiki/Framework-in-five-minutes#content-structure): article (*articles.json*) and block (*blocks.json*). Attributes set in *articles.json* may be applied to the article alone or may be configured to apply to the article's blocks. **Trickle** properties set in *blocks.json* override settings in *articles.json*. The attributes listed below are properly formatted as JSON in [*example.json*](https://github.com/adaptlearning/adapt-contrib-pageLevelProgress/blob/master/example.json). Visit the [**Page Level Progress** wiki](pageLevelProgress/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki).

### Attributes

**_trickle** (object): The Trickle attributes group. It contains values for **_isEnabled**, **_scrollDuration**, **_autoScroll**, **_scrollTo**, **_onChildren**, **_button**, and **_stepLocking**.

>**_isEnabled** (string):  Can be set in *course.json*, *contentObjects.json*, *articles.json* and *blocks.json* to disable trickle where not required.  
  
>**_scrollDuration** (string):  Specifies the duration of the scroll animation in milliseconds.  
Default: `500`.  
  
>**_autoScroll** (string):  If set to `true`, will automatically scroll according to the directions described in the **_scrollTo** attribute.  
Default: `true`.  
  
>**_scrollTo** (string):  Signifies to where trickle should scroll when the relevant step is unlocked. 
`"@block +1"` - scroll forward to the next block. 
`"@article +2"` - scroll forward two articles. 
`".className"` - scroll to the specified classname. 
`"id"` - scroll to the give id. Default: `"@block +1"`.  
  
>**_onChildren** (string):  Used when an article should set trickle on all child blocks rather than trickle on the article. Set to `false` on the article to use trickle at article level.  
Default: `true`.   
  
>**_button** (): Button attributes group.  
  
>>**_isEnabled** (string):  If set to `false`, no button will be shown, step locking will work on component completion only and trickle will scroll to the relevant section if **_autoScroll** is set to `true`. Default:  `true`.  
  
>>**_styleBeforeCompletion*** (string):  Acceptable values are `"hidden"` and `"visible"`. Default: `"hidden"`.  

>>**_styleAfterClick** (string): Acceptable values are `"hidden"`, `"disabled"`, and `"scroll"`.  
Default: `"hidden"`.  
  
>>**_isFullWidth** (string):  Will position the button fixed to the bottom of the window. This option will force to `true`  **_isEnabled** in the **_stepLocking** attribute group (**_stepLocking._isEnabled: true**). When **_autoHide** is set to `true`, the button will fade-out when the learner scrolls up, away from the button. Default: `true`.  
  
>>**_autoHide** (string):  Will hide the button when it scrolls from view.  Will show the button when it scrolls into view. Default: `true`. 
  
>>**_className** (string):  Will add a class to the button container. Available option: `"trickle-round-arrow"`. `"trickle-round-arrow"` displays a round button with an arrow and no text instead of the classic square button with text. Default: `""`.  
  
>>**_text** (string):  Defines the default button text. Default: `"Continue"`.  
  
>>**_finalText** (string):  Defines the last item button text when set on the article with **_onChildren** set to `true`. Default: `true`.  

>>**_component** (string):  Defines the Trickle plug-in which should handle the interaction. At present only `"trickle-button"` is available but it is possible to create new plug-ins. Default: `"trickle-button"`.  
  
>**_stepLocking** (string):  Steplocking (section hiding) attributes group.  
  
>>**_isEnabled** (string):  Will allow trickle to truncate the page at the step until the user is allowed to move forward. Default: `true`.  
  
>>**_isCompletionRequired** (string):  Forces the user to complete the block/article before the step is unlocked. If the block/article is reset on a page revisit, the lock will be reapplied. Default: `true`.  
  
>>**_isLockedOnRevisit** (string):  On every page revisit the step will be relocked. Default: `false`.  


## Limitations

No known limitations.  

## Browser spec

This extension has been tested to the standard Adapt browser specification.

----------------------------
**Version number:**  2.0  
**Framework versions:**  2.0     
**Author / maintainer:** Adapt Core Team  
**Accessibility support:** WAI AA   
**RTL support:** yes  
**Cross-platform coverage:** Chrome, Chrome for Android, Firefox (ESR + latest version), IE 11, IE10, IE9, IE8, IE Mobile 11, iPhone (iOS 7+8), Safari iPad (iOS 7+8), Safari 8, Opera    

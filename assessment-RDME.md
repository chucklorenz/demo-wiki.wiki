# adapt-contrib-assessment  
    
**Assessment** is an *extension* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
It is a basic assessment for use with the Adapt framework. It is not a single [question component](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#question-components). It is an extension that provides a score for all the [question components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#question-components) contained within a single [article](https://github.com/adaptlearning/adapt_framework/wiki/Framework-in-five-minutes#content-structure) and that communicates the score to the LMS if so configured. It does not display results. Results are presented with the [Assessment Results](https://github.com/adaptlearning/adapt-contrib-assessmentResults) component (for the results from a single assessment) or the [Assessment Results Total](https://github.com/adaptlearning/adapt-contrib-assessmentResultsTotal) component (for the results from multiple assessments).

>**Important:**  
>The **Assessment** extension applies to the entire article. Since `_randomisation` may reorder blocks within the article, it is highly recommended to include only question components within the assessment article. The Results component should be placed in a separate article, *not* within the assessment article.  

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

<div float align=right><a href="#top">Back to Top</a></div>

## Settings overview

**Assessment** is configured with the attributes that follow. It is configured on three levels of the [content structure](https://github.com/adaptlearning/adapt_framework/wiki/Framework-in-five-minutes#content-structure): course (course.json), article (articles.json), and block (blocks.json). The attributes are so grouped below and are properly formatted as JSON in [example.json](https://github.com/adaptlearning/adapt-contrib-assessment/blob/master/example.json). Visit the [**Assessment** wiki](assessment/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki).   

### Attributes  

#### course.json  
The following attributes, set within course.json, configure the defaults for all assessments in the course. These attributes can be overridden on a per assessment basis by setting attributes of the same names in articles.json.

**_assessment** (object): The Assessment object that contains values for `_scoreToPass`, `_isPercentageBased`, and `_postTotalScoreToLms`. 

>**_scoreToPass** (integer): This is the achievement score required to pass the assessment. The learner's score must be greater than or equal to this score. It is the cumulative raw score needed to pass unless `_isPercentageBased` is set to `true`.

>**_isPercentageBased** (boolean): Determines whether the value of `_scoreToPass` should be treated as a percentage or as the raw score. For example, if `_isPercentageBased` is set to `true`, a `_scoreToPass` value of `60` will be treated as `60%`. 

>**_postTotalScoreToLms** (boolean): Specifies whether the total score (as a percentage) should be sent to the LMS. Acceptable values are `true` or `false`.   

<div float align=right><a href="#top">Back to Top</a></div>

#### articles.json  
The following attributes are appended to a particular article within articles.json. Multiple assessments may be used within a course, but they must be configured in separate articles.

**_assessment** (object): The Assessment object that contains values for `_isEnabled`, `_id`, `_isPercentageBased`, `_scoreToPass`, `_banks`, `_randomisation`,  `_questions`, `_postScoreToLms`, `_assessmentWeight`, `_isResetOnRevisit`, and `_attempts`.  

>**_isEnabled** (boolean): Turns the assessment on or off.  

>**_id** (string): This is a unique name for the assessment.  

>**_isPercentageBased** (boolean): Determines whether the value of `_scoreToPass` should be treated as a percentage or as the raw score. For example, if `_isPercentageBased` is set to `true`, a `_scoreToPass` value of `60` will be treated as `60%`.   

>**_scoreToPass** (number): This is the achievement score required to pass the assessment. The learner's score must be greater than or equal to this score. It is the cumulative raw score needed to pass unless `_isPercentageBased` is set to `true`.    

>**_postScoreToLms** (boolean): Specifies whether the total score (as a percentage) should be sent to the LMS. Acceptable values are `true` or `false`.   

>**_banks** (object): Contains attributes for controlling which questions the user should receive based on a series of banks/question buckets (use either _banks or _randomisation). Each item represents one [plug-in specific noun] and contains
values for [list of object properties].  

>>**_isEnabled** (boolean): true,  

>>**_split** (string): "2,1",  

>>**_randomisation** (boolean): true  

>**_randomisation** (object): Contains attributes for controlling how many random questions the user should receive (use either _banks or _randomisation). Each item represents one [plug-in specific noun] and contains values for [list of object properties].  

>>**_isEnabled** (boolean):    

>>**_blockCount** (number): 1  

>**_questions** (object): Contains attributes for overriding question component behaviours. Each item represents one [plug-in specific noun] and contains
values for [list of object properties].  

>>**_resetType** (string): "hard",  

>>**_canShowFeedback** (boolean): false  

>**_assessmentWeight** (number): If there are multiple assessments in the course, this value controls the proportion of the Lms score which is attributed to this assessment. 1 = 100%.    

>**_isResetOnRevisit** (boolean): Controls if the assessment should automatically reset (up to the number of available attempts) when a user revisits the page.  

>**_attempts** (number): Controls the number of attempts available to the user. -1/0/null/undefined/"infinite" = infinite attempts.  
<div float align=right><a href="#top">Back to Top</a></div>

#### blocks.json  


**_quizBankID** (string): Add the `_quizBankID` attribute to your blocks in order to organize the assessment article's blocks into banks. According to the `_assessment._banks._split` attribute from the assessment's article, a value of '2,1' in `_assessment._banks._split` would pick 2 questions from bank 1 and and one question from bank 2. Quiz bank id's are a 1 index string value.  
<div float align=right><a href="#top">Back to Top</a></div>

### Events

**assessments:register** 
Triggered when an assessment is registered, between app:dataReady and adapt:initialize events.  
Returns `stateObject`, `assessmentModel`  

**assessments:reset**  
Triggered when an assessment is reset.  
Returns `stateObject`, `assessmentModel`  

**assessments:complete** 
Triggered when the user submits the last question of an assessment.  
Returns `stateObject`, `assessmentModel`  

**assessment:complete** 
Triggered when the user submits the last question of the last assessment and the score is to be posted back to the LMS.  
Returns `stateObject`, `assessmentModel`  
<div float align=right><a href="#top">Back to Top</a></div>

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
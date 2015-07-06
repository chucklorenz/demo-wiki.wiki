#adapt-contrib-assessment

**Assessment** is an *extension* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
It is not a single [question component](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#question-components). It is an extension that provides a score for all the [question components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#question-components) contained within a single [article](https://github.com/adaptlearning/adapt_framework/wiki/Framework-in-five-minutes#content-structure) and that communicates the score to the LMS if so configured. It does not display results. Results are presented with the [Assessment Results](https://github.com/adaptlearning/adapt-contrib-assessmentResults) component (for the results from a single assessment) or the [Assessment Results Total](https://github.com/adaptlearning/adapt-contrib-assessmentResultsTotal) component (for the results from multiple assessments).

[Question components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#question-components) normally work independently of one another. They are sources for immediate feedback during the learning process. There are times, however, when question components are required to work together to test a learner's knowledge. The **Assessment** extension keeps track of performance across question components and displays it in the **Assessment Results** component and, if desired, transmits it to the learning management system (LMS). 

<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/assessment01.gif" alt="Assessment in action" alt="Assessment in action">

Secondary description.

<img src="https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/assessment02.gif" alt="Assessment" alt="assessment ">  
<div float align=right><a href="#top">Back to Top</a></div>

##Dependencies  

**Assessment** is dependent only on the presence of [question components](). But it is commonly used with all the following:
+ [question components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#question-components): to measure performance  
+ [Tutor](https://github.com/adaptlearning/adapt-contrib-tutor): to enable feedback from the [question components](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#question-components)
+ [Trickle](https://github.com/adaptlearning/adapt-contrib-trickle): to prevent the learner from advancing until a block of questions has been completed
+ [Spoor](https://github.com/adaptlearning/adapt-contrib-spoor): to transmit performance data to an LMS
+ [Assessment Results](https://github.com/adaptlearning/adapt-contrib-assessmentResults): to display performance data to the learner

<div float align=right><a href="#top">Back to Top</a></div>  

##Usage

###Installation

As one of Adapt's *[core extensions](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#extensions),* **Assessment** is included with the [installation of the Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) and the [installation of the Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki/Installing-Adapt-Origin).

* If **Assessment** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt CLI](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-assessment`

* If **Assessment** has been uninstalled from the Adapt authoring tool, it may be reinstalled using the [Plug-in Manager](https://github.com/adaptlearning/adapt_authoring/wiki/Plugin-Manager).  
<div float align=right><a href="#top">Back to Top</a></div>


### Configuration  

In Adapt an assessment is a group of questions resulting in a single score. It differs from a mere group of several question components in that it offers additional functionality:  
- the scores from the separate questions are combined  
- a passing score is specified  
- the assessment score may be passed to the LMS  
- "banks" may be established from which questions are drawn  
- randomisation may be introduced to the selection of questions  

To set up **Assessment**,  
1. Plan    
  1. Determine what performance factors need to be assessed and which question components are best suited for measuring them.  
  2. Keeping in mind that randomisation works by shuffling blocks, assign question components (and any presentation components such as Graphic needed for reference) to blocks.   
2. Implement Assessment   
  1. Create an article dedicated to the assessment. If you are working the framework, add the **Assessment** JSON attributes.   
  2. Add your blocks & components to the article.  
  3. Configure options: feedback, quiz banks, randomisation.  
3. Display Assessment Results  
  1. Add **Assessment Results** to a block that is *not* assigned to the same article as the assessment.  
  2. Configure the reporting bands and feedback.  


establish an article that will be used to contain the blocks and their question components. It is recommended that you avoid including any presentation components. 

<div float align=right><a href="#top">Back to Top</a></div>  

###Tips
+ Sometimes, it's not enough to just set pass or fail assessment feedback&mdash;a learner who's scored 79% might need different advice compared to a learner who's scored 35%. Use the scoring bands in [Assessment Results](https://github.com/chucklorenz/demo-wiki/wiki/assessmentResults-RDME) to associate particular feedback with certain performance ranges. You can set as many bands of feedback as you wish.

+ While measuring performance as percentage value is very common, it is not the only method. Scoring bands and pass mark can be configured to use question points. This is can be achieved by allocating a score value per question in the assessment and then setting the pass to occur once a predetermined score is achieved.  
For example, assume we decide to allocate questions the following points depending on the complexity:  
&nbsp;&nbsp;&#9675;&nbsp;&nbsp;simple questions might be allocated 0.5 points   
&nbsp;&nbsp;&#9675;&nbsp;&nbsp;normal questions 1 point  
&nbsp;&nbsp;&#9675;&nbsp;&nbsp;complex questions 2 points  
Let's say there are 10 questions per level of complexity, and the pass mark is set to 20 points. Achieving a pass now involves two factors: the number of questions answered correctly and the complexity of the question. A pass may be achieved by correctly answering a high number of the more simple questions or a lower number of the more complex questions. 

+ We’ve also added question banks and randomisation into the assessment. You can have as many question banks as you need and these can hold as many questions as needed. You can then configure the assessment to take, at random, any number of questions from each bank. The order of these questions can then be randomised before being presented to the learner (you can even randomise the order of the question options as well).<br><br>
You might have a bank of questions for each learning objective within your course or perhaps you’re using banks to hold and then randomly serve up a variety of simple, normal and complex questions as per the point’s example above. If you wanted an even more advanced assessment you might have three banks per learning objective to house the different question levels, configuring the difficulty of the assessment by both the pass mark and the mix of question difficulties being taken from each pot.  

+ Randomisation is done at the block level so keep this in mind when structuring your assessment. If you want to present randomised individual questions then keep them to one per block. If you need to present a graphic along with a question for it to make sense then again, find a way to ensure that all the information can be contained within a single block.

<div float align=right><a href="#top">Back to Top</a></div>  

### Settings overview

**Assessment** is configured with the attributes that follow. It is configured on three levels of the [content structure](https://github.com/adaptlearning/adapt_framework/wiki/Framework-in-five-minutes#content-structure): course (course.json), article (articles.json), and block (blocks.json). The attributes are so grouped below and are properly formatted as JSON in [example.json](https://github.com/adaptlearning/adapt-contrib-assessment/blob/master/example.json). Visit the [**Assessment** wiki](assessment/wiki) for more information about how they appear in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki).   

#### Attributes  

##### course.json  
The following attributes, set within course.json, configure the defaults for all assessments in the course. These attributes can be overridden on a per assessment basis by setting attributes of the same names in articles.json.

**_assessment** (object): The Assessment object that contains values for `_scoreToPass`, `_isPercentageBased`, and `_postTotalScoreToLms`. 

>**Pass Mark** (_scoreToPass): This is the achievement score required to pass the assessment. The learner's score must be greater than or equal to this score. It is the cumulative raw score needed to pass unless `_isPercentageBased` is set to `true`.

>**PercentageBased** (_isPercentageBased): Determines whether the value of `_scoreToPass` should be treated as a percentage or as the raw score. For example, if `_isPercentageBased` is set to `true`, a `_scoreToPass` value of `60` will be treated as `60%`. 

>**_postTotalScoreToLms** (boolean): Specifies whether the total score (as a percentage) should be sent to the LMS. Acceptable values are `true` or `false`.   

<div float align=right><a href="#top">Back to Top</a></div>

##### articles.json  
The following attributes are appended to a particular article within articles.json. Multiple assessments may be used within a course, but they must be configured in separate articles.

**_assessment** (object): The Assessment object that contains values for `_isEnabled`, `_id`, `_isPercentageBased`, `_scoreToPass`, `_banks`, `_randomisation`,  `_questions`, `_postScoreToLms`, `_assessmentWeight`, `_isResetOnRevisit`, and `_attempts`.  

>**Enabled** (_isEnabled): Turns the assessment on or off.  

>**_id** (string): This is a unique name for the assessment.  

>**PercentageBased** (_isPercentageBased): Determines whether the value of `_scoreToPass` should be treated as a percentage or as the raw score. For example, if `_isPercentageBased` is set to `true`, a `_scoreToPass` value of `60` will be treated as `60%`.   

>**Pass Mark** (_scoreToPass): This is the achievement score required to pass the assessment. The learner's score must be greater than or equal to this score. It is the cumulative raw score needed to pass unless `_isPercentageBased` is set to `true`.    

>**_postScoreToLms** (boolean): Specifies whether the total score (as a percentage) should be sent to the LMS. Acceptable values are `true` or `false`.   

>**_banks** (object): Contains attributes for controlling which questions the user should receive based on a series of question banks/buckets. Contains values for `_isEnabled`, `_split`, and `_randomisation`.   (Use either `_banks` or `_randomisation`; the value of their `_isEnabled` attributes must be opposite booleans.)

>>**_isEnabled** (boolean): Turns on or off the ability to use `_banks`.  

>>**_split** (string): This is a comma-separated list of numbers corresponding to the number of questions to be drawn from each identified block. a value of '2,1' in _assessment._banks._split would pick 2 questions from bank 1 and and one question from bank 2. Quiz bank id's are a 1 index string value.

>>**_randomisation** (boolean): true  

>**_randomisation** (object): Contains attributes for controlling how many random questions the user should receive (use either _banks or _randomisation). Each item represents one [plug-in specific noun] and contains values for [list of object properties].  

>>**_isEnabled** (boolean): Turns on or off the ability to use `_randomisation`.      

>>**_blockCount** (number): 1  

>**_questions** (object): Contains attributes for overriding question component behaviours. Each item represents one [plug-in specific noun] and contains
values for [list of object properties].  

>>**_resetType** (string): "hard",  

>>**_canShowFeedback** (boolean): false  

>**_assessmentWeight** (number): If there are multiple assessments in the course, this value controls the proportion of the Lms score which is attributed to this assessment. 1 = 100%.    

>**_isResetOnRevisit** (boolean): Controls if the assessment should automatically reset (up to the number of available attempts) when a user revisits the page.  

>**_attempts** (number): Controls the number of attempts available to the user. -1/0/null/undefined/"infinite" = infinite attempts.  
<div float align=right><a href="#top">Back to Top</a></div>

##### blocks.json  


**_quizBankID** (string): Add the `_quizBankID` attribute to your blocks in order to organize the assessment article's blocks into banks. According to the `_assessment._banks._split` attribute from the assessment's article, a value of '2,1' in `_assessment._banks._split` would pick 2 questions from bank 1 and and one question from bank 2. Quiz bank id's are a 1 index string value.  
<div float align=right><a href="#top">Back to Top</a></div>

## Limitations
 


## Browser spec

This component has been tested to the standard Adapt browser specification.

<div float align=right><a href="#top">Back to Top</a></div>
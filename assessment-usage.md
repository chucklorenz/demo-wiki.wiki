:exclamation: Do not edit this page. Edit the repo wiki. :exclamation: 

##Usage  
Bullets describing situations **Assessment** is good at addressing. 

### Configuration  

In Adapt an assessment is a group of questions resulting in a single score. It differs from a mere group of several question components in that it offers additional functionality:  
- the scores from the separate questions are combined  
- a passing score is specified  
- the assessment score may be passed to the LMS  
- "banks" may be established from which questions are drawn  
- randomisation may be introduced to the selection of questions  

To set up **Assessment**,  
<ol>
<li>Plan<ol>
<li>Determine what performance factors need to be assessed and which question components are best suited for measuring them.</li>
<li>Keeping in mind that randomisation works by shuffling blocks, assign question components (and any presentation components such as Graphic needed for reference) to blocks. </li>
</ol></li>
<li>Implement Assessment<ol>
<li>Create an article dedicated to the assessment. If you are working with the framework, add the <strong>Assessment</strong> JSON attributes.</li>
<li>Add your blocks & components to the article.</li>
<li>Configure options: feedback, quiz banks, randomisation.</li>
</ol></li>
<li>Display Assessment Results<ol>
<li>Add <strong>Assessment Results</strong> to a block that is <em>not</em> assigned to the same article as the assessment.</li>
<li>Configure the reporting bands and feedback.</li>
</ol></li>
</ol>  
<div float align=right><a href="#top">Back to Top</a></div>  

###Tips
+ Sometimes, it's not enough to just set pass or fail assessment feedback&mdash;a learner who's scored 79% might need different advice compared to a learner who's scored 35%. Use the scoring bands in [Assessment Results][5] to associate particular feedback with certain performance ranges. You can set as many bands of feedback as you wish.

+ While measuring performance as percentage value is very common, it is not the only method. Scoring bands and pass mark can be configured to use question points. This is can be achieved by allocating a score value per question in the assessment and then setting the pass to occur once a predetermined score is achieved.  
For example, assume we decide to allocate questions the following points depending on the complexity:  
&nbsp;&nbsp;&#9675;&nbsp;&nbsp;simple questions might be allocated 0.5 points   
&nbsp;&nbsp;&#9675;&nbsp;&nbsp;normal questions 1 point  
&nbsp;&nbsp;&#9675;&nbsp;&nbsp;complex questions 2 points  
Let's say there are 10 questions per level of complexity, and the pass mark is set to 20 points. Achieving a pass now involves two factors: the number of questions answered correctly and the complexity of the question. A pass may be achieved by correctly answering a high number of the more simple questions or a lower number of the more complex questions. 

+ We’ve also added question banks and randomisation into the assessment. You can have as many question banks as you need and these can hold as many questions as needed. You can then configure the assessment to take, at random, any number of questions from each bank. The order of these questions can then be randomised before being presented to the learner (you can even randomise the order of the question options as well).<br><br>
You might have a bank of questions for each learning objective within your course or perhaps you’re using banks to hold and then randomly serve up a variety of simple, normal and complex questions as per the point’s example above. If you wanted an even more advanced assessment you might have three banks per learning objective to house the different question levels, configuring the difficulty of the assessment by both the pass mark and the mix of question difficulties being taken from each pot.  

+ Randomisation is done at the block level so keep this in mind when structuring your assessment. If you want to present randomised individual questions then keep them to one per block. If you need to present a graphic along with a question for it to make sense, assign them to the same block. It is the only way to guarantee that the two will always be presented together.  

+ See the documentation on [Trickle](https://github.com/adaptlearning/adapt-contrib-trickle/wiki) for some tips on how you can add this plugin to **Assessment** to good effect.

<div float align=right><a href="#top">Back to Top</a></div>  

[1]: https://github.com/adaptlearning/adapt_framework  
[2]: https://github.com/adaptlearning/adapt_authoring  
[3]: https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework#question-components  
[4]: https://github.com/adaptlearning/adapt-contrib-assessmentResults
[5]: https://github.com/adaptlearning/adapt-contrib-assessmentResults/wiki
[6]: https://github.com/adaptlearning/adapt-contrib-assessment
[7]: https://github.com/adaptlearning/adapt_authoring/wiki
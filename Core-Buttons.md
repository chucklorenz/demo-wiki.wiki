Applies to   
Adapt framework: v2.0+
Adapt authoring tool: v0.2+

The Adapt framework provides a core set of buttons intended to be used with question components.  

<image of buttons>  

All question components are expected to extend [_questionView.js_](#). _questionView.js_ builds these buttons using [_buttonView.js_](#) and takes label text from the model.  

### Attributes  


### Button Labels  

Text values for button labels can be set in two places:  

* **course.json:**  When button values are provided in _course.json_, they will apply to all question components.   
Example JSON:
````
"_buttons": {
        "submit": "Submit",
        "reset": "Reset",
        "showCorrectAnswer": "Correct Answer",
        "hideCorrectAnswer": "My Answer",
        "showFeedback": "Feedback",
        "remainingAttempts": "attempts remaining",
        "remainingAttempt": "final attempt"
    }
````

* **components.json:** When button values are provided in _components.json_, they will override what is provided in _course.json_.  
Example JSON:
````
"_buttons": {
      "_submit": {
        "buttonText": "Submit",
        "ariaLabel": "Select here to submit your answer."
      },
      "_reset": {
        "buttonText": "Reset",
        "ariaLabel": ""
      },
      "_showCorrectAnswer": {
        "buttonText": "Correct Answer",
        "ariaLabel": ""
      },
      "_hideCorrectAnswer": {
        "buttonText": "My Answer",
        "ariaLabel": ""
      },
      "_showFeedback": {
        "buttonText": "Show feedback",
        "ariaLabel": ""
      },
      "remainingAttemptsText": "attempts remaining",
      "remainingAttemptText": "final attempt",
      "disabledAriaLabel": "This button is disabled at the moment"
    }
````

For ease of maintenance, it is recommended that default values be set in _course.json_ and that values be set in _components.json_ only for those components that require different labels. Components that will use the default values in _course.json_ do not need to provide button properties in _components.json_.


### Button Templates and Styling

Themes are expected to provide a template and CSS/Less for the buttons (typically named _buttons.hbs_ and _buttons.less_, respectively). If a component provides its own _buttons.hbs,_ it will be overridden by the theme's _buttons.hbs._   

To style buttons:  
* Directly modify the theme's _buttons.hbs_ and _buttons.less_, **OR**  
* Add a custom/bespoke class to the theme that includes the buttons' containing `div` among the selectors. Then add the class name to the component's `_classes` property. _Avoid class names already in use by the theme._
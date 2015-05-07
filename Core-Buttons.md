Applies to   
Adapt framework: v2.0+
Adapt authoring tool: v0.2+

The Adapt framework provides a core set of buttons intended to be used with question components.  

<image of buttons>  

All question components are expected to extend [_questionView.js_](#). _questionView.js_ builds these buttons using [_buttonView.js_](#) and takes label text from the model.

### Button Labels  

Text values for button labels can be set in two places:  

* **course.json:**  When button values are provided in _course.json_, they will apply to all question components.  

* **components.json:** When button values are provided in _components.json_, they will override what is provided in _course.json_.  

For ease of maintenance, it is recommended that default values be set in _course.json_ and that values be set in _components.json_ only for those components that require different labels. Components that will use the default values in _course.json_ do not need to provide button properties in _components.json_.


### Button Templates  
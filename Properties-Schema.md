####What is *properties.schema?*  

**_properties.schema_** is a JSON file that is provided by a plug-in. It informs the Adapt authoring tool what configuration data is required from the course author and what type of field input the authoring tool should use to gather that data. It is the point of contact between the authoring tool, the plug-in, and the course author who configures it. As such, every property that appears in the plug-in's model *that is intended to be configurable by the course author* must be appear in the *properties.schema.* Also it must include those properties that the authoring tool expects to be present in a plug-in.   

####What does it contain 

####How to Create a *properties.schema*  

Who likes to start with a blank canvas?! Identify which [core plug-in](https://github.com/adaptlearning/adapt_framework/wiki/Core-Plug-ins-in-the-Adapt-Learning-Framework) has configuration needs most similar to your plug-in, copy it, and modify it.

####Options for Input Types  

"inputType": "Text"  
"inputType": {"type": "Boolean", "options": [true, false]}  
"inputType": "Asset:image"  
"inputType": "TextArea"  
"inputType": "Number"  


"enum": ["full-width", "half-width", "both"],
      "default": "full-width",
      "editorOnly": true

`"type": "boolean"` 
`"type": "number"` 
`"type": "array"` 
`"type": "string"`  
`"type": "object"` 

####Options for Data Validation    

>Notes for composition:  
>+ reference core plug-ins as models
>+ must address use with extensions

```JSON
{
  "type":"object",
  "$schema": "http://json-schema.org/draft-04/schema",
  "id": "http://jsonschema.net",
  "$ref": "http://localhost/plugins/content/component/model.schema",
  "properties":{
     "instruction": {
      "type":"string",
      "title": "Instruction text"
    },
    "_attempts": {
      "type":"number",
      "required":true,
      "default":1,
      "minimum": 1,
      "title": "Number of attempts"
    },
    "_isRandom": {
      "type":"boolean",
      "required":true,
      "default":false,
      "title": "Random order"
    },
    "_questionWeight": {
      "type":"number",
      "required":false,
      "title":"Question weight"
    },
    "_selectable": {
      "type":"number",
      "required":true,
      "minimum": 1,
      "default":1,
      "title": "Number of items to select"
    },
    "_buttons": {
      "type":"object",
      "title": "Buttons",
      "properties":{
        "hideCorrectAnswer": {
          "type":"string",
          "title": "Hide correct answer button label"
        },
        "reset": {
          "type":"string",
          "title": "Reset button label"
        },
        "showCorrectAnswer": {
          "type":"string",
          "title": "Show correct answer button label"
        },
        "submit": {
          "type":"string",
          "title": "Submit button label"
        }
      }
    },
    "_feedback": {
      "type":"object",
      "required":true,
      "title": "Feedback text",
      "properties":{
        "_incorrect": {
          "type":"object",
          "required":true,
          "title": "Feedback for incorrect answers",
          "properties":{
            "final": {
              "type":"string",
              "required":true,
              "minLength": 1,
              "title": "Incorrect final answer"
            },
            "notFinal": {
              "type":"string",
              "title": "Incorrect non final answer"
            }
          }
        },
        "_partlyCorrect": {
          "type":"object",
          "required":true,
          "title": "Feedback when answer is partly correct",
          "properties":{
            "final": {
              "type":"string",
              "required":true,
              "title": "Partially correct final answer",
              "minLength": 1
            },
            "notFinal": {
              "type":"string",
              "title": "Partially correct non final answer"
            }
          }
        },
        "correct": {
          "type":"string",
          "required":true,
          "title": "Feedback for correct answer",
          "minLength": 1
        }
      }
    },
    "_items": {
      "type":"array",
      "required":true,
      "minItems": 1,
      "maxItems": 8,
      "title": "Answers",
      "items": {
        "type":"object",
        "required":true,
        "properties":{
          "_graphic": {
            "type":"object",
            "required":true,
            "title": "Graphic",
            "properties":{
              "alt": {
                "type":"string",
                "required":false,
                "title": "Alternative text"
              },
              "large": {
                "type":"string",
                "required":true,
                "title": "Large graphic asset",
                "minLength": 1
              },
              "small": {
                "type":"string",
                "required":true,
                "title": "Small graphic asset",
                "minLength": 1
              },
              "title": {
                "type":"string",
                "required":true,
                "title": "Graphic title",
                "minLength": 1
              }
            }
          },
          "_shouldBeSelected": {
            "type":"boolean",
            "required":true,
            "default":false,
            "title": "Correct answer"
          },
          "text": {
            "type":"string",
            "required":false,
            "title": "Answer text"
          },
          "feedback": {
            "type":"string",
            "required":false,
            "title": "Incorrect answer feedback (Number of items to select must be 1)"
          }
        }
      }
    }
  }
}
```
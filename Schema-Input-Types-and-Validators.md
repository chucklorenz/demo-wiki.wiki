In order to configure a plug-in in the Adapt authoring tool, the plug-in must supply a file named [*properties.schema*](https://github.com/chucklorenz/demo-wiki/wiki/Properties-Schema). Its purpose is to specify which HTML input should be used to gather the necessary configuration data. Below are lists of *input types* and data *validators* that are recognised by the authoring tool. 

### Options for Input Types

Adapt authoring tool utilizes https://github.com/powmedia/backbone-forms. More details there.   
- `"inputType": "Text"`  
- `"inputType": "TextArea"`  
- `"inputType": {"type": "Boolean", "options": [true, false]}`  
- `"inputType": "Asset:image"`  
- `"inputType": "Asset:video"`  
- `"inputType": "Asset:audio"`  
- `"inputType": "Asset:other"` (for use with PDFs, docs, etc.)  
- `"inputType": "Number" "validators": ["number"]`  
- `"inputType": {"type": "Select", "options": ["document", "media", "link"]}`  
- `"inputType": {"type": "Select", "options": ["inview", "allItems"]}`  
- `"inputType": {"type": "Select", "options": ["hidden", "visible"]}`  
- `"inputType": {"type": "Select", "options": ["page", "block", "component"]}`  
- `"inputType": {"type": "Select", "options": ["document", "media", "link"]}`  
- `"inputType": "QuestionButton"` (textInput) Are values case-sensitive? Can new types be proposed to the authoring tool?  
Does every Select require an "enum"? e.g., "enum": ["inview", "allItems"] Boolean input does not require an enum. Every input must supply a default, though String can be an empty string.  

"enum": ["full-width", "half-width", "both"], "default": "full-width", "editorOnly": true  

"type": "boolean" "type": "number" "type": "array" "type": "string"  
"type" must match the options presented in Select. ? Can Select options only be string? Can they be Number? (Boolean has its own inputType)?

"default": 60  

###Options for Data Validation  

`"number"`, `"required"`, `"regexp"`, `"number"`, `"email"`, `"match"`
Validators are maintained in frontend\src\core\libraries\backbone-forms.js  
Custom validators may be registered by using Origin.scaffold.addCustomValidator(name, validatorMethod) per scaffold.js  
?how to implement a custom validator?  

"validators": ["number"]  
"validators": ["required"] ?Must this be used with "required":true?   

"validators": ["required", "number"]  
# How to Lock Menu Items

## The Scenario  
A course presents a number of menu items to the learner. Of this number, only the first is enabled. After the learner completes the first, the other menu items (or some subset) are enabled and the learner now has access.

## How To 

1. Ensure your framework is ^2.0.9
2. Ensure the menu includes [code snippet](https://github.com/adaptlearning/adapt-contrib-boxmenu/blob/master/js/adapt-contrib-boxmenu.js#L37), but implement menu as normal.
3. Add your "_lockType" to *course.json*
4. Style CSS and/or adjust JavaScript based on class locked.

## Lock Types
### sequential
### unlockFirst
### lockLast
### custom

CSS
_isComplete
_force

*src/core/js/models/adaptModel.js*
Matt: please note that I have instructed that all lockTypes including custom to be assigned in course.json, and that custom requires an additional assignment of `_lockedBy`in contentObjects.json.

Complete page: Developers Guide: Menu. How to ensure the menu can be locked. 
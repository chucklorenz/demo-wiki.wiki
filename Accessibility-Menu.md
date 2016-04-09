# Accessibility

1. What is meant by accessibility? 
2. For the learner: How does the accessibility feature function in Adapt?
    - tab
3. For the course author: Make your course accessible.
    - enable accessibility
    - use plug-ins that support accessibility (how to check)
    - add globals for non-core plug-ins (review globals for core plug-ins)
    - images
        - no-state
        - alt='' (for validation); alt='some text'; link resource for deciding deserves an alt value 
4. For the plug-in developer: Make your plug-in accessible. 
    - Accessibility: worked example (https://github.com/adaptlearning/adapt_framework/wiki/Accessibility:-worked-example)

## What is meant by accessibility? 

Accessibility is a short way of referring to:   
- the features in Adapt that make content usable to persons with low- or no-vision and to those who do not use a mouse;
- industry standards such as the W3C's [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/intro/wcag) and national standards such as BS 8878:2010 in the UK and section 508 in the US.  

## How does the accessibility feature function in Adapt?  

All Adapt courses have the accessibility feature built-in. It must be enabled by the course author and activated by the learner.

To activate the accessibility feature while viewing a course, press the keyboard's Tab button.

Once the feature is activated, pressing the Tab key navigates the learner through content, focused content regions are highlighted within an outline, and ARIA labels are enabled for screen readers.  

## Make your course accessible.  

To ensure a course is accessible to the learner, the course author takes several steps. 

### Enable accessibility

To enable accessibility in a course while working in the Adapt authoring tool, set accessibility to true in the Project Settings. To enable accessibility while working in the Adapt framework, set "_isEnabled" to true within the "_accessibility" section of *config.json*. If accessibility is not enabled, the learner cannot activate the feature.

### Use plug-ins that support accessibility  

All plug-ins (components, extensions, menus, and themes) bundled with the Adapt framework and authoring tool support accessibility. This means their code includes [ARIA roles, regions, and labels](https://www.w3.org/WAI/intro/aria). 


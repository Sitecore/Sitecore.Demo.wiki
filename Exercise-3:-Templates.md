# Exercise 3

In this exercise we create the data model for the feature module and wire it up to the pages in the website

## Working with feature templates

1. In Sitecore:
    1. Create a template "_Event" under "/sitecore/templates/feature/event"
    1. Add the following Fields: 
        * Title: single-line text
        * Description: rich text
        * Date: date
        * Venue: single-line text
        * Venue Address: multi-line text
    1. Add default values
        * Set $name on all title fields
2. In Visual Studio feature project:
    1. Reference "/lib/Sitecore/Sitecore.Kernel.dll"
    1. Create "Templates.cs" in the root of the feature module
    1. Add the template and field constants. [See this file](https://github.com/Sitecore/Sitecore.Demo.Group/blob/feature/events/src/Feature/Events/code/Templates.cs)
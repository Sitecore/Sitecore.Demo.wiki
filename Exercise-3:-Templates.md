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
3. Under /templates in Sitecore:
    1. Create a new "Event" page type template under "/sitecore/templates/project/group/page types"
        * Add the following base templates
            * templates/foundation/assets/_PageAssets
            * templates/feature/metadata/_PageMetadata
            * templates/feature/social/_OpenGraph
            * templates/foundation/indexing/_IndexedItem
            * templates/feature/maps/_MapPoint
            * templates/feature/events/_Event
        * Set the icon to "/Applications/32x32/history.png"
        * Add default values
            * Set $name on all title fields
    2. Create a "Event List" page type template by duplicating the "News List Page Type"
        * Add the following base templates
            * templates/foundation/assets/_PageAssets
            * templates/feature/metadata/_PageMetadata
            * templates/feature/social/_OpenGraph
            * templates/foundation/indexing/_IndexedItem
            * templates/feature/navigation/_Navigable
            * templates/feature/pagecontent/_HasPageContent
        * Set the icon to "/Applications/32x32/folder_time.png"
        * Add default values
            * Set $name on all title fields
            * Configure insert options and add the "Event" page type
    3. Configure insert options on standard values on the "Home Page" template
        * Add the "Event List" to the insert options
3. Under /content in Sitecore
    1. Create a new page "Events" under the home page for the group site
        * Use the "Event List" template
    2. Create some test events under the newly created event list page
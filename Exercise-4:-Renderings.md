# Exercise 4

In this exercise, we will create the renderings which shows the feature content as well as configure the overall page layouts for the new page types.

## Configuring Renderings for feature modules

1. In the feature module project in Visual Studio 
    1. Add the following references: 
        * Sitecore.Kernel
        * Sitecore.Mvc
        * Sitecore.Foundation.Dictionary
        * Sitecore.Foundation.SitecoreExtensions
        * Sitecore.Foundation.Alerts
    2. Under /Views/Events, create following razor views:
        * EventContent.cshtml - [See content](https://github.com/Sitecore/Sitecore.Demo.Group/blob/feature/events/src/Feature/Events/code/Views/Events/EventContent.cshtml)
        * Venue.cshtml - [See content](https://github.com/Sitecore/Sitecore.Demo.Group/blob/feature/events/src/Feature/Events/code/Views/Events/Venue.cshtml)
        * EventList.cshtml - [See content] (https://github.com/Sitecore/Sitecore.Demo.Group/blob/feature/events/src/Feature/Events/code/Views/Events/EventList.cshtml)
    3. Publish the project to the website
2. Under /layout in Sitecore 
    1. Create the following renderings under `/sitecore/layout/renderings/feature/events`
        * Event Content
            * Set the Path to `/views/events/eventcontent.cshtml`
        * Venue
            * Set the Path to `/views/events/venue.cshtml`
        * Event List
            * Set the Path to `/views/events/eventlist.cshtml`
3. In Sitecore, under `/sitecore/templates/project/group`
    1. Open the presentation details for the "Article" page type
        * Click "Copy To" on the shared layout for the default device
        * Select the "Event" page type as the target
    1. Open the presentation details for the "Event" page type
        * Remove the following renderings:
            * Page Header Image
            * Page Title
            * Page Body
        * Add the following renderings:
            * renderings/feature/Events/Event Content (placeholder: /page-layout/section/col-wide-1)
            * renderings/feature/Events/Venue (placeholder: /page-layout/section/col-narrow-1)
            * renderings/feature/Events/Map (placeholder: /page-layout/section/col-narrow-1)
        * Open the component properties on the Map rendering
            * Set "Zoom Level" to 15
    1. Open the presentation details for the "News List" page type
        * Click "Copy To" on the shared layout for the default device
        * Select the "Event List" page type as the target
    2. Copy layout from News List to Event List
        * Remove the following renderings:
            * News List
        * Add the following renderings:
            * renderings/feature/Events/Event List (placeholder: /page-layout/section/col-huge)
    3. Open the group website and navigate to the "Events" page in the top menu

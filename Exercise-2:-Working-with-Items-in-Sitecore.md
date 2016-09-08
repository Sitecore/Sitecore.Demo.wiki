#Exercise 2

In this exercise we hook up the new feature module to work with items in Sitecore.

## Working with Items in Sitecore

1. Open the Content Manager in Sitecore
    1. Create the folder /templates/Feature/Events
    1. Create the folder /renderings/Feature/Events
1. Open the Feature project in Visual Studio 
    1. To the App_Config/Feature folder, add a new file "Feature.Events.Serialization.config"
    2. Add the Unicorn configurtation to the file. [See this file](https://github.com/Sitecore/Sitecore.Demo.Group/blob/feature/events/src/Feature/Events/code/App_Config/Include/Feature/Sitecore.Feature.Events.Serialization.config)
1. Publish the file or project in Visual Studio
1. Serialize the items through Unicorn
    1. Open http://habitat.dev.local/unicorn.aspx
    2. Find the "Feature.Events" configuration and press the "Reserialize" button

### Feature.Events.Serialization.config

```xml
<configuration xmlns:patch="http://www.sitecore.net/xmlconfig/">
  <sitecore>
    <unicorn>
      <configurations>
        <configuration name="Feature.Events" description="Events content" dependencies="Foundation.Serialization" patch:after="configuration[@name='Foundation.Serialization']">
          <targetDataStore physicalRootPath="$(sitecore.demo.group.sourceFolder)\feature\events\serialization" type="Rainbow.Storage.SerializationFileSystemDataStore, Rainbow" useDataCache="false" singleInstance="true" />
          <predicate type="Unicorn.Predicates.SerializationPresetPredicate, Unicorn" singleInstance="true">
            <include name="Sitecore.Feature.Events.Templates" database="master" path="/sitecore/templates/Feature/Events" />
            <include name="Sitecore.Feature.Events.Renderings" database="master" path="/sitecore/layout/renderings/Feature/Events" />
          </predicate>
          <syncConfiguration type="Unicorn.Loader.DefaultSyncConfiguration, Unicorn" singleInstance="true" updateLinkDatabase="false" updateSearchIndex="true" maxConcurrency="1" />
        </configuration>

      </configurations>
    </unicorn>
  </sitecore>
</configuration>
```
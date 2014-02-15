The first thing you will want to do is establish the default behavior of your XQuerrail application. This is configured in the `/_config/config.xml`.  XQuerrail by default is configured to act as an html/rest based application.  This means that any requests that do not specify a format extension such as .html or .xml will automatically be routed to the html engine for processing.  In order to configure your first app you will only need to configure the `<application/>` definition.

##Configuring your application and the default conventions for your application
* Locate the default entry in your `config.xml` called `<application name="demo">...`
* Here is an example of the demo configuration:
```xml
    <application name="demo" namespace="http://xquerrail.com/demo" uri="/demo">
        <domain resource="/demo/domains/application-domain.xml" />
        <script-directory value="/demo/resources/js/"/>
        <stylesheet-directory value="/demo/resources/css/"/>
        <default-template value="main"/>
    </application>
```
`@name` - is named that is used to reference your application and defines the tag for various configuration options.
`@namespace` - Establishes the default namespace that will be used across your application code.  The namespace should be meaningful to your application.  
`@uri` - is the directory where the source code for your application will reside.  XQuerrail will use this to establish calls to your application controllers/views and other features exposed from your application.
`<domain @resource="..."/>` - Is the default entry domain used by your application.  This must be present to use any dynamic scaffolding (see Domain Models).
`<script-directory value="..."/>` - Configures the location of your application specific javascript resources.    
`<stylesheet-directory value="..."/>` - Configures the location of your application specific css files.  
`<default-template value="..."/>` - Configures the default template used to when a template is not specified by your controllers or the `<default-template>` in the /config/default-template

##Structuring your Application Directory
It is important to establish a property application directory structure in order for XQuerrail to route calls appropriately to your application.  The following outlines the directory structure required by a xquerrail applicaton.

The default configuration of XQuerrail is as follows:
```

 /src/
   /_config/
   /_framework/
   /demo/
   /myapplication/
     /controller/
     /domains/
     /models/
     /tags/
     /templates/ 
     /views/
  /resources/
 
```

###Defining the application structure

`/your-application-directory/`

  `/controller/`[Required] - Contains all controllers for your application.  XQuerrail will look into this directory when routing calls to your application.

  `/domains/`[Required] - Contains all domain configuration. The `application-domain.xml` is required if using any dynamic scaffolding features in XQuerrail.

  `/resources/` - While note specifically required ,the resource directory should match your naming conventions for your public /resources/ directory.  

  `/tags/`[Required] - Contains all the custom tags for your application.  Tags provides a mechanism to create your own custom tab libraries used in your templates and views.

  `/templates/`[Required] - Contains all the templates specified for your applications.

  `/views/`[Required] - Is the directory where your application views will be maintained. The convention for creating views are based on the names of your controllers.  So if you defined a controller named foo then you will create a folder called `/your-application/views/foo/`.  
 

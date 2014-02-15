Getting started with XQuerrail is pretty straightforward. You will need to configure your MarkLogic Database and Application servers and configure some settingsin your application server.

## Installation Instructions
* Download XQuerrail2 from git.
* Install into local machine accessible from your MarkLogic install.
* Create a database and forest to house your application

###Setup for application server
* Create an http application server that points to the XQuerrail2 source.
*  Set the root to `{filesystem-dir}/src` directory
*  Set the rewriter to `/_framework/rewriter.xqy`
 * If you are using application-level security you will need to configure the **anonymous-user** and **xquerrail **roles to ensure you have the appropriate access to your application code.
 * See (roles and user setup page)
* Navigate to the url specified by the application server.

##XQuerrail Basics
Out of the box when you download xquerrail2 there is a demo application that is prewired with some basic templates and views to get you started.  The first thing you will want to establish the definition of your application. All configuration files for xquerrail2 are located in the `/_config/` directory.

###Configuration Files
All configuration files are located under the `/src/_cof directory:
* `config.xml` - Provides the configuration options for the xquerrail framework and all applications
* `routes.xml` - Defines the how xquerrail will route incoming url-requests to controllers and resources. See Routing for specific details on how to configure routing.
* `ml-security.xml` - Defines the configuration for using the ml-security interceptor. This provides basic support for using application-level authentication. You can adapt this interceptor to support write your own custom authentication provider.
* `compressor.xml` - Defines the configuration for using the compressor interceptor. The compression interceptor allows for the ability to configure compression of output for controllers.



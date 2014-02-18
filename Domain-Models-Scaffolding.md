XQuerrail provides a way to dynamically define model code and controllers through configuration, rather than hand-coded CRUD and Controller Code.  This is done though defining an application-domain.xml file in your `/{application-name}/domains/application-domain.xml`.  This is the entry point for defining models and controllers, that will be dynamically managed by the XQuerrail framework.  There are three main defintions in a XQuerrail domain.


###Configuring your XQuerrail Domain
The `application-domain.xml` file is the starting place for defining a domain.  The definition of a domain file is specified by the `domain.xsd` located in `/_framework/schemas/domain.xsd`.  The purpose of the domain xml file is it holds your "Problem Domain" in the most common sense.  Within your domain file you will define things like, your domain namespace, models(Classes), optionlist(enumerations) and controllers(Controller for your model instances). The basic definition of a application-domain.xml is as follows:

```xml
<domain xmlns="http://xquerrail.com/domain"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://xquerrail.com/domain ../../_framework/schemas/domain.xsd">
    <name>{application-name}</name>
    <content-namespace prefix="{content-prefix}" namespace-uri="{your-application-namespace}"/>
    <application-namespace prefix="content" namespace-uri="{your-content-namespace}"/>
    <default-collation>{your-default-content-collation}</default-collation>
    <!--Implement a base class to inherit metadata-->
    <!--Define your models-->
    <model name="{model-name}">...</model>
    <!--Define your optionlist's-->
    <optionlist name="colors">...</optionlist>
    <!--Define your controllers-->
    <controller name="{controller-name}" model="{model-name}"/>
</domain>
```

> There is no particular order in which you must place your models, optionlists and controllers.  But the general order is Models >  OptionList > Controllers.  

### Models
A model represents the definition of the **"object's"** or **classes** in your domain.  The purpose of the model is to define the fields(elements|attributes|containers) that form the structure of the schema and the persistence of the model instances in the database. 

###Defining a Model

The basic structure to define a model is to create an `<model/>` element and implement the required attributes/elements. The following table defines the required attributes and their usage:

<table cellpadding="1" cellspacing="1">
 <tr><th>Option</th>
     <th>Requirement</th>
     <th>Description</th>
</tr>
<tr>
  <td>**@name**</td>
  <td>Required</td>
  <td>Represents the canonical name of the model, which will be used as the root element of the model when persisted in the database. The name must be a </td>
</tr>
<tr>
  <td>**@persistence**</td>
  <td>Required</td>
  <td valign="top">Persistence can be defined as:
   <ul>
     <li>`document` - Creates all instances of a model in a single xml file with a defined root element.  The document persistence is good when defining code tables or lookups where there are a relatively small number of entries. 
     <li>`directory` - Creates each document in a given directory.  This option is better used when there will be many elements that do not fit in a single document.</li>
     <li>`abstract` - Creates an abstract set of elements that can be used to derive other models.  Abstract models cannot be persisted in the database, but can be used to provide generic query against any derived models.</li>
     </ul>
  </td>
</tr>
<tr>
  <td>**@label**</td>
  <td>Required</td>
  <td>The label is used for expressing descriptive labels for the model. This is used extensively in the views for HTML.</td>
</tr>
<tr>
  <td>**@key**</td>
  <td>Required</td>
  <td>The key attribute defines the unique identifier for a given model.  Each model must define a unique identity usually specified by an element with the "identity" type or using the `@identity="true"` for a given field. It is common for a missing range index exception being thrown, when the element that defines the @key attribute is not present or is misnamed for the given model.</td>
</tr>
<tr>
  <td>**@keyLabel**</td>
  <td>Required</td>
  <td>The `@keyLabel` is the readable name for the element instance.  This is often used as the human readable value for the element.  For example the `uuid` which is very unreadable, but may representing a value such as `"United States of America"`. This makes lookup value human readable </td>
</tr>
<tr>
  <td>**@extends**</td>
  <td>Optional</td>
  <td>The `@extends` attribute defines a base model that can be used to provide common fields or derive new models under a common base class.  A model that extends a extension model inherits all the fields defined for that class,  but does not inherit any other attributes defined. See [Using Abstract Models]()</td>
</tr>
<tr>
  <td>**@class**</td>
  <td>Optional</td>
  <td>The class is actually a selector like a css class, but can be used to group a specific type of elements that can be accessed via reference from a field definition. The class can be a descriptor such as `"alertable reportable"`</td>
</table>

###Using Abstract Models
Often times there are global elements that are defined for every instance created in the database . XQuerrail supports this by allowing a single level of inheritance so you can define global properties and inherit those properties by referencing the abstract model's definition. This is achieved by using the @extends property for the domain model.  Consider a base class that tracks the following:

* **UUID** - A user identity field
* **Created** - The timestamp  when the model instance is created.
* **CreateUser** - The user who created the model instance
* **Updated** - The timestamp when the model instance is updated
* **UpdateUser** - The user who last updated the file.

The following definition defines the base class which implements the fields for the given base class:

```xml
<model name="base" persistence="abstract" label="Base Class">
    <element name="uuid" type="identity" identity="true" label="uuid"/>
    <element name="created" type="create-timestamp" label="Created"/>
    <element name="creator" type="create-user" label="Create user"/>
    <element name="updated" type="update-timestamp" label="Updated"/>
    <element name="updater" type="update-user" label="Update User"/>
</model>
```

The model defines the `@persistence="abstract"` to ensure that the model cannot be created/updated in the database.  This does not mean you cannot create an instance it just cannot be persisted. To inherit the model define another model and define the `@extends="base"` on the new model like so:
```xml
<model name="myModel" type="directory" extends="base" ...>
  <directory>/mydirectory/</directory>
  <element name="name" type="string" label="Name"/>
</model>
```

During runtime the _framework will extend all the classes with the @extends attribute and add the existing fields to the given model and add the extension elements.

```xml
<model name="myModel" type="directory" extends="base" ...>
   <directory>/mydirectory/</directory>
   <!--Extended Element-->
   <element name="uuid" type="identity" identity="true" label="uuid"/>
   <element name="created" type="create-timestamp" label="Created"/>
   <element name="creator" type="create-user" label="Create user"/>
   <element name="updated" type="update-timestamp" label="Updated"/>
   <element name="updater" type="update-user" label="Update User"/>
   <!--Model Defined Elements-->
   <element name="name" type="string" label="Name"/>
</model>
```

###Defining the Structure of the Model

Fields are the properties of an model. These are allow you to express the fields as elements, attributes and containers.  Each field defines additional properties using the XQuerrail Type System.  The XQuerrail typesystem is based on the underlying XML Schema dataTypes, but extends them to include builtin types such as uuid's, create/update timestamps, create/update users and references. The basic structure of a field is :

```xml
  <model name="country" persistence="document">
     <!--Field Definitions-->
     <element name="uuid" type="identity" label="ID"/>
     <element name="name" type="string" label="Country Name">
        <attribute name="iso2" type="string" label="ISO Country Code (2)"/>
        <attribute name="iso3" type="string" label="ISO Country Code (3)"/>
     </element>
     <container name="stateProvinces">
         <element name="stateProvince" type="string" label="State/Province" occurrence="+"/>
     </container>
  </model>
```

The rendered output of creating the model would be :
```xml
  <country>
      <uuid>3051332f-da41-42e0-9f1b-e9f0bb757867</uuid>
      <name iso2="US" iso3="820">United States of America</name>
      <stateProvinces>
          <stateProvince>CA</stateProvince>
          <stateProvince>NY</stateProvince>
          ...
      </stateProvinces>
  </country>
```

###Field Options
Fields provide the context for many features in the XQuerrail Scaffolding.  The purpose is to allow an expressive model to control many aspects of a model such as **types**, **constraints** ,**navigation** and **ui** logic. The basic field structure is:

```xml
  <element>
      <navigation/>
      <constraint/>
      <ui/>
  </element>
```
###Field Attributes:
<table>
  <tr>
    <th>Option</th>
    <th>Requirement</th>
    <th>Description</th>
  </tr>
  <tr><td colspan=3>**Required Attributes:**</td></tr>
  <tr>
    <td>**@name**</td>
    <td>Required</td>
    <td>Is the name used to serialize the element.</td>
  </tr>
    <tr>
    <td>**@type**</td>
    <td>Required</td>
    <td>Is the underlying type of the element. See [[XQuerrail Type System|XQuerail-Type-System]] </td>
  </tr>
    <tr>
    <td>**@label**</td>
    <td>Required</td>
    <td>Is the human readable name used to rerpesent the field.  The `@label` attribute is used in the user interface as the html:label and column headings</td>
  </tr>
  <tr><td colspan=3>**Optional Attributes:**</td></tr>
<tr>
    <td>**@namespace**</td>
    <td>Optional</td>
    <td>Is the namespace of the element used to represent the field.  This is helpful of using mixed schemas such as dublin core(`http://purl.org/dc/elements/1.1/`) that use different namespaces than the underlying model or domains namespace. It is important to note that the namespace will be inherited by any child elements nested under the element or container defined in its ancestor.</td>
  </tr>
<tr>
    <td>**@occurrence**</td>
    <td>Optional (Default = `"?"`)</td>
    <td>Determines how many occurrences of the element are allowed. The occurrence follows the cardinality forms:
    `?` - 0 or 1
    `*` - 0 or More
    `+` - 1 or More
    `0-99` - Exact number of instances allowed. 
    </td>
  </tr>
    <tr>
    <td>**@default**</td>
    <td>Optional</td>
    <td>Defines the default value for the given field. The is the value if no value is specified when creating the instance.  This will also be the value populated when building UI forms using `model:new()` functions</td>
  </tr>
<tr>
    <td>**@collation**</td>
    <td>Optional</td>
    <td>Determines the sort collation of the field.  This will override the default-collation defined at the domain or model level. This element does not inherit the parent collation.</td>
</tr>
<tr>
    <td>**@identity**</td>
    <td>Optional</td>
    <td>Used when the field definition is the identity field for the model.</td>
</tr>
  <tr><td colspan=3>**Conditional Attributes:**</td></tr>
<tr>
  <td>**@reference**</td>
  <td>@type=reference</td>
  <td>Defines the reference when that `@type='reference'`.  The reference uses the scope syntax in the form `{model|application}:{selector}:{function}`. The common patterns are used to reference models such as `model:Country:reference` or the application reference such as `application:model:selector("class")`.  See [[XQuerrail Type System|XQuerrail-Type-System]] for more details on reference's</td>
</tr>
<tr>
    <td>**@fileURI**</td>
    <td>@type=binary</td>
    <td> If `type="binary"` then fileType allows to restrict what type of files are allowed to be associated with a given field Possible values are (`xml,binary,text,auto`) optional if type is binary. Default value is `auto`
                    </td>
</tr>
<tr>
    <td>**@fileType**</td>
    <td>@type=binary</td>
    <td> Location where the URI for the asset will be created. The @fileUri may use special `$(field)` expando syntax to dynamically generate the uri based on information associated with any field in the model. The value is required if `<binaryDirectory/>` is not set at model level. </td>
</tr>
</table>

###&lt;navigation/&gt; attributes

Defines the navigational context for a model. The navigation context determines how models will be allowed to perform actions based on various attributes associated with the navigation context. Typically controls if model supports searching,editing,creating and deleting instances from UI or REST based services

====
<table>
  <tr>
    <th>Option</th>
    <th>Default</th>
    <th>Description</th>
  </tr>
  <tr><td colspan="3"><b>Create/Update Attributes:</b></td></tr>
  <tr>
    <td>**@newable**</td>
    <td>true</td>
    <td>Determines if a field value can be changed when creating a new instance through a put operation.In the html context the input element will be disabled and unchangeable.  This does not prevent service operations from changing the value.</td>
  </tr>
  <tr>
    <td>**@editable**</td>
    <td>true</td>
    <td>Determines if a model can create a editable instance usually through edit/post operation from ui context. In the html context the input element will be disabled and unchangeable.  This does not prevent service operations from changing the value.</td>
  </tr>
  <tr>
    <td>**@removable**</td>
    <td>Optional</td>
    <td>Determines if a field value can be removed from application. This is useful for only sequence elments that require 0 or more values.  Any values set from a ui context will not be allowed to be removed.</td>
  </tr>
  <tr><td colspan="3"><b>Display Attributes:</b></td></tr>
  <tr>
    <td>**@visible**</td>
    <td>true</td>
    <td>Determines if a field will be shown or present when performing get|show|edit|new operations</td>
  </tr>
  <tr>
    <td>**@listable**</td>
    <td>true</td>
    <td>Determines if a field value will appear in list results.  This is helpful where you may be storing a password or protected field that should not be shown in general listings.  The value will be stripped from the output for list/search operations, but not on get/edit operations</td>
  </tr>
    <tr>
    <td>**@findable**</td>
    <td>true</td>
    <td>Determines if a field value an use the model:find() functions to locate information in the model</td>
  </tr>
    <tr><td colspan="3"><b>Search  Attributes:</b></td></tr>
  <tr>
    <td>**@seachable**</td>
    <td>false</td>
    <td>Determines if the field will create a search constraint associated with an element using search:search constraint.</td>
  </tr>
    <tr>
    <td>**@facetable**</td>
    <td>false</td>
    <td>Determines whether the field will generate a faceted value in the search context.  The field must be configured with a range index if using any equality operators such as `=`,`!=`,`>=`,`<=`, `<`,`>`</td>
  </tr>
  <tr>   
    <td>**@searchType**</td>
    <td>`value`</td>
    <td>When set determines the search type allowed by the field. such as `value`, `range`,`path` or `word`. Only one value can be set per field.</td>
  </tr> 
  <tr><td colspan="3"><b>Import/Export</b></td></tr>
  <tr>   
    <td>**@importable**</td>
    <td>false</td>
    <td>Determines if a field can be imported. Not implemented but useful hook for application code handling import. It is required by the implementation of import feature to use this value to determine whether the field should be imported or not.</td>
  </tr>
  <tr>
    <td>**@exportable**</td>
    <td>false</td>
    <td>Determines if a field can be exported. Not implemented but useful hook for application code handling export.  It is required by the implementation of import feature to use this value to determine whether the field should be imported or not </td>
  </tr>
</table>


###&lt;constraint/&gt; attributes
====
<table>
  <tr>
    <th>Option</th>
    <th>Default</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>**@unique**</td>
    <td>false</td>
    <td>Requires the field value be unique across all instances of that type.</td>
  </tr>
  <tr>
    <td>**@required**</td>
    <td>false</td>
    <td>Requires the field must have a value when creating or updating and instance of that type</td>
  </tr>
  <tr>
    <td>**@inList**</td>
    <td>(none)</td>
    <td>Determines the value of the element must match a value present in an `optionlist`. The value of the field when assigning a list must be the name of the optionlist.  
   Ex. (<br/>`<element name="country"><constraint inList="countries"/></element>`
        <br/>`<optionlist name="countries">...</optionlist>`
        <br/>)
    </td>
  </tr>
  <tr>
    <td>**@minLength**</td>
    <td>(none)</td>
    <td>Determines the minimal length of a field according to its underlying type.</td>
  </tr>
<tr>
  <tr>
    <td>**@maxLength**</td>
    <td>(none)</td>
    <td>Determines the maximum length of a field according to its underlying type.</td>
  </tr>
  <tr>
    <td>**@minValue**</td>
    <td>(none)</td>
    <td>Determines the minimum(inclusive) value that is allowed by the field</td>
  </tr>
    <tr>
    <td>**@maxValue**</td>
    <td>(none)</td>
    <td>Determines the maximum(inclusive) value that is allowed by the field.</td>
  </tr>
  <tr>
    <td>**@pattern**</td>
    <td>(none)</td>
    <td>Determines the Regular Expression pattern that the field must match to be valid.</td>
  </tr>
  <tr>
    <td>**@validator**</td>
    <td>(none)</td>
    <td>Provides a reference to a custom validator function that will determine if the field value is valid.  The validator function reference must return the &lt;validationError/&gt; response if the value is not valid or empty-sequence()  if valid.</td>
  </tr>
</table>


###&lt;ui/&gt; attributes

====

<table>
  <tr>
    <th>Option</th>
    <th>Default</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>**@type**</td>
    <td>true</td>
    <td>Determines the underlying UI type to manage the field instance.  This allows customization of the control output, when the default is not the element type expected.</td>
  </tr>
</table>

##Domain Controllers

In the XQuerrail domain context, a controller is simply a construct that manages a `domain:model`.  Controllers are created when a `<controller/>` element is added to the domain.  The controller defines a name and the model it controls.  Without this, the domain model will have no way to interact with a request, as it would break the seperation of concerns and MVC.  

>**Note:**  The `@name` does not actually have to be the same as the underlying model's `@name`.This is intentional because often controllers are pluralized names and there are many lexical rules for properly pluralizing a name (ex . Model = `country`, Controller = `countries`). And the conventions of the target application may not want to pluralize the name such as `/country/USA`.  XQuerrail makes no attempt to do anything fancy and is up to the application to determine the name for each controller.


The basic example of a controller is as follows:
```xml
<domain>
    <model name="country" >...</model>
    <controller name="countries" model="country" label="Countries" class="lookup"/>
</domain>

```

###Controller Dynamic Scaffolding
Once the controller is defined, your controller inherits all of the functionalities defined in the base model.  This includes all features for CRUD operations, search and dynamic scaffolding features. The following are the list of scaffolded features provided by the base controller, which drives all dynamic features.  As noted in [[Controllers|Controllers]], XQuerrail handles 2 seperate concerns, the REST Context and the UI context.  Both follow have unique patterns but share the same common goal between them.  For example, if you are **creating** an model, the REST resource will do a PUT operation, vs the UI context will first initiate a **new** operation.  

###Actions

<table>
  <tr>
    <th>Action</th>
    <th>UI</th>
    <th>REST</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>**create**</td>
    <td>new</td>
    <td>put/td>
    <td></td>
  </tr>
</table>

###Controller Options

<table>
  <tr>
    <th>Option</th>
    <th>Requirement</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>**@name**</td>
    <td>Required</td>
    <td>Is the name of the controller, this will be the name used when defining routing context and any interceptor contexts. </td>
  </tr>
  <tr>
    <td>**@model**</td>
    <td>Required</td>
    <td>Is the model for which the controller manages</td>
  </tr>
    <tr>
    <td>**@label**</td>
    <td>Required</td>
    <td>Is the UI label used when building controller list</td>
  </tr>
  <tr>
    <td>**@class**</td>
    <td>Required</td>
    <td>Is a selector that can be used to group classes of controllers. This is helpful when the controllers can be grouped like lookup table classes.</td>
  </tr>
</table>
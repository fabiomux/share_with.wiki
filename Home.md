# Welcome to the ShareWith Wiki!

*ShareWith* gem is a library that targets the creation of sharing links from the most popular
social networks in the HTML format, but also offers a system to outline the service description
and template with a meta-language represented in a *YAML* file.

The rules to implement that templating language are few and simple.

The so-structured *YAML* file contains sections that:
1. Define the general *info* of the service itself;
2. declare the *params* included in the other sections with their types;
3. define the *templates* to render these info in HTML code;
4. and therefore uses *includes*: portions of a template that can be reused in other templates.

These four sections are the only parts that describe a service: every service must contain at least
the first section and can contain or inherit the other three.

*Inheritance* and *Extension* mechanisms are implemented to avoid repeating the same portions of code
to achieve similar goals.

The former helps to inherit the same templates, and it is defined in the scheme itself, the latter
extends and overrides variable details, like the icon attribution system, and is accessible run-time.

Looking at the defined services, the standard inherited template is *_base* which contains the *icon*,
*icon_and_text*, *text* templates, and the declaration of all the params needed to encode a standard
service making use of these templates.

The library's methods will instantiate these directives into objects that can be used directly or within
other libraries with ease.

## Installation

There are two equivalent methods using *Bundler*.

### Two steps

Just like other gems, it can be installed by including the gem name in the *Gemfile* file:
```ruby
gem 'jekyll-disqus-plugin'
```

Then with `bundler` from the terminal download it and *bundle* to the project:
```shell
$ bundle install
```
### One step

Otherwise in one step just type:
```shell
$ bundle add share_with
```

## Classes' implementation

While data and templates are described inside a YAML file, every service can be instantiated through one
of these classes:

**ShareWith::Service**
: Returns an object to handle the requested service built upon the YAML file directives.

**ShareWith::Collection**
: Implements a list of services at once, provides some helper methods to write the same param with a
  single instruction, and cache and reinitialize a service object without building it twice. It must be
  thought like a *provider of services*.

### ShareWith::Service

This class accepts the **service name**, which is also the service filename without extension, as mandatory
param and an optional hash with any of these keys:

**path**
: Other paths where look for custom services.

**extended_with**
: this is the layer that is used to extend the service in the form: "*<filename>*.*<key>*"

```ruby
require "share_with"

service = ShareWith::Service.new("twitter")
```

Once the object has been instantiated its params must be assigned, for that there is a couple of methods:

**set_param**
: it assigns the value to a param referenced by its key, ending quietly if the param doesn't exist.

**set_value**
: it assigns the value to a param referenced by its key and raises an error when it doesn't exist.

```ruby
service.set_param("url", "https://freeaptitude.altervista.org/projects/share-with.html")
service.set_param("title", "Share With gem project page")
service.set_param("hashtags", "ruby,programming,gem")
```

When the param list is filled, we can render the object in one of the available templates.

In that case, having the *twitter* service inherited the *_base* file, the basic templates are available:
```ruby
service.render("icon")
```

The **get_param**/**get_value** methods read the value for a specific param key:
```ruby
url = service.get_param("url")
title = service.get_value("title")
```

The difference between these two methods is the same that exists between the *set_value*/*set_param* methods.

Instead of destroying an object we can simply **reset** all its values:
```ruby
service.reset!
```

Finally we **render** the service to get the HTML string from the invoked template.
Being almost all services inheriting the *_base* service, we have at least the *icon*, *icon_and_text*, *text*
templates ready to be used:
```ruby
service.render("icon")
```

### ShareWith::Collection

This class doesn't make much more but just makes things easier when handling multiple services at once.
```ruby
require "share_with"

collection = ShareWith::Collection.new(services: ["twitter", "facebook", "linkedin"])
```

For example, we can assign the same param to all three services implemented:
```ruby
collection.set_param_to_all("url", "https://freeaptitude.altervista.org/projects/share-with.html")
```

But also to a single service:
```ruby
collection.set_param("twitter", "hashtags", "ruby,programming,gem")
```

Or a subset of them:
```ruby
collection.set_param_to(["twitter", "linkedin"], "title", "Just a test")
```

For each of them, there is the related `set_value` method:
- set_value
- set_value_to
- set_value_to_all

Another method to set a variable to a specific set of services is **set_conditional_param**,
This method accepts in a single string a list of services comma-separated `,` and the param name
separated by a colon character `:` from that list.
```ruby
collection.set_conditional_param("twitter,linkedin:title", "This is a title")
```

It comes in helps when the settings are loaded from a configuration file.

We also have the **get_param**/**get_value** methods:
```ruby
title = collection.get_param("twitter", "title")
```

We can reset all the services with the **reset_all!** method or create/reset a service as needed using the
**create_or_reset** method. Depending on whether a service has been loaded or not it creates an instance or
reset the related object.

For a collection, we can choose to **render** a single service or render them all at once with **render_all**.
```ruby
collection.render("twitter", "icon")
collection.render_all("icon")
```
In the last case, we get as a result a Hash having the service name as key and the rendered HTML code as value.

## Building a service.yml file

Every service is based upon four main sections, as we have seen above, let's describe them individually.

### Info

This is where a service is declared and contains the basic fields:

**name**
: The name of the service as it is, with the original char capitalization.

**classname**
: This string will be used as a class reference in the *anchor* HTML tag, so it should contain only lowercase
  characters; words can be separated by a dash char `-`.

**link**
: The link used to share the content within the service, contains tags referencing parameters that must be
  replaced after being properly encoded or escaped. The parameters can also refer to some other no-standard field
  added in the *info* section.

The parameters references are surrounded by the angular parenthesis `<>`, and they use the dot notation under the
*params* namespace (*<params.fieldname>*), for example: *<params.url>*, *<params.title>*.
As said above also the fields from the *info* section can be referenced: *<info.name>*, *<info.classname>*.

```yaml
info:
  :name: 'My custom service'
  :classname: 'my-custom-service'
  :link: 'https://my-custom-service.org/?s=<params.url>&t=<params.title>'
  
```

### Params

The *params* section describes all the parameters used inside the templates or referenced within the *link* field.
Each parameter is identified by a key and contains several subkeys depending on the *type*.

The *type* only tells how the param will be encoded, to check whether or not it is valid will be a matter of
the procedure that uses it.

This is how it is structured:

**param_name**
: It is a string containing only lowercase letters and the underscore character `_` to separate the words, it identifies
  the parameter and represents the reference used elsewhere in the template.

**default**
: The default value.

**type**
: It defines a parameter as one of the supported types: boolean, integer, string_list, select, encoded_text,
  plain_text, encoded_url_param, reference.

**options**
: This is the list of valid values for a *select* data type.

```yaml
params:
  :param_name:
    :type: integer
    :default: 100
  :param2_name:
    :type: select
    :default: first_value
    :options: 
      first_value: First
      second_value: Second
    ...
```

### Includes

Here is the first bite of the templating system: this section includes a re-usable part of the global templates
that can be referenced by their name.

The *includes* are meant to be embedded into the templates so think of them as optional chunks of code that are included
in different templates:
```yaml
:includes:
  :service_icon:
    :content:
      img:
        :attr:
          src: '<params.icon>'
          alt: 'Share with <info.name>'
          width: '<params.icon_width>'
          height: '<params.icon_height>'
```

The HTML code is assembled in a tree under the *:content* key, the *:attr* key contains the HTML attributes.

In the example above the *includes* named *service_icon* is simply an *img* HTML tag with some parameters filled

At this point the references within the angular brackets should be clear enough to be understood.

### Templates

This is the last part and can be seen as an extended version of the includes, working in the same way:
```yaml
:templates:
  :icon:
    :content:
      a:
        :attr:
          href: '<info.link>'
          title: 'Share with <info.name>'
          class: 'share-with-<info.classname>'
        :content: '<includes.service_icon>'
  :icon_and_text:
    :content:
      a:
        :attr:
          href: '<info.link>'
          title: 'Share with <info.name>'
          class: 'share-with-<info.classname>'
        :content: '<includes.service_icon> <info.name>'

```

Maybe is even more clear how the *:content* and *:attr* keys are used.

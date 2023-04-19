# Welcome to the share_with wiki!

*ShareWith* gem is a library that targets the creation of sharing links from the most popular
social networks in the HTML format, but also offers a system to outline the service description
with a set of parameters that can be represented in a *YAML* file.

The rules to implement that templating language are few and simple.

The so-structured *YAML* file contains sections that:
1. Define the general *info* of the service itself;
2. declare the *params* included in the other sections with their types;
3. define the main *templates*;
4. and describes *includes*: portions of a template that can be included in other templates.

These four sections are the only parts that describe a service: every service must contain at least
the first section and can contain or inherit the other three.

*Inheritance* and *Extension* mechanisms are implemented to avoid repeating the same portions of code
to achieve similar goals.

The former helps to inherit the same templates, and the latter extends and overrides variable details,
like the icon attribution system.

There is no other logic inside this templating system: as for the MVC pattern all the logic must stay
outside the view and inside the controller and this is an attempt to achieve this rule!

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
: Implements a list of services at once and provides some helper methods to write the same param with a
  single instruction, and to cache and reinitialize a service object without building it twice. It must be
  thought like a *provider of cached services*.

### ShareWith::Service



### ShareWith::Collection

```ruby
require "share_with"

collection = ShareWith::Collection.new(services: ["twitter", "facebook", "linkedin"])
```

## Services in detail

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
  replaced after being properly encoded or escaped. The parameters can refer also to some other no-standard field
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

# Welcome to the share_with wiki!

*ShareWith* gem is a library that targets the creation of sharing links from the most popular
social networks in the HTML format, but also offers a system to outline the service description
with a set of parameters that can be represented in a *YAML* file.

The rules are few and simple.

The so-structured *YAML* file contains sections that:
1. Define the general *info* of the service itself;
2. declare the *params* included in the other sections with their types;
3. define the main *templates*;
4. and *includes* portions of a template that can be included in other templates.

These four sections are the only parts that describe a service: every service must contain at least
the first section and contain or inherit the other three.

*Inheritance* and *Extension* mechanisms are implemented to avoid repeating the same code every time.

The former helps to inherit the same templates, and the latter extends and overrides variable details,
like the icon attribution system.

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

ShareWith::Service
: Returns an object to handle the single service requested built upon the YAML file directives.

ShareWith::Collection
: Implements a list of services at once and provides some helper methods to write the same param with a
  single instruction, and to cache and reinitialize a service object without building it twice.



## Services in detail

Every service is based upon four main sections, as we have seen above, let's describe them one by one.

### Info


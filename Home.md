## A framework for powerful Ruby apps on the front end.

For the sake of simplicity, this guide will assume you are using Rails. We will also provide guides for other frameworks soon.

### Configuring the Rails application

To get started, add these lines to your application's `Gemfile`:

```ruby
gem 'clearwater'
gem 'opal-rails'
```

Clearwater apps have their code compiled from Ruby into JavaScript, so this will also install the `opal` gem as a dependency to perform that compilation. The `opal-rails` gem tells Rails how to do the compilation as part of the asset pipeline.

Next, you'll need a route to handle your Clearwater app. Let's set that as our application's root route:

```ruby
# config/routes.rb
Rails.application.routes.draw do
  root to: 'home#index'
end
```

This tells Rails to use the `HomeController`'s `index` action when we visit our app with no path. That means we'll need to define that controller and action, including a template for the action.

```ruby
# app/controllers/home_controller.rb
class HomeController < ApplicationController
  def index
  end
end
```

```erb
<!-- app/views/home/index.html.erb -->
<div id="app"></div>
```

That's all there is to do on the server side. Now we get to move onto the Clearwater application itself!

### Clearwater Application

First thing we need to do is remove `application.js` and replace it with `application.rb`.

```ruby
# app/assets/javascripts/application.rb
require 'opal'
require 'clearwater'
```

That will load up our dependencies. We depend on the `opal` environment because it has all of the runtime functionality that allow a lot of the dynamism of Ruby.

Next, we can go ahead and define a component. This component will be passed to the application as the layout, so I generally just call it `Layout`:

```ruby
class Layout
  include Clearwater::Component

  def render
    div('Hello, world!')
  end
end
```

There are a few things to note about this class:

- It includes the `Clearwater::Component` mixin
- It defines a `render` method
- The return value of `render` is the result of the `div` method

#### The `render` Method

The `render` method is what tells the Clearwater application that this is a component. Clearwater expects a component's `render` method to return virtual-DOM nodes. To generate those, we use the methods provided by the `Clearwater::Component` mixin.

#### The `Clearwater::Component` Mixin

The `Clearwater::Component` mixin provides two things:

- an API for Clearwater to give routing information to your component
- a DSL for generating virtual-DOM nodes

The first part is only useful when you're using a router, but this tutorial doesn't use one. The second part is what we care the most about. Virtual-DOM nodes are how Clearwater knows what to render and the mixin provides a concise, declarative syntax for defining that.

In the example above, we call the `div` method on the component, which is defined in the mixin. This method returns a virtual `div` element that defines the structure of our document. It is a [pure function](https://en.wikipedia.org/wiki/Pure_function). That is, it does not use any state; for any given `attributes` and `content`, it will always return the same value. In fact, we could call `Clearwater::Component.div(attributes, content)`, but since any nontrivial app will need potentially thousands of these calls, we include the mixin to let us remove the module prefix.

#### The Return Value of `render`

Your `render` method needs to return a virtual-DOM node or another component whose `render` method returns one.
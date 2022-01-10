# Installation
1. On your gemfile: gem 'cm_admin'
2. Run bundle install
3. Run rails g cm_admin:install
4. Provide a namespace for the routes when asked
5. Start a server rails s and administer your data at /admin. (if you chose default namespace: /admin)


## Installation

CmAdmin works with Rails 6.0+. Add the following line to your Gemfile:

```ruby
gem 'cm-admin'
```

Then run `bundle install`

Next, you need to run the generator:

```console
$ rails generate cm_admin:install
```

At this point, a question will appear in the console. You'll need to set up the engine mount path.
Based on the input, following gets added to the `routes.rb`. 

```ruby
mount CmAdmin::Engine => "/cm_admin"
```

The generator will install an initializer which describes ALL of CmAdmin configuration options. You are ready to use CmAdmin and add any of your models to CmAdmin.
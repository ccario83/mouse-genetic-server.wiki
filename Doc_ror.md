Ruby on Rails Application Configuration
----
### __Gemfile__ ###
One of the most important files of any RoR app is the Gemfile, which includes several 3rd party gems required for functioning of the site:  

1. [mysql](http://www.mysql.com/ "")  
2. [jquery-rails](https://github.com/indirect/jquery-rails "")  
3. [redis](Doc_redis.md "")  
4. [simple_form](https://github.com/plataformatec/simple_form "")  
5. [sidekiq](https://github.com/mperham/sidekiq "")  
6. [rinruby](https://github.com/clbustos/rinruby)
7. [will_paginate](https://github.com/mislav/will_paginate/wiki)
  
There are more gems listed in the Gemfile, but these are the important ones.  
  
  
### __config/routes.rb__ ###
Another very important file is the config/routes.rb file, which serves as a starting point for any rails-handled browser request.
The landing page directs to app/controller/static\_pages#home. There are several routes for the sign-in/up pages, and resource routes for the user and groups pages. AJAX reload post routes, following the "post '/:type/:id/panel/reload' => 'panel_controller#reload'" template also exist for each panel in the user or group page (eg. tasks, jobs, datafiles, microposts, etc...). Static handlers and job specific routes are also present. Please refer to the route file for specifics. 
  
  
### __config/initializers/globals.rb__ ###
Some global paths are also set in the globals.rb file. These are used throughout the RoR app to define site-wide variables.
```
#!ruby
# Each user's disk quota in Gb
USER_DISK_QUOTA = 5.0

# Paths where tool and data directories can be found
USER_DATA_PATH = File.join(Rails.root, '../data/')
GENO_DATA_PATH = File.join(Rails.root, '../../Genotype Data/')
EMMA_PATH      = File.join(Rails.root, 'lib/EMMA/')
CIRCOS_PATH    = File.join(Rails.root, 'lib/Circos/')
BULK_PATH      = File.join(Rails.root, 'lib/Bulk/')
REPORTS_PATH   = File.join(Rails.root, 'lib/reports/')
```
  
  
### __config/initializers/mime_types.rb__
A few mime types are also specified in config/initializers/mime_types.rb
```
#!ruby
# Registers the svg xml format and plain text extensions
Mime::Type.register "image/svg+xml", :svg
Mime::Type.register "text/plain", :txt
```
  
  
### __config/initializers/redis.rb__ ###
The redis key:value store used for communication between subprograms and rails is also defined as an initializer. This connects to the redis server on localhost:6379
```
#!ruby
# Create a global $redis object for Redis communication
$redis = Redis.new(:host => 'localhost', :port => 6379)
```
  
  
### __config/initializers/setup_mail.rb__ ###
The feedback form present in the navbar uses a mailer which initialized:
```
#!ruby
# Uses a gmail accound setup for berndtlab.pitt.edu to send contact/comment forms to the web admin
ActionMailer::Base.smtp_settings = {
  :address              => "smtp.gmail.com",
  :port                 => 587,
  :domain               => "berndtlab.pitt.edu",
  :user_name            => "contactberndtlab",
  :password             => 'xD1METDmClybm9UwGzthCDQontRWJDCOH3YMGNznisbD1eKrXEaxCJTJBq1wjDI',
  :authentication       => "plain",
  :enable_starttls_auto => true
}
```


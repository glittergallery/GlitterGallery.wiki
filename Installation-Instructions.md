## This page is outdated. We will update it soon.

All the customizable parts of GlitterGallery are defined in `config/initializers/0_glitterconfig.rb`. For security reasons sensitive information is stored in environment variables by default.

If you're using OpenShift (which is the easiest way to get GlitterGallery running), [read this](https://www.openshift.com/blogs/taking-advantage-of-environment-variables-in-openshift-php-apps) for help on how to configure environment variables. 

Tip: You can load all variables from a single text file using `rhc set-env /path/to/file -a myapp` (details are provided in the above link)

## Secret Keys

Use `rake secret` to generate keys and use them to setup following variables in `config/secrets.yml`:
* DEVISE_SECRET_KEY 
* SECRET_KEY_BASE 

## Delayed Jobs

We use [Delayed Job](https://github.com/collectiveidea/delayed_job) to execute longer tasks in background. You can start working off jobs with:
```Rake jobs:work```

## Mailcatcher

In development environment, [Mailcatcher](http://mailcatcher.me/) will handle the sending of emails for you. You can set it up with following:

* Execute: `gem install mailcatcher`
* Don't add it to gemfile. just run `mailcatcher` to start it.
* Go to "127.0.0.1:1080" to see the mails.

## Email

To set up email, you'll have to setup environment variables for the following variables:

* MAIL_ADDRESS
* MAIL_PORT
* MAIL_DOMAIN
* MAIL_USERNAME
* MAIL_PASSWORD
* MAIL_AUTHENTICATION

For gmail, these would be 

* MAIL_ADDRESS = smtp.gmail.com
* MAIL_PORT = 587
* MAIL_DOMAIN = gmail.com
* MAIL_USERNAME = yourgmailid@gmail.com
* MAIL_PASSWORD = yourgmailpassword
* MAIL_AUTHENTICATION = plain

## Social Authentication

You can choose which providers you want to enable in `config/initializers/0_glitterconfig.rb`. For example if you only want Facebook and Github, you'd change
```ruby
Glitter::Application.config.auth_methods=[:facebook,:twitter,:open_id,:linkedIn,:github]
```
to 
```ruby
Glitter::Application.config.auth_methods=[:facebook,:github]
```

For every auth provider that you enable, you'll have to set the respective _key_ and _secret_ in the environment variables. For facebook, that would be `FACEBOOK_KEY` and `FACEBOOK_SECRET`


All the customizable parts of GlitterGallery are defined in `config/initializers/0_glitterconfig.rb`. For security reasons sensitive information is stored in environment variables by default.

If you're using OpenShift (which is the easiest way to get GlitterGallery running), [read this](https://www.openshift.com/blogs/taking-advantage-of-environment-variables-in-openshift-php-apps) for help on how to configure environment variables. 

Tip: You can load all variables from a single text file using `rhc set-env /path/to/file -a myapp` (details are provided in the above link)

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
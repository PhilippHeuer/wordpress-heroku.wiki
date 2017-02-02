## Installation
You need the install the following tools if you want to work with this repository.

#### Composer
Composer is a tool for dependency management in PHP. It allows you to declare the libraries your project depends on and it will manage (install/update) them for you.

Downloads:
 - [Windows](https://getcomposer.org/Composer-Setup.exe)

#### Heroku CLI
This provides the heroku CLI tool for creating and managing your Heroku apps.
Therefore you have to install the [Heroku Toolbelt](https://devcenter.heroku.com/articles/heroku-cli#download-and-install) and configure it for your account. 

Downloads:
 - [Windows x32](https://cli-assets.heroku.com/branches/stable/heroku-windows-386.exe)
 - [Windows x64](https://cli-assets.heroku.com/branches/stable/heroku-windows-amd64.exe)
 - [OSX](https://cli-assets.heroku.com/branches/stable/heroku-osx.pkg)
 - [Other](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

Now you need to configure Heroku CLI with your credentials.
```bash
$ heroku login
Enter your Heroku credentials.
Email: adam@example.com
Password (typing will be hidden):
Authentication successful.
```
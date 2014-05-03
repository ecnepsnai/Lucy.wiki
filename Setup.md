Setting up lucy is a breeze with our automated setup script.  However, you can manually set up lucy if you need to.

# Installing Lucy

To install Lucy into your web server, just download the source archive from the releases section of this GitHub page into your server.

## Windows & OS X

1. Download the latest version of Lucy from this [GitHub](https://github.com/ecnepsnai/Lucy/archive/master.zip)
2. Extract to your html directory

## Linux (CLI)

```Bash
$ curl -OL https://github.com/ecnepsnai/Lucy/archive/master.zip
$ unzip master.zip
```

# Database Settings

Lucy uses the CDA framework, which currently supports either MySQL or SQLite.   For MySQL, Lucy needs a database and a user with the following permissions:

* SELECT
* INSERT
* UPDATE
* DELETE
* CREATE

As of Beta 4, Lucy no longer dynamically creates or deletes tables after setup so you can safely remove the `CREATE` permission after you've set Lucy up.

# Automated Setup

The Automated Setup Script will do all the hard work for you, and make sure that you won't have any nasty surprises down the road.  The setup script can only be ran once, and can be safely deleted after use.

The first time you browse to Lucy you will be presented with the setup script page.  There are four sections of information in the page:

1. The Basics
2. Database Settings
3. Appearance Settings
4. Email Settings

## The Basics

This is information about you.  Think of it like a normal signup form on a website.  Give Lucy your name, email, and a password to login with.  That's all we need!  You can change these later, but they are required right now.

## Database Settings

These are settings about your database.  The first setting is the type of database you are using.  Most often, you're probably going to use MySQL, so it's default.  The database location is the accessible web address of your MySQL server.  This is often just `localhost` meaning the server that is running your web software, is also running MySQL.  The Database Name is the name of the database that lucy will use to store its data.  We recommend naming your database as `lucy` so it's easy to recognize, but you can put whatever you want here.  The username and password are what Lucy will use to login and access this database.  We highly recommend you do not use the root account.

## Appearance Settings

These are optional settings that will change the appearance of Lucy.  We give some default values, and you can change them at any time.

## Email Settings

Lucy uses the settings of your php.ini file to send emails, these settings just customize the senders identity and the appearance of messages.  These can be changed at any time.

*Lucy does not support a manual setup, but it can be done.  You'll need to review the source code however*
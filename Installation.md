One of the important goals for the project are simple installation and upgrades. Let us know where you experience problems and we'll try to reduce the friction.

When you unpack the code into `users` folder, open it in your browser and installation wizard will walk you through the process.

***

## Prerequisites
Startup API uses [PHP 5.3.0](http://www.php.net/releases/#5.3.0) or newer, after all it was released on 6/30/2009.

It also requires a few common extensions that might not be installed on your LAMP server. Click the links for installation instructions:
* [php-mysqli](http://www.php.net/manual/en/mysqli.installation.php) for support of more performant and secure MySQL interface
* [php-mcrypt](http://www.php.net/manual/en/mcrypt.installation.php) encryption library for better security
* [libcurl / cURL](http://www.php.net/manual/en/curl.installation.php) for various network operations
* [php-mbstring](http://us.php.net/manual/en/mbstring.installation.php) for international strings support (user names, for example)

***

## Get the code
### From Git repository
Get the code from GitHub and place into the root directory of your website.

The following command places Startup API in the `users` folder (recommended default):

    git clone git://github.com/StartupAPI/users.git users

If you already use Git for your code, you can use StartupAPI as a submodule:

    git submodule add git://github.com/StartupAPI/users.git users

NOTE: A submodule can only be added from your git repository root directory. If your WEBROOT is not the root directory you can specify the applicable directory, e.g. www/users

### Downloadable packages
If you do not use Git, you can just download [latest package](https://github.com/StartupAPI/users/releases) from package archive section.

### Create MySQL database
If you don't have it yet, create MySQL database and get user credentials for it with following permissions: CREATE, ALTER, CREATE TEMPORARY TABLES, DELETE, DROP, INDEX, INSERT, SELECT, UPDATE.

    mysql> CREATE SCHEMA IF NOT EXISTS example_schema;
    mysql> CREATE USER schema_user@localhost IDENTIFIED BY 'password';
    mysql> GRANT INSERT,UPDATE,DELETE,SELECT,CREATE,ALTER,DROP,CREATE TEMPORARY TABLES ON example_schema.* TO schema_user@localhost;

Some of these permissions (`CREATE`, `ALTER`, `DROP`, `INDEX`) are needed for creating database schema and can be removed after the installation step has been completed.

`CREATE TEMPORARY TABLES` is required for `aggregatepoints.php` script.

There is an [issue #79](https://github.com/StartupAPI/users/issues/79) open for separating admin credentials (for schema manipulation) from application credentials. Why it is important to do so, see here: [Why GRANT ALL is bad](http://ronaldbradford.com/blog/why-grant-all-is-bad-2010-08-06/) by Ronald Bradford.

## Create configuration file
Copy the [sample configuration file](https://github.com/StartupAPI/users/blob/master/users_config.sample.php) from the installed `users` folder to the base directory of your website.

    cp users/users_config.sample.php users_config.php

Open the `users_config.php` file with your favorite editor, and as minimum, seed the secret for cookie encryption and set your defined MySQL database credentials

```php
<?php
/**
 * You must fill it in with some random string
 * this protects some of your user's data when sent over the network
 * and must be different from other sites
 */
UserConfig::$SESSION_SECRET= '...type.some.random.characters.here...';
    
/**
 * Database connectivity
 */
UserConfig::$mysql_db = '...database...';
UserConfig::$mysql_user = '...username...';
UserConfig::$mysql_password = '...password...';
#UserConfig::$mysql_host = 'localhost';
#UserConfig::$mysql_port = 3306;
#UserConfig::$mysql_socket = '/tmp/mysql.sock'; // in case you are using socket to connect
```

## Build code and schema
Run make to generate database tables and other submodules and files required by the different parts of Startup API.

    cd users
    make

When completed you will see the following

    ...
    [*** SUCCESS ***] Installation and upgrade of Startup API completed successfully

### Without make
If you do not have make installed on your system, you can get the [latest downloadable package](https://github.com/StartupAPI/users/releases) (which contains all files including submodules) instead of checking code out of the repository.

For schema setup, just run

    cd users
    php dbupgrade.php

open `http://yoursite/users/dbupgrade.php` in your browser - this will create database schema (or update it if you already have older version).

## Configure authentication modules
Uncomment and configure API keys for more authentication modules for Facebook, Twitter, Google and etc.

## Complete Installation

You should now in a browser goto `http://yourwebsite.com/users` and complete the installation via the provided Wizard.

***

## Use it
Start building your app by copying code from [sample.php](https://github.com/StartupAPI/users/blob/master/sample.php).

### Global code
Basically, you'll need to include `users.php` above any other output
```php
<?php require_once(dirname(__FILE__).'/users/users.php'); ?>
```

and then include a call to `StartupAPI::head()` function in your HTML `<head>` tag to include some global styles and scripts controlled by StartupAPI and it's modules.
```php
<head>
<?php StartupAPI::head() ?>
...
</head>
```

### Get a User
and then use either <tt>User::get()</tt> static method to get a user object

```php
/**
 * Get User object or null if user is not logged in
 */
$current_user = StartupAPI::getUser();
```

or if you want to protect the page from anonymous users, use `User::require_login()` instead - this will automatically redirect to a login form and back to yout page after user successfully logged in or registered.

```php
<?php
/**
 * Get User object or redirect to login page if user is not logged in
 */
$current_user = StartupAPI::requireLogin();
```
you can get numeric user ID to use in your data model by calling `getID()` method

```php
<?php
/**
 * Get user's unique ID
 */
$user_id = $current_user->getID();
```

### Power Strip
You will most likely want to show a login menu in the top-right corner of your page. You can do it by simply calling `StartupAPI::power_strip()` function like so:

```php
<div style="float: right"><?php StartupAPI::power_strip() ?></div>
```

### Use Accounts
It is recommended to use `Account`s instead of `User`s to associate your data. This way you'll be able to upgrade your initial single-user setup to multi-user accounts and work with subscription payments in the future without changing any of your code, just Startup API configuration. Each user gets one free account associated with them by default so it is the same as using users out of the box.

Similarly to `User`s, `Account`s have unique integer IDs associated with them so you can display data associated with user's current account:
```php
<?php
/**
 * Get current Account object
 */
$current_account = $current_user->getCurrentAccount();
$current_account_id = $current_account->getID();
```

or you can get a list of all user accounts:
```php
<?php
/**
 * Get all user accounts
 */
$user_accounts = $current_user->getAccounts();
```

## Now what?
<del>Sit back and relax</del> Go implement your business logic now. You can call `getID()`, `getName()` and other methods on the user and account objects to utilize it in your code.

## Upgrading
As usual, make a backup of the database to avoid loosing data in case of disasters.

Then just run make - it should grab the latest code and run database update scripts to bring schema up to date with the code.

    make
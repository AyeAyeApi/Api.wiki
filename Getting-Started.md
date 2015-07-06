# Getting Started with Aye Aye

## Pre-requisites

You will require:

 * [PHP 5.5](http://php.net/)* or greater, or [HHVM](http://hhvm.com/)
 * [Composer](https://getcomposer.org/)

\* Aye Aye currently works on PHP 5.4, but this is not considered a supported configuration

## Installation

Aye Aye currently only supports installation through composer. You can start a new project using Aye Aye like this:

```bash
php -r "readfile('https://getcomposer.org/installer');" | php # Install composer to the current directory
./composer.phar init --require="ayeaye/api ^1.0.0@beta" -n    # Create composer.json and require AyeAye/Api
./composer.phar install                                       # Install dependencies
```

If you've already started a composer project and want to add Aye Aye to it, then you can add it like this:

```bash
./composer.phat require "ayeaye/api ^1.0.0@beta"
```
# Linters
## What's a linter?
A linter is a helper tool which helps you to find potential bugs, errors as well as stylistic errors. It also establishes a default style for other collaborators in the project. I've looked at a few linters to figure what's best for my own project.

## JS Lint
![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/jslint.gif?raw=true)

Js Lint is an old package created in 2002 by Douglas Crockford. The oldest linter in fact. He wanted to enforce, what was is his mind the good parts of javascript Lets get over some of the pros and cons.

### Pros
* Easy to install
* Is already configured and ready to go

### Cons
* Does not have a configuration file
* Configuration options are very limited
* Can't write custom rules
* Difficult to know which rule is causing the error
* Documentation on website is outdated and not very clear at all

### Why should you use it?
If you agree with Crockford these are the good parts of JS this is the tools for you.

## JS Hint
![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/jshint.png?raw=true)

JS hint is a fork of Js Lint. Is was intended as a more configurable version of Js Lint. 

### Pros
* Does have a configuration file
* Every rule can be configured
* Good documentation
* Has support for lots of different libraries like Nodejs, Mocha and jQuery

### Cons
* Difficult to know which rule is causing the error
* No custom rule support

### Why should you use it?
It a more configurable version of JS Lint. If you liked that one, but want a bit more control? This could be the best option.

## JSCS
![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/jscs.png?raw=true)

JSCS doesn't do anything unless you add a configuration file. Configurations aren't difficult to come by, because they can simply be downloaded form their own website and they come with a number of presets, such as jQuery coding styles. JSCS however is a coding style checker. It only catches errors related to code formatting. Not potential bugs and errors

Pros
* Can be integrated with other tools
* Presets and complete configuration files can be downloaded
* It is easy to know which line is causing the error 
* Can be extended with other plugins

Cons
* It only catches code formatting errors
* A bit slower than other linters

## EsLint
![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/eslint_logo.png?raw=true)

EsLint is the most recent out of the above mentioned packages. Its design aimed to be easily extendable, comes with a large number of custom rules and it is easy to install plugins. Its output is concise and it shows you which rule is causing the error.

### Pros
* Very flexible. Rules can be toggled on or off or can be tweaked.
* It is easy to understand the output
* It can be extended with other plugins
* There are lots of plugins available
* Supports custom rules
* Good es6 support. It also supports lots of other libraries

### Cons
* You do need to configure it first
* A bit slower than the other packages

## My setup
I've chosen to use EsLint. EsLint seems to be the most complete and flexible package. It checks for stylistic errors and finds potential bugs. It did require some understanding of the config file itself and I needed to install a plugin for my editor, but now it works really well.

### My Configuration
Strings should always be written as double quotes. This makes them more distinguishable between template literals. Although it also can be a bit annoying sometimes. Online documentation often use single quotes. So using code from official parties requires some extra work. 

I'm using tabs for indentation. I've seen lots of other developers using 2 spaces, but that looks a bit messy to me. Using tabs makes the current scope more clear.

![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/eslint.png?raw=true)


Errors are shown in my problems tab. They are clear and concise and it shows me where the error is located.

![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/errors.png?raw=true)

## .envconfig
### package name: dotenv
#### why?
The dotenv package sets sensitive information about your environment. I've used it to set my host url, username and password for the database and my the port where I am running my app from. .env files should never be published and should therefore be included in your .gitignore.

## Sass
### package names: node-sass and onchange
#### why?
I wanted to use sass to keep things modular. Onchange watches my site.scss file. This file includes all other sass files. Whenever I change something in a sass file, onchange will see that and will run `npm run compile` on the site.scss file, so all changes are compiled and saved to the regular site.css file.

## Hashing passwords
### Package name: bcrypt
#### why?
I've made sure all created passwords are hashed. In fact, passwords should never be stored in the database as plain text. Instead, they should be encrypted. This is done using hashing. The government will be pleased!

#### Plain dough is always better with some extra Salt
Salt basically is a string of some random characters which are added to the plain password string before it gets hashed. Salt is used to protect form brute force attacks and [Rainbow table attacks](https://en.wikipedia.org/wiki/Rainbow_table).

# Tools
## Postman
![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/postman.png?raw=true)
### why?
I like Postman a lot! With Postman you can send all kinds of requests to the server like POSTS. This makes it so it is really easy to test your backend without having to build the frontend first. It is also much easier to test your methods, because you don't have to alter your form. In the example move, I can enter my name with the firstName and lastName fields or by using the fullName field. I happen to have a method which destructures the fullName input and saves it as firstName and lastName. This tool allows me to test this method much more conveniently. I've also used it to test my other methods like unique emails and password hashing.

## Compass
![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/compass.png?raw=true)
### why?
Compass is a simple tool which allows you to host your db in the cloud and actually makes your data visible.
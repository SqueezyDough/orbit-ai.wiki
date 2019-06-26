# Packages
## Nodemon
### Package name: nodemon
#### why?
Nodemon executes the specified file once it registers a change. This is handy for debugging code.

## Mongoose
### Package name: Mongoose
#### why?
Mongoose allows me to host my db in the cloud and make writing and reading to it easier. It also enables the use of schema's.

## Unique validator
### package name: mongoose-unique-validator
#### why?
This package allows me to set unique properties. I've used it to ensure emails should be unique.

## Body parser
### package name: body-parser
#### why?
This package is helpful when dealing with forms.

## JS Linters
### Package name: EsLint
#### why?
I am using EsLint to catch my style errors and establish a default style for other collaborators.

#### My setup
![](https://github.com/SqueezyDough/orbit-ai/blob/master/lib/upload/eslint.png?raw=true)

#### why not JSLint?
JSLint is easy to install, but is not configurable or extendable. The documentation is quite poor and you can't write any custom rules.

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
# Research
This is some research on the libraries I'm using.  
It's always good to explain what I'm using, why I'm using it, alternatives and to show that I know what it does/can do for me.  

## Templating engine: Handlebars
The templating engine of my choice is Handlebars.  
This is a well thought out decision but for a rather strange reason.  
I've used EJS before, even wrote a [little tutorial](https://github.com/DanielvandeVelde/browser-technologies-1920/blob/master/tutorial/tutorial.md) on it.  
I've used Pug before in a [team project](https://github.com/bazottie/strvct) I did.   
But, I have never really used Handlebars even though I've heard a lot about it.  
So that means this would be the perfect opportunity to try something new and see if I like it.  

Handlebars is a templating engine which means in dynamically generates HTML pages thanks to some minimal logic such as variables that will set up the content.  
It's an extension of Mustache which is fully logic-less, Handlebars isn't since it adds helpers such as `if` and `each` which are of course very helpful.  

## MongoDB & Mongoose
Mongoose is an Object Data Modeling library and will help me manage my MongoDB Atlas database.  
MongoDB is a database that stores... ~~data~~ documents with a dynamic structure.  
All these documents are saved inside a collection, which I then can address to access them.  
It is not an SQL database and very flexible with the data I can store in it.  
For example JSON-like objects that can be different almost every time.    

Mongoose however will help me specify default values, required fields and other good stuff.  
It also has options that let me convert Strings to lowercase, uppercase or Numbers to min/max values even the ability to push items into an array.  
I might not use any of them, but I wanted to mention them to show how powerful Mongoose is.  
It will let me define schemas, create a model based on them and then map that to the MongoDB database.  
Then I can access those through Mongoose and query, edit, save or delete these easier.  

## Passport
Passport is authentication middleware to authenticate requests.  
That's pretty much it.  
I've used express-session before, but from my research it seems like a lot of people are using passport now.  
I see no reason not to try it out.  

## Bcrypt 
Pretty much the same as I said with passport.  
I used argon2 in the past, but looking at what other people are using I'm finding a lot of bcrypt/bcryptjs.  
Technically it's just password hashing.  

## Leaflet
After looking how I could use Google Maps I figured out that there's no way to do so without setting up payment details.  
I therefore went looking for alternatives and found HERE, Mapbox and Leaflet. 
Leaflet seems to be an open-source library that would be great for my needs, it even has a little quick-start guide to get me going.  
The only thing I need for it is MapBox key that I can get for free without giving any information (or billing info) so that's the way I'm headed.

## Body-parser  
I had body-parser but apparently that was outdated.  
I thought I needed something like multer but since I don't use any multiforms I'm good with just express'.  
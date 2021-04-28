# Process

## Week 1

Set-up Node, Express, MongoDB and all that goodness.  
Wrote down a concept idea, some job stories and slowly working out the requirements/functionalities of the app.  
Currently looking up what other people use to tackle this.  

### Templating engine
I also maybe want to try Handlebars, I've heard good things about it and so far I've only used Jade, EJS and Pug.  
Would be a good thing to try out and learn these upcoming weeks. 

### Libraries 
#### Mongoose
Mongoose is an Object Data Modeling library that makes queries to MongoDB easier.  
It seems like most of the information I can find on MongoDB and the connection to Node/Express servers has them communicating with use of Mongoose.   Mongoose has several interesting features among which different schemes and models that outline the stored information.  
I can definitely use something like Mongoose and it might be interesting to learn as well.  

#### Authentication
I've also been looking at a way to authenticate the user and keep that authentication.  
The most common used options for handling sessions, passwordhashing and general authentication seem to be 'Passport.js', 'Bcrypt' and 'Json Web Tokens'.  
Bcrypt seems to be the obvious choice for hashing the password so that they're not stored plain text in the database.  
Json Web Tokens seems to be the same as sessions I used before but now on the client-side.  
This of course has its problems like the fact that the server doesn't hold the 'only truth but its easy implementation and less load on the database.  
There do however also seems to be a lot of negatives to it. I'll definitely have to research it more before I make a decision.  
Passport.js is a middleware for authentication and supports both session and JWT.  This one pops up a lot as well so it might be interesting to look at it and see if it's useful in any way for my needs.  

## Week 2  
I did some more research on the things I mentioned in the last part.  
And because it's important for educational purposes I wrote it all down too!  
Next to that I also implemented my research.  
The technical side is now working (well enough for now, anyway)  
I added some wireframes I was missing before and updated my README to actually look like one.  

## Week 3
Worked some more on the technical part so my code looks cleaner.  
Also, finally committing and pushing it to GitHub.  
I notice I've been doing that less now that I only have a meeting once a week.  
Making a note for myself to do daily commits & pushes.  
I did some expanding on requirementslist as well.

## TODO: Week 4
I'm thinking about implementing some more features.  
Maybe adding some build scripts.  
Improving performance and other good PWA things.  
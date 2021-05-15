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
Got to know handlebars a bit better, how to set it up and also change stuff to .hbs so the filenames aren't the longest thing in the world.  
Removed body-parser since that's deprecated now and express can do it all on its own.  

## Week 4
Big steps this week.  
I added some progressive enhancement by using Leaflet for a map so users with javascript can use that.  
This was added to the registration form but also to the overview and profile page.  
Users without javascript wont be hindered and will be given the same information but in text or asked to fill in inputfields like regular. 
Big shout-out to an [almost 13 yo SO question](https://stackoverflow.com/questions/27928/calculate-distance-between-two-latitude-longitude-points-haversine-formula) for giving me a nice way to calculate the distance to put on user profiles.  
Using [leaflet color markers](https://github.com/pointhi/leaflet-color-markers) the maps became more readable as a PE.  
The overview now shows a red marker for the user themselves and a pop-up for other users with a link to their place in the list so the user can then confirm by clicking it. This seemed like the right way to add this, rather than immediately pushing the user to the profile-page.  

Refactored a lot of code.  
Better more descriptive function and parameter names, divided a lot of things up in different files and multiple functions to keep it clean.  
A lot of fucntions were rewritten to keep the same style (except for two, where I use leaflet) and I've basically rewritten a whole bunch.  
I rewrote the database query a total of 2 or 3 times as well but more about that... now.

Mongoose was a really nice to work with.  
The query first just found all users, now it was rewritten with `$near` which used 2dsphere to find other users close to what the viewing user has set their point at.  
I then rewrote the registration and model to also keep gender and people's preference so I could also add that to the Mongoose query.  
Making it a little harder on myself, but it's a good way to learn how Mongoose does chaining and conditional query operations.  
I also wrote some validation myself which was annoying but fun.  
Mongoose apparently thinks 'null' is a proper number (Maybe checks with NaN?) and assigns it 0.  
This means that if someone doesn't select anything they will arrive at 0,0 on the map.  
I wrote a small validation that checks if it's actually a 'Number' before accepting the value and sending it to the database. 
Although thinking back it might be a bit falsy.   

Profile editing is a thing now too.  
PUT/POST requests were a bit of a headache but I was able to solve it.  Usually you'd update information by doing a PUT, but for some reason a POST request was preferred by Mongoose when I tried everything out.  
I also made a route for people trying to edit other people's profile and users that are not logged in trying to view users.  
We take privacy oh so serious.  

Made sure the HTML was semantic and proper and added some css on top of that.
I also added some much needed styling.  
Slightly quick and dirty but there are some nice things in there like using the `:target` selector for the overview-map whenever that's clicked it will scroll to the user confirming if they want to move to that profile.  
Added a nice SVG background as well of a little heart and made sure you could still tab through everything to keep accessibility standards.  

# Features

I decided to make a small page just to show the features and everything they need to work.  
I've divided the features over these pages:

* [Register](#Register)
* [Overview](#Overview)
* [Profile](#Profile)

## Register

**Feature:** Registering a user.  
Registering was the first feature I really wanted to create and it became larger when the project became bigger.  
The page itself is mostly a semantic form with a fieldset and a legend and can be viewed [here](https://github.com/DanielvandeVelde/Matcher/blob/main/views/register.hbs)  
The form has its own requirements and will validate itself.  
If there is any validation that needs to be done serverside it will also send a message back to the user stating the message of what went wrong.  

### Progressive enhancement

There is progressive enhancement where if the user has any javascript the input fields are hidden and instead a map is shown.  
This map is made with Leaflet using Mapbox and OpenStreetMaps.  
The user can click to place a marker (or touch if using a tablet or phone) and click to remove it.  
Once the submit button is pressed, client-side javascript takes the values of the marker and inserts them into the form so they can be posted.  

```js
hideInputs = () => {
  const latlabel = document.getElementById("latlabel");
  const lnglabel = document.getElementById("lnglabel");
  latlabel.style.display = "none";
  lnglabel.style.display = "none";
};

document.getElementById("form").onsubmit = () => {
  if (marker) {
    let lat = document.getElementById("lat");
    let lng = document.getElementById("lng");
    lat.value = marker._latlng.lat;
    lng.value = marker._latlng.lng;
  }
};
```

Once the form is submitted the server catches the form and sends these using and according to the Mongoose model/User schema specification to MongoDB.  
The password gets hashed and the rest of the information gets put into the database.  
The database structure can be found [here](https://github.com/DanielvandeVelde/Matcher/wiki/Database%20Structure) or at the sidebar.  
With this information the user is properly registered and has an account.  
They can then use the login-form to log-in to the application and view everything inside.  

## Overview

**Feature:** Viewing other users based on criteria  

The overview was the most fun to create database-wise.  


## Profile

**Feature:** Viewing and updating a profile.

When a non-user is viewing a profile they get a message stating that they need to sign-up before viewing other profiles.  
If anyone tries to edit a profile that isn't theirs they get send back to the profile of that user.  
If a user sends a profile update request it will always update their profile.

Viewing a profile uses a couple of helpers that create an interesting looking profile.  
While registering the database also stores the date that the profile is created.  
This will be shown on the user's profile thanks to a handy little helper I wrote that creates something human readable from a datestring.  
```js
//Example of dateHelper
const exampleDateStringFromDatabase = "2021-05-14T12:12:12.231+00:00";
handlebarsHelpers.formatDate = ( exampleDateStringFromDatabase ) => {
  const options = {
    year: "numeric",
    month: "long",
    day: "numeric",
  };
  const readableDate = date.toLocaleDateString(undefined, options);
  return readableDate; //14 May 2021
};
```

### Progressive enhancement

Next to that I also had the pleasure of finding a [Stack overflow question from 2008](https://stackoverflow.com/a/21623206) that helped me solve another part of progressive enhancement I had.  
I wanted to tell the viewer of a profile what spot that user had picked to go to.  
With the answer from this question I could create a helper that could tell the distance between those two latitude and longitudes.  
According to the answer it wouldn't be perfect, but it's close enough for my calculations.  




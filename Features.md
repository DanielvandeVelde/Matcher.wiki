# Features

I decided to make a small page just to show the features and everything they need to work.  

* [Register](#Register)
* [Profile](#Profile)
* [Overview](#Overview)

## Register

Register was the first feature I really wanted to create and it became larger when the project became bigger.  
The page itself is mostly a semantic form with a fieldset and a legend and can be viewed [here](https://github.com/DanielvandeVelde/Matcher/blob/main/views/register.hbs)  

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

Once the form is submitted

## Profile

## Overview
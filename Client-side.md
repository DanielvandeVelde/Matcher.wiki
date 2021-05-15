# Client-side

There's some stuff happening on the client-side as well.

## Progressive enhancement

On the registration page there are two inputs for the long- and latitude of where the user wants to go.  
You might have seen it and you might not have because of the following Javascript:

```js
const latlabel = document.getElementById("latlabel");
const lnglabel = document.getElementById("lnglabel");
latlabel.style.display = "none";
lnglabel.style.display = "none";
```

With this I hide the inputs that are set in the form.  
The other client-side javascript-file makes sure that Leaflet (an open-source map) runs.  
With more client-side javascript I then take the values from the marker the user puts down on this map and convert this to a lat- and longitude I put into the form before submitting it.  

```js
document.getElementById("form").onsubmit = () => {
  if (marker) {
    let lat = document.getElementById("lat");
    let lng = document.getElementById("lng");
    lat.value = marker._latlng.lat;
    lng.value = marker._latlng.lng;
  }
};`;
```

These I create within the handlebarshelpers-file.  
Why there? Not sure, felt like the right place when I started before it went rather huge.  
Luckily I'm still keeping it in different functions and modules.  

## Leaflet

At first I wanted to try implementing Google Maps but you need to provide payment information to Google to do that.  
I didn't feel quite comfortable with that, especially since charges might occur when you put such a thing live.  
That's why I looked for alternatives for Google Maps and found things like HERE, Mapbox and stumbled upon Leaflet.  
Leaflet is open-source and looking at their [Quick-start guide](https://leafletjs.com/examples/quick-start/) I knew it had exactly what I needed.  
So I used it as a way that users can point out where they want to go on a map.  

I set-up Leaflet using a [client-side Javascript-file](https://github.com/DanielvandeVelde/Matcher/blob/main/public/js/createLeafletMap.js)
The Javascript for Leaflet gets loaded in the <head> of the HTML-document.  
Using handlebarshelpers I also added an IIFE to add whatever I needed to the map on that specific page.  
This could be a single marker, eventlisteners for that marker or handling the form.  


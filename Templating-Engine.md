# Templating Engine

For templating engine I'm using Handlebars.  
I have used Jade, [EJS](https://github.com/DanielvandeVelde/browser-technologies-1920/blob/master/tutorial/tutorial.md) and [Pug](https://github.com/bazottie/strvct) before.  
Handlebars I had heard a lot about but not really used before.  
This would be the perfect opportunity to try it out and learn how it works.  

## Setting up
Using `npm install express-handlebars` I installed handlebars.  
I of course set this as templating engine by using:
```js
const express = require("express");
const exphbs = require("express-handlebars");
const app = express();

app.engine('handlebars', exphbs());
app.set('view engine', 'handlebars');
```

I later changed the second line to change the `.handlebars`-file extension to `.hbs` and adding herlpers.  
So it became:  
```js
const express = require("express");
const exphbs = require("express-handlebars");
const app = express();

app.engine(
  ".hbs",
    exphbs({
      helpers: require("./helpers/handlebars.js"),
      extname: ".hbs",
    })
);
```

## Expressions

Variables can be used inside the handlebars template by passing them to the template and using:  
`{{variablename}}`   
Objects and adn the value of their keys can be reached in the same way:   
`{{ObjectName.ObjectKey}}`

Pasting raw characters can be done with 3 braces/curly brackets: `{{{variable}}}`  
Or html-escaped by using two: `{{variable}}`  

I also use the `if` syntax, I used the `each` but later created a helper for that part of the template.  
A combined example of this is:  
```js
//Array example
const users = [
  {
    name: "Arthur",
    hasPet: true,
    petName: "Spot"
  },
  {
    name: "Betty",
    hasPet: false,
  }
]
```

```hbs
//Template example
{{#each users}}
  {{name}}
  {{#if hasPet}}
    {{name}} their pet: {{petName}}
  {{/if}}
{{/each}}
```

```
Output example:

Arthur
Arthur their pet: Spot
Betty
```


## Helpers

Helpers are used to implement certain functionalities that Handlebars itself does not have.    
It uses almost the same syntax as normal Handlebars expressions.   
For example: `{{{helperFunctionName parameter1 parameter2}}}`   
A helper can be created within a route or function to use, I personally use a different helperfile that I have declared.  
I find that to be cleaner.  

Example of a helper:
```js
const createLink = (link, text) => {
return `<a href="${link}">text</a>`
}
```
Example of template:
```hbs
{{{createLink "https://www.google.com" "Google website"}}}
```

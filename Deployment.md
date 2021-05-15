# Deployment

## Heroku

I use Heroku to deploy my server-side applications on.  
I haven't tried any others such as Netlify or DigitalOcean but that's mostly because I'm very satisfied with Heroku.  
I've never ran into any problems that took me long to solve or any reason to move to another service.  
I don't quite know what so say except the things I always do so they'll be here:  

## Set-up

I always make sure I specify a node-version in my `package.json`.  
Next to that I always add a `npm start` and a build-script if needed.  
Those are I believe the few things Heroku needs to make sure your application is running.  

## Connect

I also connect my Heroku to my GitHub.  
This is so when I push my newest version Heroku will automatically build and deploy from the main branch.  

## Hidden variables

Since I'm using .dotenv I also add config variables in Heroku.  
An example of these can be seen in the [.env-example](https://raw.githubusercontent.com/DanielvandeVelde/Matcher/main/.env.example)
Even without those you will always need to set a dynamic PORT for Heroku since it likes to use its own and won't run otherwise. 

## Problems

There was a big little problem that I didn't realize before creating this application that would have some consequences.  
It turns out that Heroku can't properly hold images since it will reboot itself every deployment/so often.  
Storing a blob in mongodb would be possible but a very annoying and slow way of storing images.  
For this reason I have decided not to include uploading images and just focused on the rest.  
 

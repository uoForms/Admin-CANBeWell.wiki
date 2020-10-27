Deployment can be done through the Heroku Admin panel. Below is the manual process to deploy changes to Heroku.

To deploy to Heroku, you first need to [install Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) on your machine. 

If this is the first time you are deploying the app to Heroku, you should first log in:
```
$ heroku login
Enter your Heroku credentials:
Email: your_email@emailprovider.com
Password: *********
Logged in as your_email@emailprovider.com 
```

Push the project to the remote repository (deploy app from `develop` branch to Heroku):
```
$ git push heroku develop:master
```
## This guide will walk you through the steps to hosting your own moosic for free

<big>**Make sure you have already set up your moosic bot, if you're not sure how, [click here](https://github.com/zubairfazal/Moosic/wiki/Setting-up-the-bot-for-the-first-time)**<big>

1) First go to https://heroku.com/ and register and make sure you verify your email!

2) Go to https://dashboard.heroku.com/ and click the create a new app button

3) Assign the app a name, and choose the location to host it (*we recommend USA*)

4) After creating the app, click the app and go to **Deploy** Tab

5) In this guide, we will be using Heroku CLI so make sure you install it.

6) After installing it, open CMD **inside the folder you have Moosic setup in by Shift + Right Clicking a blank space in the folder then clicking open command window here**, and type the following command:  
`heroku login`

7)  Then login with your heroku account credentials.

8) Type the following commands:   
`git init`  
`heroku git:remote -a <app name>` 

9) Once you have navigated to your folder, type the following commands:  
`git add .`  
`heroku plugins:install heroku-cli-deploy`  
`heroku deploy:jar moosic.jar --app <appname>`  
`git commit -am "Moosic Bot"`  
`git push heroku master`  

10) Once you have done that, type the following command :  
`heroku run:detached java -jar moosic.jar -Xmx100M`  

<big>**Thats it! You have successfully hosted your very own Moosic bot for free! You will have to remake an application and redo the process after 22 days! Have fun!
If you have any doubts, feel free to join our support server [Here](https://discord.io/botz)**<big>
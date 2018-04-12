Welcome to the assignment-6 wiki!
Name: Vuradi Madhukar Reddy ,Class ID- 47 Team 3-1
Technical partner Details: Name: MD usman Gani,Class ID- 41,Team 3-1
Contribution:
Madhukar: Pushed the Project into Git and Heroku Cloud, Wiki document (50%)
Gani: Configured the files that are required for Cloud deployment, Turntin document (50%)
Done deploying the Application in the Cloud Platform (Heroku)
Heroku Cloud Deployment Link : Heroku Deployment

Heroku url : https://damp-ravine-36412.herokuapp.com/
Configurations
1.	Registeration in Heroku and creating an account
2.	Downloading the Heroku CLI to windows
3.	Now we to go to Nodejs terminal and install Heroku CLI
4.	After that Check that whether Heroku is installed using heroku -version
Web service Application
5.	We have created  a web service using Clarifai API for prediction of image
6.	From this create a html page to take the input as the image from user
7.	Now we need to pass the uploaded image base 64 value to the API using HTTP post method in the Angular JS code
8.	Now we need to show the results to the user.
Steps for Deploying application into cloud
9.	Here we need to add the server js file created into the Package JSON file as a starting script
10.	Now we should add the express dependencies into the Package JSON file
11.	Now install the dependencies of express using npm install express --save
12.	Specify the server file as the starting point of the application in Profile page
13.	Now go to terminal where the Nodejs application is located and login to Heroku using heroku login
14.	Specify the Email and Password created in the terminal
15.	Now check whether the application is running in the localhost using heroku local web
16.	Now here we need to Initailaize the github project
17.	Afterwards add it to the github repository
18.	Now we need to commit it to  the changes to the uploaded github repository
19.	Now here we need to  create the Heroku URL where the application is deployed using heroku create
20.	Now push the application to the Heroku cloud using the URL created earlier by using the command git push --set-upstream <<URL created in Step 19>> master
21.	Now we can check the application deployment in the heroku by logging into it using the credentials registered.
22.	we can now run the application from the heroku by opening the application from the heroku cloud

Screenshots
![](https://github.com/Madhukar1268/assignment-6/blob/master/Documentation/deploy.png)


![](https://github.com/Madhukar1268/assignment-6/blob/master/Documentation/Screenshot%20(2).png)

![](https://github.com/Madhukar1268/assignment-6/blob/master/Documentation/Screenshot%20(3).png)

![](https://github.com/Madhukar1268/assignment-6/blob/master/Documentation/WhatsApp%20Image%202018-04-11%20at%2011.39.39%20PM.jpeg)

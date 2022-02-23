The codebase is structured by the typical Ruby on Rails MVC convention. Inside the `app` folder is located the `models`, `views` and `controllers` folders. The models hold the classes that we use in the code. The controllers are the logic behind the website and handle database interactions, logins, timetables, and anything involving calculation. The controller is responsible for setting up all the information needed for the view. The view is just that, the view. It is written in HAML which allows you to write HTML with embedded Ruby code (which allows access to variables set using the @ symbol from the controllers!) While the views do contain some logic in them, ideally it should be kept minimal as it should be done mostly in the controllers. 



**Logistics**
The website is configured with Google OAuth and hosted by Heroku. The Google OAuth keys are exported to the Heroku dyno. We currently pay for the Hobby plan and use a Postgres database.
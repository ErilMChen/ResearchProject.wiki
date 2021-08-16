**Database and Models**

As mentioned in the repository ReadMe file, the database information is not publicly available and thus, to run the project, another database must be filled into the dbinfo.py file. The instructions to do so are in the ReadMe.


**Database**

This project uses an RDS database for storage and model creation. Have a read of our [Django](https://github.com/ErilMChen/ResearchProject/wiki/Django) section for a run down of how Django interacts with the database. We chose to use a MySQL database as all party members were familiar with this. If you are linking your own database to the project, a MySQL database is highly recommended, particularly for regex matching. 

All models are stored in this database as objects, along with other tables that support the project.
In general, calls to the database are through models, but there are one or two incidences of pure SQL calls.


**Models**

Models are declared in the models.py file of each application, and were all manually created apart from StopTimesGoogle which was created by running the python inspectdb command. This looks at an existing table in the database and creates a model from it. This occurred as the data had already been loaded into the database before the model had been created.

**Favourites Models**

This application supports the real time features available in our app. Here, StopTimesGoogle contains all of the GTFS static schedule which can be found [here](https://transitfeeds.com/p/transport-for-ireland/782), as stoptimes.txt. Each object contains the route, arrival time, destination time, stop number, distance travelled, and stop sequence number. It is used in the script that creates the live schedule for an array of stops.

**Map Models**

These two models, BusStops and NameToID, contain the information for users to see all of the bus stop names, and a key to match stop numbers to stop names. The former is used to fill the dropdowns on the index page that allow the user to star a favourite stop. The latter is used to translate stop numbers to names or visa versa.


**User Models**


These models are the most complex of the models in the project, and are implemented to override the default Django user classes. MyUserManger uses the BaseUserManager as a super class and can be used to access the /admin pathways can be access if the Manger user is created in the terminal. This can be done by running python manage.py createsuperuser in the shell and following the commands. Once created, the admin can access the backend by entering /admin after the basic URL of the site.
A custom class was created as we wanted to restrict the Manger's access in the back end. We have restricted the alteration of user IDs, as these are used in other models. This class managers the user class that our application implements.


The User class MyUser, is a subclass ofAbstractBaseUser. The fields can be seen in users/models.py, but the most important fields are them emails and the passwords. These are used for authentication when a user logs in. The primary keys are the users' email. 
The forms for user creation and logging in use this class for their Meta construction.


**Weather Models**

Although this app contains more than weather, it also has road reports, these models are used in our cron scripts to save API data into oir database. The AA road report scraper gathers live AA API data and saves the road report along with the longitude and latitude. These are then added into our sidebar on the map page.
The forecast scrapes the OpenWeatherAPI and saves it as forecast objects in our database for use in the predictive scripts.




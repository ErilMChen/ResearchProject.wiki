**Users and Accounts**

The accounts and related features are designed to provide the client with software that allows users to store their favorite stations, their plans, and view a live schedule for their favorite stops. The features and supporting software are documented below, with the architecture, design and interactivity outlined, as well as their respective backend processes and front-end outputs. These features add to the personalization of the app by allowing the user to not only save their plans but have access to a live bus timetable relating to their five favorite stops; a timetable which integrates live schedule changes as reported by the GTFS API. We believe including a live schedule makes the app more relevant and applicable for every day usage.



The features associated with registering and logging come to light when the user accesses their ‘Profile’ page. This can be accessed by creating an account on the index page, or by logging into an existing account. The following section details the front end of the account features, and the back end of these features is described further in the section following.


**Forms and Registration**


Front end:
As mentioned, the users can register or log in when they complete the registration/login forms on the index page successfully. If the form fails in any way, the users are notified by a banner and will not be logged in or registered. The email and passwords are used for authentication in the back end, and the name is used for a personalized greeting on the user’s profile page. If passwords do not match, if they are too short, or if the email is already in use, the form will fail. If the registration is successful, the passwords are hashed using a SHA hash function to prevent the passwords being exposed in our database. 



Once logged in, our templates display a new button in the navigation bar, ‘Profile’. This is implemented using django’s builtin ‘if user.is_authenticated’ tags. If the user clicks this, they are brought to the other HTML page. Additionally, users can also ‘star’ a station on the index page, which will add the station to the user’s favorites, and can also click ‘add plan’ to save it to their account.

If the users navigate to their profile page, they are presented with a live schedule for their favourite stations for the upcoming hour. This is implemented by unpacking a json object of the relevant schedule sent from the backend. Javascript creates divs that contain the time, bus, stop name, stop number for each scheduled bus arrival. Selector menus are also filled with the buses and the stops contained in this object.
Using JQuery, the users can choose from these selectors and filter the listed buses by time, by stop or by time and stop. The JQuery hides the irrelevant divs that do not match the user’s selection. A selector menu to delete a stop from the user’s favorites is also created by Javascript and is submitted by JQuery. An alert appears for the user to confirm they wish to delete a stop. If they confirm, the page refreshes and the stop is deleted from the schedule returned.
Users can change their passwords on their profile page as well as log out. This is styled using modals, where a drop down menu for different functionality ensures our navigation bar is not too crowded.
There is room for improvement with the change password form (in users/forms.py) as the passwords are not encrypted on the way to the server. When the server is reached, a makepassword() function is called to encrypt it, but ideally, this would happen within the form itself in case the form is intercepted on its way to the server.


**Technical Backend Design**


 
**Access and Architecture**

Users
Django provides a template for creating accounts which stands as the foundation of our app’s accounts. Django has a built-in user class and a manager class for these users, however, we decided to rewrite these classes to suit our needs. We have restricted the permissions of the admin accounts to prevent any manual changes to the IDs of clients by staff as these ID’s are used as foreign keys in other models. Although the other models are set to cascade, we felt it was important to keep the user accounts as secure as possible, by not allowing the IDs to be manually altered. 

GDPR compliance:
Users must give their consent for their names and emails to be stored upon registration. They also have an option to delete their account, which will delete all data relating to this user in our database.

 
Back end:
Two forms, located in users/forms.py, hold the two forms that are used for login and registration. These are rendered on the index page whenever the page is loaded. When the forms are submitted, they trigger the login/ or users/ pathways located the users/views.py file. The AuthForm is used for login, and when submitted, the login function cleans the fields of the form and authenticates them. If this user exists, the function logs the user in, otherwise, a message is sent to the front end using django.contrib.messages software and they are returned to the same index page and a message banner displays the failure message.
If the user is creating an account for the first time, they do so using the UserForm. When submitted, the users function creates a user by cleaning the form, checking if this email is not already in use, saves the user as a MyUser object and then logs them in with a success message. If the form fails, the user is notified by message again and returns to the index page. 
 
 
Account Features
 
Saving Stations and Plans
For station saving, the my_stations model is called to save the station ID and the user ID into a table. To prevent the users from saving hundreds of stations, the class has a method, ‘check_num()’ that prevents the users from saving more than 5 stations. We felt this was necessary to ensure a quick return of data to the front end. Before a my_station object is saved on the index page using the AddFavouriteStop function, the object calls the check_num method to count the number of stations the user has already saved. If there are more than 5, the function deletes the last added station and replaces it with the new one. We decided this is the optimal order of deletion as the users would probably save their most used stations first and would have to re add them if they were deleted. If the user wishes to delete a station themselves, they can do so on their profile page.
The plans model works in a similar way to the my_stations model. The fields saved are plan name, start stop, end stop, date and the user ID. This class has the same method as the my_stations class  to prevent the users from saving too many plans. The user can also manually remove them from their account on the index page by navigating to ‘My Plans’ window and clicking ‘Delete’. 
 
 
The Stations Page
This page demonstrates the main perks the users can access once they register with the app. Here, a live schedule of their favorite stops for the next hour is loaded, along with filters for stop, bus or stop and bus. There is also a drop-down menu where the users can delete a stop from their favorite stops list. This page immeasurably increases the usefulness of the app by making it relevant for not only future plans, but also current plans. 
On this page, the user can also  log out of their account on this page or change their password.
 
When this page is loaded, it calls the show_favs() function in favorites/views.py. If the user is authenticated, an array of their favorite stops is loaded from the my_stations objects, using their ID as a filter. These station IDs are then sent into a function that scrapes the schedule (see below), and returns a json object as a result. JavaScript on the front end unpacks this data for display, and also fills the dropdown menus.
 
 
Scraping and API Amendments
There are two operating scripts used to gather bus data and return it to the views function described above. 
The first one, ‘API_Bus_Scrape.py’ is the main script which takes the array of stops as parameters and returns a json object of the schedule for the next hour for those stops. It uses both static bus data gathered from the GTFS website that is loaded in our database and live API data, gathered by the other script (see below). It is located in the favorites directory as get_sched2.py. 
The script’s main function ‘get_times’ takes the array of stops and carries out a number of functions. 
It first calls the ‘get_API’ function which takes the stop ID as a parameter. This function checks our database of live GTFS data, and sends any time amendments back to the main function.  If there is a match with the API data returned, it means the row’s time must be amended as there is a delay of a bus. If we do not have the stop in our schedule or there are no buses scheduled for the next hour, an appropriate message is outputted. 
When all stops are finished, the function ‘return_json’ is called to create a json object from all the data. For each row, there is the route, the bus, the arrival time, departure time, stop ID, stop sequence number and stop name. This is sent to the frontend to be unpacked by JavaScript.
 
The Live Scraper: 
This script, API_Live_Scrape.py, is located in the ‘weather’ directory. Although we would like to rename this app, this is where all scrapers are located and refactoring the app name has caused a few issues! This accesses the GTFS live API using the key our team requested, and scrapes the time amendments for each route. It is in our apps cronjob, and is operating on our server’s crontab to run scrape new data every two minutes. For every ‘stop_time_update’ field in the API, it extracts the trip ID, start time and date, route_ID, stop sequence, stop ID, and the arrival time and delay into an array. This is made into a tuple and added to an array. For every 999 rows, they are sent to our database, and any remaining rows are sent once the length of the object has been reached.



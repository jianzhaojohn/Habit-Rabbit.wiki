# Getting Started
Please do the following before continuing:
* read [our collaborator guidelines](https://github.com/jianzhaojohn/Habit-Rabbit/wiki/Contributor-Guidelines) for expected procedures
* read [our README](https://github.com/jianzhaojohn/Habit-Rabbit/blob/develop/README.md) for information on how to run, build and test code
* and [download Android Studio](https://developer.android.com/studio/index.html)

# Frontend
We will be using Android Studio to develop our frontend.

    Habit-Rabbit/app/src/main/
    ├── java/comjianzhaojohnhabit_rabbit/httpsgithub/habit_rabbit/
    |   └── ...  
    ├── res/
    |   ├── layout/
    |   |   └── ...
    |   ├── minmap-hdpi/
    |   └── ...  
    ...
    ├── AndroidManifest.xml
    ...

* In the `layout` folder are the XML files, the code which the consumer directly sees, which correlate directly to every page of the app.

* In `java/comjianzhaojohnhabit_rabbit/httpsgithub/habit_rabbit/` lies the Java code, the underlying functionality to the XML files, including but not limited to, animation declarations, variable declarations, and constructors. In the `minmap` series of folders are the PNG image resources that our app relies on.

* The AndroidManifest.xml file describes the essential information about the app to the build tools and Android OS and is necessary. Editing the AndroidManifest file may be necessary depending on what you're changing with the build.


## details and relations in all classes
* **LoginActivity.java** - the is our login class. it create the login page and handle all the functionalities for user to 
sign in to the app. All the data initialization also happened here. when user sign in with their account, program will automatically verify their information and pull their data from database and initialize them into Habit Object that program can use locally.

* **Habit.java** - this is habit class. which used to turn the data from database into a habit object which program can modified locally. this class also contain functions for saving and updating the changes which users made for their habit.

* **HabitList.java** - same as Habit.java the only difference is this class turn the data into a List of habit instead of single habit object.

* **MainActivity.java** - this is the activity which program will start after user logged in. this activity create our main page. consider this as a central station which does no other functionality beside direct user to different pages.

* **ProfileActivity.java** - this class handle part the functions that related to user account; include: set/change the user name, review the user achivement, ressting password and so on. (IMPORTANT- this page is not required in our user story, so nothing is implemented now; however, we will get it done later)

* **EditProfileActivity.java** - part of ProfileActivity.java. this class handle other part of function related to user account

* **SettingsActivity.java** - this is the setting page. (same as ProfileActivity.java, we have the user interface but dont have time to implement also it is not required in our user story. will be implemented later)

* **AppCompatPreferenceActivity.java** - part of SettingActivity (nothing has implemented)

* **DeadRabbitActivity.java** - this Activity only response to create page for users' habit when they NOT follow their habit

* **RabbitReview.java** - this Activity only response to create page for users' habit when they DO follow their habit

* **RegisterActivity.java** - this class handle the page and function for user to create new account. this activity can be activated through LoginActivity

* **HabitListActivity.java** - this class is for displaying all the habit user have. Also response for deleted and created new habit.

* **HabitDetailActivity.java && HabitDetailFragment.java** - those two class is created for user to review the detai of their habit and modified if neccessary. to undersatnd the relationship between Activity and Fragment you can read the document https://developer.android.com/guide/components/fragments.html

* **CalendarActivity.java && AgendaItem_Fragment.java && AgendaAdapeter.java && Agenda_Fragment.java** - these four class create a Agenda view for user to review their habit. all habit is generate in the constructor of Agenda_Fragment.java. here are two link for you to undersatnd Adapter and Fragment in andorid: https://developer.android.com/guide/components/fragments.html  https://developer.android.com/reference/android/widget/Adapter.html

* **StreakGraph.java** - a class that is not used in alpha release. may need to for later assignment.

* **SharedPref.java** - most important class. this class handle all the functions we need for manipulating local data stored in device (involve both reading from and writing data to device). all of data exchange involves this class

# Backend

### Database

We are using MySQL Database to store users information at the server end.
The relational schema is as follow (keys are bold and italic):
* user(_**user_id**_, username, password)
* habits(**_habit_id_**, email, habit, description, period, times, reminder, start_time),
habits(email) references user(username)
* record(**_task, time_**, date),
record(task) references habits(habit_id)

The temporary user data are stored in the local device using shared preferences as key-value pairs. We now have habit_[id], records, etc. saved as keys. 
All those temporary data will be cleared if the user logout or delete our app.

### Language

At the same time, we use Php language to write MySQL queries to communicate with our sever Database. Those php files are running at the background of our [homepage](http://habit-rabbit.000webhostapp.com/), together with database.

    Habit-Rabbit/
    └── php file/

The php file folder under this project contains backups of our server php files. Each file takes care of one request from user end, including register, login, add habit, delete habit, edit habit, add record, etc.

Backend functionality to the server is located here and has mostly been taken care of.

### Server-User Communication

We are using volley, an HTTP library, to help transmit network data. In short, you put your user data into a map whenever sending the request and take some action after you get the response.
[https://developer.android.com/training/volley/index.html](https://developer.android.com/training/volley/index.html)

All data transmitting from server to user are in JSON format, the same as temporary data stored in local device. With the help of Gson, Java objects can easily convert to Json objects, vice versa.

### where most of data exchange happend

* when user login (LoginActivity), local device will request from database to verify user input user name and password, and pull all the related data from database to local device.

* when user create/deleted and modified their habit. (HabitDetailActivity && HabitListActivity)

* when user check the progress of their habit. (AgendaItem_Fragment) 
***

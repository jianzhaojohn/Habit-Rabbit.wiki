# Getting Started
Please do the following before continuing:
* read [our collaborator guidelines](https://github.com/jianzhaojohn/Habit-Rabbit/wiki/Collaborator-Guidelines) for expected procedures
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

# Backend

> 
We are using MySQL Database to store user information.
The relational schema is as follow (keys are bold and italic):
* user(_**user_id**_, username, password)
* habits(**_habit_id_**, email, habit, description, period, times, reminder, start_time) 
** habits(email) references user(username)
* record(**_task, time_**, date) 
** record(task) references habits(habit_id)
> 

At the same time, we use Php language to write MySQL queries to manipulate our Database. The Php files are stored at php folder.

    Habit-Rabbit/
    └── php file/

Backend functionality to the server is located here and has mostly been taken care of.
***

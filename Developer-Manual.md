Welcome to the Developer Manual of the OSCHub.

## Who is this manual for?
- Developers
- Technical Team of the Community

## What are the topics that are covered?
1. [Setting up Local Environment](https://github.com/Open-Source-Community-VIT-AP/oschub/wiki/Developer-Manual#1-setting-up-the-local-environment)
2. [Files and Scripts](https://github.com/Open-Source-Community-VIT-AP/oschub/wiki/Developer-Manual#2-files-and-scripts)
3. [Google Sheets and OSCHub](https://github.com/Open-Source-Community-VIT-AP/oschub/wiki/Developer-Manual#3-google-sheets-and-oschub)
4. [Testing Sheets API](https://github.com/Open-Source-Community-VIT-AP/oschub/wiki/Developer-Manual#4-testing-sheets-api)
5. [Google OAuth Login](https://github.com/Open-Source-Community-VIT-AP/oschub/wiki/Developer-Manual#5-google-oauth-login)
6. [Adding a SuperUser](https://github.com/Open-Source-Community-VIT-AP/oschub/wiki/Developer-Manual#6-adding-a-superuser)
7. [Attendance Calculation](https://github.com/Open-Source-Community-VIT-AP/oschub/wiki/Developer-Manual#7-attendance-calculation)
8. [Testing Out Events](https://github.com/Open-Source-Community-VIT-AP/oschub/wiki/Developer-Manual#8-testing-out-events)
9. [Further Developments](https://github.com/Open-Source-Community-VIT-AP/oschub/wiki/Developer-Manual#9-further-developments) 


Follow the Developer manual in order to develop the project on your own, and recommend that you contact the Tech Leads of the Club, or the Maintainers of the project when you need assistance. \
The manual acts as reference material, and as such, please ensure that you go through the manual before attempting to contact the maintainers. 


Enjoy developing this project further!

## 1. Setting up the Local Environment

In order to work on developing this project, you will be required to set up the Local Environment, for initial testing.

Let us start by setting up your Local environment.

- Clone the project using `git clone https://github.com/Open-Source-Community-VIT-AP/oschub.git` command. 

  If you face any issues, then please follow this [link](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository) to know more about cloning git repositories. \
There is a fair chance that you do not have access to clone the project, and in that case you might need to contact the Tech Leads of the club to grant you the necessary permissions.

Once your cloning is successful, please navigate to the oschub folder.

- Before going further, you will need a `.env` file (containing the secrets of the application) which can be obtained by requesting the maintainers, if you wish to contribute to this project, for the Open Source Community at VIT AP. \
You will not be requiring the `.env` file, if you are basing your project off this repository.


  If you want to develop this project for personal or other use then we suggest you to make an `.env` file by referring the [`.env.example`](https://github.com/Open-Source-Community-VIT-AP/oschub/blob/f8e4bddafaa4c987c430c4c35f800036e7b0eaf8/.env.example). \
You will need a Google Cloud Platform account, PostgreSQL database and a Google Account, if you are making a environment key file on your own, further information about the `.env` file will be updated soon.

**Make sure that the file name is **`.env`**.**

Now we need to install dependencies or packages that are necessary to run this project, onto your machine.

### Dependencies

- To work on this project you will need python 3, and if you don’t have python installed on your personal computer then checkout the [python installation](https://realpython.com/installing-python/).

* Next, open your preferred terminal and navigate to the directory where the oschub project is located.

  Following are some tips on navigating through files using your terminal. 

  * Mac users, please refer this [link](https://www.macworld.com/article/221277/master-the-command-line-navigating-files-and-folders.html).
  * Linux / Ubuntu users, please refer this [link](https://www.digitalocean.com/community/tutorials/basic-linux-navigation-and-file-management).
  * Windows users, please refer this [link](https://www.digitalcitizen.life/command-prompt-how-use-basic-commands/).

* We suggest you to make a python virtual environment next, as it gets easy to manage the installed packages without affecting your global python environment. \
Follow [venv - Python Documentation](https://docs.python.org/3/library/venv.html) to set up your own virtual environment for this project. \
Once done with the setup, please make sure to **activate** your python virtual environment.

* Now to install the packages run the `python -m pip install -r requirements.txt` command on your terminal. 

  To know more about this process, you can refer: [Installing python packages using requirements.txt](https://pip.pypa.io/en/stable/user_guide/#requirements-files).

  We are finally done with setting up the Dependencies. 

### Migrations

Migrations are used to apply the changes we made on the [Django Models](https://docs.djangoproject.com/en/3.2/topics/db/models/) to the Database Schema. \
In simple terms, the database is not yet made or updated on your machine and without the Database you cannot proceed.

So, to continue we need you to make or update the database. \
To know more about Migrations, checkout [Django Migrations](https://docs.djangoproject.com/en/3.2/topics/migrations/#module-django.db.migrations). 

Let’s get started with the Django Migration process.

- Comment out all the scripts that use this specific table. 

  ​	i.e. Comment all the lines in: 

  > **\oschub\SheetMe.py**
  >
  > **\oschub\accounts\admin.py**
  >
  > **\oschub\dashboard\admin.py**
  >
  > **\oschub\eventreg\admin.py**

- Now, run the following command on your terminal.

  >  ```shell
  > python manage.py migrate
  >  ```
  >
  > this command will create/update the database and converts the changes to Database Schema.

- Next, run the following command to generate a Database file.

  > ```shell
  > python manage.py makemigrations
  > ```
  >
  > this command will apply the updated Schema to the Database.

- Uncomment all the scripts which you had previously commented out.

  ​	i.e. Uncomment all the lines in: 

  > **\oschub\SheetMe.py**
  >
  > **\oschub\accounts\admin.py**
  >
  > **\oschub\dashboard\admin.py**
  >
  > **\oschub\eventreg\admin.py**



Now, all you need to do is to make sure that everything is working fine and in order to do so, you need to run the server on your local machine.

Try opening the server on a browser to view the project. We will fill you in on more details in the following section.

## Running the server


Running the server is really easy and a straightforward task. 

- Run the following command in your terminal which we opened in the last section…

  > ```shell
  > python manage.py runserver
  > ```
  >
  > This command will start the server, first it checks all the settings and applications added to the project and runs a local server which you can open in your browser.

  Once the server starts, you will be able to see either a **URL** or some errors. 

  If you face any error output then either you messed up some step before or it might be due to some other issue.

  The proper fix for the error could be possible if you provide the log (you can also copy paste the error from your terminal). \
So, feel free to create an **Issue** in the repository (Know more about creating Issues in Github: [Mastering Issues - GitHub Guides](https://guides.github.com/features/issues/)).

- Executing this command will run a local server on your machine as host and you will be able to see a link on your terminal. The localhost URL will mostly look like this:

  > ```shell
  > http://127.0.0.1:8000/
  > ```

  But it might differ for some machines. 

  Open the URL in your browser and you should be able to see the main page of the OSCHub.



By the way, if you wish to stop the server then press **`Ctrl + C`** and for Mac users it should be **`Cmd + C`**.


Kudos mate, you are done with setup and now it’s your turn to start developing this project. \
Well, next up is checking out the Admin Interface Panel, and understanding how things work.

### Access Management

We have a server, data and a database in our hands but, we now definitely need a place to manage all these things. \
Django provides you with the Django Admin Interface panel to access and manage the database.

Checkout Admin Manual page to know more.

***

## 2. Files and Scripts

- ### What is this about?

  This section is included to let you know about the purpose of the files present in the project directory.

  The main directory of the project is the folder "`oschub`" which contains about 12 or more files and folders. \
So whenever we mention "the main project directory", it means we are referring to the `oschub` folder.

  Our main project directory contains these files and folders as per the latest version of the project.

  ```shell
  08-05-2021  19:00               578 .env
  08-05-2021  18:48               223 .env.example
  08-05-2021  18:48    <DIR>          .github
  08-05-2021  18:48             2,416 .gitignore
  08-05-2021  19:00    <DIR>          accounts
  08-05-2021  18:48    <DIR>          assets
  08-05-2021  18:48             2,303 credentials.json
  08-05-2021  19:00    <DIR>          dashboard
  08-05-2021  19:00    <DIR>          eventreg
  08-05-2021  18:48            11,558 LICENSE
  08-05-2021  18:48               647 manage.py
  08-05-2021  18:52    <DIR>          oschub
  08-05-2021  18:48             2,136 PopulateMe.py
  08-05-2021  18:48                40 Procfile
  08-05-2021  18:48               579 README.md
  08-05-2021  18:48               171 requirements.txt
  08-05-2021  18:48                14 runtime.txt
  08-05-2021  18:48             5,455 SheetMe.py
  08-05-2021  18:48    <DIR>          staticfiles
  08-05-2021  18:48    <DIR>          templates
  ```

  You might not have the "`.env`" file as it is only available to the maintainers and the technical team of the Open Source Community club of VIT-AP. But you can create your own `.env` file by going through `.env.example` file and if you are a member of our campus then you can also request us the latest `.env` file and depending on your request we will help you out with what we can do.


  >  **`.env.example`**: This is a template file that contains the sample data that is present in the original .env file. The `.env` file contains the developer environment variables such as username and password for google auth account, exclusive configuration settings for Django including the developer key and some other hosting settings.
  >
  >  **`.github`**: A folder created by git and contains the Issue Templates. You won't be tampering this file in the future as it's development is restricted to the maintainers of the repository.
  >
  >  **`.gitignore`**: A file created by git and contains the files and folders that are meant to be excluded from the repository.
  > 
  > **`accounts`**: A django application, a directory that contains necessary all the python scripts to handle user accounts, mailing list and more.
  >
  > **`assets`**: A directory to store all the repository assets such as images, gifs and other files that will contribute to the look of the repository.
  >
  > **`credentials.json`**: A json file that contains the required data to enable Google Sheets API. I won't recommend you to touch this file 😅.
  > 
  > **`dashboard`**: A django application, a directory that contains all the necessary python scripts to handle dashboard views, events and more.
  >
  > **`eventreg`**: Another django application, a directory that contains all the necessary python scripts to handle event registration, event handling, "attendance" and more.
  >
  > **`LICENSE`**: A file created by github which specifies the current license that the project is using.
  > 
  > **`manage.py`**: A python script created by django. It is used by developers to execute and configure django shell commands. To know more about `manage.py` checkout - [Django Admin and Manage.py](https://docs.djangoproject.com/en/3.2/ref/django-admin/#django-admin-and-manage-py)
  >
  > **`oschub`**: The **django project directory** that contains python scripts that are capable of setting up the main configuration and hosting settings.
  >
  > **`PopulateMe.py`**: A python script that is used for testing the database capability and data population with google sheets. More about this file will be described in **Population Test** section of Developer Manual.
  >
  > **`Procfile`**: A log file for the hosted server. Again, this file does not need any development so avoid tampering it.
  >
  > **`README.md`**: The main README file of the OSCHUB repository.
  >
  > **`requirements.txt`**: A text file that contains all the required python packages to run this project.
  >
  > **`runtime.txt`**: A text file that defines the python version on which the project was built. This file directs the online server to use the given python version to run this project.
  >
  > **`SheetMe.py`**: A python script that is fully responsible for uploading the event data to the Google Sheets. And yes, by event data we meant your attendance for different events. More about this file will be described in **Google Sheets and OSCHUB** section of Developer Manual. 
  >
  > **`staticfiles`**: A directory that holds all the static files such as images, css scripts and js files for every django applications that are used by this project.
  >
  > **`templates`**: This folder consists the modified webpage templates. This directory lets django know that there are some changes made to the auto-generated django webpages and renders these webpages instead of the auto-generated webpages.

We hope that this section was enough to let you understand the file directories and scripts that are used in this project.

***

## 3. Google Sheets and OSCHub

- ### Why OSCHub uses Google Sheets ?
  The club usually keeps a record of events and other details such as attendance in a Google Sheet as it lets the club to handle and circulate data easily. Keeping this in mind, we tried to send the stored data in the database to the Google Sheets and all this in a single click of a button so that the club admins need not worry about manually entering data.

- ### How did we achieve this ?
  We used [**gspread package**](https://pypi.org/project/gspread/) to handle the Google Sheets API requests. The event-user registration data is present in the database of this project and the **`SheetMe.py`** script contains method to process data, find out which events are over and it gets the data of those events from the database and finally sends a batch upload request using gspread and shares the data to the email IDs present in the `mail-list` database.

  The script doesn't make new google sheet for every new event instead it creates a sheet in a pre-defined spreadsheet and that sheet will be renamed to the event name so that the admins can identify the updated data and know that this sheet contains the data of event `x`.

  There is more room of updates and improvements such as sorting out the sheets and adding more fetaures to it will make this project more efficient and user-friendly.

- ### How did we learn to use Google Sheets API ?
  Nope we didn't cram a book 😂, we almost read the whole [official documentation of GSheets API](https://developers.google.com/sheets/api).

- ### Why are we using Gspread package instead of the Offcial GSheets API by Google ?
  The first stages of development included the use of Gsheets API and the script was working fine. But we were unable to figure out a way to reduce the number of requests that is being sent, and as the data present in the database might be more than 1000 we cannot afford to send 1000 requests to upload each row. 

  Google Sheets API accepts only a limited number of requests that can be sent per project and time.

  So, we found the perfect alternative and it was Gspread package. The package includes a method that lets the script to send batch update that may contain more rows but altogether the total request will be considered as 1.

- ### What should you know before you work on Google Sheets API integration of OSCHub ?
  Even though we are using Gspread package, we are indirectly using the official GSheets API and to use the API we must configure an account and other things. To know more simply refer the `prerequisites section` of this [webpage](https://developers.google.com/sheets/api/quickstart/python)

And if you need further details on this then checkout the official documentation of **Gspread** and **GSheets API**.

Feel free to checkout the `SheetMe.py` script to know how we implemented the backend. Don't worry, we do have some comments to let you understand the purpose of the code.


***

## 4. Testing Sheets API

- ### What is this section about ?
  Even though we have all the features, we cannot simply deploy it for production level as every software needs to be tested several times to figure out bugs so that the user experiencing the service will not face any issues. To test this project we required to have a large user and event data to test the efficiency of the database and also to test the Google Sheets integration.

- ### How did we manage to do the bug removal for the backend part ?
  Well, we created a script to add tons of fake data to the database.

  It was only possible with the help of the [Faker Package](https://pypi.org/project/Faker/). We wrote a script to create realistic fake user data including our campus registration number and email IDs.

  You can know more about the implementation by referring the `PopulateMe.py` script.

  The script works by adding the inputted number (eg: 1000 or more) of user data to the events that are not over yet. So to test the Database with this script, you need to first create one or more events that are set as ongoing and you need to run this script to add fake user data.

  `Note: This script takes nearly 2 mins to 5 mins to generate 5000 rows of fake user data.`

- ### What do we need to improve here?
  The current version of `PopulateMe.py` only supports generating fake user data such as name, email, reg id, attendance. We need the script to also generate fake events and speakers. But nonetheless, the script doesn't need any immediate development.

***

## 5. Google OAuth Login

This section covers all about the login feature offered by OSCHub. As mentioned before, we didn't want you to go through the hassle of making a new login account and remembering the password and besides it will be hard for us to validate your account that way.

So, we made OSCHub in such a way that you can login with your university email-id and that makes validation easier too. 

It is not impossible to write a new django application to handle the Google OAuth login but to save time and to support open source codes, we used a package that lets you add OAuth feature to your Django project. It also supports numerous exisiting accounts such as Google, Facebook, Github, etc...
For this project, we chose only Google auth login as our official university communications are done using Gmail.

- ### Implementation of Google OAuth
  To integrate OAuth features, we used [django-allauth](https://django-allauth.readthedocs.io/en/latest/installation.html) package. It is simply a django application, but before using it we required to configure some settings to support the Google Auth Login.

  Better refer [User Registration with Google OAuth and Django-AllAuth](https://www.section.io/engineering-education/django-google-oauth/) to know how we implemented this feature. 

`Note: You will be required to manually add some configuration settings to the database rows for AllAuth and you will get errors if you don't comment out the files we did before to prevent any database errors.` 

**`Before making any changes to the database, please make sure to comment out the files that use the database tables.`**

And again to implement this feature you will need a google account. Everything is already mentioned in the above webpage link.

***

## 6. Adding a SuperUser

`Note: This topic has been already covered in Admin Manual.`

- ### Who is a superuser ?
  A superuser account is an account which gives the account holder the power to modify and view the database and more. You can relate a SuperUser account to an Administrative account. This account is used by admin and staff to handle the site and databases and also developers are given superuser accounts to test a new feature that requires them to handle database and backend stuff.

- ### Why do we need a superuser account ?

  As introduced previously, Django provides you with its own Admin Interface. Django admin panel is a page where only developers and admins who have access to the server can login and manage data. Firstly, you need to make a super account to access the Panel and once you are done with that, you will be able to login. The home page of the Django Admin Interface consists of all the databases and some basic operations like Create, Update, Delete for  every database present there. And apart from that, you can even customize the Admin Interface. To know more about customizing Django Admin Interface [click here](https://docs.djangoproject.com/en/3.2/ref/contrib/admin/).

- ### Creating a new staff account

  To setup a new Super User account or Staff account, you need to follow the steps given below:

  Creating a New Super user account means the new superuser account data will be added to the database and you cannot update the table when the backend scripts needs access to the database files. 

  So, we need to comment and uncomment files again like we did for migration.

  - Comment out all the scripts that use this specific table. 

    ​	i.e. Comment all the lines in: 

    > **\oschub\SheetMe.py**
    >
    > **\oschub\accounts\admin.py**
    >
    > **\oschub\dashboard\admin.py**
    >
    > **\oschub\eventreg\admin.py**

  - Now Run the following command on your terminal.

    >  ```shell
    > python manage.py createsuperuser
    >  ```
    >
    > this command will create a new Super user account and follow the user input steps...

  - Uncomment all the scripts which you had previously commented out.

    ​	i.e. Uncomment all the lines in: 

    > **\oschub\SheetMe.py**
    >
    > **\oschub\accounts\admin.py**
    >
    > **\oschub\dashboard\admin.py**
    >
    > **\oschub\eventreg\admin.py**

With this you must have successfully created a superuser account for the project.

***

## 7. Attendance Calculation

- ### OSCHub needs to calculate student attendance for an Event ?
  One of the main motives of OSCHub is to make form filling and attendance calculation easy and as a club it won't be a great idea to circulate the Google Forms again and again. So, OSCHub will let the club organisers relax and calculates attendance data on its own. Apparently this feature will be really helpful but sadly it is not yet implemented atleast it is not fully functional for now.

- ### How is Attendance Calculated ?
  The attendance calculation depends on the type of Event and whether you attended the event or not. As the club conducts various events from webinars, hackathons, ideathons and more.. every event will be allotted some amount of credits and if you are present for that event and have completed any task if required then you will be given the credits for that attended event. But in the end the amount of credits allotted to the events might vary time to time, so as a club member it will be efficient for you to attend as many events as you can.

  For now, OSCHub will remember the events you had registered and attended from now on and you can view your attendance status by checking out the profile page on dashboard. More about this can also be found in `Attendance and other details` section in  `User Manual`.

- ### How do we know if you had attended an Event or not ?
  As soon as a new Event is made, you can register for the event and also look up the details such as start time, date, speaker and more...

  Once the registered event starts, you will be able to notice an option to `check-in` and to let us know that you have attended the event, you need to press the check-in button once then the user data will be stored in the database and further will be sent to the google spreadsheets when the event is over.

For related queries to attendance, contact us in discord or by email.

***

## 8. Testing Out Events

- ### Test the working of the Event Registration and Check-in
  Try creating a new Event and Speaker in database, more about creating a new Event, a new Speaker and Handling the data with Google Sheets API are present in Admin Manual. For any queries feel free to create an issue in this repository or ask in our official [Discord Server](https://discord.gg/acdgYVN6).

***

## 9. Further Developments 

- ### What more can we include to this project ?
  Presently, this project requires some optimizations and tweaks. But there is more room for new features and the possibility of finding a bug may not be zero, so you are always welcomed to give your ideas and opinions so that we can improve this project further.

## Wondering what next ?
We will recommend you to read all the documentation manuals available, so you understand the concept and features of this project, which is necessary to understand before developing this project.

And hey, thank you for reading until the end of the Developer Manual.
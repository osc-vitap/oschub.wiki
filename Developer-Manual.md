# Developer Manual

Welcome to the Developer Manual of the OSCHub.

## Who must read this ?
- Developers
- Technical Team of the Club

## What are the topics covered ?
1. Setting up Local Environment
2. Files and Scripts
3. Google Sheets and OSCHUB
4. Population Test
5. Further Developments 


Follow the Developer manual to start developing the project on your own and feel free to contact the Tech Leads of the Club, the Maintainers of the project when needed. This manual might not be able to cover all the topics, so we managed to cover as much topic as we could to support you. 

Please enjoy developing this project further!

## 1. Setting up the Local Environment

Before you work on developing this project, we would like to help you out with setting up the Local Environment so that you can run the project with ease.

Let us start with setting up your Local environment.

- clone the project using `git clone https://github.com/Open-Source-Community-VIT-AP/oschub.git` command. 

  If you face any issues, then please follow this [link](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository) to know more about cloning git repositories. There is a good possibility that you don't have access to clone the project and in that case you might need to contact the Tech Leads of the club to give you access.

Once your cloning is successful, please navigate to the oschub folder.

- Before going further, you will need a `.env` file (something like a developer key file) which can be obtained by requesting the maintainers, if you want to contribute to this project for **OSC-VITAP**. 


  And if you want to develop this project for personal or other use then we suggest you to make an `.env` file by referring the [`.env.example`](https://github.com/Open-Source-Community-VIT-AP/oschub/blob/f8e4bddafaa4c987c430c4c35f800036e7b0eaf8/.env.example). You will need a Google Cloud Platform account, PostgreSQL database and a Google Account if you are making a environment key file on your own, further information about the `.env` file will be updated soon.

**Make sure that the file name is **`.env`**.**

Now we need to install dependencies or packages that are necessary to run this project, onto your machine.

### Dependencies

- To work on this project you will need python 3.x.x, and if you don’t have python installed on your personal computer then checkout the [python installation](https://realpython.com/installing-python/).

* Next, open your preferred terminal and navigate to the directory where your oschub project is located.

  Following are some tips on navigating through files using your terminal. 

  * Mac users, please refer this [link](https://www.macworld.com/article/221277/master-the-command-line-navigating-files-and-folders.html).
  * Linux / Ubuntu users, please refer this [link](https://www.digitalocean.com/community/tutorials/basic-linux-navigation-and-file-management).
  * Windows users, please refer this [link](https://www.digitalcitizen.life/command-prompt-how-use-basic-commands/).

* We suggest you to make a python virtual environment next, as it gets easy to manage the installed packages without affecting your global python environment. Follow [venv - Python Documentation](https://docs.python.org/3/library/venv.html) to set up your own virtual environment for this project. Once done with the setup, please make sure to **activate** your python virtual environment.

* Now to install the packages run: `python -m pip install -r requirements.txt` this command on your terminal. 

  To know more about this process, you can refer: [Installing python packages using requirements.txt](https://pip.pypa.io/en/stable/user_guide/#requirements-files).

  

  We are finally done with setting up the Dependencies. 

### Migrations

Migrations are used to apply the changes we made on the [Django Models](https://docs.djangoproject.com/en/3.2/topics/db/models/) to the Database Schema. In simple terms, the database is not yet made or updated on your machine and without the Database you cannot proceed. So, to continue we need you to make or update the database. To know more about Migrations, checkout [Django Migrations](https://docs.djangoproject.com/en/3.2/topics/migrations/#module-django.db.migrations). 

Let’s get started with the Django Migration process…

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
  > python manage.py migrate
  >  ```
  >
  > this command will create/update the database and converts the changes to Database Schema.

- And, Run the following command to generate a Database file.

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



Hurray, you have finished the boring part of the whole process. Now all you need to do is to make sure that everything is working fine and to do so, you need to run the server on your local machine. 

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

  The proper fix for the error could be possible if you provide the log (you can also copy paste the error from your terminal). So, feel free to create an **Issue** in the repository (Know more about creating Issues in Github: [Mastering Issues - GitHub Guides](https://guides.github.com/features/issues/). 

- Executing this command will run a local server on your machine as host and you will be able to see a link on your terminal. The localhost URL will mostly look like this:

  > ```shell
  > http://127.0.0.1:8000/
  > ```

  But it might differ for some machines. 

  Open the URL in your browser and you should be able to see the main page of the OSCHub.



By the way, if you want to stop the server then press **`Ctrl + C`** and for Mac users it should be **`Cmd + C`**.


Kudos mate, you are done with setup and now it’s your turn to start developing this project. Maybe you are thinking what next? Well, next is checking out the Admin Interface Panel and understanding how things work and why you need to know about this.

### Access Management

We have a server, data and some database in our hands but we now definitely need a place to manage all these things. And Django provides you with the Django Admin Interface panel to access and manage the databases. 

Checkout Admin Panel page to know more. 
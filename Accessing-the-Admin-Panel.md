# Admin Panel Access

As introduced previously, Django provides you with its own Admin Interface. Django admin panel is a page where only developers and admins who have access to the server can login and manage data. Firstly, you need to make a super account to access the Panel and once you are done with that, you will be able to login. The home page of the Django Admin Interface consists of all the databases and some basic operations like Create, Update, Delete for  every database present there. And apart from that, you can even customize the Admin Interface. To know more about customizing Django Admin Interface [click here](https://docs.djangoproject.com/en/3.2/ref/contrib/admin/).

## Setting up a superuser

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

## Accessing the Admin Interface

- ### Login with a Super User account

  Let us try logging in to the Django Admin Interface of OSCHUB, so that we can gain access to the database and some other backend stuff that we might want to view or edit.

  To login to the Django Admin Site, simply go to this URL: `http://127.0.0.1:8000/admin/` or just add `/admin/` to your current URL after opening the main page. This will take you to a page where you will be able to see a form with two required inputs such as `username` and `password`.

  Enter the `username` and `password` of the superuser account that you just made sometime ago and press Login.

  If your login details are correct then you will be redirected to the mainpage of the Admin Site of OSCHUB. At first it might seem a bit overwhelming as lot of options are present on the page, but let's take it step by step.

  
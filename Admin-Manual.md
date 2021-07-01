This manual is mainly useful for:
- Project Admins
- Club Members

## What are the topics covered ?
1. [Creating a Staff or Superuser account](https://github.com/Open-Source-Community-VIT-AP/oschub/wiki/Admin-Manual#1-setting-up-a-superuser)
2. [Event Creation](https://github.com/Open-Source-Community-VIT-AP/oschub/wiki/Admin-Manual#2-event-creation)
3. [Speaker Creation](https://github.com/Open-Source-Community-VIT-AP/oschub/wiki/Admin-Manual#3-speaker-creation)
4. [Handling Attendance with Google Sheets](https://github.com/Open-Source-Community-VIT-AP/oschub/wiki/Admin-Manual#4-handling-attendance-with-google-sheets)

This manual is focused to provide the basic information on Operating the Admin Panel of OSCHub, to the Organizers who will be handling Event Management. \

## 1. Setting up a Superuser

- ### Why do we need a Superuser Account?

  As introduced previously, Django provides you with its own Admin Interface. \
  The Django Admin panel is a page where only the Developers and Admins who have access to the server can login and manage data. \

  Firstly, you need to make a Superuser account in order to access the panel, and once you are done with that, you will be able to login. \
  The home page of the Django Admin Interface consists of all the Data Models and allows the Admin to perform basic CRUD operations for each of the Model present in it. \
  Apart from that, you are free to customize the Admin Interface.

  To know more about customizing Django Admin Interface [click here](https://docs.djangoproject.com/en/3.2/ref/contrib/admin/).

- ### Creating a new staff account

  To setup a new Superuser account or Staff account, you will be required to follow the steps given below:

  Before proceeding further, we have a slight forewarning. \
  Creating a new superuser account means that the account will be added to the database. \
  You will not be able to update the table when the back end scripts require access to the database files. \
  Concurrency in this state is yet to be achieved.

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

  - Now, run the following command on your terminal.

    >  ```shell
    > python manage.py createsuperuser
    >  ```
    >
    > this command will create a new superuser account and follows the user input steps.

  - Uncomment all the scripts which you had previously commented out.

    ​	i.e. Uncomment all the lines in:

    > **\oschub\SheetMe.py**
    >
    > **\oschub\accounts\admin.py**
    >
    > **\oschub\dashboard\admin.py**
    >
    > **\oschub\eventreg\admin.py**

  With this, you must have successfully created a superuser account for the project.

- ### Accessing the Admin Interface

  Let us try signing in to the Django Admin Interface of OSCHUB, so that we can gain access to the database and the back end.

  To login to the Django Admin Site, simply go to this URL: `http://127.0.0.1:8000/admin/` or just add `/admin/` to your current URL after opening the main page. \
  This will take you to a page where you will be able to see a form with two required inputs such as `username` and `password`.

  Enter the `username` and `password` of the superuser account that you just made sometime ago and press Login.

  If your login details are correct then you will be redirected to the main page of the Admin Site of OSCHUB. \
  At first, this might seem a bit overwhelming as there are a lot of options are present on the page, but let's take it step by step.

 ## 2. Event Creation

  The data added here will be displayed on the events section under Dashboard.

 - ### Creating an Event

    The process of creating an event is important to know, especially if you are organizing an event.
    What does this mean? Well in short, adding a new event row to the event table present in our database.

    Follow the steps below to create an event without any errors:

    - [ ] Login to the Admin Interface with your Superuser account.
    - [ ] Click on `Events` table under EVENTREG application.
    - [ ] Click the button `ADD EVENT +` once that is present on the top-right side of the page.
    - [ ] Now you need to fill up all the fields with appropriate data.

      > `Event name`: Name of the Event.
      >
      > `Event caption`: Event Info which will be displayed on the event card, dashboard.
      >
      > `Event description`: Event description (detailed), will be displayed on the event registration page.
      >
      > `Event venue`: Venue where the event takes place, Eg: Online, Building: xyz, etc.
      >
      > `Event date`: The date when the event starts.
      >
      > `Event start time`: The time when the event starts.
      >
      > `Event end time`: The time when the event ends.
      >
      > `Event reg end date`: The last date for registration.
      >
      > `Event reg end time`: The time after which registration is blocked.
      >
      > `Event speaker`: The speaker details for this event.
      >
      > `Event url`: The url link of the event livestream video or the webpage link.
      >
      > `Event documentation`: The url of the document or any other materials related to event that needs to be shared with the participants.
      >
      > `Event logo`: The url of the event poster that present in the official google drive of the club.

    - [ ] After filling up the details, click on `SAVE` and it will be saved as a new event.

    ```shell
    Note:
    1. The registration for the event will automatically close on the given date and time (event-reg-end-time and event-reg-end-date).
    2. The event will automatically start as soon as the (event-date and event-start-time) arrives.
    3. The event will automatically end itself on the same day when the event started and at the given time (event-end-time).
    ```
    So, to extend any date or time, change it in the database by using the `EDIT` option.

    Remember that the spreadsheet can be only updated once as soon as the event gets over and it is not an automated process, so, you might need to press the `UPDATE SHEET` button on the top navigation bar to update the attendance to the spreadsheet.

    If by mistake you updated the sheet once and you need to update it again that is in the case where you extended or modified the event end time after updating the spreadsheet, then simply go to the drive and delete the sheet named `Event name` in the spreadsheet `Events`. \
    After deletion, you can update the sheet again to upload the new updated data to the spreadsheet.

    But nonetheless, no need to panic if any error occurs as all the data will be stored in the database. \
    So, even if there is some issue with updating data to the spreadsheet it can be fixed soon.

    You are free to contact the technical team or the maintainers anytime to fix any issues related to this.

## 3. Speaker Creation

  The data added here will be displayed on the Speakers section under Dashboard.

- ### Creating a Speaker

  When a new event is conducted, we are supposed to share the basic information of the speaker to our participants to let them know about the speaker and sometimes we may come over a new speaker who isn't registered in our database then in such cases we create a new Speaker.

  Follow the steps below to create a Speaker without any errors:

    - [ ] Login to the Admin Interface with your Superuser account.
    - [ ] Click on `Speakers` table under DASHBOARD application.
    - [ ] Click the button `ADD SPEAKER +` once that is present on the top-right side of the page.
    - [ ] Now you need to fill up all the fields with appropriate data.

      > `Speaker name`: Name of the Speaker.
      >
      > `Speaker profession`: Profession of the Speaker.
      >
      > `Speaker image`: Image of the speaker in the form of link or URL.

    - [ ] After filling up the details, click on `SAVE` and it will be saved as a new Speaker.

  That's all, now automatically the Speakers section will display the latest speaker with other previous speakers.

## 4. Handling Attendance with Google Sheets

  We have integrated the feature of sending the latest event-user data to the Google Spreadsheets directly to reduce the workload of the event organizers. \
  Please read the following section carefully as people might often make mistake when updating the data.

- ### Updating Attendance to Google Sheets

  To update the data, you need to have access to the Admin Interface of OSCHub. \
  After logging in to the Admin Interface you will notice a top bar which has a button `Update Sheet` on the right hand corner and this button is used to upload the data from the database to the Google spreadsheet and don't worry the spreadsheet will be made automatically if it is not present in your Google Drive.

  But before you use the `UPDATE SHEET` button, you need to configure the email list so that the program will send the spreadsheet to your Google Drive.

- ### Things to remember before updating

  Before you send the data to the Google sheet, you need to add all the club member's email IDs to the `Mail lists` database table under `Accounts` section, so, that the file will be shared with all the other event managers but this can also be done manually by sharing the files to the people by giving them access to the file by email or public link.

  But at least one Email-ID should be there in the `mail_list` table under `Accounts` section, otherwise the file will not be created unless some Email-ID is given as input. \

  If the table is not empty, then no issues will occur and you can add a new Email-id to share the file with someone else and all the Email-Ids will get a mail from OSCbot that OSChub is trying to share a spreadsheet with you. \
  Sometimes the mail can be found in `Spam` section, so ask the other registered organizers to check their Email or better will be to check the Google Drive.

  ```txt
  Note:
    The first Email-ID is considered as the head account and the first Email-ID account will get the owner access of the Google Spreadsheet file and as a
  result the Google sheet will be sent to that person's account first and will be shared to other email-IDs and others will get editor roles. It is
  important to know on who has the ownership of the file, so that when the file needs to be deleted it should be deleted from the email-ID flagged as the
  Owner of the file. As there can be only one owner of a file. We were not able to do any fix for this issue, so please remember that the first entered
  Email-ID when the table was empty is considered to be the owner of the file.
  ```

- ### Data filtering and Spreadsheet

  The way the script works is really simple, it looks for the completed events and checks whether a spreadsheet named `Events` was created before or not and according to that it either creates a new spreadsheet and adds all the completed event data or if the file is found then it checks for the name of the sheets and gets the already uploaded Event names. \

  Finally, this data is compared and only the completed events which are not updated to the spreadsheet are sent to the spreadsheet as new sheets.

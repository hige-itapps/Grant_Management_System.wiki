- [/client/](#client)
- [/maintenance/](#maintenance)
- [/scheduled_tasks/](#scheduled_tasks)
- [/server/](#server)
- [/sql/](#sql)
- [/tests/](#tests)
- [/uploads/](#uploads)
- [/vendor/](#vendor)
- [other files](#other-files)

This page details each directory and file within the project, to a general degree.

# /client/
Files that are loaded for primarily client-side interaction are stored here.

The first 5 directories listed below correspond to the different pages of the site. Each one contains a .php file which contains the html structure of the page and retrieves data upon being loaded, as well as a .js file which acts primarily as the AngularJS controller for that page, among other javascript code.

## /administrator
This page is accessible only by administrators defined in the database. On this page, they are able to add and remove other admins, committee members, application approvers, and final report approvers.

## /application
This page represents a single application, however, it can be rendered in many different states. 

If a new user accesses this page, they get the ability to fill out and interact with each field, and then submit the application. Later, they can upload additional files if desired. 

Department chairs specified in the application may view it and sign their name at the bottom of the page, but can otherwise not interact with it. They will still be able to view the application afterwards.

Application approvers may view as well as approve, deny, hold, or decline the application, while choosing whether to send out an email on confirmation. They may also write staff notes which may be seen by other staff members.

Administrators can do everything application approvers can do. Additionally, they can modify most fields of the application.

Committee members may view the application and staff notes, but cannot do anything else.

## /application_list
Similar to /application, this page represents a list of applications which may have different states. These can be filtered by cycle, name, date, or status. Additionally, an *Application Summary Sheet* may be downloaded based on the current filtered applications; this allows the user to download an excel summary of each one.

Applicants may view any applications they have submitted in the past.

Department chairs may view any applications that still require their approval, and may view any that they've previously signed.

Administrators, Approvers, and Committee Members may view any applications.

## /final_report
This functions very similarly to /application. However, final reports only exist after an associated application has been approved, and a final report has been filled out for it.

## /home
This page simply exists to allow users to redirect to other pages that they are allowed to view.

## /images
Site images are stored here. Currently only a WMU *W* icon and a budget item list example image exist.

## /include
Client-side dependencies are stored here. These are documented in more detail elsewhere.

Additionally, some other generic client-side code is stored here, including:
### head_content.html


## /style



 - **DatabaseHelper.php** - The most important one of all. This contains plenty of useful methods for communicating with the database. For example, it can submit applications, verify users as HIGE staff by using Bronco NetIDs, and add new staff members. No other functions in the entire project should interact directly with the database. Depending on the method, verification might or might not be done within it.

# /maintenance/
As with many web projects, this one follows a general MVC (Model, View, Controller) structure that is split between the client and the server. Client files are found within the /client subdirectory, whereas server files are at root.

 - **DatabaseHelper.php** - The most important one of all. This contains plenty of useful methods for communicating with the database. For example, it can submit applications, verify users as HIGE staff by using Bronco NetIDs, and add new staff members. No other functions in the entire project should interact directly with the database. Depending on the method, verification might or might not be done within it.

# /scheduled_tasks/
As with many web projects, this one follows a general MVC (Model, View, Controller) structure that is split between the client and the server. Client files are found within the /client subdirectory, whereas server files are at root.

 - **DatabaseHelper.php** - The most important one of all. This contains plenty of useful methods for communicating with the database. For example, it can submit applications, verify users as HIGE staff by using Bronco NetIDs, and add new staff members. No other functions in the entire project should interact directly with the database. Depending on the method, verification might or might not be done within it.

# /server/
As with many web projects, this one follows a general MVC (Model, View, Controller) structure that is split between the client and the server. Client files are found within the /client subdirectory, whereas server files are at root.

 - **DatabaseHelper.php** - The most important one of all. This contains plenty of useful methods for communicating with the database. For example, it can submit applications, verify users as HIGE staff by using Bronco NetIDs, and add new staff members. No other functions in the entire project should interact directly with the database. Depending on the method, verification might or might not be done within it.

# /sql/
As with many web projects, this one follows a general MVC (Model, View, Controller) structure that is split between the client and the server. Client files are found within the /client subdirectory, whereas server files are at root.

 - **DatabaseHelper.php** - The most important one of all. This contains plenty of useful methods for communicating with the database. For example, it can submit applications, verify users as HIGE staff by using Bronco NetIDs, and add new staff members. No other functions in the entire project should interact directly with the database. Depending on the method, verification might or might not be done within it.

# /tests/
As with many web projects, this one follows a general MVC (Model, View, Controller) structure that is split between the client and the server. Client files are found within the /client subdirectory, whereas server files are at root.

 - **DatabaseHelper.php** - The most important one of all. This contains plenty of useful methods for communicating with the database. For example, it can submit applications, verify users as HIGE staff by using Bronco NetIDs, and add new staff members. No other functions in the entire project should interact directly with the database. Depending on the method, verification might or might not be done within it.

# /uploads/
As with many web projects, this one follows a general MVC (Model, View, Controller) structure that is split between the client and the server. Client files are found within the /client subdirectory, whereas server files are at root.

 - **DatabaseHelper.php** - The most important one of all. This contains plenty of useful methods for communicating with the database. For example, it can submit applications, verify users as HIGE staff by using Bronco NetIDs, and add new staff members. No other functions in the entire project should interact directly with the database. Depending on the method, verification might or might not be done within it.

# /vendor/
As with many web projects, this one follows a general MVC (Model, View, Controller) structure that is split between the client and the server. Client files are found within the /client subdirectory, whereas server files are at root.

 - **DatabaseHelper.php** - The most important one of all. This contains plenty of useful methods for communicating with the database. For example, it can submit applications, verify users as HIGE staff by using Bronco NetIDs, and add new staff members. No other functions in the entire project should interact directly with the database. Depending on the method, verification might or might not be done within it.

# /other files/
As with many web projects, this one follows a general MVC (Model, View, Controller) structure that is split between the client and the server. Client files are found within the /client subdirectory, whereas server files are at root.

 - **DatabaseHelper.php** - The most important one of all. This contains plenty of useful methods for communicating with the database. For example, it can submit applications, verify users as HIGE staff by using Bronco NetIDs, and add new staff members. No other functions in the entire project should interact directly with the database. Depending on the method, verification might or might not be done within it.
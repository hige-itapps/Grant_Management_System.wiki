This page documents the basic code structures of the project, so that you can get a general understanding of where things are and why they are made a certain way. We'll start with a higher-level description and then work down to lower levels.

# Client and Server MVC structure
As with many web projects, this one follows a general MVC (Model, View, Controller) structure that is split between the client and the server.

## Client Model
The client has no real model, since everything is stored server-side. The closest thing to models would be temporary variables used in JavaScript files.

## Client View
All of the views can be found under the /pages directory. Inside here are subdirectories for each page. Each page's view is contained inside the associated .php file as standard HTML with some AngularJS tags within. This HTML is always underneath the main PHP code within the file, so that it is clearly separated from server-side content. Only a tiny, tiny bit of PHP is included inside the HTML, in order to import shared html head content and the site banner, to load a JavaScript Disabled page warning if applicable, and to display a *Permission Denied* page if the user is not allowed to view the current page.

## Client Controller
Each page has an associated controller, also within the /pages directory. These controllers are saved as JavaScript files. For example, *home.php* has another file named *home.js*. These files use AngularJS controllers embedded inside the HTML structures, so that it may interact with various AngularJS tags/directives.

These controllers often have AJAX (Asynchronous JavaScript And XML) functions that send requests to server-side controllers, which are described below.

## Server Model
The server's model can be considered to mainly be the database, which is described more fully in other pieces of documentation. Additionally, user-uploaded content is saved to the /uploads directory.

Notably, the server also contains class definitions for applications and final reports, which can be found under /include/classDefinitions.php. 

## Server View
The server has no view component.

## Server Controller
This is by far the most complex piece of the project, because there are many server-side controllers spread around different directories.

Each .php page contains some PHP code at the top, which imports various functions and sets variables, often used for permissions/security. As mentioned in the *Client View* section above, a tiny bit of PHP also exists in the HTML, which may be considered as part of the server-side controller too.

Most of the server functions can be found in /functions:

 - **database.php** - The most important one of all. This contains plenty of useful functions for communicating with the database. For example, these functions can submit applications, verify users as HIGE staff by using Bronco NetIDs, and add new staff members. No other functions in the entire project should interact directly with the database. A few of the functions in this file only call other functions, used mainly to verify permissions.

 - **customEmail.php** - contains functionality for sending custom email messages. This way, applicants can be notified when a change had occurred with their applications.

 - **cycles.php** - holds functions relating to cycles. With this, it is possible to determine cycle names and which cycles applicants are allowed to submit for.

 - **documents.php** - provides support for working with documents, including file uploads, downloads, and reading file names from a directory.

Lastly, there is another directory, /ajax, which as the name suggests is used for asynchronous calls from JavaScript. Essentially, this directory is the API of the project. The functionality of each function varies greatly; some of them just call a single database function, whereas others call different functions in succession. Here is a general overview of each file (although many of them are self-explanatory):

 - **add_admin.php** - adds a specified admin to the database, if the caller is an admininstrator

 - **add_application_approver.php** - adds a specified application approver to the database, if the caller is an admininstrator

 - **add_committee_member.php** - adds a specified committee member to the database, if the caller is an admininstrator

 - **add_final_report_approver.php** - adds a specified final report approver to the database, if the caller is an admininstrator

- [Client Model](#client-model)
- [Client View](#client-view)
- [Client Controller](#client-controller)
- [Server Model](#server-model)
- [Server View](#server-view)
- [Server Controller](#server-controller)

This page documents the basic code structures of the project, so that you can get a general understanding of where things are and why they are made a certain way. Check out other documentation for more lower-level details and specifics.

# Client and Server MVC structure
As with many web projects, this one follows a general MVC (Model, View, Controller) structure that is split between the client and the server. Client files are found within the /client subdirectory, whereas server files are at root.

## Client Model
The client has no real model, because currently, data is stored in associative arrays rather than well-defined objects.

## Client View
All of the views can be found under the /client directory. Inside here are subdirectories for each page. Each page's view is contained inside the associated .php file as standard HTML with some AngularJS tags within. This HTML is always underneath the main PHP code within the file, so that it is clearly separated from server-side content. Only a tiny, tiny bit of PHP is included inside the HTML, in order to import shared html head content and the site banner, to load a JavaScript Disabled page warning if applicable, and to display a *Permission Denied* page if the user is not allowed to view the current page.

## Client Controller
Each page has an associated controller, also within the /pages directory. These controllers are saved as JavaScript files. For example, *home.php* has another file named *home.js*. These files use AngularJS controllers embedded inside the HTML structures, so that it may interact with various AngularJS tags/directives.

These controllers often have AJAX (Asynchronous JavaScript And XML) functions that send requests to server-side controllers. These exist in /client/api.php. This file is considered the API of the project. The functionality of each function varies greatly; some of them just call a single database function, whereas others call different functions in succession. For the most part, these functions should be self-explanatory.

Since these functions run server-side PHP code, they cannot be modified by malicious clients.

## Server Model
The server's model can be considered to mainly be the database, which is described more fully in other pieces of documentation. Additionally, user-uploaded content is saved to the /uploads directory.

Notably, the server also contains class definitions for applications and final reports, which can be found under /server/Application.php and /server/FinalReport.php.

## Server View
The server has no view component.

## Server Controller
This is by far the most complex piece of the project, because most of the action happens server-side.

Each .php page contains some PHP code at the top, which imports various functions and sets variables, often used for permissions/security. As mentioned in the *Client View* section above, a tiny bit of PHP also exists in the HTML, which may be considered as part of the server-side controller too.

Most of the server functions can be found in /functions:

 - **DatabaseHelper.php** - The most important one of all. This contains plenty of useful methods for communicating with the database. For example, it can submit applications, verify users as HIGE staff by using Bronco NetIDs, and add new staff members. No other functions in the entire project should interact directly with the database. Depending on the method, verification might or might not be done within it.

 - **EmailHelper.php** - contains functionality for sending custom email messages. This way, applicants can be notified when a change had occurred with their applications.

 - **Cycles.php** - holds methods relating to cycles. With this, it is possible to determine cycle names and which cycles applicants are allowed to submit for.

 - **DocumentsHelper.php** - provides support for working with documents, including file uploads, downloads, and reading file names from a directory.

In addition, the api.php file mentioned earlier can be considered to be part of the server controller too.
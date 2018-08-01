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
The client has no real model, since everything is stored server-side. The closest thing to models would be temporary variables used in JavaScript files.

## Client View
All of the views can be found under the /pages directory. Inside here are subdirectories for each page. Each page's view is contained inside the associated .php file as standard HTML with some AngularJS tags within. This HTML is always underneath the main PHP code within the file, so that it is clearly separated from server-side content. Only a tiny, tiny bit of PHP is included inside the HTML, in order to import shared html head content and the site banner, to load a JavaScript Disabled page warning if applicable, and to display a *Permission Denied* page if the user is not allowed to view the current page.

## Client Controller
Each page has an associated controller, also within the /pages directory. These controllers are saved as JavaScript files. For example, *home.php* has another file named *home.js*. These files use AngularJS controllers embedded inside the HTML structures, so that it may interact with various AngularJS tags/directives.

These controllers often have AJAX (Asynchronous JavaScript And XML) functions that send requests to server-side controllers. These exist in the /ajax directory. Essentially, this directory is the API of the project. The functionality of each function varies greatly; some of them just call a single database function, whereas others call different functions in succession. Here is a general overview of each file (although many of them are self-explanatory):

 - **add_admin.php** - adds a specified admin to the database, if the caller is an administrator.

 - **add_application_approver.php** - adds a specified application approver to the database, if the caller is an administrator.

 - **add_committee_member.php** - adds a specified committee member to the database, if the caller is an administrator.

 - **add_final_report_approver.php** - adds a specified final report approver to the database, if the caller is an administrator.

 - **approve_application.php** - sets the status of an application to the specified status ("Approved", "Denied", or "Hold"). If this is successful, a specified custom email is also sent out to the applicant. This all requires being an application approver or administrator.

 - **approve_final_report.php** - sets the status of a final report to the specified status ("Approved", "Denied", or "Hold"). If this is successful, a specified custom email is also sent out to the applicant. This all requires being an final report approver or administrator.

 - **chair_approval.php** - signs an application with the specified department chair's signature; the caller must be the application's associated department chair.

 - **download_file.php** - this function is unusual because it redirects to the php function in /functions/documents.php *downloadDoc*, which makes it *technically* not AJAX. It is still used in the same way though, and doesn't destroy forms when called (unlike typical PHP redirection). If everything works correctly, the specified document is downloaded in the browser. This requires having permission to view the specified document.

- **get_admins.php** - retrieves a list of all admins, if the caller is an administrator.

- **get_applications.php** - retrieves a specified application, if the caller has permission to see it.

- **get_application_approvers.php** - retrieves a list of all application approvers, if the caller is an administrator.

- **get_committee_members.php** - retrieves a list of all committee members, if the caller is an administrator.

- **get_final_report.php** - retrieves a specified final report, if the caller has permission to see it.

- **get_final_report_approvers.php** - retrieves a list of all final report approvers, if the caller is an administrator.

- **remove_admin.php** - removes a specified admin from the database, if the caller is an administrator. Also, the specified admin to remove cannot be the same as the caller.

- **remove_application_approver.php** - removes a specified application approver from the database, if the caller is an administrator.

- **remove_committee_member.php** - removes a specified committee member from the database, if the caller is an administrator.

- **remove_final_report_approver.php** - removes a specified final report approver from the database, if the caller is an administrator.

- **save_note.php** - saves a specified staff note to the database, if the caller is part of HIGE staff.

- **submit_application.php** - if the caller owns the application, this function inserts it into the database, uploads specified documents if the insertion was successful, and then sends an email to the department chair if the upload & insertion were successful. Otherwise, if the caller is an administrator, this function updates the application in the database, and then uploads the specified documents if the insertion was successful.

- **submit_final_report.php** - if the caller owns the report, this function inserts it into the database, and then uploads specified documents if the insertion was successful. Otherwise, if the caller is an administrator, this function updates the application in the database, and then uploads the specified documents if the insertion was successful.

- **upload_file.php** - uploads the specified user documents to the /uploads directory, if the caller owns the application or is an administrator.

Since these files run server-side PHP code, they cannot be modified by malicious clients.

## Server Model
The server's model can be considered to mainly be the database, which is described more fully in other pieces of documentation. Additionally, user-uploaded content is saved to the /uploads directory.

Notably, the server also contains class definitions for applications and final reports, which can be found under /include/classDefinitions.php. 

## Server View
The server has no view component.

## Server Controller
This is by far the most complex piece of the project, because most of the action happens server-side.

Each .php page contains some PHP code at the top, which imports various functions and sets variables, often used for permissions/security. As mentioned in the *Client View* section above, a tiny bit of PHP also exists in the HTML, which may be considered as part of the server-side controller too.

Most of the server functions can be found in /functions:

 - **database.php** - The most important one of all. This contains plenty of useful functions for communicating with the database. For example, these functions can submit applications, verify users as HIGE staff by using Bronco NetIDs, and add new staff members. No other functions in the entire project should interact directly with the database. A few of the functions in this file only call other functions, used mainly to verify permissions.

 - **customEmail.php** - contains functionality for sending custom email messages. This way, applicants can be notified when a change had occurred with their applications.

 - **cycles.php** - holds functions relating to cycles. With this, it is possible to determine cycle names and which cycles applicants are allowed to submit for.

 - **documents.php** - provides support for working with documents, including file uploads, downloads, and reading file names from a directory.

In addition, the /ajax files mentioned earlier can be considered to be part of the server controller too.
This project includes a number of dependencies on other programs; some of these are simply links to various scripts, whereas others are static libraries included in the project.

# Linked Dependencies
These dependencies are linked to from a static html file included in the header content of each page.

## AngularJS (version 1.6.6)
This is the JavaScript framework upon which much of the client-side interactivity is built. It is what allows for easy separation of the view and controller, as well as dynamic variable binding.

## jQuery (version 3.2.1)
A very popular JavaScript library that AngularJS uses. Technically, AngularJS may be functional without it, as it includes its own minified jQuery fallback, but for now it's there just in case. It used to be used for some other bits of client side interactivity before being replaced with AngularJS code.

## Bootstrap (version 3.3.7)
Used to easily achieve more modern-styled elements and responsive design. Allows the site to change its looks across many devices to keep looking good.

# Stored Dependencies
These dependencies are actually stored as project files within the repository.

## phpCAS (version 1.3.5) - in /include directory
This library allows the site to securely connect to WMU's CAS servers to create login sessions using Bronco NetIDs. Without this, there would be no good way to verify users.

## PHPMailer (version 6.0.2) - in root directory
Allows the system to easily connect to mail clients to send emails to users.

## FileSaver.js (version 1.3.8) - in /client/include directory
Javascript library which lets users create and download new files directly in the browser, used for the excel summary sheet.
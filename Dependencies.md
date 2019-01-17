This project includes a number of dependencies on other libraries to fully function. These are all hosted within this repo.

# AngularJS (version 1.6.6)
## /client/include/angular.min.js
This is the JavaScript framework upon which much of the client-side interactivity is built. It is what allows for easy separation of the view and controller, as well as dynamic variable binding.

# jQuery (version 3.2.1)
## /client/include/jquery.min.js
A very popular JavaScript library that AngularJS uses. Technically, AngularJS may be functional without it, as it includes its own minified jQuery fallback, but for now it's there just in case. It used to be used for some other bits of client side interactivity before being replaced with AngularJS code.

# Bootstrap (version 3.3.7)
## /client/include/bootstrap-3.3.7-dist
Used to easily achieve more modern-styled elements and responsive design. Allows the site to change its looks across many devices to keep looking good.

# phpCAS (version 1.3.5)
## /CAS/phpCAS
This library allows the site to securely connect to WMU's CAS servers to create login sessions using Bronco NetIDs. Without this, there would be no good way to verify users. A config.php file is stored in the root /CAS directory.

# PHPMailer (version 6.0.2)
## /PHPMailer
Allows the system to easily connect to mail clients to send emails to users.

# FileSaver.js (version 1.3.8)
## /client/include/FileSaver.js-master
Javascript library which lets users create and download new files directly in the browser, used for the excel summary sheet.

# Custom Jquery UI
## /client/include/jquery-ui-1.12.1.custom
A Jquery UI import that is only used for browsers that do not inherently support the HTML Date input field (specifically, this means non-mobile Safari).
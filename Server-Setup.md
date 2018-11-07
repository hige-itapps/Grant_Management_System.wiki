 1. [Set Up The LAMP Stack](#1-set-up-the-lamp-stack)
 2. [Configure Apache](#2-configure-apache)
 3. [Configure MySQL](#3-configure-mysql)
 4. [Configure PHP](#4-configure-php)
 5. [Move Server Files To Server Directory](#5-move-server-files-to-server-directory)
 6. [Modify Config File](#6-modify-config-file)
 7. [Other Configurations](#7-other-configurations)
 8. [Final Tests](#8-final-tests)
 
This guide will describes the steps you will need to take when setting up a new server. It is assumed that a compatible OS is already up and running.

# 1. Set Up The LAMP Stack
This application was built on the LAMP stack. Although it was originally built on WampServer, using a Windows version of the LAMP stack (WAMP), it should work on any modern LAMP build. It is recommended to use the most up-to-date long term stable release versions of these technologies.

On our production server, we used Oracle Linux 7 (4.1.12-124.17.2.el7uek.x86_64), Apache 2.4.6, MariaDB 10.3.8, and PHP 7.2.8. All of these packages were managed with the Yum package manager.

If you would like to set up the server as it was originally during development, download and install WampServer from http://www.wampserver.com/en/download-wampserver-64bits/. Specifically, we used version 3.0.6 which includes Wampserver 3.1.0, Apache 2.4.27, PHP 5.6.31, and MySQL 5.7.19. It is important to note though that we updated PHP to version 7.2.5. Notably, PHP 7 is required in order to use the included PHPUnit testing suite.

# 2. Configure Apache
First, set up the default web hosting directory for the LAMP stack. With many pre-made LAMP options, this directory is usually labled under something like /www or /html. In our production server, the full directory was "/var/www/html". In our dev server, the full directory was "C:\wamp64\www\IEFDF".

Next, Apache must be configured so that the public root directory points to the project's /client directory. This should be done by modifying the apache config file. look for **DocumentRoot**, and change it to match the full directory (something like "/var/www/html/client"). On the production server, this had to be done once in /etc/httpd/conf/httpd.conf. On the dev server, this had to be done twice in httpd.conf and twice in httpd-vhosts.conf.

Apache then needs to be modified to support SSL (HTTPS) connections. On the production server, we had to install the mod_ssl module with "yum install mod_ssl". We saved our SSL certificates/keys to a /ssl subdirectory under /etc/httpd. We then had to modify the Apache config file to create a VirtualHost to support this (see https://support.globalsign.com/customer/portal/articles/1225234).

Additionally, when users go to the site's URL, they should automatically be directed to HTTPS even if they didn't specify the HTTPS header. Follow  https://www.sslshopper.com/apache-redirect-http-to-https.html to modify the Apache config file to do this.

Lastly, the /uploads directory must be configured so that Apache can read/write to it; otherwise, file uploads & downloads won't be possible. On the production server, we had to change the Apache user group to own /var/www/html/uploads ("sudo chown -R apache:apache /var/www/html/uploads/"), with correct file permissions ("sudo chmod -R g+rw uploads/").

EDIT: both /uploads and /logs need permissions, and it may require slightly different commands:

chcon -R -t httpd_sys_content_t /logs

chcon -R -t httpd_sys_content_rw_t /logs

chcon -R -t httpd_sys_content_t /uploads

chcon -R -t httpd_sys_content_rw_t /uploads

# 3. Configure MySQL
In MySQL, you must create an account so that the site can interact with the database. You should randonmly generate a username/password, and securely store them. This account should receive all permissions, or at least create, retrieve, and update permissions (see https://stackoverflow.com/questions/16287559/mysql-adding-user-for-remote-access).

You will then need to import the grant application schema using the database_schema.sql file. During development we named this database 'iefdf', but you can name it to anything that makes sense; this will require modifying the top of the .sql file. Optionally, you may want to import other saved data with a saved file; see [Manipulating The Database](Manipulating-The-Database) for more specific instructions.

On our production server, we had to enable TCP access on port 3306 (see https://mariadb.com/kb/en/library/configuring-mariadb-for-remote-client-access/) in able to remotely connect with a MySQL client. We also had to run the mysql_upgrade command at one point to make MariaDB recognize the updates.

# 4. Configure PHP
Depending on your LAMP stack, you may not have to modify PHP at all. On our production server, we had to install the php-xml module to support DOM functions. We also enabled PHP error messages for easier debugging.

# 5. Move Server Files To Server Directory
Most (but not all!) of the files in the repository need to be moved over to the web hosting directory. These include: 
 - sample_config.ini: sample configuration file to hold information such as relative directories and username/password combinations; this way, no critical information needs to be hard-coded
 - /client: all client-side code
 - /server: server-side PHP code
 - /uploads: an empty directory which will fill up over time with subdirectories containing user-uploaded files for their applications
 - /CAS: holds phpCAS files necessary for using the CAS module
 - /PHPMAILER: dependency which allows for email messages to be sent from email clients in PHP

It's easiest to use Git to clone the repo, and then (optionally) remove the irrelevant files.

# 6. Modify Config Files
Perhaps the most important file is the configuration file, as described above. The first step is to remove "sample_" from the name, so it is just named "config.ini".

Within this file, you will need to set all the variables to their appropriate values. This includes the database username/password, the mail server username/password, and more. Some variables may be correctly set ahead of time, but it is recommended to double check all of them regardless. String variables that have special characters need to have quotes around them, although all strings can have quotes around them with no issue.

You may also have to modify /CAS/config.php. This specifies the urls to use in order to integrate with CAS.

# 7. Other Configurations
On the production server, the system had to be configured to allow external mail server connections to send emails. We tried opening up port 587 for mailserver connection, using "sudo firewall-cmd --zone=public --add-port=587/tcp --permanent", but that had no effect. We had to set "sudo setsebool httpd_can_sendmail 1" and "sudo setsebool httpd_can_network_connect 1" for it to work.

Note: at some point(s) throughout this setup you will probably have to restart Apache in order to detect some of your changes.

# 8. Final Tests
At this point, everything should be ready to go. However, there could have been an error when setting up the server, so it is imperitive that you test the application's functionality in full. Here is a basic checklist of functionality that you should verify:
  - [ ] Users (who aren't HIGE staff) can create and submit applications. Appropriate errors should pop up when fields are left empty or invalid data is given. Applicants can optionally upload file attachments. After submitting, applicants can no longer modify their applications, but they may attach more documents. Specified department chairs should be emailed with a confirmation message upon submission.
 - [ ] Department chairs can give their approval on other users' applications where appropriate. They can later view their associated applications, but make no changes.
 - [ ] Application approvers can approve, deny, or hold applications. Emails shoud be sent out to applicants after confirmation. Appropriate errors should appear if email or amount awarded is left empty.
 - [ ] Committee members can view applications, but make no changes.
 - [ ] Applicants can create final reports after getting their applications approved. The same things that were tested during the initial application should be tested here, except for notifying the department chairs.
 - [ ] Final report approvers should have the same functionality on the final report page that application approvers had on the application page.
 - [ ] Administrators can access an admin page, from which they can add and remove other admins, committee members, application approvers, and final report approvers.
 - [ ] Administrators have all the same functionality as application approvers and final report approvers on their respective pages. In addition, they have access to an admin menu, from which they can modify application/report fields directly, and then save changes.
 - [ ] HIGE staff can view all applications on the application list page. They can use various filters to narrow down the list. They can also download a summary excel sheet to view details of the current applications in the list.
 
 You should also make sure that you're able to manipulate the database directly without any issues, probably using MySQL Workbench. See [Manipulating the Database](Manipulating-The-Database) for more details.

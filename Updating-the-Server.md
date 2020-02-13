Here are the steps one should take to update the production server with a new version of the project, or to do major database updates securely:

1. Set warning headers to explain that maintenance and downtime will be happening on any projects on the server, done through the administrators page.
2. Make sure you are on WMU's network; if working remotely, use Pulse Secure to connect. Keep track of your IPv4 address for this connection, this can be found with the 'ipconfig' command on Windows.
3. Connect to the production server via ssh, on Windows you can do this with Putty.
4. If you need to access the database, use MySQL Workbench, and create a connection with the correct credentials.
5. On the server, stop Apache with "apachectl stop". If the MariaDB database needs to be stopped, run "systemctl stop mariadb".
6. Optionally take a snapshot of the server for safety (this requires having both Apache and MariaDB off).
7. Navigate to the /var/www/ directory.
8. Optionally make a backup of the project directory, and any other project directories.
9. For this and any other projects, copy the /maintenance/.htaccess file to /client/ . Modify this copy to include your IPv4 saved from earlier, while keeping the formatting around it.
10. Start up the Apache server again with "apachectl start". All users besides you should now be redirected to the maintenance page.
11. Do any work at this point that requires modifying the database.
12. In /var/www/, clone the repository to a new directory with a temporary name, then navigate into it.
13. Remove the sample_config.ini file, and just copy over the most recent config.ini file from the last version of the project.
14. Similarly, remove the /CAS/config.ini, and copy over the one from the last version of the project.
15. Redo step 8 for this project, you should now have a .htacces file under /client.
16. Now navigate out of the project, and run "sudo chown -R apache:apache <project_directory_temp_name>" followed by "sudo chmod -R g+rw <project_directory_temp_name>" to give full access to the Apache user/group.
17. Rename the last stable version of the project to a temporary name, and then rename this newest version to the official name, so that Apache will start to serve it now. Optionally turn off Apache beforehand, and then turn it on afterward.
18. Run tests on the site to make sure it works, and that Apache has access to everything it needs, like the ability to write files to a /uploads directory for example.
19. Once you're sure it all works, remove the .htaccess file from /client (for all projects), and choose whether to delete your backed up versions.
20. Try accessing the site from another device; it should now all work!
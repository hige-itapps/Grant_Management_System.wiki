With test-driven development, it is important to be able to automatically test the project's code before committing. This was accomplished by using the PHP testing library PHPUnit. You can find the tests in the /tests directory. Although not everything is currently tested, a lot of stuff is. Each tested php file gets its own directory, with separate Test.php files within to test various functions.

Note- It is not recommended to run these tests on the production machine, at least not while there is any important data in the database. When the tests run, they destroy data that was previously saved in order to populate the tables with test data. Also note that the tests will leave behind scrap data in the database- you do not have to remove this yourself for the tests to work, but if you are running this on the production server, make sure to wipe it clean before deploying.

To set up the testing framework on your machine, you will need to follow a few steps:

1. **Install PHP v7.2.5 or newer.** When I set it up on Windows, I put it under C: PHP7 (follow steps from: http://kizu514.com/blog/install-php7-and-composer-on-windows-10/)

2. **Install Composer.** This is a PHP package manager, which supports PHPUnit. Follow steps from: https://getcomposer.org/doc/00-intro.md

3. **Install PHPUnit using Composer.** This is the testing suite which is required for any testing to occur. Follow steps from: https://phpunit.de/getting-started/phpunit-7.html

4. **Install DbUnit using Composer.** This allows PHPUnit to carry out database tests. You basically just do the same thing you do to install PHPUnit (on Windows, I ran the command: "composer require --dev phpunit/dbunit ^4")

5. **Install a local MySQL/MariaDB server.** When I set it up on Windows, I used version 8.0, and set it up to run as a service in the background. You may want MySQL Workbench 8.0 as well to help with administration. Note- I had to configure my password to work locally; to do so, I used the command "ALTER USER 'username'@'ip_address' IDENTIFIED WITH mysql_native_password BY 'password';" (with my real username & ip).

6. **Set up the testconfig file.** This is just like setting up the config file for the server; you'll have to remove the sample_ from the beginning of the filename, and input the appropriate database username and password. The database name should also match that of the production server.

And that's it! At this point, you can proceed to automatically run the saved tests. This should be done every time before committing any code.

To run a single test from the command line, type: vendor\bin\phpunit tests\verification\areCyclesFarEnoughApartTest.php (just as an example).

To run ALL tests, type: vendor\bin\phpunit tests. This may take a few minutes to complete, mostly due to the database functions which need to reset the database every time.
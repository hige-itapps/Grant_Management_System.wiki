With test-driven development, it is important to be able to automatically test the project's code before committing. This was accomplished by using the PHP testing library PHPUnit. You can find the tests in the /tests directory. Although not everything is currently tested, a lot of stuff is. Each tested php file gets its own directory, with separate Test.php files within to test various functions.

Note- It is not recommended to run these tests on the production machine, at least not while there is any important data in the database. When the tests run, they destroy data that was previously saved in order to populate the tables with test data. Also note that the tests will leave behind scrap data in the database- you do not have to remove this yourself for the tests to work, but if you are running this on the production server, make sure to wipe it clean before deploying.

To set up the testing framework on your machine, you will need to follow a few steps:

1. **Install PHP v7.2.5 or newer.** When I set it up on Windows, I put it under C: PHP7 (follow steps from: http://kizu514.com/blog/install-php7-and-composer-on-windows-10/)

2. 

3. 

 You will have to modify the testconfig file to fit your needs. You will also need to have an instance of MySQL running to match the testconfig file, including username, password, and the test database name. The test database should follow the schema of the real one; use the .sql file found in the root of this project to import it. It is recommended not to run these tests on the production server while currently in-production, use a separate machine if possible; 

Steps (I took) to get PHP unit testing working on Windows:


Install Composer (follow steps from: https://getcomposer.org/doc/00-intro.md)

Install PHPUnit using composer (follow steps from: https://phpunit.de/getting-started/phpunit-7.html)

Install DbUnit by typing: composer require --dev phpunit/dbunit ^4 (same thing as installing PHPUnit)

Install local MySQL server v8.0 and run it as a service; also install mysql workbench v8.0. In addition, configure password to work locally with "ALTER USER 'username'@'ip_address' IDENTIFIED WITH mysql_native_password BY 'password';" (you may have to configure it differently depending on your machine/mysql build)

To run a single test from the command line, type: vendor\bin\phpunit tests\verification\areCyclesFarEnoughApartTest.php

To run ALL tests (which should probably be done before committing any code), type: vendor\bin\phpunit tests; This may take a few minutes to complete
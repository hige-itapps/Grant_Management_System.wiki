This is a list of changes & features that would benefit the project, but for one reason or another weren't implemented yet:

 - [ ] Full code coverage with unit tests. The testing framework we use now (PHPUnit) was brought in very late in development; it was difficult just to get it to where it is now. Unfortunately, it only covers a few PHP files, whereas it should really cover 100% of the code. This would not be an easy task; mail client testing would be needed, more functions would have to be rewritten to accept objects as dependencies (to avoid issues with things like timestamps for example), and another testing suite would probably have to be introduced for the JavaScript files. Despite the difficulty in doing this, it may very well be worth the effort, especially if this project is to be expanded to support more functionality.

 - [ ] Better usage of classes and methods. Currently there exist a number of classes in /server, which allows for a modular Object-Oriented implementation, but more parts of the program could be reformatted to be like this. This makes reorganization and unit testing/mock testing easier than it otherwise would be.

 - [ ] Organized JavaScript functions. In a similar vein as above, the JavaScript files are not organized as well as they could/should be. Some functions are just copy/pasted between pages, when they could be shared. 

 - [ ] Simplify the API. Possibly return message objects rather than just associated arrays. Refactor some of the operations involved (for example, some error handling is done inside api.php, whereas some is done within the called classes; it could be made more obvious where this should occur).

 - [ ] Redesign parts of the database for efficiency and simplicity. With the database set up the way it is, there is more redundancy than necessary. For example, there are 4 tables for different HIGE staff members, plus another one for applicants, when you really only need 1 table to hold BroncoNetID, Name, and Position (if any). Certain tables would work better with a No-SQL structure too; for example, instead of having applications_budgets separate from applications, they could just be stored within the applications' data in a JSON database like MongoDB.

 - [ ] Test with screen readers, and other accessibility tests. Although this project was built with accessibility in mind (we followed the WCAG 2.0 AA guidelines, using the SiteImprove Chrome plugin for assistance), it was never tested with any screen readers. Running tests of this nature could be very helpful.

 - [ ] Implementation & Browser testing. Right now, implementation testing is done 100% manually. It would be nice to automate at least part of it. Also, it would be nice to be able to test automatically on different versions of different browsers. Tools like Selenium could help with this.

Many of these issues could be mitigated if the system was rewritten with a newer framework, such as the MEAN stack. This may be the recommended path forward if this system is to be significantly expanded.
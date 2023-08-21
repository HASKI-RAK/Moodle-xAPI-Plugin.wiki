Welcome to the Moodle-xAPI-Plugin wiki!
There are some events that did trigger a log-notification, but are not represented as a xAPI-statement.

# Event in Logs but not in xAPI
### Extension has been granted to Assignment
Event description: Assignment has been set with a Date. For every Student or for a specific one the submission Date has been extended.
Moodle-Url = http://localhost/mod/assign/view.php?id=11&action=grading
Moodle-Log = 
```
14 August 2023, 9:23:12 AM

[Admin User](http://localhost/user/view.php?id=2&course=3)

[Dimitri Bigler](http://localhost/user/view.php?id=7&course=3)

[Assignment: Test assignment](http://localhost/mod/assign/view.php?id=11)

Assignment

[An extension has been granted.](http://localhost/mod/assign/view.php?id=11)

The user with id '2' has granted an extension for the user with id '7' for the assignment with course module id '11'.

web

[172.20.0.1](http://localhost/iplookup/index.php?ip=172.20.0.1&user=2)
```

# Components
This project is split into a few different categories:
* The main event loop (`main.cpp`)
* Web scraper (`scraper.py`)
* Course class files (`Course.*`)
* User class files (`User.*`)
* Utility functions (`utils.*`)
* User configuration files (`user.txt`)

**Note:** This will most likely be deprecated in favor of `Users/[username].txt`
in the near future!
* Course "databases" (`Courses/*`)
  * Course descriptions (`[department]_descriptions.txt`)
  * Course ID values (`[department]_IDs.txt`)
  * Course prerequisite relationships (`[department]_prereqs.txt`)
* User "databases" (`Users/*`)
  * Current user's taken classes, one per line (`[username].txt`)

## `main.cpp`
Before the main event loop, this file first:
* Loads in all of the information found in `Courses/`
* Initializes an empty user

The main loop then consists of:
* Taking input from the user
* Validating the input using a table
* Performing the corresponding action via methods found in the `User` or
  `Course` classes
* Repeat

## `scraper.py`
This file contains the code necessary to scrape information from [UCLA's Course
Descriptions Website](https://registrar.ucla.edu/academics/course-descriptions).
It uses WebDriver to run Google Chrome in a headless (without graphics) state,
and then waits for the site to fully load. It then scrapes the course IDs and
descriptions from the site and puts each on its own line in
`Courses/[department]_IDs.txt` and `Courses/[department]_descriptions.txt`.

**Note:** Empty lines are used to denote that a course does not have a
description, and to "align" the two files with a one-to-one correspondence.

**Note:** `Courses/[department]_prereqs.txt` contents are still parsed manually,
because I'm not that great with RegExp :skull: (see the README for more info).

## `utils.cpp`
This just contains a few useful functions that have been extracted/abstracted
into a separate file. See the function comments for more information.

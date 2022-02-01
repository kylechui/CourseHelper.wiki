## TODO/Short Term Ideas
- [X] Make all queries case-insensitive
- [X] Add user information file that contains list of completed courses
  - [X] Add login and logout features
  - [ ] Allow each user to define their own set of aliases and blacklisted
    classes
- [X] Implement interactive command that allows the user to add/remove courses
  from their own list
- [X] Web scraping to automatically generate the input text files
- [X] Read the course data from the input files in `Courses/` and store them in
  `Course` class objects
- [X] Implement command that gives the user a list of all classes that can be
  taken
- [X] Implement command that gives the user information about a certain class:
  - [X] Course ID/name/description
  - [X] List of pre-requisite courses necessary to take that class
  - [X] Whether or not the user has taken the class, whether or not the user can
    take that class, which courses are still needed to take it
    - [X] Figure out how DFS should work for choices and pathways


## Long Term Goals
- [ ] Visualizer for the course graph
- [ ] Turn this into a web app
  - [ ] Implement a *secure* login system
- [ ] Automagically get the course requisite graph into a local database via
  RegExp parsing or a friendlier website

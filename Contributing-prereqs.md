# How to Contribute Pre-requisite Information

## Syntax

The general syntax for listing the pre-requisites is as follows:
* If a course's ID number appears on line `n` of
  `Courses/[department]_IDs.txt`, then its pre-requisites *must* appear on line
  `n` of `Courses/[department]_prereqs.txt`
* Empty lines are used to denote the lack of pre-requisite courses for a given
  class
* Course IDs without a corresponding department name are implied to be in the
  current file's department

For each line, just know that commas demarcate course "components". The
general idea is that `,` denotes "and" and `|` denotes "or". For some reason
I coded it such that `|` takes precedence over `,`, unless parentheses are
present.

## Examples

> In the file `Courses/Mathematics_prereqs.txt`

* `31A, 31B, 32A`: You must take Mathematics 31A, 31B, 32A
* `31A | 3A`: You can choose between Mathematics 31A and 3A to satisfy the
  requirement
* `170E | Statistics 100A, 33A`: Since `|` takes precedence, you
  *must* take Mathematics 33A but have a choice between Mathematics 170E
  and Statistics 100A
* `105A, 110A | 117, 120A | 123, 131A`: You must take Mathematics 105A and
  131A, and you have the choice between Mathematics 110A and 117, and
  another choice between Mathematics 120A and 123

> In the file `Courses/Computer_Science_prereqs.txt`

`(Life Sciences 30A, Life Sciences 30B) | (Mathematics 3A, Mathematics 3B) |
(Mathematics 31A, Mathematics 31B)`: You can take any of the following "series"
of courses to satisfy the requirement:
* Life Sciences 30A and 30B, or
* Mathematics 3A and 3B, or
* Mathematics 31A and 31B

Open an issue or PR to help make this project better!

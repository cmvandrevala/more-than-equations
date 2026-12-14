---
title: Lab Grading Rubric
tags: [csc-121, csc-122, csc-214]
description: This document describes how I will grade lab assignments in the course.
---

The rubric for how I grade labs is presented below. Each lab is worth ten points, with the grade broken down into four categories. Most labs follow this structure very nicely, but there will be occasional labs that do not. For those, I will adjust the rubric on a case-by-case basis.

| Grading Item | Percent |
| ---- | ---- |
| Code Passes Acceptance Criteria | 30% |
| Code is Well Tested | 30% |
| Clean and Organized Code | 20% |
| Assignment-Specific Requirements | 20% |
| Extra Credit | Varies |

Note that the Thought-Provoking Questions included with each lab are graded separately on a ten point scale.

## Code Passes Acceptance Criteria

When I grade the lab assignments, I test your code via a combination of automated tests, manual checks, and code review.

| Earned | Description |
| -------- | ----------- |
| 0% | The code does not compile, run, or pass any of my tests / checks. |
| 33% | The code compiles and runs, but it has substantial problems. It does not pass the majority of the automated tests, manual checks, or code review. |
| 66% | The code compiles, runs, and passes more than half of the automated tests, manual checks, and code review. |
| 100% | The code compiles, runs, and passes all of the automated tests, manual checks, and code review with no issues. |

## Code is Well Tested

You are expected to thoroughly test your code for each assignment. There are a variety of strategies we might use including `assert` statements, driver programs, and testing frameworks. In some assignments, I will write all of the tests whereas in others, you will be responsible for writing tests.

| Earned | Description |
| -------- | ------------- |
| 0% | The code is not tested, the program does not compile, or the tests do not run. |
| 33% | The code has a test suite or driver function, but there are many glaring holes in the tests. Alternatively, the tests are manual rather than automated if the assignment specifies that they should be automated. |
| 66% | The code has a test suite that covers the "happy path" of the program, but it does not check all of the potential edge cases. |
| 100% | The code has a test suite that covers the "happy path" as well as most of the potential edge cases. |

## Clean and Organized Code

There are many things that I look for when assessing clean and organized code. For example:

* Is the code well-written, well-organized and easy to follow?
* Are different functions / classes split up into separate files, where appropriate?
* Is the execution of the problem easy to understand and follow?
* Are comments kept to a minimum and describe why something is implemented in a certain way, rather than how it is implemented?

| Earned | Description |
| -------- | ------------- |
| 0% | The code is very difficult or impossible to follow due to the project organization or formatting choices. |
| 50% | The code has some organization and is readable with some effort. The student uses canonical formatting guidelines most of the time. |
| 100% | The code is well-organized and easy to follow. The student uses canonical formatting guidelines everywhere. |

## Assignment-Specific Requirements

Most assignments have additional requirements included within them. For example, I might specify that students perform a code-review on their classmate's work, pair program on a given problem, use a particular library, or avoid the use of certain functions.

| Earned | Description |
| -------- | ------------- |
| 0% | Student has not accomplished the assignment-specific requirements as outlined in the problem statement. |
| 50% | Student has partially completed the assignment-specific requirements as outlined in the problem statement. |
| 100% | Student has fully accomplished the assignment-specific requirements as outlined in the problem statement. |

## Extra Credit (Optional)

At the bottom of each lab assignment is a set of extra credit opportunities. You can complete these optional add-ons for some extra credit points on your lab assignment. When you complete this extra credit, do not start the lab over from scratch. Instead, make additions / changes to your code and submit the final version of the with everything included. If you decide to complete multiple extra credit features for one lab, you will still submit ONE program with all of the add-ons implemented.

Each extra credit for a lab is given a point value to indicate approximately how difficult it is. Roughly speaking, a quarter of a point is easy, half a point is moderate, and one or more points is difficult. It is your choice which problems / credits you want to complete. You are allowed to do multiple extra credit features from a single lab.

# Grade Edit Simulator
The grade simulation utilities in Schoology Plus let you calculate impacts to your grade in various hypothetical scenarios.

What would you like to do?

* [Enable grade editing](#Enabling-Grade-Editing) (start here)
* [Set a grading scale](#Setting-Grade-Scales) (what is meant by an A, a B, etc)
* [Add new assignments](#Adding-New-Assignments)
* Edit existing assignments
* Drop an assignment
* Find the grade you need on an assignment to get a desired grade

## Enabling Grade Editing

To enable grade editing, first go to a grades page, either the overview with all of your grades, or a course-specific grades page.

Once on the grades page, check the box labeled "Enable grade modification:"

![The grades page, with the enable grade modification checkbox highlighted](https://i.imgur.com/BhcX8jM.png)


Note that all grades with simulated edits have an indicator (a circled **`!`**) of this status, so it is always clear they are not the real course grades.

![An (!) appears next to every modified grade](https://i.imgur.com/LjPOeH4.png)

## Setting Grade Scales

For use in calculating minimum grades as well as in displaying letter grades next to already-existing percentages, grading scales can be set in Course Options.

To get to course options, you can either:
- Right-click a course name in your gradebook, or
- Click the "Course Options" button on a course page

The course options dialog looks like this:
![Course Options dialog screenshot](https://i.imgur.com/pkKaRbH.png)

Clicking "Add Grading Symbol" will add a row to the bottom of the list of grade symbols (letter grades), and clicking the "X" next to any row will delete that grade symbol. This list should be kept in descending minimum-percentage order.

Each grade symbol will be used for percentages greater than or equal to the defined minimum percentage, but less than the next highest grading symbol. For instance, an 85% in the above example will be a "B" because 85 is greater than 80, but is less than 90, the next highest symbol.

Once the grading scale is set, you're ready to start simulating.

## Adding New Assignments

Once grade editing is enabled, at the bottom of each category an italicized "Add Assignment" link will appear:

![Screenshot of the "Add Assignment" ability](https://i.imgur.com/P4zCAWB.png)

Either by clicking the edit button (the pencil) next to the dash or by clicking the "Add Assignment" text, you will be prompted to enter a grade for the new assignment:

!["Add Assignment" in grade edit mode with the grade entry dash selected](https://i.imgur.com/GnQNsRr.png)

Ensure the dash is selected (usually indicated by a blue highlight - if it is not, try clicking near it and pressing Ctrl+A), then type your desired grade.

Grades are entered as `numerator / denominator`. Use a denominator of zero to simulate adding extra-credit.

Good examples:
* `3 / 3`
* `5 / 3` (extra-credit is OK)
* `1 / 0` (extra-credit is OK)
* `3/3` (spacing doesn't matter)

After you type your grade, **press enter** to create the assignment.

A new assignment will appear, a new "Add Assignment" row will appear, and the category and course grades will be updated to reflect what would change if that assignment was added.

![Added Assignment](https://i.imgur.com/d2GjQeb.png)
## Goal
Improve navigation and page layout, add an end date for a poll, and externalize configuration data for security and portability.

Another objective is to externalize configuration data for security and portability.
## Features
1. Visitor can view results without voting.
2. Visitor can back to polls list in voting, results page.
3. If visitor go to base URL of the website its will redirect to polls list page.
4. Improve appearance of results page.
5. Improve security.

## Tasks
[Project Board for Iteration 2](https://github.com/users/koonwill/projects/1/views/7)

## Acceptance Criteria
1. Applications run and show the list of current poll that active/ended (if polls ended hyperlinks will not show).
2. Visitor can select the question and vote for a choice, and their vote count correctly.
3. Voting is allowed if question in voting period.
4. If someone navigates to a poll detail page when voting is not allowed redirect them to poll list page.
5. All navigation link works correctly.
6. Application pass unit test.

## Retrospective Summary
I have learn more in Django to path and redirect.
I have learn how to improve security by python-decouple
I have learn more in Django html template which really useful to edit, improve appearance and manage web page.
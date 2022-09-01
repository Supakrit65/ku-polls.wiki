_The application will be implemented in 3 iterations. Each iteration has a duration of 1 week._
## Timeline

Iteration | Features
-- | --
1 | Display a list of poll questions
  | Visitors can select a poll and submit a vote for a choice. His vote is added to the total.
  | Visitors can see the total votes for each choice in a poll
  | A Poll has a start date & is visible only on and after this date
  | Administrator can add or modify poll questions and choices
2 | A Poll has an end date. No voting is allowed after the end date.
  | Question has methods for is_published and can_vote with unit tests.
  | Navigation: user can return to the polls list screen from any page or view results w/o voting.
  | Navigation: user can go directly to the poll results page from the polls index.
  | If the user enters the URL of a poll not yet published then redirect him to the polls list page.
  | Separate sensitive configuration data from code.
  | Automate running of unit tests.
  | Add code coverage to measure how well unit tests cover our code.
  | Improve formatting of poll detail and poll results page. Layout things in columns.
3 | User must authenticate (log in) to vote.
  | Unauthenticated users cannot vote, and the poll detail page has a link to the login page.
  | Each user has only one vote per poll question.
  | A user can change his previous vote while a poll is open.
  | Provide instructions for installing and running the application.
  | Provide sample data for polls and instructions on how to import it.

## Milestones

Iteration | Milestone
-- | --
1 | Application displays a list of active polls and allows voting on each poll.
  | Application shows total "votes" for each choice in a poll. Results are persistent across restart.
2 | Ending date of a poll is enforced.
  | User can easily return to the polls list from any page. Does not need to use the browser "Back" button.
  | If a URL of the unpublished poll is entered, the user is redirected to the polls list page.
3 | Users can log in and log out.
  | Logged-in users can vote, but are allowed only 1 vote per poll. Users can change his/her vote on a poll.

## Software Process
* Iterative and Incremental Development with 1-week iterations
* Iteration plan with goal, milestones, and tasks updated before the start of each iteration
* The Project board and Issue Tracker are kept up-to-date and show the actual status
* GitHub Flow to manage development using branches
* Unit testing and code review of all code
* Retrospective at the end of each week. A summary of findings is added to each Iteration Plan.

## Technology and Tools
* Python - a programming language for server-side web applications.
* Django web framework was used for the application.
* Python extensions as needed, such as python-decouple to externalize configuration.
* GitHub as source code repository, issue tracking, and automatic testing.
* GitHub Wiki for project documents.
* GitHub Project for backlog, tasks, and work management.
* Pydev IDE (Eclipse) for coding.
* Add your own technology & tools. You should update this during the project if you add/change your tools.

## Open Issues
* How to respond to Pull Requests on an individual project?
* Do we have time to add deployment to a cloud service?
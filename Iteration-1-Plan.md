## Goal
A working web app that displays poll questions, allows a visitor to select a poll question and choose from a list of responses. The application correctly displays the number of "votes" for each choice in the selected poll question. Results persist across restarts of the application.

## Features
Display a page showing a list of current poll questions.
Each poll question has a publication date (starting date) and the question is not shown before the starting date.
Each poll question has a link to a page displaying the question and a list of choices. A visitor can select a choice and press a button to submit a vote. His vote is recorded.
After voting, a visitor can see the total votes for each choice on a poll question.
Poll questions and choices are saved to a database.
Poll questions are created using the admin interface (no custom interface yet).

## Tasks 
All tasks should be recorded on [Project Board for Iteration 1](https://github.com/users/Supakrit65/projects/4/views/1?layout=board).

1. Create a task board on Github for this iteration, and enter tasks.
2. Create a poll application with Question and Choice model classes (Tutorial part 2).
3. Design the UI and navigation.
   * The home page (index) displays a list of poll questions with links to each question
   * question detail page displays poll questions and a list of choices with a way of selecting a choice
   * The results page displays vote totals for a particular question, with navigation links
4. Implement the view for the home page and start of the question detail page (Tutorial part 3)
5. Implement a web form for question detail page, and back-end to handle the form submission and record a vote (Tutorial part 4)
6. Write Unit Tests (Tutorial part 5)
   * test that the question is not displayed before starting date (pub_date)
   * test that question is displayed after the pub_date
   * test that the index page displays correctly even if no poll questions available
   * test that "votes" are counted correctly - this is not in the tutorial
7. Add CSS styling (Tutorial part 6)
8. Add at least 2 interesting questions to the application, and delete the stupid "What's up?" question.
   * No trivial or boring questions like "What's your favorite color?", "What is today?".

## Evaluation Criteria
1. The application runs and displays a list of current poll questions.
2. Users can select a poll question, see a list of choices, select a choice, and submit their choice. His selection is added to the "vote" count for the selected choice.
3. After the user submits his choice, the application shows vote totals for each answer to a question.
4. The application passes all unit tests.
5. All navigation links work correctly.
6. The application has some CSS styling and the text is easy to read.
7. The application has at least 2 interesting questions. No dumb questions like "What's up?", "How do you feel?".
8. All code committed to Github on iteration1 branch and merged into master.

## Retrospective Summary
### What went well?
All functionality and requirement are successfully implemented on time.
### What needs improvement?
The webpage interface is too simple and unattractive and has little detail. The functionalities are limited causing 
limited user experience.
### What changes can we make next time?
Do some work every day. Be more committed to the work. More revision is needed.
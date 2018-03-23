# List of team meetings

### Friday, January 26th
* 1 hour
* First meeting discussing core features, technologies to use, and creating issues.

### Wednesday, January 31st
* 20 minutes
* Discussed how the front end is going to communicate with the back end, boiled down to using Angular or JQuery.

### Sunday, February 2nd
* 20 minutes
* Luca will be working on the Roles feature since the UserModel is implemented, discussed using an int over an actual RoleModel object for the attribute in UserModel. Concluded that a RoleModel object would be ideal.
* Karthi has finished the login/register pages and will be on hold for Sagar's login feature so we can sort out how that front end will work with the back end.
* Sagar will be working on the login feature. Discussed whether Spring Security or our own implementation would be better. Concluded that we will try Spring Security but if it is not ideal we will move to our own implementation. 
* Kevin is currently working on the VoteModel (upvotes, downvotes), the voting mechanism is functional but there is an issue with the VoteController (involving retrieving the set of users who voted) which he is working to resolve today.

### Wednesday, February 7th
* 20 minutes
* Shane: Will commit his branch and begin working on tickets assigned using Angular .
* Shawn: Committed templates and set up environment for Angular, will work on the index.html.
* Karthi: Will work on the index.html and Angular.
* Kevin: Added tests, did some cleanup on the RoleModel.
* Sagar: Working on the register and login feature.

### Friday, February 9th
* 30 minutes
* General: Discussion about index.html. Frontend needs to write a Wiki on working with Angular so there are templates to follow. Login will be first priority in terms of functionality.
* Shane: Will do the dashboard with angular (page that displays all questions).
* Shurid: Will work on the Q/A  page.
* Luca: Will work on the choosing best answer feature.
* Shawn: Greeting page (adding angular), also the Q/A page (asking, post answer).
* Karthi: Will work on login/registration, and will look into how the "session variable" works.
* Kevin: Implemented vote function, will write tests for repositories and voting.
* Sagar: Implemented login and registration, will write tests for these.

### Sunday, February 11th
* 20 minutes
* Shane: 
* Shurid: Still learning Angular and will on working on the answer page
* Luca: Merged the best answer feature api, so for this week will work on the rest of tasks assigned.
* Shawn: Initially was going to work on QA page, but login/register/dashboard is a bigger priority so will work on that instead.
* Karthi: Working on the login functionality (using Angular), discussed how the session variable would be saved (local storage or browser storage), decided that the user would stay logged in so local storage would be preferable, with that complete plans to work on registration.
* Kevin: Will write tests for all the repositories, and the  VoteController.
* Sagar: Login/Register is implemented, will move on to writing corresponding unit tests.

### Thursday, February 15th
* 1 hour
* General: Sprint Planning for sprint 3 -- all the issues have been created and assigned 
* Shane: Implemented the dashboard (page displaying all questions) with working back end communication, will improve the CSS.
* Shawn: Will be refactoring and improving current front end code with bootstrap.
* Karthi: Implemented the login and register feature with back end, still not 100% complete but main functionality is there. Will work on fully complete this core feature.
* Kevin: Wrote several unit tests, mainly for all of the repositories.
* Sagar: Working on unit tests for loginController and registerController, currently the tests are working but TravisCI is not producing the same results.
* Shurid: 
* Luca: 

### Thursday, February 22nd
* 30 minutes
* Shane: Finished with search function on front end, will work on leader board next, searching by categories will be added when back end is finished.
* Shawn: Finished with QA page (may need adjustments), will work on upvoting and downvoting questions/answers.
* Karthi: Mostly done with the user profile, still working on displaying all of the user's posted questions/replies, will work on "forgot password" afterwards.
* Kevin: Will work on unit tests for new controllers.
* Sagar: Working on adding categories to questions, and function to search by category (will need to change unit tests and update REST endpoints wiki)
* Luca: Will work on backend for "forgot password function"
* Shurid: 

### Tuesday, February 27th
* 1 hour
* General: Discussed possibility to edit replies/questions, changing user passwords, small changes to UI 
* Shane: Finished leader board, working on searching by category
* Shawn: Finished with Q/A page with the voting functionality
* Karthi: User profile is done, will work on the forget password functionality
* Kevin: Changed the back end for replies to provide parent question (for user profile post history)
* Sagar: Added question categories and search by categories implementation
* Luca: Added forget password implementation (security question/answer)
* Shurid: Finished "Ask a question" page

### Friday, March 2nd
* 30 minutes
* General: Had discussion on how we would proceed with creating story descriptions, assigning story points, assessing risk/priority, and creating a task breakdown for each. Concluded that we would make a Google doc containing all of our issues with columns for each piece of information that would be continually updated as more issues are created. Each member would take care of issues assigned to them.

### Sunday, March 4th
* 30 minutes
* Shane: Will work on best answer functionality, and displaying questions by category 
* Shawn: Will work on editing/deleting questions and answers
* Karthi: Will work on editing user information on profile, and finishing up the forgot password functionality
* Kevin: Worked on creating a preliminary block diagram and sorting out issue planning
* Sagar: Also worked on preliminary block diagram, will try to write some missing tests
* Luca: Start working on his assigned unit tests
* Shurid: Will work on cleaning up the HTML/CSS on the dashboard and main page

### Wednesday, March 7th
* 1 hour
* General: Had discussion on how our block diagram should look with regard to the architecture we currently have in place, came to a consensus and pushed block diagram to the wiki. 
* Shane: Finished with the best answer functionality and filtering questions, just needs to sort out some conflicts before pushing to master
* Shawn: Editing/deleting questions and answers is now implemented, will get started on figuring out front end tests
* Karthi: Forgot password functionality is implemented, still working on editing user information
* Kevin: Finished block diagram and issue planning, will work on last tests
* Sagar: Could not get around to writing tests, will complete next sprint with integration tests
* Luca: Will continue working through his tests
* Shurid: Finished with fixing the aesthetics for the dashboard and main page 


### Friday, March 9th
* 45 minutes
* General: Distributed test tickets created for sprint 4 to team members according to what they implemented. Discussed how front end would proceed with testing. Discussed what tests are left for back end, concluded that we are only missing some unit tests, and we can go ahead with integration tests

### Sunday, March 11th
* 15 minutes
* General: Most members were not able to work on the project since last meeting, had a quick discussion on what everyone is working on, what areas need improvement in terms of CSS, and small bugs that currently exist in the project. 

### Wednesday, March 14th
* 45 minutes
* Shane: Fixed some existing bugs, working on tests
* Karthi: Will work on loading screen animation, working on edit user, working on tests
* Kevin: Finished left over unit tests, worked out how edit user would be supported in the back end
* Sagar: Finished missing unit tests, one more left to complete then will move on to integration test 
* Luca: Will work on changing password
* Shurid: Working on HTML/CSS for posting a question (needs complete overhaul)

### Friday, March 16th
* 20 minutes
* General: Quick meeting to reiterate what everyone is working on, there were no issues to discuss and most of the tickets remaining were test tickets.

### Monday, March 19th
* 30 minutes
* General: Went over our Github issues to ensure all completed issues are closed and that that everyone knows what needs to be completed before the end of the sprint. Discussed some fixes that need to be made (ensuring that the tickets are created). Back end sorted out how the integration test will be split, they will start working on it right away. Front end ensuring that their tests are consistent with each other and working correctly.

### Thursday, March 22nd
* 1 hour 30 minutes
* General: Had discussion on our Github issues to ensure that everything was on track to be closed by tonight, discussed filling out our user stories/story points/risk/priority to make sure every issue is now entered into the document. Took a final look at our application, functionality was fine but there were some small CSS changes that were needed, therefore several small issues related to CSS fixes were made.

## SCRUMs

* Sunday
* Wednesday
* Friday


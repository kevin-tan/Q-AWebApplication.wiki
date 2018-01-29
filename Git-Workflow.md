## Creating issues for features/bugs/questions
When creating an issue, it is essential to provide a clear and descriptive description related to the problem/feature so that the assigned developer will know exactly what is expected. The issue should be marked with the appropriate labels, and any related issues to the ticket should also be mentioned.

## Workflow
In order to maintain the quality of our code(through code reviews) and prevent conflicts from arising, follow these steps:

* Clone the repository <br>
`https://github.com/kevin-tan/Q-AWebApplication.git`
<br> Alternatively IntelliJ has an option New... Project from version control

* Create a branch in which you will be implementing your feature<br>
`git branch [branch-name]`
<br>**NOTE** It is important that we don't implement many features/issues into one branch... this will lead to our repo being less organized and making code reviews more difficult
 
* Switch to your branch<br>
`git checkout [branch-name]`

* Once you've done a part of your implementation, commit your changes<br>
`git commit -m "MEANINGFUL COMMIT MESSAGE"`
<br>**NOTE** **Commit Often**, try to split up your implementation into as many significant commits as possible.
It is absolutely necessary to add significant commit messages when you commit changes

* When your implementation is complete, update your branch with master<br>
`git pull origin master`
<br>You may get conflicts here

* Double check if there's anything that needs to be committed<br>
`git status`

* Push your branch into the branch repository<br>
`git push origin [branch-name]`

From this point go to GitHub, click branches, and click new pull request
This is where you can ask someone for a code review before your code is implemented into master




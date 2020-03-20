# Formative Assessment


## Change Management

| Small, frequent commits to the project SCM by all members of the team. |
| ------------------------------------------------------------ |
| For committing to the project SCM, all members of the team committed frequently and tried to keep commits small and not too large.                              |
| Take the 19th of January for example: 
Looking at the commit activity: [activity](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/commits/master)
Notice that four commits occurred on that day. Focusing on these four commits:[commit 1]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/commit/35bb1e750db7dc8505e18e6738bdfdeef9237c4d),[commit 2]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/commit/301c07fe3b96ed6277564bb8e1e40daa3f48b316), [commit 3]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/commit/4f67ee0c184f8fc409772770f33e562a86418bae) and [commit 4]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/commit/9a8f521775ea361a1ccf8df6de4652939e9d63c5) 
It can be seen that the commits were of reasonable length and content.
In regards to all members contributing, viewing the [commit activity]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/commits/master) on master branch commits by all members can be viewed.|
                                              

| Commits have informative log messages, explaining the rationale for the change in more detail, with a reference to the relevant ticket in the issue management system. |
| ------------------------------------------------------------ |
| Before beginning development, we created a commit template to ensure consistent commit messages. The commit template would include what changed and the reason for change.                              |
| Taking the example of this commit [Commit 175baf34](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/commit/175baf34e9d9ba28f7bf116d792391c7997e99c4) 
The initial message gives an overview of what the commit entails: “Fix multiple issues with ray casting logic”. From this we know that logic issues within ray casting have been fixed. From the further commit message indicating what has changed we can see what was wrong with the logic: Raycasts were failing to do wrong assumptions i.e float precision issues.                                             |

| Only configuration items are stored in the SCM. |
| ----------------------------------------------- |
| Only Configuration items are stored in the SCM, With the exception of Documentation and images to be referenced in the wiki. Before adding images/ documents we confirmed with our coach that it was suitable to add these documents to our repository. The use of a .git ignore file also helped achieve this. 
[Click here to view the git ignore file](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/blob/master/.gitignore)          |
| To guarantee that there is a separation of concern, the documentation was placed into a  separate folder called [docs]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/tree/master/docs)
Viewing the master branch shows that indeed only configuration items are stored in the SCM : [Master branch showing that only configuration items are stored]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/tree/master) |

| The team has an agreed strategy for managing concurrent development, such as feature branching. |
| ------------------------------------------------------------ |
| From the design document you can see that the branching strategy consists of `master` branch being the stable version of the project and can only be merged from `devel` branch.  `devel` is the on-going development branch, it is protected in the same manner as `master`. The Idea is to branch off `devel` which would be a `featurebranch`, once `featurebranch` has been tested and deemed fit a merge request should be created. If the pipelines pass and the code has been reviewed by at least one other developer, the merge request would be accepted.                           |
| Design document [Branching Strategy]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/wikis/Important-Documents/Branching-Strategy)                                            |


| Other (optional)               |
| ------------------------------ |
| [Comment here - 100 words max] |
| [Evidence Here]                |


## Project Planning

| Details of ticket (ownership, milestones, issue type, priority etc.) are complete in the issue management system.  Milestones exist for each iteration of the project with associated tickets. |
| ------------------------------------------------------------ |
| When creating tickets, we ensured all relevant details were included so that each ticket had as much information as possible.                             |
| For example, this ticket [Fix shielding bug]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/issues/70)                                         |

| Tickets frequently updated during the course of the iteration as tasks are completed. New tickets are created as needed throughout the iteration. |
| ------------------------------------------------------------ |
| During our software process, we allocated Wednesdays to be the day we review tickets. Any new tickets would be created primarily by the scrum master at the beginning of the iteration (or by any other individual if the scrum master isn’t available). Any tickets which were completed would be removed by any team member in a timely manner. Any tickets needed updating would be changed fittingly.                              |
| Looking at this example ticket:    
[Automate REST  parameter parsing]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/issues/40) We can see that this ticket after its creation has been updated accordingly. From the dialogue between Paolo and Matthew the status and sprint number has been updated. As well as having a discussion on the ticket issue.                                      
Another example demonstrating ticket creation would be the creation of the new issues straight after the customer day. After gathering requirements for the final iteration, three customer day issues were created:
[Ticket 1]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/issues/78)
[Ticket 2]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/issues/79)
[Ticket 3]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/issues/80)|

| Realistic estimates of the effort required for the latest iteration were made, such that all objectives were achieved; or the team actively manage the project plan and identify low priority tasks to be removed from the iteration. |
| ------------------------------------------------------------ |
| When working through our latest iteration realistic estimates of the effort required were made, such that all objectives were achieved. We based our estimation on our previous iterations and what we could achieve in that iteration. Using this information we set realistic goals that should be achievable. Alongside this, we ensured that high priority tasks were worked on first, such that more time could be dedicated to more challenging problems.                           |
| For example, the ticket below was removed from the respective iteration as it was no longer a priority 
[Example of a low priority task which was removed from the iteration](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/issues/45)                                             |

| The project has a wiki page containing key details such as a summary of the project, the locations of issue trackers and SCM systems, and team member contact details and responsibilities and the change management strategy. |
| ------------------------------------------------------------ |
| The wiki page includes all relevant key details. It includes team member and coach contact details and their respective roles. There is a link at the beginning of the wiki to the issue tracker. The wiki includes documents such as Quadtree Design/Diagram, user stories and branching strategy. We also recorded all the meetings (both customer and team meetings) as well as retrospectives (e.g. [Retrospective 1](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/wikis/Retrospectives/Retrospective-1) and customer day documentation (e.g. [November Customer Day]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/wikis/Customer-Day/November-Customer-Day)).                          |
| For example looking at the wiki [Home page]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/wikis/home), it is structured into its appropriate sub-sections. Communication with the client is also noted at the bottom.                                         |


| Other (optional)               |
| ------------------------------ |
| [Comment here - 100 words max] |
| [Evidence Here]                |


## Quality Assurance

| Every commit to master (at least) is tested in a continuous integration environment by executing an automated regression test suite. |
| ------------------------------------------------------------ |
|  Our initial CI configuration was used to build the SGame file and ensure the game could be built on the local host - this also helped with static analysis though the ‘dotnet build’ function. We then decided to add other stages to ensure that the unit tests and pytests would pass successfully. Having these tests within the CI environment allowed us to check for any errors every time a team member pushed to any branch. We decided to enhance the CI configuration by only running the unit tests and pytests when someone merges into the ‘devel’ or ‘master’ branches.                             |
| [CI Script](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/blob/master/.gitlab-ci.yml)
[Pipeline for a merge into ‘devel’ showing all jobs passed](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/pipelines/20164)
[Pipeline for a commit to a feature branch showing that only the build and static analysis jobs are tested](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/pipelines/20161)
[Pipeline Charts](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/pipelines/charts)

| The team immediately fixed any broken builds report by the CI environment and no new features are added until this is done. |
| ------------------------------------------------------------ |
|In the beginning, our builds were being reported as failed by the CI environment due to the server not being killed properly within GitLab. We fixed this using a hotfix by adding a separate script which kills all jobs no matter what the exit code of the script is. During the development of the scan feature, we encounter some issues which had broken the build within the CI environment. At this time, we stopped all other work and focused on creating a hotfix to ensure that we could get the jobs to pass in the CI script. |
|[List of all pipelines - Showing that when a pipeline fails, we use a hotfix before moving on](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/pipelines?page=1&scope=all)
[Issue showing how we fixed the CI script failing](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/issues/33)                                             |

| The team performs code reviews, e.g. during a merge request. |
| ------------------------------------------------------------ |
|We used the GitHub system to assign team members to a merge request so that they can perform a code review before the feature was merged fully. This helped us to ensure we were abiding to naming conventions as well as helping to spot any logical errors within our code. We also met as a team on Fridays to do pair programming which helped us to perform code reviews.                              |
|[Merge request tracker showing code review for a feature merge](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/merge_requests/28)
[Merge request tracker showing code review for a merge into devel](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/merge_requests/20)
[Merge request tracker showing code review for a merge into master](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/merge_requests/40)


| The software test suite is *effective*.  The build/test cycle executes quickly (less than 10 minutes). |
| ------------------------------------------------------------ |
| Our test suite is very efficient when building and testing through the CI environment. To start with, our build/test cycle was taking a long time to complete or timeout. However, we managed to improve this process by only testing on any merges into the ‘devel’ or ‘master’ branches. This allowed us to improve efficiency of the test suite as a commit to a feature branch builds and completes static analysis in around 20 seconds whereas a merge into the devel or feature branches only take around a minute to build, complete static analysis and run the test suite.  |
|[Pipeline for feature branch](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/pipelines/22063)
[Pipeline for a merge into devel branch]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/pipelines/20164)
[Timeout pipeline for a merge into devel branch]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/pipelines/13225)


| Other (optional)               |
| ------------------------------ |
| Although we were only running tests using the CI environment on our merges into the devel and master branch, we were also running the tests locally before pushing to ensure that they would still pass when merged.  |
| [Evidence Here]                |


## Process Improvement

| The team elicited and documented software process issues during the latest retrospective. All team members contribute to the retrospective. |
| ------------------------------------------------------------ |
|During our February retrospective, our main process issue was that we were missing a team member due to excused absence. This caused the rest of the team to take on extra work to ensure we could meet our goals. Another issue was that we had a lot of floating-point precision errors; fixed by converting the ‘vector2’ variable type. We have managed to use this to help our current iteration because if we did not get the floating-point issue solved straight away, we would have fallen behind for this iteration. Also, we now have all team members working on the project.|
| [Evidence Here]                                              |

| Software process problems been thoroughly analysed by the team, e.g. by using a 5 whys or other root cause analysis technique. |
| ------------------------------------------------------------ |
| During our retrospectives, we used many different techniques to help us analyse our process. These included: Start, stop, continue; the 4 L’s; as well as the sailboat technique. Once we had an array of ideas, we looked at each issue in depth discussing why these occurred and how we could improve them. One of the biggest issues we had was that we were meeting too often; this was unproductive as we were not sure what each person was meant to be doing. We managed to improve this by using the issue tracker and assigning team members to tasks. |
|[Retrospective 1]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/wikis/Retrospectives/Retrospective-1)
[Retrospective 2]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/wikis/Retrospectives/Retrospective-2)
[Retrospective 3]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/wikis/Retrospectives/Retrospective-3)
[Retrospective 4]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/wikis/Retrospectives/Retrospective-4)
 

| The team identified process improvement actions, documented them and assigned to a team member for monitoring/completion. |
| ------------------------------------------------------------ |
| We used a variety of techniques to help identify any issues within our software development process. These issues were discussed in the retrospective and then added to our issue tracker on GitHub, usually within 24 hours. Once an issue was created, each team member could either assign themselves to a task or the scrum master would assign a task to each member of the team. These issues were closed when the task was completed or when a merge request was completed. However, we had some issues which were left open as the merge request did not always close it properly. |
| [Issue Tracker]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/issues)
[Issue Boards]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/boards)
 

| Results from previous software process improvement actions been evaluated and acted upon |
| ------------------------------------------------------------ |
| At the beginning of our project, we lacked in communication when discussing issues with our software process. We managed to improve this by participating in team building exercises and using pair programming to learn each other’s strengths and weaknesses. Now, during our retrospectives, all team members communicate extremely well and could monitor progress though our weekly meetings. Each week, we assigned a specific issue in our meetings we would ensure the next week that it has been completed. For example, someone was ensuring there was no issues outstanding and another person was ensuring that all code reviews had been completed. |
|[October Formative Assessment]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/wikis/Formative-Assessment/Formative-Assessment-1-(October))
|[November Formative Assessment]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/wikis/Formative-Assessment/Formative-Assessment-2-(November))
[December Formative Assessment]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/wikis/Formative-Assessment/Formative-Assessment-3-(December))
[January Formative Assessment]( https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/wikis/Formative-Assessment/Formative-Assessment-4-(January))
[February Formative Assessment](https://stgit.dcs.gla.ac.uk/tp3-2019-cs21/cs21-main/-/wikis/Formative-Assessment/Formative-Assessment-5-(February))|

| Other (optional)               |
| ------------------------------ |
| [Comment here - 100 words max] |
| [Evidence Here]                |

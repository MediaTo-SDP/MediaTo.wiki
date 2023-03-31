## Overall team 
This sprint witnessed a steady development of existing features (eg: collections, login, api) and the implementation of new features (eg: follower/following system, search). Another notable development that happened this sprint is the increase in test coverage. When it comes to the organization, we changed the standup meetings to be held during the beginning of the week so that we can coordinate our work properly which helped. However, some tasks were not done on time which caused some team members (depending on those) to be blocked and,consequently, we might need to extend some user stories to the next sprint. Finally, we started discovering some bugs in the app and integrating them to the scrum board so that they can be taken care of in the future.   

## Mariem (Scrum Master)
For this sprint, I continued working on the Database. I implemented the followers system on the database by adding methods for following and unfollowing users. I also added methods to interact with collections on the database (removing, retrieving) and with the collections items (adding them).
In that context, I had to do some refactoring on the model since I realized that Firebase databases don't support array storage correctly.
Another task I had was increase the test coverage for the database and certain model / format classes. 

This sprint was much more reasonable for me compared to the first one since I now understand better how Firebase and emulator testing works and managed to make better time estimates.

## Simone
This sprint I got all my assigned tasks done. Creating the multiple collections task was easier than the single collection task since I was already used to the view models and adapters. Next time I should read the documentation more carefully at the start, so I do not to lose time on issues that could be avoided. I also get sidetracked sometimes trying to fix minor things before I actually finish the main task, and I should try to be more focused.

## Benoît 
This sprint I finished implementing the Search Menu with the ability to search for Movies. 
The search results are successfully displayed as a grid of movies and when we click on an item we are brought to the movie reviewer.
But time went short, and I wasn't able to implement tests. 

## Michael
This sprint, I created an activity to be able to show the Movie API. I also implemented the book API but faced few problems. The larger was to find a good API. The first three ones had very big issue, and it took me time to pick the best one (Google Book)(4 hours). This one only provides very small pictures, so I also needed to find a workaround to have poster size covers(2.5 hours). I also implemented the part to showcase the book api.

During the last hours of the sprint (the testing part) of the book API, I faced issues to be able to load large strings in order to test the book API (it took me more than 3 hours). I could therefor not debug it and have a fully working book api.

## Pierre-Hadrien
During this sprint I was able to implement a login for existing users, in order for them to access their MediaTo profile, since the login page used to always redirect you to a profile creation page. I also managed, with Benoit, to link to the movie grading and review part to the profile, that is being able to add reviews of movies to your profile page. Unfortunately, I was not able to create tests for this tasks, and I will do so begining of next sprint. I also plan on fixing bugs I was assigned too, as well as making an off-line login, so that users can access their profile without having to login every time they reopen the app.

## Stuart
This sprint my mission was implemented the user search to be able to see their profile and follow/unfollow them. During the implementation of the user search, I hit a wall named "Firebase doesn't have any search engine" therefore at the end I was able to only do a simple user search where you need to input the exact username to find it. And I will use a third part search engine like Algolia during the next sprint. 

Otherwise I was able to add the functionality of follow and unfollow user. There is also now the possibility to display all the following in a list by clicking on the button "Following" of the profile. And this task was easy to implement because I just had to make my code for the user search generic to reuse some part.
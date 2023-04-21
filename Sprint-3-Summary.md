## Overall team 
  

## Michael (Scrum Master)
During this sprint, I finished to implement the book API and the testing of it (which took me quite a while). I also started implementing the Room Cache.
Since we decided to store everything, the expectation about timings where way too low. I also needed to take a lot of time to understand exactly how Room works, since in the Bootcamp we only had a single trivial entity. Technically the room cache creation is done. But I am facing quite a few problems, starting with how to pass the database to the different fragments. I also added more than a half of the entities. Note that all the work on the Room cache is not merged yet since it is very incomplete. The daos are created with their basic functionnalities, but since Room uses SQL, we will need some more advanced ones which will be available next sprint.

## Simone
This sprint was pretty good in terms of planning. There was one task that I did not complete, but it was a bugfix that did not have high priority. Next sprint I should plan a little bit more time for my tasks, and then my accuracy in predicting time for tasks would be pretty good.

## Pierre-Hadrien
During this sprint, I was able to implement all my tasks. My first one was to fix a bug related to the profile pictures: when a user created a profile without choosing a profile picture, this would crash some processes of the app. This was fixed by adding a default profile picture to users who didn't choose one. The second task was to increase test coverage of my Sprint 2 task: the reviewing and other medias, since I wasn't able to write tests for this during last sprint, and I was thus able to completly catch this up. Finally, my last task consisted of allowing users to access their profile when offline, as well as automatically login them in once they have logged in once.

## Mariem 
During this sprint, I started working on the location feature. I implemented the necessary database methods for it (searching for nearby user and updating the location). I also started working on my third and last task for regularly determining the users' location and uploading it to the database but it was a bit more complicated than I thought since I didn't have previous experience with services and authorizations so reading the documentation and trying things out took more time. I therefore decided to continue working on that task during the next sprint. 

## Benoit
During this sprint, I started working on the nearby user feature. For this I added the GPS location permission request after login and the location listener in order to send the user location to firebase for one of the two event : a certain time passed since the user is using the app or the user location changed by a certain distance.

## Stuart
During this sprint, I add the MyFollowers page accessible from the profile page and the a better search user. Otherwise I failed to finish the task to be able to open the Read Only profile page of the other user. Because I found a major bug that allow me to connect to any user and change their collection, followings and followers. And Because of that I wasn't able to increase the tests.
## Simone (Scrum Master)
For my task of showing a collection of movies on the profile, I should have started thinking about how it would be connected to other tasks way earlier. Because the specifics were not clear yet and it depended on other tasks, I left that point too open and noticed only too late that the layout I implemented was not going to work.

I also underestimated the tasks of displaying a list of movies that come from an api and adding to that list based on the what the user clicks in another fragment a lot. For next time I need to read some documentation about how to do this in a clean way.


## Overall team

Before everyone starts their work, create blank fragments or activities for all planned tasks and define how they are connected. That way everyone implements their tasks on an existing structure and this leads to less conflicts at the end of the sprint. For example, some people did their layouts as fragments and others as activities, which was not coherent and should be defined beforehand.

We should define dependencies among tasks better. If a dependecy is detected, we should first define interfaces with functions before the actual implementation is done. This way everyone can start working and it will be easier to connect the parts at the end of the sprint. It is also good for testing, as for example a mock database can be created with the same interface.

When doing the sprint planning, we should split tasks into more parts. Because some tasks were complex and took a long time to complete, we could mark almost no task as fully done after the first week. This makes it hard to see the current progress. It would also be good to do more pull request that are associated with smaller tasks, instead of huge pull requests that are complex and take a long time to review. Particularly, we should define tasks that are about connecting the work done by different people, because this actually took a significant amount of time and was not included in our first sprint planning.

## Michael
I implemented the API from TheMovieDB. I thought that it would take me a little bit more time as the API bootcamp. But I forgot that every API call should be provided in an asynchronous code. In addition, the API that I needed to implement is way more complex than the one in the bootcamp. This led to heavy underestimation of the time needed to implement this API. Next Sprint I plan two implement a new API, and this should be faster now all the architecture is ready. 

In addition, I did not complete the task involving Hilt, since I did not find it very useful and seems to take lot's of time to completely understand how it is supposed to work.

## Pierre-Hadrien
This week, I was able to take care of both my tasks. I implemented the authentication page using the bootcamp authentication part, but this time adding tests, which took a very large part of my time this sprint. Also, I created the rating page when adding an item to the profile's collections, allowing users to rate and comment it; tests for this activity where also implemented. 

#Mariem 
I worked on defining the model used to represent different entities in the system (users, collections, media etc...) as well as the database interface and the different methods we can use to interact with it both for data and profile pictures (which are using a realtime database and a google storage one respectively). 

## Stuart
During this sprint I was able to implement the new profile page without to much problem because I used external librabies found on github under Apache License. But it was different for the tests, I still didn't find a way to test the profile picture picker and my last PR didn't pass Cirrus CI for an unknown reason. And I also made the link between the authentification page and new profile page. And I didn't start my other task because it was too much for me.

## Benoit
This sprint I created the search menu that can handle user interaction. What I started working on but wasn t able to complete is to list-display the results for a given search querry. For now the layout was tested with a "local database". The search bar isn't yet linked with firebase user-requesting or an API.
# Sprint 2 Report: 
## (Prepared by: David Fletcher, Halston Raddatz, Trevor Chappell, Alan Bunch)

### Intended Progress

Going into Sprint 2, our project had several key features that we intended to focus on. These were the App Locking functionality, the Fitbit API communication, and implementing User accounts and data storage. These tasks are notably the largest and most time consuming parts of our project.

In regards to the app locking functionality, we intended to have an app locker that would prevent users from opening applications that were not “whitelisted” by the admin user. The app would redirect users to the application if they tried to open a non-whitelisted application. Our app currently accomplishes this, but we stall have to resolve issues with how to handle certain system apps like youtube.. In regards to our fitbit API, the intended progress for the Fitbit API was to have our application communicating with the API. Our application currently sends an authentication request when clicking the refresh button and will return an authorization token. This is done by using the Google custom chrome features. In regards to User accounts and data storage, we sought to have a database or textfile to hold variables (step goals, names, et cetera) and the ability to log in to different users. 

### Progress Reflection

Overall our project has made significant progress coming from Sprint 1. We are on track to integrating the most complex part of our application, the API communication, and have already had success integrating the second most complex part of our application, the App locker. On the other hand, it is unclear at this time how much of our existing work will need to be adjusted to accommodate the upcoming integration of the API communication and User accounts. It is likely that we will spend a significant amount of time simply remodeling our code to work with these features. 

Our usage of Issues has improved from Sprint 1, likely due to a combination of now having experience with judging time complexity of tasks as well as learning that “done” on Zenhub does not actually mean “done” until you close the issue. Additionally we have learned to split up our work into more sub tasks for our epics to better visualize the work we need to accomplish for each.

Communication has improved in the last week, but for most of the sprint it remained relatively the same as last sprint (poor). As a group we have started to use Slack and hope this will improve turnaround time for messaging.

Our sponsor has been very easy to deal with and even though he is not a dev himself he does not have unreasonable expectations for work and, if anything, has encouraged us to explore our own ideas for what would be interesting or fun to code

### Problems Encountered

Similar to sprint 1, communication was the primary issue with our project this sprint. We are busy college students and it is expected to not be able to reply to some messages, but this should have been improved at this point. We have started using Slack after not using it for the entire year, and have already been experiencing improvements but unfortunately it was too little too late to praise for this sprint. If this week has been an indication, perhaps next sprint this will not be an issue.
On the application front, we had expected to be able to integrate the API communication this sprint, but progress was hindered with the Fitbit API due to inexperience with Android and the libraries used for authentication and making requests. More could have been done with a prior knowledge in Android development. 

There was a learning curve with implementing the authentication into the application. Initially, any call to the Fitbit API would return a 403 Forbidden error message. Eventually this was resolved. Additionally, the requirement that WebView is restricted from Fitbit required that we learn Google custom chrome tabs or opening the default browser for authentication. 

The whitelist functionality of the app locking function was made twice by two different people in our group, largely due to lack of communication, but it is unclear if this is a problem at this time as sometimes it's beneficial to have multiple options when going forward. For now we are not using a database but with the addition of the User account function this may change.

In the same respect, the ambiguity of what is considered “done” when talking about functionality is hard to decipher. We have made great strides toward the completion of several of a lot of functions in our project, but going forward it is obvious that while they may “work” they do not work as well as they could and will require more time later on. While not inherently an issue that we encountered, this is something that has caused our work load to be slightly hard to track. For example, our app locking function works but may be unstable if the OS forces the service down. To further improve it we may need to change the way locker service communicates with our activities and stores data, moving more to files or a database.

### Projected Progress

Going from sprint 2 to sprint 3, we can focus more on the smaller features that we have been putting aside while focusing on the large ones. We have had success in implementing most of the features of the applock and whitelist, and going into sprint 3 we only have to add minor features and improvements to it. For example, our Applocker works and has a timer but the timer does not currently only expire from using blocked apps only, like our sponsor envisioned. Also the locker can not pull information from different users. While most of the features have been implemented, improving the manner it operates and its reliability is incredibly important to the usability of the project. Additionally, we have had 2 sprints worth of research into the API communication and are confident that it can be done and also confident that it can be done in our application soon. Along with these large functions we are going to completely bugcheck our existing work. During sprint 1 and 2 there was little effort given in this respect - as long as it did not crash it was deemed worthy enough to pass for now. This will no longer fly in sprint 3 as it is our final sprint, and we have to make it as safe as possible for those who will use it outside of the safety of an emulator.

### Conclusion

All of our group members are happy to have received this project from our sponsor. We as a group are pleased with our sponsors communication with us. The project is is moving forward but regrettably suffering from the unfriendliness of Fitbits API. As developers we know that this is just something that happens and not something that could have been planned for - no one could have known the difficulties of an API that they’ve never used before. Following sprint 2 we have a marginally usable application that can lock applications and displays an aesthetically pleasing graph and data. Going into sprint 3 we can begin honing in on the gaps in our existing functions rather than creating more like we have been doing for the past 2 sprints. As this is our final sprint we are going to do do our best to make a usable application that will fulfill our sponsors requests.



















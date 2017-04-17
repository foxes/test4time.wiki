# Sprint 3 Report: (Prepared by: David Fletcher, Halston Raddatz, Trevor Chappell, Alan Bunch)

### Intended Progress

Going into Sprint 3, our project only had several key features left to implement. Ultimately, most of our work was to be done improving existing features or integrating previously completed, or nearly completed, work into our main application. These were improvements to the App Locking functionality, the Fitbit API communication, and implementing User accounts or some form of data storage. These tasks are notably the largest and most time consuming parts of our project.

In regards to the app locking functionality, our application coming from Sprint 2 suffered from several bugs due to poor logic in the code. Our sprint 3 goal was to iron out these bugs and make the applocker as unbeatable and as reliable as possible. In regards to the API communication, coming from sprint 2 our application had a separate branch which could send an authentication request when clicking the refresh button and return an authorization token. Our goal for sprint 3 was implementing the rest of the methodology to then use that token to send requests to fitbits server and receive responses that we could use to track the user's steps.  

### Progress Reflection

Overall our project has made significant progress coming from Sprint 2. We have had success implementing the most important part of our application, the API communication. In sprint 2 we had success implementing the second most important part of our application, the App locker, and in this sprint we simply built upon that by fixing various bugs and making the whitelist more user friendly with warning messages and a better selection of apps that can be chosen. For user data storage we opted to make the application support only one user so that we could focus our user experience the best. We did this using android's Shared Preference functions,  a feature that uses a type of hard storage so that we could save and return variables if the app is killed or crashes. In addition to this we added additional features for users such as the ability to choose the color of their graph and added a color picker menu for them to choose from one of the 8 default colors. There are also now warning messages when a user tries to block a system application, as well as default selections so that users users do not need to manually select or default every time. All of these settings and variables now save and return on close of the application using the shared preference functionality.

### Problems Encountered

The largest issues with this sprint were unrelated to the class itself and more related to the workload of other classes picking up. As a group this was definitely the lightest workload sprint that we’ve had due to simply having less time to work on the project than previous sprints, but thankfully we did not make plans to integrate any insanely complex new features. As previously stated our work this sprint was primarily working and improving on things that were close to done or already done from previous sprints. This meant that our hard work on previous sprints paid off completely for us. 

To be more specific in the problems encountered, we had issues choosing which data storage method to implement. We had previous work done toward implementing user accounts, but due to time constraints and overall uncertainty in whether it would even be useful we decided to opt out of building a somewhat functional application that could be used by multiple users in exchange for build a very functional application to be used be one user. In the same vein, we decided to use android's Shared Preference functions for variable storage instead of spending a lot of time implementing a database via sqlite or otherwise. On the API front, the API communication integration is not as complete as it could be, but it is functional for one user. Going forward it will need significant user experience improvements.

Communication was much the same as last sprint, but with less complex tasks to complete it was less of an issue. Our group has benefited a lot from switching to slack over using email threads, but the communication only seems to start once the deadline for the sprint starts to dwindle down. 

### Conclusion

Coming out of sprint 3, our project is very nearly complete. If we look back at our goals for sprint 1, we listed the big tasks of this project to be: data storage, applocking, and API communication. We have completed all of these in at least a functional level. Everything could be improved upon, but we have a very large portion of our work going forward that we can use to show the success of our concept. Our sponsor has indicated that he is happy with design choices that we have made and is happy with the progress that we have made. We are very confident that we will have a very good showing at the project events.



















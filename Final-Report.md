https://docs.google.com/document/d/10VNfqVtgiAhSEW_mAZZDhmhYWUVPrMOART_6x94n13k/edit


















### Team Test4Time

CIS 467

4/24/2017

Dr. Robert Adams

Halston Raddatz

David Fletcher

Alan Bunch

Trevor Chappell

### Abstract
America's kids are more inactive than ever. Handheld devices such as phones and tablets are becoming more and more accessible to children. These devices grant children access to a never-ending supply of games, media, and social networking which become massive time sinks of inactivity. Test4Time seeks to combat this with an android application that allows parents to set fitness goals that the child must complete in order to access their favorite applications. 

### Introduction
According to the World Health Organization, approximately 3.2 million deaths each year are attributed to insufficient physical activity. In an article titled “Physical Inactivity: A Global Public Health Problem”, the organization found over 31% of adults and 35% of children to not be sufficiently active. The organization found these numbers to correlate with a “failure to participation in physical activity during leisure time and an increase in sedentary behaviour during occupational and domestic activities” (http://www.who.int/dietphysicalactivity/factsheet_inactivity/en/).  Test4Time seeks to combat this by making users get up and move. Test4Time is an Ada, Michigan based company founded by entrepreneur Tim Smock. Through the direction and guidance of Test4Time, our team has created an Android based application to assist in battling the widespread issue of inactivity. Using the proprietary API provided by Fitbit, our application allows users the ability to lock specific applications until fitness goals are met. The expected use case for our application is adults with children. The adult first chooses which applications to lock, and then sets a step goal for the child to complete before confirming to start the lock. Once the lock has started, the child will not be able to access any of the locked applications without immediately being redirected back to our application. Children, wearing any chosen fitbit branded fitness tracker, must gather enough steps to reach their parent allotted step requirement, and once they are successful the lock will disengage and they may use all of their applications. At any time the parent can temporarily or permanently stop the lock. Our application puts control in the parents hands to ensure that their child is receiving some level of activity.

### Body
Upon starting the application for the first time, our application requests special permissions. These permissions are necessary for the locking mechanism that our application uses. This mechanism will be discussed further in detail later in the report. Our application first checks if permissions are already granted, and if they are not it opens a new fragment which will first explain to users why these permissions are necessary and then a button that opens Android’s application permission settings page directly. The reason that we employ this methodology is because our average user is assumed to not be a developer/power user and may be afraid of turning on a feature like this, so we make attempts to qualm any fear using this fragment as well as making it as easy as possible to turn on. The user only needs to activate this once, even if the app is force closed. As long as the app is not uninstalled they will never need to activate it again.

Once permission are granted to our application, users arrive at the our main activity. Because this is the screen that users will see for the majority of their usage of our application, we made attempts to keep it as modern and aesthetically pleasing as possible. We were able to allot all of the primary features of our application their own buttons with icons that we felt represented their function. This helped keep our interface minimal as well as looking uncrowded. Our interface was inspired by Google’s Material design guidelines. The majority of our interface is used by a circular progress bar - inspired by the circular timer that is used in android lollipop and above. Our circular progress bar is a subclass of android.view.View, and has many functions that can be used to control the color, stroke width, max, min, and current progress of bars. 

In the right corner of our application’s main activity is a white hamburger icon. This icon functions as the settings pane for our application, as well as being the first step for a user to start using our application. The user is prompted to with options “Connect fitbit”, “Allowed Apps”, and “Color”. Our application uses a color selecting library imported from org.xdty.preference:color-picker:0.0.4 which allows us to easily create a color selection dialog, which we can then set the color of our progress bar with. This allows users to change the color of their progress bar to any given color, in a user friendly and easy way. 

In order for our application to get user information from Fitbit’s proprietary API, we must first get their user token in order to begin making Json pulls. Without a valid token, we will simply receive 401 errors until a valid one is supplied. To do this, users select “Connect fitbit” which opens a custom chrome tab that leads to our application's authentication page. Our application is registered on Fitbit’s web portal, so we can simply direct users using the URL supplied and then redirect the token (encased in the entire URL) back to an activity in our application using a callback in our manifest. Our application receives the callback in an activity, AccessTokenReceiver, which first receives the entire string of the url and then parses out the token. It then appends “Bearer” to the beginning of the key. This key is necessary to make Fitbit API requests, and will be refreshed every time the user logs into their Fitbit account while using our application. 

When “Allowed Apps” is selected, a list of all applications on the phone is generated using a white_list_list_view layout which is then populated with white_list_item layout in the same number as all of the applications on the device by creating the array  ArrayList<PackageObj> packageListTemp = dataAdapter.packageList and iterating through them numerically with packageListTemp.get(i).
For safety, many system applications are automatically allowed and unable to be “locked” by the parent user. Parents select the applications that they want to allow using checkboxes. Once all of the desired applications are checked, the user selects the button “Finish Selecting Allowed Apps” which saves these selections in a formatted text file on the device. This means that upon restart of the phone and the device, the selections are preserved.

Once all settings are complete, a lock can be set. Users set a lock by selecting the “lock” icon at the top of the application. The application uses AlertDialog boxes with custom layouts. A pin is required to use the lock function - a pin that is assumed to only be known by the parent or “admin”. Toast alerts are generated with messages indicating whether the pin was successful or unsuccessful. Once a valid pin is supplied, an additional AlertDialog box is generated which requests a step requirement. This will be the step goal that the user must reach to use their applications. Once the step goal is entered, the interface updates presenting the step goal in the middle of the screen. A locking service is started in the background, operating on its own thread. This locking service will constantly check if the currently active application is in the text file of whitelisted applications using the Android function getForegroundApp(). If the application is not in the whitelist, it will redirect the user to our application's main activity. The lock service thread makes this check every two seconds, making using a locked application almost impossible. Additionally, the service automatically restarts the application if it is manually killed - including if the phone is restarted. 

The bottoms to the left and right of the “lock” icon simply manipulate the lock service to accomplish different things. The button on the left with the “timer” icon, after requesting and receiving a valid pin, will expand an additional AlertDialog that requests a number of minutes for the lock to be disabled. The usecase for this function is parents that want to allow their children X amount of time, for example if they need to use Chrome for their homework, and after that time completes the lock will automatically restart. This function works by simultaneously halting the thread that contains the locking service, and then starting an AlarmManager which will notify users every 1 minute (adjustable) as the time decreases. Once the time reaches 0, the AlarmManager will stop sending notifications and also restart the lock. We chose to use the AlarmManager to accomplish this to avoid manually creating an additional service thread just to keep time. AlarmManager will continue to keep time even if the application is closed.

The “unlock” button on the right, after requesting and receiving a valid pin, will expand an additional AlertDialog that warns the user that entering confirm will permanently disable the locking service until a new one is set. This function simply halts the locking service thread. The expected use case is that if a parent accidently set a lock, set the step requirement too high, or if they need to use the device immediately they can do so by using this function.

The initial step goal appears in a textView located in the center of the circular progress bar. Below this step goal is the percentage of completeness toward the step goal. Users progress toward completion of their goal by accumulating steps on their Fitbit devices, and then syncing their steps to our application. As mentioned earlier in this report, our application receives the user's Fitbit account token once they sign in using our custom chrome tabs. When a lock is set, a baseline of steps is created using an API pull of the connected accounts steps. This is so that the lock can always start at 0 as users progress. The progress is updated using API pulls that are done using  the “refresh” button located on the bottom of the application's main activity interface. Once the user's current steps are higher than the step goal, the locking service thread is stopped. Users can start a new lock or update the step requirement at any time using the “lock” button.Through the creation of this application our group has garnered significant growth in working with APIs and working with non-standard android libraries. Looking back at our time at Grand Valley, our group has noted that not a single required Computer Science course has spent a respectable amount of time discussing proper API implementations or how best to use non-standard libraries. We understand that this may be because it is better to learn how to do something from scratch, but during large projects it seems like it would be unreasonable to “recreate the wheel” so to speak if a library already exists to do what we need. In the same respect, there should be more discussion on topics such as how to understand programming licenses to know when it is ok and when it is not ok to use 3rd party libraries in real world practice. 

### Ethical Considerations


## 3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose.

To our sponsor, this project was more of a question of what could be done as opposed to a specific request of what he wanted to be done. Aside from the ability to lock applications, many of the requirements and requests were very static and could change at any time. In the recent meetings we had to turn our sponsor away from ideas that were simply undoable in the time remaining on the project. We believe that we did well in choosing achievable goals during our original conception and mockups of the application, and we accomplished these goals.

## 3.05. Ensure an appropriate method is used for any project on which they work or propose to work.

Because of the scale of this project, our team utilized Git for source management as well as the Zenhub app for project management. 

## 3.07. Strive to fully understand the specifications for software on which they work.

A significant portion of project was working in fields that none of our team had worked in before. These included API integration and Operating System level service manipulation. Significant time was spent ensuring that we understood every function that we used and how they impacted the device that they were being used on.

## 3.11. Ensure adequate documentation, including significant problems discovered and solutions adopted, for any project on which they work.

Code was documented as was necessary, and adequate discussion was hosted on messaging services (Slack, email threads, et cetera). Additionally, some members kept an active journal on Github listing issues and solutions


## 3.14. Maintain the integrity of data, being sensitive to outdated or flawed occurrences.

In order to make requests to the Fitbit proprietary API, our application must have a token created using the user's Fitbit account. Our application preserves users personal detail by not ever touching this information directly. We use https over Android’s Custom Chrome Tabs to ensure secure authentication of user information. Our application only receives the callback url for the user's account.

## 6.05. Not promote their own interest at the expense of the profession, client or employer.

During Project Day, various adults and teachers were telling us about many ideas that they had for monetization of the app. We had to remind them that the application was not ours to monetize, and that it was a sponsored project.

## 6.08. Take responsibility for detecting, correcting, and reporting errors in software and associated documents on which they work.

When an issue is discovered, our team made adequate attempts in reporting the issue to other members using messaging services. Once the issue is tracked down to a specific section of code the original writer of that section would make attempts to first explain their logic in writing it, their goals, and then try to resolve the issue. If a user needs assistance correcting issues, they must indicate as such or else no one would know.


## 7.04. Review the work of others in an objective, candid, and properly-documented way.

All merges (whether manual or automatic using Git) were extensively tested before being added. Comments were added in our github portal or on messaging services, and care was taken in making sure that all work was being attributed correctly.


### Teamwork Reflection

For this project our team has found it hard to quantify our experiences as a team. We have had instances of great cooperation that have created successful parts of the program, as well as cases of frustration caused by bad schedules and complex feature requests. As a team we have learned that learning how to properly use Git will be an extremely important part of our future as developers, software engineers, and programmers in general. It is absolutely crucial to keep track of all the work that is being done, especially if it affects something that someone else is doing. This is something that our team had learned halfway into Sprint 2, and is the reason why we began using Slack much more heavily than we were previously. Our team, overall, accomplished what we originally set up to do.

### Conclusions

With the conclusion of this project and the completion of the application, we have compiled several notable difficulties that we experienced through development of the project. The first of which is that only one of the members of our team had any experience with Android development prior to the project. Originally our sponsor expressed interest in having an application for either Android or iOS, which in retrospect would have been completely undoable given the complexity of learning Android alone. Additionally, our team had no experience using APIs and no relevant experience with how services were handled on the operating system level in Android. Because Android is technically *nux we assumed that there would be some amount of crossover, but this was not really the case. These being the largest parts of our application we were at a severe disadvantage compared to other groups whom had significant experience in the technology that they would use for their projects. Because of this knowledge drought, managing of the work was absolutely crucial in our development. No single member could be expected to learn everything related to our application in a short period of time. Instead, we split the work individually and then regrouped once we had a reasonable understanding of what our specific task would require and how to best take it on. In this same respect, version control using Git was crucial - as 4 people can not work on the same thing at the same thing. We all operated on our branches and when we found success we would make attempts to merge with the “master”.  

While building our application there were several things that we wish Grand Valley’s Computer Science classes  would have discussed more. The first was previously referenced, and is Git/ Git source control. Although a lot of students used Git on their own during their time at Grand Valley, CIS 467 was the only class in our memory that specifically made us work with Git. Git is something that should be taught as early as possible, even in CIS 163 if possible. If in-class time constraints are an issue they should at least assign something similar to the “github bootcamp” that we completed in this course. The next topic is is 3rd party libraries. Many tasks that would take a lot of time to do well, can be completed with 3rd party libraries. No course in our memory directly encouraged the use of 3rd party libraries. We can see the arguments for both sides of this, but overall we believe that once a student has proven to understand the concept they should be encouraged to employ third party libraries as this is most likely what will happen during future employment ventures. No one wants to “recreate the wheel”, and there should instead be discussion on topics such as how to properly decipher programming licenses for 3rd party libraries. And our last recommendation is discussion on APIs implementation. This may be hard to accomplish as all APIs are different, but as a team we feel that there is not adequate discussion on how to find and read documentation of APIs. All of these things can be improved significantly with minor changes in the curriculum. 

As previously stated in this report, our application was created to prove what could be done within Android toward the goals of our sponsor. This means that it can ultimately be improved or repurposed later. Our sponsor has expressed interest in creating his own fitness tracking band, which would mean removal of the Fitbit API from the application completely. Our sponsor has expressed interest in hosting a server that could be used to send emails to registered users about the progress of their children, and for security such as a “forgot your password” feature.  The server could also be used as a way to notify parents if the app was uninstalled too. Because of the modularity of our applications features, all of these features and more could be added in the future given adequate development time.






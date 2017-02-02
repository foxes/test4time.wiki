## Test4Time android application Feasibility Study
### Software Languages
* Java 1.8
  * Developing android application, to be imported using Gradle

### Frameworks/Libraries
* Android (4.4 - 7.0.1)

  * Application will developed for Android devices that are using software versions 4.4 (KitKat) to 7.0.1 (Nougat)
* Fitbit API (JSON)

  * Application will use Fitbit's proprietary API for many of its features
* Jackson (JSON Parser)

  * Used to access and manipulate data from Fitbit's proprietary API

### Rationale for approach
* Android structure
  * iOS is extremely locked down in comparison to Android. Our app will be able to lock out specific applications - a function that, as far as we can tell, is extremely complicated or even impossible on iOS
* Accessibility of development in Android
  * The process for creating an application in iOS requires development to take place with direct access to Apple products. Additionally, Apple requires a much more rigorous development application than Google.
* Knowledge of language
  * Our team has little to no experience with iOS development. Alternatively, our group has significant experience with Java. This made the decision to go the Android route very simple.
* Fitbit's popularity & API
  * Fitbit, at the time of the creation of this document, has the largest marketshare of any fitness tracker. This means that they are the safest choice for the focus of our application. Additionally, their API is moderately easy to access - only requiring a developer account that can be made and verified relatively quickly. 

### Feature Requirements
* "Admin"/Parent menu
  * Parent/guardian has to be able to set the step requirement for their child, we will incorporate menu that will appear
    when you swipe down on the phone (with the app open) and uses a passcode to access a parental menu that can be used to add, alter, remove, or temporarily ignore the step requirement. 
* App locking
  * For now we plan to launch a background service that has a list of apps to block, where the service will launch our app as soon as it detects an app from that list has been launched. However, if the user has completed the required number of steps apps will not be blocked.
* Step requirement
  * Using Fitbit's proprietary API, we will sync steps allotted from the users fitness band. They will be displayed in the app and once the Admin-set step requirement is reached, the app locking function of the app will disengage and allow the user access to the previously locked applications.
* Functional UI
  * Interface will be attractive and functional at all resolutions, on varying devices, incorporating design elements
from Google's material guidelines (https://material.io/guidelines/).

### Code Repository Organization
* Create new Issues for feature discussion, feature implementation, enhancements, or bugs
* Each issue should be made into its own branch if it would require more than 1 significant commit (and commits should be small and focused). This way we can more easily detect and manage merge conflicts
* Code reviews by every other member of the repository; comment directly on pull requests, cite lines, etc. when a pull request is submitted
* Discuss with all members before merging pull requests
* Collaborators should comment on issues directly for discussion related to the issue, but also added to the Github issue when a final decision/suggestion/whatever has been reached, so that the communication is visibly tied to the code

### Database Information
* There should be no database required. The data is stored on the Fitbit servers and synced with our application.

### System Organization
* The Fitbit will sync its data with the Fitbit server. The Test4Time application will communicate with the Fitbit Server to retrieve and process the data.

### Requirements/Solutions

### Division of Labor
* David Fletcher:
  * Implements service that retrieves data from the Fitbit Server to the application using the Fitbit API 
  * Uses Jackson API to parse the retrieved JSON data from the Fitbit Servers.
* Halston Raddatz:
  * Working with design and construction of User Interface 
  * Working with admin panel
* Alan Bunch:
  * Working on implement background service to block apps.
  * Working on UI.
  * Other features on the android side.
* Trevor Chappell:
  * Design built in step counter.
  * Contribute to backend data management. (storing separate accounts and associated date including step count and time earned)

### Team Work Policies
* Meet with sponsor at least once every two weeks
* Keep GitHub journals updated
* Maintain communication with other team members
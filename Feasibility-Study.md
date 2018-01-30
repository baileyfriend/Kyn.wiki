# Kyn Team
***

#####  Amanda Malaric, Bailey Freund, James Corey, and Jeffery Kawasaki
# Overview
Kyn is a family oriented, mobile platform designed to facilitate in the communication between members of an extended family. Kyn will house a shared calendar feature that will integrate the calendars of all of the associated family members and will generate notifications if the children are assigned to an event but there is no caretaker assigned to retrieve the child. We will provide an in house messaging application complete with a chatbot that will extract relevant information from messages to ease communication processes.

***
# Languages
The languages we will be using are Dart, Flutter, and Nodejs for app construction on iOS and Android. Flutter is a new mobile app construction SDK. Dart is an application language heavily used by Google for large apps. Nodejs will be implemented for cloud functions and is a cross-platform JavaScript run-time environment for executing JavaScript code server-side. 
***


# Frameworks, Libraries, and API's
The frameworks, libraries, and API’s that will be used are:
* Flutter SDK
* Cloud Firestore API
  * Cloud Firestore is a flexible, scalable database for mobile, web, and server development from Firebase and Google Cloud Platform.
* Firebase Authentication API
  * Firebase Authentication provides backend services, easy-to-use SDKs, and ready-made UI libraries to authenticate users to your app.
* Firebase Cloud Messaging (FCM) API
  * Flutter plugin for Firebase Cloud Messaging, a cross-platform messaging solution that lets you reliably deliver messages on Android and iOS.
* Google Cloud function
  * Event triggering (emergency button pressed and more)
  * Lets you build and host applications and websites, store data, and analyze data on Google's scalable infrastructure.
* Google API
  * Calendar 
  * Google Calendar API to find and view public calendar events. If you're authorized, you can also access and modify private calendars and events on those calendars.
* Android and iOS SDK and API (if native is necessary)
***

# Code Repository Organization
Our repository will be organized using three branches; development, testing, and production. Each person opens up there own branch from development when adding a new part. That branch gets approved for testing and then we test it out on a select group of people. Production is self explanatory. 
***

# Preliminary Database Structure
Google Firestore will be used for any and all database needs.
>Family (familyId, name, familyMembers)
>>The Family table has attributes about the family such as family name and a list of the family members. 

>familyMembers(profileId, name, role, DOB, age(calculated) )
>>Each family member will have an entry in the familyMembers table which will list information about the familyMember. Each family member will have permissions and a profile attached to them.

>Permissions(profileId, role, sendCash, addRemoveMembers)
>>The permissions table specifies the role of the person (parent, child, caretaker), allows that person to send cash to another person, and the ability to remove members from the family profile.

>Profile(profileId, allergies, medCondition, medication, bedTime, emergencyNotification)
>>The Profile table will be a subtable of family member. Each family member will have a profile which will list important information for the family member.

>Medication(time, instructions, dose)
>>The Medication table has the medications a member of the family may be taking. This table covers the time at which the medication should be administered, the instructions for administration, and the dose.

>Calendar(timeStamp, details, assignedParent, assignedChild)
>>The Calendar table has the date and time within the timeStamp, details about the event, the parent assigned and child assigned to said event.

>Resources(name, phoneNumber, address, url, location, type)
>>This table would list resources for family members and/or caretakers to use if needed. It would list the name of the resource, the phoneNumber, address, url, location, and type of the resource (if applicable).
***

# System Organization
The system is a mobile app (iOS and Android) which communicates with a cloud back-end serviced by the Google Cloud Platform.
The system is a mobile app (iOS and Android) which communicates with a cloud back-end serviced by the Google Cloud Platform. Each app will also trigger a Google Cloud Function when the ‘emergency’ button is pressed. 

<a href="https://imgbb.com/"><img src="https://image.ibb.co/dAxnOm/Screen_Shot_2018_01_29_at_9_05_00_PM.png" alt="Screen_Shot_2018_01_29_at_9_05_00_PM" border="0"></a><br />
***

# Development
Each team member will be working primarily remotely except when we meet as a group. When we meet as a group we will meet in the computer architecture lab or elsewhere as decided by the team prior to meeting. 
We will be using IntelliJ for Flutter development, XCode for iOS, Android Studio, MacOS, and Windows to develop the application. 
***

# Non-Trivial Requirements 
The big non-trivial requirement will be interfacing with other applications to import features such as the calendar, messaging platforms, and a payment applications.

<a href="https://ibb.co/g3JxpR"><img src="https://image.ibb.co/iVuFb6/calendar.png" alt="calendar" border="0"></a>
<a href="https://ibb.co/figxOm"><img src="https://image.ibb.co/dJoNpR/Home.png" alt="Home" border="0"></a>
<a href="https://ibb.co/cnDBim"><img src="https://image.ibb.co/dSXhpR/messaging.png" alt="messaging" border="0"></a>
<a href="https://ibb.co/kfSAb6"><img src="https://image.ibb.co/hiz1im/RealHome.png" alt="RealHome" border="0"></a>
***

# Division of Labor
Division of tasks will occur as tasks continue to become available. Each team member will attempt to build pieces of the app as we get to them. Each team member is willing to work on every part of the app. 
* Bailey has experience in back end design and cloud architecture design, so he can perform that work.
* Amanda has an interest in working in the cloud.
* Jeff is interested in working on front end design and implementation.
* James would like to work on all parts of the app. 
***

# Sprint's
## Sprint 1
* Create basic database
* Create basic front end to interface with rudimentary backend
* Calendar interfacing
  * Include multiple user scheduling
  * Notifications for items with no assigned caretaker
* UX design
  * Create early prototypes
  * User testing 
  * Revise prototypes based on user feedback

## Sprint 2
* Messaging interface
* UX design
  * High fidelity prototypes
  * User testing part 2
  * Make revisions

## Sprint 3
* Chatbot to pull important information out of the messenger
* UX design
  * More user testing with current production of application
***

# Work Policies
The source code repository will be a shared resource. Each user will create their own branch when working on a new issue/story/task. Upon completing the branch, he or she will resolve all merge conflicts and submit a Pull Request with all other team members as reviewers. Upon accepting and merging the change into the dev branch.
After the pull request is merged, the team will download the app to their phone which we will use to plan all team meetings. This will be a first level testing. After the changes are verified to work (or fixed) they will be merged into the ‘test’ branch which will be deployed to our group of testing users. After the changes are verified to be function. After this is verified to work, the changes will be merged into the ‘prd’ branch which will be pushed to the Play Store and the App Store. 




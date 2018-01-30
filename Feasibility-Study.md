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


***
# Non-Trivial Requirements 
The big non-trivial requirement will be interfacing with other applications to import features such as the calendar, messaging platforms, and a payment applications.

<a href="https://ibb.co/g3JxpR"><img src="https://image.ibb.co/iVuFb6/calendar.png" alt="calendar" border="0"></a>
<a href="https://ibb.co/figxOm"><img src="https://image.ibb.co/dJoNpR/Home.png" alt="Home" border="0"></a>
<a href="https://ibb.co/cnDBim"><img src="https://image.ibb.co/dSXhpR/messaging.png" alt="messaging" border="0"></a>
<a href="https://ibb.co/kfSAb6"><img src="https://image.ibb.co/hiz1im/RealHome.png" alt="RealHome" border="0"></a>
# Sprint 2
# Introduction 
***
Our Group, Kyn, was tasked with developing an app that is the ultimate application for family communication and scheduling for CIS 467 - CS Capstone at Grand Valley Sate University (GVSU). 

## Product Description
Kyn will house a shared calendar feature that will integrate the calendars of all of the associated family members and will generate notifications if the children are assigned to an event but there is no caretaker assigned to retrieve the child. We will provide an in house messaging application complete with a chatbot that will extract relevant information from messages to ease communication processes. The app will also serve as an information center for parents, caretakers, and children alike. The app will also have an emergency notification system to notify caretakers when a child presses the button. 

## Developers
Amanda Malaric (Back-end iOS/android)
Bailey Freund (Back-end iOS/android)
James Cory (Front-end iOS/android)
Jeffery Kawaski (Front-end iOS/android)


In this report, we describe the intended progress, progress reflection, and problems encountered in Sprint 2 and the projected progress for Spring 3.
# Intended Progress
## Database
One of the main goals of Sprint 1 was to create a basic database to store our google logins and keep track of user credentials. This would be done using Firebase and the Firebase Authentication API.

## Front End
The objective for the front end development was to get a log in screen for google login to work on both iOS and android phone simulations and on actual devices.

## Calendar interfacing
After the front end and back end were developed and could communicate effectively, we would turn our focus to adding the attribute of a calendar. This calendar would show any events any family member had on a given day. Each family member could access the calendar but only parents and other allowed users could edit it.

## Multiple user scheduling
As mentioned above in the calendar section, we would want the ability of multiple Kyn users to interface and schedule with the calendar. This would be done by giving said user a given permission status in order to edit, say a parent could edit but not a child of a certain age.

## Notifications
Pop up notifications would be given to the parents or caretaker when a calendar item has no assigned caretaker associated with the event.

## UX design
Our UX design, which was already partially established, would need pages added for the calendar, messaging, and any other design decisions along the way. This acts as a TODO list if you will.
***

# Progress Reflection
## Database
The progress for the database was rocky. It seems that the learning curve for firebase was steep and caught many of us off guard. However, we did manage to get the Google-SignIn working in the end and authenticated several users. 
<a href="https://ibb.co/fitBXc"><img src="https://preview.ibb.co/c8ZwyH/database.png" alt="database" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>how to upload pic</a><br />

**partially accomplished**

### Lesson Learned
Read more documentation and see if a database software is for you and then correctly integrate if so.

## Front End
The progress for the front end development was fairly simple and straight forward. The front end development team had an easy time adding buttons and features for the application.

<a href="https://ibb.co/ehfivx"><img src="https://image.ibb.co/kWck8H/Screen_Shot_2018_02_19_at_9_31_33_PM.png" alt="Screen_Shot_2018_02_19_at_9_31_33_PM" border="0"></a><br />

<a href="https://ibb.co/kHgRyH"><img src="https://image.ibb.co/nL9qQx/android.png" alt="android" border="0"></a><br />


**partially accomplished**

### Lesson Learned
Start more tutorials on how to correctly use the front end tool.

## Calendar interfacing
The Calendar interface was not added in this sprint. This is a key part and will be pushed back into the following weeks. There was a lot of time spent on working with firebase that held up this portion of the sprint.

**not accomplished**

### Lesson Learned
Start sooner and address a problem faster (like with FireBase).

## Multiple user scheduling
Again, because the calendar was not implemented, the scheduling calendar feature could not be added.

**not accomplished**

### Lesson Learned
Again, start things sooner and troubleshoot better with FireBase.

## Notifications
Notifications were not added. The notifications were seen as least important in this sprint and there was not time to get to them.

**not accomplished**

### Lesson Learned
Don't bite off more than you can chew.

## UX design
<a href="https://ibb.co/g3JxpR"><img src="https://image.ibb.co/iVuFb6/calendar.png" alt="calendar" border="0"></a>
<a href="https://ibb.co/figxOm"><img src="https://image.ibb.co/dJoNpR/Home.png" alt="Home" border="0"></a>
<a href="https://ibb.co/cnDBim"><img src="https://image.ibb.co/dSXhpR/messaging.png" alt="messaging" border="0"></a>
<a href="https://ibb.co/kfSAb6"><img src="https://image.ibb.co/hiz1im/RealHome.png" alt="RealHome" border="0"></a>

**accomplished**

### Lesson Learned
Always use software you know (like what was done here) to create UX designs.

***

# Problems Encountered
## FireBase
FireBase was the most time consuming variable of this sprint. A functioning backend was needed, but not achieved. The issue with firebase was actually running it with the project. One group member managed to get this working and the other members are trying to see where they went wrong. This will be a process to find our "bug" so to speak.

### Overcoming Problem
This problem will be overcome by reading more about the workings of FireBase and collaborating with the group member that has database working. Another way to overcome the issue is to run "git diff" on his branch of code to ours to see any differences.

## Flutter
Flutter was needed for iOS development. Because only two people in the group had Xcode, the process of setting up and apple ID and getting Xcode downloaded took the longest. Each member struggled in their own way, but eventually everyone got their Flutter up and running.

### Overcoming Problem
To overcome the problem, Bailey and Amanda joined forced on multiple nights to get Flutter working and pushed the code to Git for the rest of the users.
***

# Projected Progress
Nothing in sprint 2 will have to be pushed back, because of the progress and close completion of the majority of sprint 1's objectives. 
***

# Update of Burn Down Chart
<a href="https://ibb.co/funVax"><img src="https://preview.ibb.co/gZ61hc/Screen_Shot_2018_02_19_at_9_43_59_PM.png" alt="Screen_Shot_2018_02_19_at_9_43_59_PM" border="0"></a>

***
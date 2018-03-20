# Sprint 2
# Introduction 
***
Our Group, Kyn, was tasked with developing an app that is the ultimate application for family communication and scheduling for CIS 467 - CS Capstone at Grand Valley Sate University (GVSU). 

## Product Description
Kyn will house a shared calendar feature that will integrate the calendars of all of the associated family members and will generate notifications if the children are assigned to an event but there is no caretaker assigned to retrieve the child. We will provide an in-house messaging application complete with a chatbot that will extract relevant information from messages to ease communication processes. The app will also serve as an information center for parents, caretakers, and children alike. The app will also have an emergency notification system to notify caretakers when a child presses the button. 

## Developers
Amanda Malaric (Back-end iOS/android)
Bailey Freund (Back-end iOS/android)
James Cory (Front-end iOS/android)
Jeffery Kawaski (Front-end iOS/android)


In this report, we describe the intended progress, progress reflection, and problems encountered in Sprint 2 and the projected progress for Sprint 3.
# Intended Progress
## Calendar Interface
After the front end and back end were developed and could communicate effectively, we would turn our focus to adding the attribute of a calendar. This calendar would show any events any family member had on a given day. Each family member could access the calendar but only parents and other allowed users could edit it.

## Multiple User Scheduling
As mentioned above in the calendar section, we would want the ability of multiple Kyn users to interface and schedule with the calendar. This would be done by giving said user a given permission status in order to edit, say a parent could edit but not a child of a certain age.

## Notifications
Pop up notifications would be given to the parents or caretaker when a calendar item has no assigned caretaker associated with the event.

## Messaging Interface
We wanted to get a simple messaging interface between the family members.

## UX Design
Our UX design, which was already partially established. The previous design was updated and is now more user friendly.
***

# Progress Reflection

## Calendar Interface
The Calendar interface was not added in this sprint. This is a key part and will be pushed back into the following weeks. There was a lot of time spent on working with firebase that held up this portion of the sprint.
We have no way of seeing how to call functions in the API because they are not available and thus no way to display the physical calendar.

**not accomplished**
### Lesson Learned
Looked this up before implementation. The assumption was that google calendar would have a viable google dart integration, someone at google dropped the ball.

## Multiple User Scheduling
Again, because the calendar was not implemented, the scheduling calendar feature could not be added.

**not accomplished**

## Notifications
Notifications were not added. The notifications were seen as least important in this sprint and there was not time to get to them.

**not accomplished**

## Messaging Interface

A simple messaging interface was created allowing for all signed-in users to have access to a public chatroom. The chatroom is integrated with a real-time database and can support the logging and exchange of conversation through text and images.

**accomplished**



## UX Design
**accomplished**

<a href="https://ibb.co/g1UQ2x"><img src="https://image.ibb.co/iT6ipc/signingin.png" alt="signingin" border="0"></a>
<a href="https://ibb.co/j6uEvH"><img src="https://image.ibb.co/gG93pc/family.png" alt="family" border="0"></a>
<a href="https://ibb.co/fWPshx"><img src="https://image.ibb.co/cJVnFH/home.png" alt="home" border="0"></a>
<a href="https://ibb.co/cggG9c"><img src="https://image.ibb.co/fHjEvH/questions.png" alt="questions" border="0"></a>
<a href="https://ibb.co/f25b9c"><img src="https://image.ibb.co/etdw9c/signedout.png" alt="signedout" border="0"></a>
<a href="https://ibb.co/gxsdNx"><img src="https://image.ibb.co/mDD7FH/signedin.png" alt="signedin" border="0"></a>
<a href="https://ibb.co/d4BcFH"><img src="https://image.ibb.co/bG98Nx/rule.png" alt="rule" border="0"></a>
<a href="https://ibb.co/d04W9c"><img src="https://image.ibb.co/cyMpvH/chatroom_Screenshot.jpg" alt="chatroom_Screenshot" border="0"></a>

***

# Other Progress
## Welcome Screen
We implemented a simple welcome screen as shown below.

<a href="https://ibb.co/gxsdNx"><img src="https://image.ibb.co/mDD7FH/signedin.png" alt="signedin" border="0"></a>

## Q&A
We added a question and answer screen so that users can ask and answer questions, forum style.

<a href="https://ibb.co/cggG9c"><img src="https://image.ibb.co/fHjEvH/questions.png" alt="questions" border="0"></a>

## Family Section
This section will show your family members so that eventually you can add or delete at your choosing.

<a href="https://ibb.co/j6uEvH"><img src="https://image.ibb.co/gG93pc/family.png" alt="family" border="0"></a>

## Choose Account
This screen allows the user to choose from a variety of possibly emails (here only one is shown).

<a href="https://ibb.co/g1UQ2x"><img src="https://image.ibb.co/iT6ipc/signingin.png" alt="signingin" border="0"></a>

## Rules Page
The rules page allows parents to add rules for the kids to follow.

<a href="https://ibb.co/d4BcFH"><img src="https://image.ibb.co/bG98Nx/rule.png" alt="rule" border="0"></a>
***

# Problems Encountered
## Calendar Interface
We have no way of seeing how to call functions in the API because they are not available and thus no way to display the physical calendar. James worked heavily on this problem only to come to multiple dead ends and even posted on stack overflow question, which has remained unanswered. This calendar issue cascaded to cause other objectives (multiple user scheduling and notifications) to not be completed.

## Messaging Interface
Although a messaging interface has been created, the overall functionality is far from desired. Opposed to the intended Cloud Firestore implementation, the messaging interface was developed with a real-time database due to greater availability of aiding resources regarding real-time database development. Moving forward, the interface may be transitioned to the anticipated Cloud Firestone database. An additional issue encountered includes Firebase user authentication; as of now, the chatroom is access anonymously by users.

***

# Projected Progress
Calendar and its accompanying notifications will need to be pushed back to sprint 3. 
***

# Update of Burn Down Chart
<a href="https://ibb.co/hWJShx"><img src="https://preview.ibb.co/evFUvH/Screen_Shot_2018_03_19_at_9_04_39_PM.png" alt="Screen_Shot_2018_03_19_at_9_04_39_PM" border="0"></a>

***
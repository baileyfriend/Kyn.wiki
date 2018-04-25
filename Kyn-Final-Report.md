# Abstract
Staying connected with your family in a technological environment can be a challenge. It seems that everyone has their face in a screen at all times, leaving a massive disconnect in the family dynamic. We have proposed a way to use technology productively in the form of a mobile app. Kyn is a family oriented, mobile platform designed to help facilitate communication between members of an extended family. The app will provide a place for families to communicate about familial events, share family photos, ask and answer key questions regarding the family, access emergency contact information and even provide a way for parents to log rules and decisions. Though the app is for all families, it is particularly targeted for non-traditional households with divorced parents, and households with caretakers other than the parents who may have a harder time “staying in the loop”. Meaning that families which may rely on individuals such as babysitters or grandparents to help take care of the children in the family. Kyn provides a platform in which all of the pertinent information about the children can be stored in one centralized location. Kyn aims to bring communication within the family into the twenty first century.

# Introduction
Kyn focuses on engaging the whole family and quickly and easily sharing information between all family members. Once authenticated with Google, the user must join a family. The user can either claim that they are the head of household and set a password for other family members to use, or they can enter the email and password of the existing family’s head of household. Once added to a family, the family member has access to the rest of the features of the app. This includes, chat, pictures, family question and answer, resources, and rules. 

# Kyn
## Sign In
<a href="https://imgbb.com/"><img src="https://image.ibb.co/iNrmOc/1.png" alt="1" border="0"></a>
<a href="https://ibb.co/cvGLic"><img src="https://preview.ibb.co/dL9vGx/2.png" alt="2" border="0"></a>

## Home Page
<a href="https://imgbb.com/"><img src="https://image.ibb.co/kinFGx/3.png" alt="3" border="0"></a>

## The Hub
<a href="https://ibb.co/iXZHUH"><img src="https://preview.ibb.co/dGDpbx/4.png" alt="4" border="0"></a>

## Questions
<a href="https://ibb.co/nFocUH"><img src="https://preview.ibb.co/ic1xUH/5.png" alt="5" border="0"></a>

## Pictures
<a href="https://ibb.co/nkh49H"><img src="https://preview.ibb.co/hrUUbx/6.png" alt="6" border="0"></a>

## Resources 
<a href="https://imgbb.com/"><img src="https://image.ibb.co/kR0rpH/7.png" alt="7" border="0"></a>

## Family
<a href="https://imgbb.com/"><img src="https://image.ibb.co/ezQP9H/8.png" alt="8" border="0"></a>
<a href="https://ibb.co/kOvfic"><img src="https://image.ibb.co/g0ZvGx/9.png" alt="9" border="0"></a>

## Rules
<a href="https://imgbb.com/"><img src="https://image.ibb.co/cnUj9H/10.png" alt="10" border="0"></a>

# Database 
Our Database is a combination of Google Firestore and Google’s Cloud Storage, where Google Firestore is used to store the core of the database and Google’s Cloud Storage is used to store larger dataforms such as images. We chose Google Firestore on the basis of anticipating it was the most efficient design as we watched Youtube tutorials about implementing Flutter and Google Firestore together to create complex applications as simply as possible. Google Firestore makes retrieval and storage of information fairly easy to do after you have gotten the application communicating with the database. We had multiple iterations of our database as we created Kyn, the final model that we decided on was that the email of the head of household would be the key for the family structure, which would contain all of the required information about the family. We decided on the head of household email because it is guaranteed to be unique, since Google does not allow repeat email addresses. It is also easier to get this information from the database when a member of the family who is not head of the household wants to access any of the information inside of Kyn. 

After a number of attempts, we ultimately produced a simple solution to our family-oriented design. There would be two main collections: the Users and the Family. The User collection consists of a number of documents in form of unique emails that act as each user’s form of identification. Within these documents, there are four fields that makeup each User: a display name, an email, the head of the household (also an email), and a unique user ID. Backtracking, the Family collection consists of a number of documents in form of unique emails that are specific to “heads of households”. New users, upon time of login, are required to either join a family by providing an existing “head of household” email and password or to begin a new family by assigning themselves as “head of household” and creating a corresponding password. Users are grouped by their “head of household” field (also known as their family). With that said, there are a list of subcollections each family can view privately (only accessible by fellow family members), they include: Messages, Photos, Questions, Resources, and Rules. Each of these subcollections include documents consisting common fields such as the sender’s display name and the URL applicable to the sender’s profile picture. 

# Technical Growth
## Amanda Malaric
Coming into this project, I realized that my skill set was not going to be all that helpful. I am mostly a computer engineer and less of a computer scientist. My team really helped me learn how to expand my programming horizon and forced me to take on a new language. I did, however, get to teach the group how to use Github and git commands on the command line. Overall, my technical growth was in database structure development, github source control, Dart language, and communication skills.

## Bailey Freund
This project caused me to grow tremendously as a software developer. In the past, I had only done a very small amount of Android development. This project helped me to focus on creating a front-end which matches the back-end code. In addition to having to create a front end - in a language and framework I’d never used before - I had to learn how to access and store data in a back-end I had never used before. Our app uses Firebase as our back end, which I had never worked with before. Because I had never worked with it before, I had to learn a great deal about the somewhat weird way that Cloud Firestore stores data. Instead of normal database entries, it uses its own system of collections and documents, which took some getting used to. All in all, I would say that I have grown quite a lot as a result of this project.

## James Cory
As this project began, I had minimal exposure to working with databases and absolutely no experience with mobile development or the Dart language. So all of the progress made in this application is testament to the technical growth that we as a group made. I also learned entirely how to use GitHub as a source of version control, this project was my first major use of GitHub as a control feature. Also this project was good practice for user experience work, since the application had to be both functional and beautiful.

## Jeffrey Kawaski
In its entirety, this project has pushed me to grow in a way that no project has done before. When beginning, I had little, or no, experience when it came to a large majority of the technical requirements the app would consist of. I had no history with the Flutter SDK or the Dart language, no formal history working with databases, and only a brief amount of time spent developing mobile applications-- these are all skills that have dramatically improved over the course of the semester in ways that I am quite proud of. After battling vigorous learning curves throughout the duration of the project, I am much more confident in my overall ability as a developer as areas reflecting, both, front-end and back-end development have been exposed to a significant degree of technical growth.

# Software Engineering Code of Ethics and Professional Practice Reflection
## 1.2 Avoid harm to others.:
We wanted to create an application that would be beneficial to people, with that in mind we strove to make sure that anything we added to the application could not be used in a way that would cause others harm. We strove to ensure that passwords were encrypted when accessing the database, we made it so that the only way to access family data was if that user were already a member of that family. We also made it so that the only way that a user could join a family was that they had to have the email of the person who created the family unit and that user also has to enter a password that was set by the creator.

## 1.6 Give proper credit for intellectual property.:
When we were working on the prospectus we had some interesting goals in mind for what we might want to do with this application. Many of these goals involved using APIs that were made publicly available to access other services, such as the Google Calendar and login with Google. As such we had to make sure that as we were working on building our application we gave the appropriate credit to these organizations to ensure that they were credited for their intellectual property. 

## 1.7 Respect the privacy of others.:
This was a major idea that we had to keep in mind when we were designing and building Kyn. We had to make sure that any information that was intended to only be shared within the family was only able to be accessed by members of that family. This is idea is mostly implemented in the database where the information is stored in collections that are unique to the family that created that information.

## 1.8 Honor confidentiality.:
This goes hand in hand with respecting the privacy of others, but this takes things a step farther. There is the potential that members of a given family might exchange information that might be considered confidential under other circumstances. Such as medical information as it pertains to the children in the family. So we implemented the already discussed strategies to keep confidential information safe.

## 2.3 Know and respect existing laws pertaining to professional work.:
This standard was a bit of a stretch, but given the fact that this application is intended for use by parents and minors alike, we recognise that there might be particular legalities about what we can and cannot do, how easy the information is to access and the protection of potentially confidential information.

## 2.5 Give comprehensive and thorough evaluations of computer systems and their impacts, including analysis of possible risks.:
This coincides with the standard that is to not harm others. We want our application to neither cause harm intentionally or cause harm accidentally.  So with this in mind we tried to think of any possible way that any potential features could be misused or abused in a way where it could potentially allow for sensitive information to be leaked. For example we decided to forgo an idea that a parent could use our application to look at the GPS location of their child. We were concerned about what happens if that parent loses their phone or of the family was breached by an unintended user. That information if in the wrong hands could endanger the users. We had another idea where the app could add a payment method so that parents could send their kids allowance through the app, or pay a babysitter. This information could jeopardize the financial information of our users, since this information would be in our database somewhere. We decided to abandon these ideas because we were not sure that we had the knowledge or skills to properly protect this information.

## 2.6 Honor contracts, agreements, and assigned responsibilities.:
This standard was mostly on an interpersonal level within the team. The big thing was that each one of us were responsible for the tasks that we chose to work on. This is really a matter of being able to trust that each one of us would accomplish the tasks that we set out to do to the best of our ability.

## 2.8 Access computing and communication resources only when authorized to do so.
Once again this is a matter of privacy. We need to make sure that we get authorization from the users before we might access any other applications or folders on their phones. That way the users are informed of the potential information that our application could theoretically have access to, and an informed user could make the choice to refuse authorization. 

# Teamwork Reflection
## Overall Experience
As a team we brought many different ideas to the table. Each idea was encouraged and expanded upon where we all saw fit. We may had many time conflicts when it came to meeting each other, but our communication remained strong throughout the semester. 

## Individual Experience
### Amanda Malaric
Working as a team was a challenging and fun process, in my humble opinion. We all depended on each others strengths and made up for our weaknesses. My professional ability to work on a team was greatly influenced by this project in the most positive way. Through working on this app, I discovered the importance of communication. Even the smallest message to someone can keep you all on the same page. I already understood the importance of source control, but have never used it on such a level. Making issues and commenting on those issues kept everyone active and invested in the project as a whole.

### Bailey Freund
It was a strange and exciting experience working with a team. I have worked with student partners a few times before in the semester, but never have I had a team as large as this one. Working with 3 other students was a slight challenge at first, as coordinating everyone’s schedules was a bit complicated, but as the semester went on we got into a groove and everything fell into place. My ability to work on a professional team has greatly increased as a result of this project, as I more fully understand all parts of the software development process. 

### James Cory
Working with the team was great. We got off to a bit of a rocky start where we didn’t communicate as well as we should have with one another, and we also chose to do most of our meetings in discussions like slack as opposed to meeting up in person. We later recognised that we got better quality, and more, work done when we met up together to work on our application than we did when we were working on it individually.

### Jeffrey Kawaski
As with many new teams or groups, there was, at first, a short period requiring adaption to each other’s schedules. With that said, it did not take long before team chemistry began to build, members began to fall into roles, and progress was continually being made. As I have never before worked with a group as large as four or worked within a single group for as long of a period, this project taught lessons-- such as reliability, forgiveness, understanding, and accountability--  in a way that can only be experienced under the  unique circumstances that are most commonly found in a professional setting-- where else would you work with three random people towards one goal over the course of four months? I am appreciative of the experience.

# Conclusion
Throughout the design process during the semester, the kyn group developed an app to truly keep families in the loop with day to day information. We utilized flutter sdk, dart language, and firestore database to create a unique user experience. The team came together using slack and Github to further communication and source control. Although the project was completed in a timely fashion, there were some things the team struggled with.

## Challenges Encountered
Every aspect of this project from a software perspective was very new to every member of the group. A couple group members also had never developed a mobile app before, let alone one of this caliber. iOS integration was the one of the challenges encountered. iOs development was put on hold so that the developers could focus on just getting a working android version of the application. The other major challenge that we had was working with Firestore, storing and retrieving data from it. The last challenge was of implementing the calendar.

## Future Work
In the future we expect to have the iOS version completed and integrated correctly. Secondly, we would want to add the calendar with scheduling notifications for all family members. The thought behind the calendar was to keep up with all family events, and have the ability to schedule or reschedule at just a touch. It was also a shared thought amongst the group that this could be a family app that also has features for extending your family. These features could include calendars with dates marked for the best chances of conceiving.

## Keys to Success
The major key to our success was communication. We all had very busy schedules but still made plenty of time to meet. Having our Github tickets constantly updated and commented on helped with the constant forward momentum of the project. As a team with different skill sets, we applaud GVSU for giving us the tools that prepared us for an endeavor such as this. That being said, we understand that application development is an elective given at GVSU, and if any of the team members had taken it maybe we would have had an easier go. 

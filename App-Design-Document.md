Welcome to the runnermatcher wiki!
## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
[explain the goal of the app]
find running partners around you based on your GEO location. 
#### Audience
[who is this app targeting?]
running enthusiastic, bar goer
#### Experience
[how will your users interact with this app?]
Overall: Swipe right if you want to join the user for a run, and if you are matched with the user, you'll see a suggested bar near to you guys' midpoint, and you can live chat to work on the detail.

As a user, I can see other runners around me that's interested to run, and I can see other runners' age, picture, expected running mile, running type:(jog, speed training, sprint, escalating training)
As a user, I can see the midpoint bar between me and the matched user.
I can chat with the matched user.
[Back to top ^](#)

---

### Technical

#### Screens
* Login/signUp screen
* create profile
(1. upload pic: has picture chosen from library or take a photo function,
2. gender : Men, Women, no-binary,
3. username,
4. running miles,
7. age
5. Bio,
6. setting (show runners based on chosen gender)
)
* swipe page With collapsable profile under image cell.
* if matched: midpoint bar pop out modal
* live chat

#### External services

Firebase
1. Used to handle user info and data storage.
2. Used to handle user authentication.
Alamofire
SwiftyJson
Email Login
Facebook Login
Google Login
google realtime location
googleplace API

#### Views, View Controllers, and other Classes
* Views
  * [list all views you will need]
1. User Image Cell
 a. A cell that contains a picture
2. User info Cell
a. A cell that contains the user information like username, age, meetup location, expected running miles
3. User spotify fav song 
a. A cell that contains user's favorite spotify song
4. Congratulation match cell
a. A cell that contains the 'you are matched' info and has the suggested midpoint meetup bar picture and name, address.

* View Controllers
  * [list all view controllers you will need]
Create Username VC, LoginViewController, UserdetailViewController, SwipePageViewController, LivechatViewController
* Other Classes
  * [list any other classes you will need]
User, bar
#### Data models
* [list all Firebase data models your app will need]
* User: uid, username, pic, picHeight, age, running miles 
* Location
* matched: followerUid, ismatched: true
* matcher: followeeUid, ismatched: true
* profile Bio 

#### Services
* User
* Location
* Match

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
* [goals for the week]
MONDAY: 
Create Wireframe							           
Create ADD 									 
3 HRS
Basic Xcode, Cocoa Pods, & Firebase Set Up. 					 
1 HRS
Create Folder & Project Structure for Xcode project				
.5 HRS 
Basic Login & User Setup							 
3 HRS	
Create Login View Controller	 (1 HRS)
User Authentication with Firebase (2 HRS)
Finish all storyboard setup
TUES, Wed:
finish the service that call the googleplace api to get user current location, midpoint location and the bar associated with it.
Rest of the week:
finish basic firebase model
#### Week 2
_finishing a usable build_
* [goals for the week, should be finishing a usable app]
finish the UI of searching runners around you cell, runner info cell, midpoint bar pop modal
#### Week 3
* [goals for the week]
Finish implementing the liveChat function
#### Week 4
* [goals for the week, should be finishing all core features]
Finish all basic set up of the APP
#### Week 5
_starting the polish_
* [goals for the week]
Get as much user to use this app as possible to test out the app.
#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]
MONDAY:
Read through the App Store Guidelines 					  
2 HRS
Check the app if that follows the guidelines					     
1 HR
Get Apple developer account							  
3 HRS
TUESDAY:
Remove anything that does not follow the guideline if needed	                 
0.5 HR
App Icon									  
3 HRS
App Keywords & Description						  	  
3 HRS
WEDNESDAY:
App Screenshots 					 			  
3 HRS
App Keywords, Icon, Description Revisited					  
3 HRS
THURSDAY:
Submit to App Store								 
6 HRS
FRIDAY:
Submit to App Store
[Back to top ^](#)


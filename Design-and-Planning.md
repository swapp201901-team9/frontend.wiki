# MODEL

Here is E-R (Entity Relationship) diagram for model design.

![Model](https://user-images.githubusercontent.com/37105158/59603543-a4c9c100-9144-11e9-9965-488d645134f1.png)

Rectangle stands for entity set, oval stands for relationship set, and numbers next to line means mapping cardinality constraints (min…max). Entity attributes are listed inside entity rectangle.

This is a relation schema diagram based on E-R diagram. This is also the structure of Django models the service is going to use. It also contains the core methods of each model.

![Model_Relationship](https://user-images.githubusercontent.com/37105158/59603555-aeebbf80-9144-11e9-845b-176a27adcc8a.png)

Rectangle stands for relation schema. Schema attributes and methods for Django models are listed inside the rectangle. Arrow represents foreign key constraints.


# VIEW

![a](https://user-images.githubusercontent.com/44845920/59018217-4e28d100-8880-11e9-8918-ff008d8afe0a.png)
<image>

1. MAIN (`/`)
- Navigation bar: our logo, log in button, join button
- Select style: select various design option of ‘과잠’
- My group: deactivated when user did not login yet.
- If user signed in, ‘MY GROUP’ will be activated and shows groups list that user registered.

2. LOGIN(`/login`)
- Sign in
- Get USERNAME (or E-MAIL) and PASSWORD as user inputs.
- Join button: user can join this website as long as user is not member.

3. JOIN(`/join`)
- Sign up a new user
- Get USERNAME, E-MAIL, PASSWORD, PASSWORD CHECK as user inputs
- Simplified user input.

4. MYPAGE(`/mypage`)
- User can modify his/her information
- Register group that user belonged: If user register at first in the group, that user can be owner of the group. Other users can join the group.

5. GROUP DETAIL(`/groupdetail/:groupid`)
- Show list of 과잠 which group members designed.
- Sort photos by newly added and most liked.
- Like button: user cannot press the same like button more than once.


# CONTROLLER

![a](https://user-images.githubusercontent.com/44845920/59018223-5123c180-8880-11e9-9df1-d87f51a9c80e.png)
<image>

The left-headed arrow represents the control logic of a GET method. It fetches the queried information from models to views. The right-headed arrow represents a POST/PUT method and updates or creates the corresponding model according to the incoming data. Besides the models we defined we made use of sessions. To simplify, the control logic related to sessions was mostly
omitted.


# DESIGN DETAILS

## FRONTEND DESIGN

**Frontend Components**

Below is frontend components which contain attributes and the methods of each component.

![Frontend_Component](https://user-images.githubusercontent.com/37105158/59603566-b4490a00-9144-11e9-8296-d1810b34bcc7.png)

**Frontend Algorithms**

1. MainPage
- <NavBar>: contains links to other pages
- <DesignPage>: contains design tools, canvases and my group list

2. NavBar
- <Logout>: link for logout
- <MyPage>: link to the profile page
- <Group>: link to the group page
- <Login>: link to the login page
- <Join>: link to the join page

3. LoginPage
- <SignIn>: contains sign-in 
- <SignUp>: link to the join page

4. SignIn
- LOGIN: button for submit username and password => if username and password are correct, redirect to the main page(logged in state)

5. SignUpPage
- SUBMIT: button for submit username, password and password check => if username is not exist already and password and password check is same, redirect to the main page(logged in state)

6. ProfilePage
- username: text
- <NavBar>: 

# FRONTEND RELATIONS
![Frontend_Component_Relationship](https://user-images.githubusercontent.com/37105158/59603595-c2972600-9144-11e9-983d-6feb7673cb21.png)


# RESTFUL API

![a](https://user-images.githubusercontent.com/44845920/59018233-58e36600-8880-11e9-8f65-fd50fd443028.png)
<image>
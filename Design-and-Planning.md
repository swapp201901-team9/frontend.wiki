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

**Frontend Components**\n
Below is frontend components, subcomponent, and services. It contains attributes and the methods of each component.

![Frontend_Component](https://user-images.githubusercontent.com/37105158/59603566-b4490a00-9144-11e9-8296-d1810b34bcc7.png)

**Frontend Algorithms**
components
1. constructor
- Check whether the user is logged in or not by calling backend api, and redirect to the main page if user is not logged in.

2. main
- onClickLoginButton(): Redirect to the login page.
- onClickJoinButton(): Redirect to the join page.

3. logged_in_main
- onClickLogoutButton(): Call backend signout api, and redirect to the main page.
- onClickMypageButton(): Redirect to the my_page page.

4. login
- onClickEnterButton(username: string, password: string): Call backend signin api. If sign-in is accepted, redirect to the logged_in_main page.
- onClickJoinButton(): Redirect to the join page.

5. join
- onClickSubmitButton(username: string, email: string, name: string, password: string password_check: string): Make a new user. If username is already being used, alert to use other username. If joining is successful, redirect to the main page.

6. design
- constructor(): 
- onClickSleevePalette(sleeve: color): Change the color of sleeves.
- onClickCollarPalette(collar: color): Change the color of collar.
- onClickBodyPalette(body: color): Change the color of body.
- onClickFileButton(): Find the image file and upload it.
- onClickSaveButton(sleeve: color, collar: color, body: color, file_path: string, user_id: number, community_id: number): Save the design with user_id and community_id.

7. community_list
- onClickOtherDesignsButton(community_id: number): Redirect to the community_detail page corresponding to the community_id.

8. community_detail
- onClickSortByRadio(sort_by: string): Sort designs by ‘sort_by’.
- onClickLikeButton(design_id: number): Increase the likes of the design with the given design_id. 

9. my_page
- onClickSubmitButton(username: input, email: input, name: input, password: input, password_check: input, grouptype: radio, groupname: input): Change the user information.

**subcomponents**
1. palette
- onSelect: Change the selected color

**services**
1. user_service
- login(username: string, password: string): Call Backend login api, and return the result
- join(username: string, email: string, name: string, password: string, password_check: string): Call Backend join api, and return the result
- logout(): Call logout api
- get_user_by_id(userid: number): Call backend api, and return the user

2. design_service
- save_new_design(designid: number, Detail, likes: number, User: User, Group: Group): Call backend api to save new design, and return the result
- get_design_by_id(designid: number): Call backend api, and return the design corresponding to the design id.
- get_design_by_user_id(userid: number): Call backend api, and return the design corresponding to the user id.
- get_design_by_group_id(groupid: number): Call backend api, and return the design corresponding to the group id.

3. community_service
- make_new_community(groupname: string, grouptype: string): Call backend api to make new group, and return the result
- get_community_by_id(groupid: number): Call backend api, and return the group corresponding to the group id.
- get_community_by_user_id(userid: number): Call backend api, and return the group corresponding to the user id.

# FRONTEND RELATIONS
![Frontend_Component_Relationship](https://user-images.githubusercontent.com/37105158/59603595-c2972600-9144-11e9-983d-6feb7673cb21.png)


# RESTFUL API

![a](https://user-images.githubusercontent.com/44845920/59018233-58e36600-8880-11e9-8f65-fd50fd443028.png)
<image>
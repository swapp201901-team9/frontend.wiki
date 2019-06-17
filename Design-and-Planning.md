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
- \<NavBar>: contain links to other pages
- \<DesignPage>: contain design tools, canvases and my group list

2. NavBar
- \<Logout>: link for logout
- \<MyPage>: link to the profile page
- \<Group>: link to the group page
- \<Login>: link to the login page
- \<Join>: link to the join page

3. LoginPage
- \<SignIn>: contain sign-in form
- \<SignUp>: link to the join page

4. SignIn
- onSubmit: submit username and password => if username and password are correct, call backend signin api and redirect to the main page(logged in state)

5. SignUpPage
- onClickSubmit: submit username, password and password check => if username does not exist already and password and password check is same, call backend signup api and redirect to the main page(logged in state)

6. ProfilePage
- \<ChangePWPage>: contain changing password form
- \<EscapePage>: contain withdraw form

7. ChangePWPage
- onChangeSubmit: submit current password, new password and new password check => if the current password is correct and the new password and the new password check is same, call backend changing password api and redirect to the main page with changed password(logged in state)

8. EscapePage
- onChangeSubmit: call backend withdraw api and redirect to the main page(logged-out state)

9. GroupPage
- \<CreateGroup>: contain creating new group form
- \<SearchingGroup>: contain searching group form
- \<MyGroupList>: contain my group list

10. CreateGroup
- onSubmit: submit grouptype and groupname => if groupname does not exist already, call backend creating group api and redirect to the new group detail page

11. SearchingGroup
- \<GroupList>: contain filtered group list by a searchword
- onSubmit: filter groups with a searchword and call backend searching api

12. GroupList
- onClickGroup: call backend redirecting to the group detail page api and redirect to the group detail page
- onClickWithdrawGroup: call backend withdrawing from group api
- onClickJoinGroup: call backend joining group api and redirect to the group detail page

13. MyGroupList
- \<MyGroup>: contain my group data form
- withdrawGroupCheck: after checking whether the user really wants to withdraw, call backend withdrawing group api and redirect to the group page

14. MyGroup
- onClickGroup: call backend redirecting to the group detail page api and redirect to the group detail page
- onClickWithdrawGroup: call backend withdrawing from group api
- onClickJoinGroup: call backend joining group api and redirect to the group detail page

15. GroupAdminPage
- \<ChangeGroupInfo>: contain changing group information form
- \<GroupDesignList>: contain list of designs which are belonging to the group
- \<GroupUserList>: contain list of users which are belonging to the group  
- deleteGroupCheck: after checking whether the user really wants to delete the group, call backend deleting group api and redirect to the group page

16. ChangeGroupInfo
- onSubmit: submit new grouptype and new groupname => if the new groupname doesn't exist already, call backend changing group information api

17. GroupDesignList
- deleteDesignCheck: after checking whether the administrator really wants to delete the design, call backend deleting design api

18. GroupUserList
- deleteUserCheck: after checking whether the administrator really wants to delete the user, call backend deleting user api
- giveAdminCheck: after checking whether the administrator really wants to give an admin authority to the user, call backend giving admin authority api

19. GroupDetailPage
- \<DesignForm>: contains design images and comment form
- deleteDesignCheck: after checking whether the user really wants to delete the design, call backend deleting design api

20. DesignForm
- \<CommentForm>: contain adding comment form
- \<CommentList>: contain comment list
- onClickEdit: call backend editing design api and redirect to the main page with the design
- onClickPost: call backend posting design api and redirect to the group detail page
- onClickLike: call backend liking design api
- onClickUnlike: call backend unliking design api
- onClickDelete: call backend deleting design api

21. CommentForm
- onSubmit: submit name and message => call backend adding comment api

22. CommentList
- \<Comment>: contain comment content and buttons

23. Comment
- deleteCommentCheck: after checking whether the user really wants to delete the comment, call backend deleting comment api
- onClickEditComment: change to the edit mode
- onClickCompleteEditComment: change to the read mode and call backend editing comment api
- editModeRender: render comment in edit mode
- readModeRender: render comment in read mode

24. DesignPage
- onClickSave: make image url of canvas and call backend saving design api

# FRONTEND RELATIONS
![Frontend_Component_Relationship](https://user-images.githubusercontent.com/37105158/59603595-c2972600-9144-11e9-983d-6feb7673cb21.png)


# RESTFUL API

![a](https://user-images.githubusercontent.com/44845920/59018233-58e36600-8880-11e9-8f65-fd50fd443028.png)
<image>
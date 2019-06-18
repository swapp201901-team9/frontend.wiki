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
- Navigation bar: our logo, buttons
  - log in, join buttons when users are not logged in
  - log out, my page, group buttons after logged in
- Select style: select various design option of ‘과잠’
  - Pick colors for ‘과잠’ elements
  - Insert texts to ‘과잠’ design
  - Insert logos to ‘과잠’ design
- My group
  - deactivated when users are not logged in
  - If users are logged in, they will see the group list that they joined
  - Next to each group there is a ‘탈퇴’ button to drop from that group
  - If user is admin of a group there will be a ‘관리’ button alongside with the ‘탈퇴’ button and will be redirected to GROUP ADMIN page.

2. LOGIN(`/log_in`)
- ‘JOIN’ button in case user is not registered yet
- Get USERNAME and PASSWORD as user inputs and a ‘LOGIN’ button

3. JOIN(`/sign_up`)
- Sign up a new user
- Get USERNAME, E-MAIL, PASSWORD, PASSWORD CHECK as user inputs

4. MYPAGE(`/profile`)
- Users can see their username
- Users can their change passwords by clicking on the ‘CHANGE PASSWORD’ button
- User can withdraw from website

5. GROUP(`/groups`)
- Users can create new groups
- Users can search for existing groups and join them

6. GROUP ADMIN(`/admin/:groupid`)
- Admin can change group info (type and name)
- Admin can delete group
- Admin can delete members from groups
- Admin can give admin privilege to normal users
- Admin can also delete designs from this page

7. GROUP DETAIL – ‘User Group’ (`/group/:groupid`)
- Show list of 과잠 which user designed (and saved)
- Sort photos by most recent order
- User can delete a saved design
- User can edit a saved design
- User can post designs to a group he/she is registered to

8. GROUP DETAIL – ‘동아리’/’학과’ (`/group/:groupid`)
- Show list of 과잠 which group members designed.
- Sort photos by most liked and see how many users liked each of them
- ‘좋아요’ button
  - User can like a design
  - Users cannot like a design more than once and like button will be changed to a ‘좋아요 취소’ button once pressed
- Comment
  - User can post a comment to each design
  - Each comment will be liked just like designs and will be sorted by most liked also
- Delete
  - User can delete a design or a comment if he/she is the owner of it or is an admin of the group

# CONTROLLER
![a](https://user-images.githubusercontent.com/48277237/59665093-355bdc00-91ed-11e9-8787-8a95ef92564c.png)
<image>

# DESIGN DETAILS

## FRONTEND DESIGN

**Frontend Components**

Below is frontend components which contain attributes and the methods of each component.

![Frontend_Component](https://user-images.githubusercontent.com/37105158/59639214-8809a980-9195-11e9-9d1c-5eef9ed20a68.png)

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
![Frontend_Component_Relationship](https://user-images.githubusercontent.com/37105158/59639217-8b049a00-9195-11e9-8284-58d65ef58805.png)


# RESTFUL API

![a](https://user-images.githubusercontent.com/44845920/59018233-58e36600-8880-11e9-8f65-fd50fd443028.png)
<image>
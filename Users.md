# Add/Edit Users
The **Users** page allows the administrator to add/edit users that have access to the website and the roles that the users will have (Admin or User). The list of all of the users is initially shown, allowing the admin to click on an icon to make a change:  
![Settings - Users](https://github.com/turnkey-commerce/go-ping-sites/blob/master/screenshots/settings-users.png)  
The following actions are available, click on the links for more information about each option:
* __[Add User](#add-user)__ - The ![Plus Icon](https://github.com/turnkey-commerce/go-ping-sites/blob/master/screenshots/plus_icon.png) icon on the top left of the Users table allows adding new users to the website.
* __[Edit User](#edit-user)__ - The ![Edit Icon](https://github.com/turnkey-commerce/go-ping-sites/blob/master/screenshots/edit_icon.png) icon on the left of each row in the Users table allows editing the settings for the user shown in that row.
* __[Delete User](#delete-user)__ - The ![Delete Icon](https://github.com/turnkey-commerce/go-ping-sites/blob/master/screenshots/delete_icon.png) icon on the left of each row in the Users table allows deleting the user in that row.

### Add User
Clicking on the Add User icon will bring up an edit form for the new user:  
![Settings - Users Add](https://github.com/turnkey-commerce/go-ping-sites/blob/master/screenshots/settings-users-add.png)  
The form has the following fields that must be entered:
* __Username__ - The user name that the new user will use to login to the site.
* __Password__ - The password that the new user will use to login to the site.  The password must be at least 6 characters in length.
* __Email__ - The email address of the new user.
* __Role__ - The role of the new users. It should be either **User** or **Admin**. The User role will be able to view the Dashboard and Reports for the sites, but will not be able to change settings.  The Admin role will be able to change settings as well as viewing the Dashboard and Reports.

### Edit User
Clicking on the Edit User icon will bring up a similar edit form for the existing user:  
![Settings - Edit User](https://github.com/turnkey-commerce/go-ping-sites/blob/master/screenshots/settings-users-edit.png)  
The form has similar fields as described above for the new user case:  
* __Username__ - The user name that was selected for editing. This field is not to be changed.
* __Password__ - A new password should only be entered if it is meant to be changed, otherwise leave blank to keep it the same. The password must be at least 6 characters in length if it is provided.
* __Email__ - The email address of the new user.
* __Role__ - The role of the user. See description above for more details.

### Delete User
Clicking on the Delete User icon will bring up a confirm screen to confirm whether the user should be removed from the website. The currently-logged-in user cannot be deleted. This action cannot be undone.

[<< Back to Settings](Settings)
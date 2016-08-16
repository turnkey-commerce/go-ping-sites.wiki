# Add/Edit Sites
The **Settings** page shows a list of the sites that are available and allows to add new sites and show details or edit existing sites:  
![Settings List of Sites](https://github.com/turnkey-commerce/go-ping-sites/blob/master/screenshots/settings.png)  
The following actions are available and the details for each action are described on this page:
* __Add Site__ - The ![Plus Icon](https://github.com/turnkey-commerce/go-ping-sites/blob/master/screenshots/plus_icon.png) icon on the top left of the Sites table allows adding new sites to be monitored.
* __Site Details__ - The ![Info Icon](https://github.com/turnkey-commerce/go-ping-sites/blob/master/screenshots/info_icon.png) icon on the left of each row in the Sites table allows showing the detail about the site for the site shown in that row.
* __Edit Site__ - The ![Edit Icon](https://github.com/turnkey-commerce/go-ping-sites/blob/master/screenshots/edit_icon.png) icon on the left of each row in the Sites table allows editing the site information for the site shown in that row.

###Add Site
Clicking on the Add Site icon will bring up an edit form for the new site:  
![Settings - Add New Site](https://github.com/turnkey-commerce/go-ping-sites/blob/master/screenshots/settings-sites-add.png)  
The form has the following fields that must be entered:
* __Name__ - The short name for the site that will be shown in lists and reports. 
* __URL__ - The full URL of the site that will be pinged when monitoring the site availability.
* __Site Active?__ - Check this box if the site will be actively monitored. This is usually used for existing sites that will no longer be monitored.
* __Ping Rate (seconds)__ - The rate at which the site will be pinged for availability, after the number of seconds that is entered between pings.
* __Timeout (seconds)__ - The number of seconds that if the site doesn't respond it will be considered an unresponsive site.
* __HTML Content Must Contain (optional)__ - Optionally add text that must be present in the HTML body response to consider the site to be up.
* __HTML Content Must Not Contain (optional)__ - Optionally add text that must NOT be present in the HTML body response to consider the site to be up. When used this would likely be an error message that shouldn't be present when the site if functioning normally.
* __Assigned Contacts__ - Check the contacts that will receive notifications for status changes for the site. If a contact is not in this list they can be added in the Settings - Contacts page and then assigned to the site on that page.

###Site Details
Clicking on the Site Info icon will bring up a details view of the site
![Settings - Site Details](https://github.com/turnkey-commerce/go-ping-sites/blob/master/screenshots/settings-site-details.png)  
This shows the details about the site with fields as described above.

###Edit Site<span id="edit-site"></span>
Clicking on the Edit Site icon will bring up a similar edit form for an existing site:  
![Settings - Edit Site](https://github.com/turnkey-commerce/go-ping-sites/blob/master/screenshots/settings-sites-edit.png)  
The form has the same fields as described above for the new site case.

[<< Back to Settings](Settings)
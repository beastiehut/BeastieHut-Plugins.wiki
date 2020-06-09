The plugin adds several options to work with comments:

* Comments menu in profile section
* Comments Dialog menu on current page
* Comments icons panel on current page
* Two macros (Pages comments and Attachments comments)

## Comments menu in Profile section

You can generate the table of comments from all (any) space(s) in the <b>Comments Menu</b> located in your <b>Profile</b> section:

![comm_profile_menu](https://user-images.githubusercontent.com/47575249/84154044-4097bf80-aa6f-11ea-9509-10ffe35dd70f.png)

To open the menu, choose your profile picture at the right side of the navigation, then choose <b>Comments Menu</b>

![prof_menu_button](https://user-images.githubusercontent.com/47575249/84149652-7b96f480-aa69-11ea-9576-2be75807d752.png)

##  Comments dialog

Press <b>'U'</b> on the keyboard or click last ![comm_icon](https://user-images.githubusercontent.com/47575249/84153665-d54ded80-aa6e-11ea-8f15-ee5311d018b7.png) icon on the panel to open comments dialog with 3 tabs:

* (threaded) Page comments
* Inline Unresolved comments
* Inline Resolved comments

<b>NOTE:</b> Please note that if the ![comm_icon](https://user-images.githubusercontent.com/47575249/84153665-d54ded80-aa6e-11ea-8f15-ee5311d018b7.png) icon is displayed in the icons panel is configured in the plugin admin section.

Each tab shows listed blocks of corresponding comments.

![Selection_041](https://user-images.githubusercontent.com/47575249/74272131-c0f32180-4d16-11ea-88b8-65c462f442cd.png)

<hr>
<br>
<br>

## *****  Panel with comments icons  *****

The icons in the top right of the page show the count of the comments on current page:

![123](https://user-images.githubusercontent.com/47575249/82328640-d009ff80-99e8-11ea-8cad-51e813e9582c.png)

Icons are clickable - by clicking you will go to the first comment of relevant type on current page.

The icons panel is controlled through <b>Bht Comments Plugin</b> admin menu:

![serv_comm_adm_menu](https://user-images.githubusercontent.com/47575249/65322727-48959380-dbb0-11e9-8028-8c13982f83ed.png)

It has 2 sections:

1. Icons Panel Location
2. Icons Panel Type

### *****  Icons Panel Location  *****

![image](https://user-images.githubusercontent.com/47575249/63224490-ab6cc700-c1cd-11e9-865c-43f98f11321d.png)

In this menu you can control where to display icons panel:

* In all spaces
* In all spaces except specified ones
* In specified spaces only

### ****  Icons Panel Type  ****

![comm_panel_menu](https://user-images.githubusercontent.com/47575249/82325485-fed1a700-99e3-11ea-844f-d38b2512c9aa.png)

In this menu, you can control how the icons panel will be displayed by changing the settings.

There are two options:

* Select Panel Type
* Display Main Dialog Icon

#### ***  Select Panel Type  ***

Four options are present:

* <b>1. Default</b>
* <b>2. Advanced</b>
* <b>3. Just Page Comments</b>
* <b>4. Just Attachments Comments</b>

![comm_drop](https://user-images.githubusercontent.com/47575249/82325697-540db880-99e4-11ea-942e-19cfd74634dc.png)

<b>1. Default</b>

![default](https://user-images.githubusercontent.com/47575249/82327057-83252980-99e6-11ea-8d83-37a88066746e.png)

* Number of page comments 
* Number of inline Unresolved comments
* Number of inline Resolved comments
* Number of attachments inline Unresolved comments
* Number of attachments inline Resolved comments

<b>2. Advanced</b>
![adv](https://user-images.githubusercontent.com/47575249/82327081-8b7d6480-99e6-11ea-8a10-26eaa14f202e.png)

* Number of page comments 
* Number of content parent inline Unresolved comments / Number of all content inline Unresolved comments
* Number of content parent inline Resolved comments / Number of all content inline Resolved comments
* Number of parent attachments inline Unresolved comments / Number of all attachments inline Unresolved comments
* Number of parent attachments inline Resolved comments / Number of all attachments inline Resolved comments

<b>3. Just Page Comments</b>

![just_page](https://user-images.githubusercontent.com/47575249/82327231-c1224d80-99e6-11ea-8e77-063eeb41ecc0.png)

Just Pages comments icons will be displayed

<b>4. Just Attachments Comments</b>

![just_att](https://user-images.githubusercontent.com/47575249/82327262-cda6a600-99e6-11ea-89a4-9658a530b70b.png)

Just Attachments comments icons will be displayed

#### Display Main Dialog Icon

![icon_check](https://user-images.githubusercontent.com/47575249/82329228-a8676700-99e9-11ea-948c-8fb9b44cb066.png)

The menu controls if ![dialog_img](https://user-images.githubusercontent.com/47575249/82327702-75bc6f00-99e7-11ea-904c-face3484c8db.png) icon will be displayed.

By clicking the icon, the comments menu is displayed.

<b>Note:</b>Please note that if the icon is not displayed, you can anyway press <b>U</b> on the keyboard to open the menu.

## Macros ##

* Pages Comments
* Attachments comments

### Pages Comments ###

![image](https://user-images.githubusercontent.com/47575249/63224675-3bac0b80-c1d0-11e9-84b4-1e5a56add5c7.png)

By default, the macro shows page comments (at the bottom of a page), but you can control the table comments displaying.

The macro has the following options:

* <b>Show INLINE comments</b> - if switched on, the inline comments will be displayed instead of page ones
* <b>Inline comments type</b> - If <b>Show INLINE comments</b> is selected, you can set here if you want to see all, just Resolved or just Unresolved inline comments
* <b>Space Key</b> - select the space where the page to display the comments from, is located
* <b>Page Title</b> - select the page from which to display comments
* <b>Author name</b> - checkbox to display the name of the comment's author
* <b>Commented content</b> - checkbox to display the commented content of inline comment (for INLINE comments only)
* <b>Display page title</b> - display the Page Title column with pages from which the comments will be collected
* <b>Creation date</b> - checkbox to show the date when the comment was created
* <b>Date format</b> - specify the format in which the date should be displayed
* <b>Descendents</b> - checkbox to display the comments from descendent pages
![](https://marketplace-cdn.atlassian.com/files/images/dda53e75-3fa8-470a-8963-2a249ffae775.png)
In the following fields you can specify the width of the corresponding column:

You can specify the width in pixels or percentage for these columns:

* <b>Commented content column width</b>
* <b>Author column width</b>
* <b>Comment column width</b>
* <b>Is Resolved column width</b>
* <b>Page title column width</b>
* <b>Date column width</b>

Example : "120", "120px", "24%"

### Attachments Comments ###

![image](https://user-images.githubusercontent.com/47575249/63224620-93964280-c1cf-11e9-93b4-3b4547629311.png)

* <b>Show Inline comments</b> - Display Inline comments of attachments, not page ones

* <b>Space</b> - select the space with necessary page
* <b>Page Title</b> - select the necessary page from the correct space

* <b>Author</b> - checkbox to display the name of the comment's author
* <b>Page name</b> - checkbox to display the name of the page with attachments' comments
* <b>Date</b> - checkbox to show the date when the comment was created
* <b>Date format</b> - specify the format in which the date should be displayed

You can specify the width in pixels or percentage for these columns:

* <b>Comment column width</b>
* <b>Attachment column width</b>
* <b>Author column width</b>
* <b>Date column width</b>
* <b>Page Name column width</b>

Example : "120", "120px", "24%"

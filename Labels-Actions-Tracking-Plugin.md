The plugin allows to track all the actions(events) on page labels in Confluence. You can see what labels were:
* <span style="color:green" >Created</span> - user created new label on a page
* <span>Added</span> - user added existing label to a page
* <span>Deleted</span> - user deleted label from a page, but it is present on other pages
* <span>Removed</span> - user deleted label from page and as it was on no other pages, it was removed from space
 on pages in all spaces. 

The information can be viewed in:
* Space Labels Events menu
* Admin Labels Events menu
* Labels Changes macro

## Space Labels Events menu ##

To open the menu, go to <b>Space Tools</b>, <b>Content Tools</b> and click on <b>Labels Events Report</b> tab.

![](https://marketplace-cdn.atlassian.com/files/images/49ad1112-9c26-4680-89c6-e23eb5f4a682.png)

Here you can see the actions on labels in this space.

![labels_space](https://user-images.githubusercontent.com/47575249/66631500-e8be6580-ec0e-11e9-86b3-c77597479d5b.png)
The following columns are present:

* Label Name - name of the label
* Action Type - what action was performed on label
* User Name - who performed the action
* Page - on what page the action on label was performed
* Date - when the action was performed

By default, the actions for last 7 days are displayed, you can use Dates range menu to select needed dates.

## Admin Labels Events menu ##

To open <b>Admin Labels Events</b> menu go to Confluence Administration menu, in <b>ADMINISTRATION</b> section click on <b>Labels Events Report</b> tab.

![labels_adm_location](https://user-images.githubusercontent.com/47575249/66632132-777fb200-ec10-11e9-970b-c8670570ff6d.png)

Here you can specify the space from drop-down menu to see the information on labels events in this space.

![labels_adm](https://user-images.githubusercontent.com/47575249/66633200-ecec8200-ec12-11e9-89cf-8b1955cef96d.png)

By default, the actions for the last 7 days will be displayed, use Dates range to select other dates.

![labels_adm_relults](https://user-images.githubusercontent.com/47575249/66632104-6767d280-ec10-11e9-889e-bb26a0773b53.png)

## Labels Events Database Control ##

In this menu you can:

* Remove all labels events in the database for <b>selected space</b>
* Remove all label events in the database for <b>ALL spaces</b>

<b>NOTE!</b>
<b style="color:blue">Empty Events Database</b> button deletes all the data in the database on labels events.





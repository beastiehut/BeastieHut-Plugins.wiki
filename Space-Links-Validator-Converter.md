Links to pages within Confluence site are relative, which means that the links will remain correct and will not be broken after moving pages or renaming pages.

If a link from one page to other Confluence page is set as Web Link (<b>absolute</b> - for example, using Insert > Link > Web Link), it will be ported as a fully-qualified URL, containing the current base URL. 

Such links will have to be manually updated if the base URL is changed or if the page title is renamed.

In 'Links Replacer' space tools menu you can generate the list of links on all the pages of current space that are set to other Confluence pages as Web links (<b>absolute</b> links). 

You can further convert the links to the correct format (<b>relative</b> Confluence Page links - for example, inserted by using Edit > Insert > Link, then from "Recently Viewed" or "Search").



Atlassian documentation on working with Links - https://confluence.atlassian.com/doc/links-776656293.html.

## Generate report on absolute Confluence Web Links in a space ##

Use 'Links Replacer' space tools menu to generate report on all the links in the space that are set to other Pages as Web links (<b>absolute</b> links).

![links_collector](https://user-images.githubusercontent.com/47575249/68754797-0e74cb00-0610-11ea-8d6f-4bf051e35661.png)

## Convert absolute Confluence Web links to Confluence relative Page links ##

After running the links replacement, the web links that lead to the pages inside Confluence spaces are converted from Web Link format (<b>absolute</b>) to Page Links <b>relative</b>. In such a way the links are treated as Confluence links, not just absolute links.

![links_convert](https://user-images.githubusercontent.com/47575249/68754808-16346f80-0610-11ea-8a62-db2f4a8900cd.png)

## See report on converted links ##

See the results report on converted links from Web format to Confluence Page <b>relative</b> link format.

![links_replaced](https://user-images.githubusercontent.com/47575249/68754819-1e8caa80-0610-11ea-90e6-26f0b5060395.png)

After links conversion, all pages will be marked with 'Links replaced with BHt Links Replacer plugin' comment in Page History menu.
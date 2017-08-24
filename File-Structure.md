# File Structure

There are two different locations you were you can put your files.

1. `www`
2. `web files`

![Two folder File Structure](https://solodev.zendesk.com/hc/en-us/article_attachments/115004687588/file-structure-1.jpg)
 
## www Folder

The **www** folder is where all of the site's `Pages` are located. It should consist of the **.stml files and Asset folder**. SoloDev will parse your file and redirect your paths to find the files you mention so you don't need to worry about file paths when uploading your projects.

**The WWW folder should reflect the site map.** It should contain all of the root files of your website -- folders, .stml, assets, etc.

Generally speaking, the most important files in the WWW folder are your .stml files. These are your individual website files that are publicly visible and which get served up in a browser as a user visits your website.

These .stml files are built with [templates that use Dynamic Divs](https://github.com/LargerStoryDev/SoloDevWiki/wiki/Templates). A template is used to import common elements to a page such as the header and footer. You then use the Dynamic Divs to include unique page content, such as specific text, images, sidebars, etc.

#### Asset Folder

Asset files refer to any resources outside of HTML markup that style and add functionality to your website. The most common type of assets are CSS, JavaScript, Fonts, and Images.

![Asset Folder](https://solodev.zendesk.com/hc/en-us/article_attachments/115000727648/Screen_Shot_2016-12-28_at_12.03.52_PM.png)

The **assets folder is in the www directory** despite being referenced in HTML files in the web files directory. The reasoning behind this is that the www directory is where your web pages live so storing your assets there ensures a consistent path to your assets as they live in the same directory.

[SoloDev doc on Asset Files](https://solodev.zendesk.com/hc/en-us/articles/235450388-Asset-Files)

## Web Files Folder

The **web files** folder is where all of your sites parts are stored. This folder contains four subfolders

* **Content** - Used to store content (HTML files, images, etc.)
* **Forms** - Used to store any datatables that power forms
* **Modules**  - Used to store any managers related to your website(s) such as calendars (Events, Blog, News, etc.)
* **Templates** - Used to store the various templates that make up the structural foundation for the pages.

## Putting It All Together

The web files and WWW folders mutually reinforce one another and help each other power the content, code, and pages that make up a website. As such, it is important to understand how these two folders are intended to work with one another.

As as been mentioned, the web files folder is generally used to store all of your website's component pieces. Create HTML files, upload images, create forms, create datatable managers, and house your site's template and theme assets.

The WWW folder includes various .stml files which are your visible web pages and are where all of your disparate components get assembled together and make a complete web page.

Below is the web files folder for the "home" folder:

![File Structure](https://solodev.zendesk.com/hc/en-us/article_attachments/115004649427/file-structure-4.jpg)

As you can see, the folder contains several different elements including a template file for a news widget, a template file for an image slider, an .html document containing the base content for the page, and an images folder containing all the graphics that go on the page.

Below is the "index.stml" file which is under the WWW folder and corresponds to the homepage of a website.

![Example site](https://solodev.zendesk.com/hc/en-us/article_attachments/217521927/Screen_Shot_2016-11-21_at_10.44.23_AM.png)

The index.stml page is comprised of the base template (the header and footer) and contains a number of Dynamic Divs. As in the example here, the Dynamic Divs are filled with the various elements from the corresponding "home" folder under the web files folder.

Most pages should follow this basic relationship, where content and page elements are under the web files folder and the WWW file contains .stml files that puts its all together.
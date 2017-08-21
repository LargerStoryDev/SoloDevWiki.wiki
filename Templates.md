# SoloDevWiki

Creating Templates
----------

SoloDev uses a special class named `class="dynamicDiv"`. To mark different sections it's as easy as:
``` html
<div class="dynamicDiv"></div>
```
This will create a **drop zone** which is were your modular content cane be placed in SoloDev's development environment. Info taken from [here](https://solodev.zendesk.com/hc/en-us/articles/235434308) and [here](https://solodev.zendesk.com/hc/en-us/articles/115001730748-Building-your-Website-Using-an-Existing-Theme)

### Walk Through on SoloDev
 
1. **Start by creating your basic HTML template. We will make a template with three drop zones**
	``` html
	<h1>I am the start of a template</h1>
	<div class="dynamicDiv"></div>
	<div class="dynamicDiv"></div>
	<div class="dynamicDiv"></div>
	<h1>I'm the end of template</h1>
	```
	Save this file as .tpl file type.

2. **Upload the .tpl file to SoloDev**

 	 1. Navigate to your `templates` folder.
 	 2. Click Add+>File 
 	 	
        ![alt text](https://solodev.zendesk.com/hc/en-us/article_attachments/115003466047/Screen_Shot_2017-01-24_at_9.54.01_AM.png "Upload File")
        ![upload](https://github.com/LargerStoryDev/SoloDevWiki/blob/master/Images/Templates/upload.PNG)
        ![uploaded](https://github.com/LargerStoryDev/SoloDevWiki/blob/master/Images/Templates/uploaded.PNG)
 3. **Once uploaded, navigate to your `www` folder**
 4. **Click Add+>Page**
 5. **Create your `Page` and with file type .stml (Do not choose a template for the template drop down menu.)**
 6. **Save your new `Page` you just created.**
     	
      ![page](https://github.com/LargerStoryDev/SoloDevWiki/blob/master/Images/Templates/stmlBefore.PNG)
 7. **Now click the Drop Zone. It should turn blue, then click your `.tpl` template file under you `templates` folder.**
      
      ![blue box page](https://github.com/LargerStoryDev/SoloDevWiki/blob/master/Images/Templates/blueBox.PNG)
 8. **It should now Look like this:**
      		
       ![Finish Product](https://github.com/LargerStoryDev/SoloDevWiki/blob/master/Images/Templates/finishedProduct.PNG)
 9. **Hit `Publish` and your're done!**
        
     	 
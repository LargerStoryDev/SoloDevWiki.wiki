# SoloDev's API

### SoloDev Docs

* [API](https://solodev.zendesk.com/hc/en-us/articles/115007389447-API)
* [API Info](https://solodev.zendesk.com/hc/en-us/articles/221384527-API-Info)

## API Basics

SoloDev provides and API Url that you can call to receive Your data in and datatable that you have created. To obtain your API Url:

1. Go to your datatble you want to process
2. Click `modify`

	![API Info](https://github.com/LargerStoryDev/SoloDevWiki/blob/master/Images/API/getAPI.PNG)
	
    A screen like above should show up.
3. Click `API INFO`
	
    ![](https://solodev.zendesk.com/hc/en-us/article_attachments/207341987/api.jpg)
    This screen shows all the feilds your API call will return. Here you obtain your API Url but it is not complete. We need to fill in the **Token** and **Secrete** fields.
  
4. To obtain the **Token** and **Secrete** fields navigate to your most nested user folder. When openned it should look like this:

	![User folder](https://solodev.zendesk.com/hc/article_attachments/115012855527/Screen_Shot_2017-05-18_at_12.29.16_PM.png)
    Here you see your API information containing your **Token** and **Secrete**. Copy and pste them into the your API Url where their corresponding X's are.

5. Finally, infront of your url add your domain name. Your Url should now look like:
	
    `http://connorswalm.com/api/index.php/search/solodev_view?qry={%22datatable_id%22:5}&token=YOUR_TOKEN&token_secret=YOUR_SECRETE`

6. When you navigate to your new API Url, you'll see something like this:
	
    ![API Data](https://github.com/LargerStoryDev/SoloDevWiki/blob/master/Images/API/APIData.PNG)
    
 	You will recieve data in the form of JSON and you can now process this data however you want!
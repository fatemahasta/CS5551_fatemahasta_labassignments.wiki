Name: Fatema Hasta  
Class id: 16  

The Summary of the Lab Assignment 5 is:  
1)Ask user to upload or click an image using camera.   
2)Using Clarifai and BestBuy API to display information of the photograph and the nearby locations where this product or item can be bought.   

I have used Clarifai API to identify details of the image.   
https://clarifai.com/developer/docs/    

I have used BestBuy API to display the nearby locations of where the product or item can be found.      
https://bestbuyapis.github.io/api-documentation/#user-guide    


**Web Applications:**    
Web Application for Home Page: Here the user will have two options to choose from: Either he can select camera to click a photograph or he can use Gallery to upload a photograph from his phone gallery. Once he chooses this the photo will appear on the page.    
![Application for Home Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB5/Documentation/HomePage.png)   
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB5/Documentation/Camera.png)

Web Application for Item:  
Here the name of the item will be displayed depending on the highest percentage prediction result.   
![Application for Identification of item](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB5/Documentation/ItemIdentify.png)   


Web Application for ItemFound:   
Once we click on the Identify Item button, all the different image names captured by clarifai api will be displayed with their probable percentage prediction values.   
![Application for Values for items identified](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB5/Documentation/ItemValues.png)  


Web Application for StoreAddress:   
Here the different locations where that item can be found so that the user can buy it, is displayed. It displayes the city and the address of that store.   

![Application for Addresses of stores](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB5/Documentation/StoreAdresses.png)   


Source code link:  
https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/tree/master/LAB5/Source/SearchItems
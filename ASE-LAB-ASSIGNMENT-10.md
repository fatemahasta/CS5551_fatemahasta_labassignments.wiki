Name: Fatema Hasta  
Class id: 16  

The Summary of the Lab Assignment 10 is:  
1) Create a REST application and deploy it on smart watch emulator.    
2) Create a NodeJS mash up application and deploy on any of the available public cloud platforms like Heroku, AWS, Google Cloud Platform or Microsoft Azure also share the link in the wiki page.       

I have used Google's Knowledge Graph Search API to display the list of all entities as matched and specified in the search key by the user.   
https://developers.google.com/knowledge-graph/   

To develop asynchronous communication between client and server and to exchange the data between client and Google's Graph Search API, I have used OkHttp library.   
http://square.github.io/okhttp/       

**Android Wear Application:**  

Web Application for Home Page:   
This page is basically a knowledge search page for the user to enter the text he wants to search and the results will be displayed on clicking the 'SEARCH' button. The knowledge search uses Google's Knowledge Graph Search API to display the list of all entities as matched and specified in the search key by the user. So if you enter SRK in the search box, it will display the Name and Description of the entities with name SRK. In this case it is 2 indian actors: Shahrukh Khan and Shiva Rajkumar.     

Similarly if you enter Rani it gives you two results: Rani of Jhansi and Rani Mukherji.    

![Application for Knowledge Search](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/First.png)   
![Application for Knowledge Search](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/second.png)
![Application for Knowledge Search](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/third.png)
![Application for Knowledge Search](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/Fourth.png)
![Application for Knowledge Search](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/fifth.png)

  
**Heroku Deployment:**   

I have deployed the Lab 9 assignment on HEROKU cloud. The application gives the 10 most trending Youtube videos and will be displayed depending on the searched keyword entered by the user. A button is provided below each video to store the data into MongoDB. Details like 'Title', 'Video ID', 'Channelid', Description etc is stored. Once you click the button 'Save Video Details', the user will be able to Save the corresponding video in MLAB.

![Pushing data on heroku](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/heroku.png)

![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/heroku1.png)


Web Application for Reading a video: Videos are always read from the database everytime a store, update or delete is done to the application.     

![Application for Search Video](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/ReadVideos1.png)   

Web Application for Storing video: A button is provided below each video to store the data into MongoDB. Details like 'Title', 'Video ID', 'Channelid', Description etc is stored. Once you click the button 'Save Video Details', the user will be able to Save the corresponding video in MLAB.    

![Application for Storing Video](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/SaveVideo.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/SaveVideo1.png)
  

Web Application for Deleting video: Each video once saved, is shown in the web page as 'Saved Videos'. Each video has a button called 'Delete Record'. If the user clicks on that, the corresponding video is deleted from the application as well as from MLAB.   
![Application for Deleting Video](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/DeleteVideo1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/DeleteVideo2.png)
   

Web Application for Updating video: Each video once saved, is shown in the web page as 'Saved Videos'. Each video has a button called 'Edit Details'. If the user clicks on that, the corresponding video details allow the user to edit the Video Title, Video URL and Channel Title. Once edited, this data is stored in the application as well as in MLAB.   
![Application for Updating Video](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/EditVideo1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/EditVideo2.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB10/Documentation/EditVideo3.png)     



Source code link:  
https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/tree/master/LAB10/Source

Link for application deployed on Heroku:  
https://fierce-meadow-40084.herokuapp.com/    
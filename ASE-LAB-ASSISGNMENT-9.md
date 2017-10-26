Name: Fatema Hasta  
Class id: 16  

The Summary of the Lab Assignment 9 is:  
1)Create REST services for CRUD operation in MongoDB for any service.   
2)Use this REST services and create Web Application which should have following features:   
(i)Page display the details according to selected use case.    
(ii)Provide options for update or delete data.     

I have used Youtube Data Api to display the corresponding youtube videos depending on the keyword or text searched by the user. These details will be stored, retrieved, updated and deleted in MLAB database.    

https://developers.google.com/youtube/v3/docs/videos/list    

**Web Applications:**    

Web Application for Home Page: Here the 10 most trending Youtube videos will be displayed of the searched keyword entered by the user. A button is provided below each video to store the data into MongoDB. Details like 'Title', 'Video ID', 'Channelid', Description etc is stored. Once you click the button 'Save Video Details', the user will be able to Save the corresponding video in MLAB.

![Application for Search Video](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/Home.png)   

![Application for Storing Video](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/StoreVideo.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/StoreVideo1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/StoreVideo2.png)    

Web Application for Deleting video: Each video once saved, is shown in the web page as 'Saved Videos'. Each video has a button called 'Delete Record'. If the user clicks on that, the corresponding video is deleted from the application as well as from MLAB.   
![Application for Deleting Video](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/DeleteVideo.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/DeleteVideo1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/DeleteVideo2.png)     

Web Application for Updating video: Each video once saved, is shown in the web page as 'Saved Videos'. Each video has a button called 'Edit Details'. If the user clicks on that, the corresponding video details allow the user to edit the Video Title, Video URL and Channel Title. Once edited, this data is stored in the application as well as in MLAB.   
![Application for Updating Video](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/EditVideo.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/EditVideo1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/EditVideo2.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/EditVideo3.png)     
Web Application for Reading video: Each video once saved, can be read from MLAB
![Application for Reading Video](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/ReadVideo.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/ReadVideo1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB9/Documentation/ReadVideo2.png)



Source code link:  
https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/tree/master/LAB9/Source
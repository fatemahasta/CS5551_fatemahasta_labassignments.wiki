Name: Fatema Hasta  
Class id: 16  

The Summary of the Lab Assignment 8 is:  
1)Create a Private REST service that is Mashup of at least two public REST services suitable for your project..   
2)Explain how the web service would be useful for your project in the wiki page.   

I have used Clarifai API to identify the details of the image link entered by the user.   
https://clarifai.com/developer/docs/   

I have also used uClassify API to identify the gender of the person in the image link entered by the user.   
https://www.uclassify.com/docs   

**Usefullness of the services in the project**   

uClassify API will be really helpful for my project as we will be doing sentimental analysis of the Student Attendance and Feedback form submitted by the student using sentimental analysis api of uClassify API.
	

**Web Applications:**    
Web Application for Login Page: Here the user will enter his username and password and then login if he is an existing user.  
![Application for Login Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB8/Documentation/Login.png)

Web Application for Register Page: Here the user will register himself if he already doesn't have an existing account. He enters different fields like name, email id etc and then sets a username and password for his account.  
![Application for Register Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB8/Documentation/Register.png)

Web Application for Home Page: Once the user login's into his account he will be redirected to the home page where the user has to enter the image link for which he wants identify.    
Once the link is entered, the tags related to that image that is the objects captured in that image are displayed using Clarifai API. The tag with the highest probability is displayed  first and likewise goes in the descending order of probabilities.    
Along with that the gender classification of the image is done by uClassify and it displays the probabilities of both gender's that is  Male and Female.       
In the screenshot below, the image of a women is displayed and the tags related to that image is displayed. The highest probabale object identified by Clarifai is **Women** and is displayed first. Then the gender probabilities of the image is displayed by uClassify giving the highest probability of **FEMALE-0.962583**.    

![Homepage](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB8/Documentation/Home.png)    
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB8/Documentation/Home1.png)    
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB8/Documentation/Home2.png)     

Source Code link:    
https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/tree/master/LAB8/Source/LabAssignment9

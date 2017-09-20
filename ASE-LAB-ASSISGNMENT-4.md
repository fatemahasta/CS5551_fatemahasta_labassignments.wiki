Name: Fatema Hasta  
Class id: 16  

The Summary of the Lab Assignment 4 is:  
1)Create Login, Register and Home application pages. Create login with any social media network(Eg. Facebook and Google+). I have used Google Sign in for login in.  
2)Create Wireframe for all the pages.  
3)Using any api display information in the home page. 

I have used Google's Knowledge Graph Search API to display the list of all entities as matched and specified in the search key by the user.   
https://developers.google.com/knowledge-graph/   

To develop asynchronous communication between client and server and to exchange the data between client and Google's Graph Search API, I have used OkHttp library.   
http://square.github.io/okhttp/   

Please use Firefox to run the pages as sometimes chrome doesnt work well with the application.

**Wireframes:**      
Wireframe for Login Page  
![Wireframe for Login Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/LoginPage.png)

Wireframe for Register Page  
![Wireframe for Register Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/RegisterPage.png)

Wireframe for Home Page(Knowledge Search)  
![Wireframe for Home Page(Knowledge Search](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/KnowledgeSearchPage.png)


**Web Applications:**    
Web Application for Login Page: Here the user will enter his username and password and then login if he is an existing user.  
![Application for Login Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/AppLoginPage.png)

Web Application for Register Page:  
Here the user will register himself if he already doesn't have an existing account. He enters different fields like name, email id etc and then sets a username and password for his account.    
I have kept a minimum length for password which is 8 characters. If the length is less than 8 characters, it will display a message to the user to enter a password of minimum 8 characters.   
There is also a feature to check for valid email address entry. If the user enters and invalid email address, it will prompt the user to enter a valid email address.

![Application for Register Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/AppRegisterPage.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/AppRegisterPage1.png)

![Password Length Verification](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/PasswordLengthVerification.png))

![Email Address Verification](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/EmailAddressVerification.png)

Here the user will only be able to login if his username an passwords match with the one used while registering.
![Login after registering](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/AppLoginPageAfterRegistering.png)

Web Application for Login Using Google+:   
Here the user will login using Google. He will first choose from existing accounts if he has one else he will create one. He will enter his username and password and then login.  
![Application for Google Login Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/GoogleSignIn1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/GoogleSignIn2.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/GoogleSignIn3.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/GoogleSignIn4.png)   

Web Application for Home Page:   
Once the user login's into his account(either using username-password or GOOGLE+, he will be redirected to the home page which is basically a knowledge search page for the user to enter the text he wants to search and the results will be displayed on clicking the 'SEARCH' button. The knowledge search uses Google's Knowledge Graph Search API to display the list of all entities as matched and specified in the search key by the user. So if you enter Shahrukh Khan in the search box, it will display the Name, Decription and detailed description of the entities with name Shahrukh. In this case it is actor and film named shahrukh.  

![Wireframe for Home Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/KnowledgeSearch.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/KnowledgeSearch1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB4/Documentation/KnowledgeSearch2.png)


Source code link:  
https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/tree/master/LAB4/Source/KnowledgeSearch
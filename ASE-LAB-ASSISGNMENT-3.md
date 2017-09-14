Name: Fatema Hasta  
Class id: 16  

The Summary of the Lab Assignment 3 is:  
1)Create Login, Register and Home application pages. Create login with any social media network(Eg. Facebook and Google+)  
2)Create Wireframe for all the pages.  
3)Store user credentials using local storage.  
4)Display top 10 trending Youtube videos depending on the keyword or text searched by the user. 

I have used Youtube Data Api to display the corresponding youtube videos.
https://developers.google.com/youtube/v3/docs/videos/list   
I have used Yandex Translate Api to translate the keyword searched by the user from English to Arabic  
https://tech.yandex.com/translate/doc/dg/concepts/About-docpage/

I have used Angular JS Mashup to display the Youtube Videos and Translate the searched keyword.

Please use Firefox to run the pages as sometimes chrome doesnt work well with the application.

**Wireframes:**      
Wireframe for Login Page  
![Wireframe for Login Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/Login%20Page.png)

Wireframe for Register Page  
![Wireframe for Register Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/Register%20Page1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/Register%20Page2.png)

Wireframe for Home Page  
![Wireframe for Home Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/HomePage1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/HomePage2.png)


**Web Applications:**    
Web Application for Login Page: Here the user will enter his username and password and then login if he is an existing user.  
![Application for Login Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/AppLoginPage.png)

Web Application for Register Page: Here the user will register himself if he already doesn't have an existing account. He enters different fields like name, email id etc and then sets a username and password for his account.  
![Application for Register Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/AppRegisterPage.png)

Web Application for Home Page: Once the user login's into his account(either using username-passord or FACEBOOK or GOOGLE+, he will be redirected to the home page where 10 most trending Youtube videos will be displayed of the searched keyword entered by the user along with the translated search keyword from English to Arabic. A feature to play the video is also provided. Once you click the button 'Play Video', the user will be able to play the corresponding video.
![Wireframe for Home Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/AppHomePage1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/AppHomePage2.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/AppHomePage3.png)

Web Application for Login Using Facebook: Here the user will login using Facebook. He will enter his username/Phone number and password and then login if he is an existing user or create an account on Facebook if he doesn't have one.  
![Application for Facebook Login Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/FacebookLogin1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/FacebookLogin2.png)

Web Application for Login Using Google+: Here the user will login using Google. He will first choose from existing accounts if he has one else he will create one. He will enter his username and password and then login.  
![Application for Google Login Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/GoogleLogin1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/GoogleLogin2.png)

Web Application for Successful login by the user: If the user enters the correct credentials, he will login successfully.
![Application for successful login Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/SuccessfulLogin.png)

Web Application for Failed login by the user: If the user does not enters the correct credentials, he will be redirected to the login page.
![Application for unsuccessful login Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/FailedLogin.png)

Web Application for Local Storage of user details: This stores the user's name and password in the local storage of the browser.   
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB3/Documentation/LocalStorage.png)

Source code link:  
https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/tree/master/LAB3/Source
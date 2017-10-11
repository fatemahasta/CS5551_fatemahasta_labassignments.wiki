Name: Fatema Hasta  
Class id: 16  

The Summary of the Lab Assignment 7 is:  
1)Create Login, Register and Home pages.   
2)Use two services to display relevant information using ionic framework.   
3)Use at least one cordova plugin related to your project.    
4)Use Yslow to analyse the performance of all your html pages.    
5)Deploy your application to your android device.    

I have used Google Maps Javascript API to display the users current location on the map.   
https://developers.google.com/maps/documentation/javascript/    
    

I have used Eventful API to display the user with events happening in a  nearby place when he enters the city he wants to find events about.   
http://api.eventful.com/docs/events/search  


I have used the Battery-Status Cordova Plugin to check the current battery status of your device.    
http://ngcordova.com/docs/plugins/batteryStatus/     
 


**Web and Android Applications:**     
 
Application for Battery-Status Plugin: This is the alert given to the user who is using the android device when he starts the android application. Here the current battery status of the android phone is displayed to the user when the phone is in two modes:   
a)Charging   
b)Normal condition(Not charging).  
![Application for Plugin](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/BatteryStatusPlugin.png)      
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/BatteryStatusPlugin1.png)      
       

Application for Login Page: Here the user will enter his username that is his email ID and password and then login if he is an existing user.  
![Application for Login Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/Login.png)   
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/Login2.png)   
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/Login3.png)    

Application for Register Page:  
Here the user will register himself if he already doesn't have an existing account. He enters different fields like name, username that is email ID etc and then sets a password for his account.       

![Application for Register Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/Register.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/Register1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/Register2.png)    
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/Register3.png)     

Application for Home Page:
Here the user will only be able to login if his username and passwords match with the one used while registering. Here the current location of the user will be displayed on map. After displaying the current location it will display all the events happening in a place depending on the information entered by the user. Here events taking place in Kansas city are shown. The event's name, address and description is displayed.   
![User's Current Location](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/MyLocation.png)   
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/AndroidMyLocation.png)        
![Events](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/Event1.png)   
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/Event2.png)  
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/AndroidHomePage.png)    
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/AndroidHomePage1.png)  

Analyze Performance through YSlow: YSlow basically analyzes your webpages and provides details as to why is your application slow and gives suggestions on how to improve the performance of your web page. Here all the  3 pages that is Login, Register and Home pages are analyzed by YSlow.
![Performance for Login Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/YSlowLogin.png)    
![Performance for Register Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/YSlowRegister.png)  
![Performance for Home Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB7/Documentation/YSlowHome.png)   
 
Source code link:  
https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/tree/master/LAB7/Source/MashUpApp
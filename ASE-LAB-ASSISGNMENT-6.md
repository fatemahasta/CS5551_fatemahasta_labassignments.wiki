Name: Fatema Hasta  
Class id: 16  

The Summary of the Lab Assignment 6 is:  
1)Create Login, Register and Home pages.   
2)Use two services to display relevant information using ionic framework.   
3)Write test cases using Karma/Jasmine.

I have used Google Maps Javascript API to display the users current location on the map.   
https://developers.google.com/maps/documentation/javascript/    
    

I have used Eventful API to display the user with events happening in a  nearby place when he enters the city he wants to find events about.   
http://api.eventful.com/docs/events/search   


**Web Applications:**    
Web Application for Login Page: Here the user will enter his username that is his email ID and password and then login if he is an existing user.  
![Application for Login Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB6/Documentation/Login.png)   
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB6/Documentation/Login2.png)   
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB6/Documentation/Login2.png)    

Web Application for Register Page:  
Here the user will register himself if he already doesn't have an existing account. He enters different fields like name, username that is email ID etc and then sets a password for his account.       

![Application for Register Page](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB6/Documentation/Register.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB6/Documentation/Register1.png)
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB6/Documentation/Register2.png)    
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB6/Documentation/Register3.png)     

Web Application for Home Page:
Here the user will only be able to login if his username and passwords match with the one used while registering. Here the current location of the user will be displayed on map. After displaying the current location it will display all the events happening in a place depending on the information entered by the user. Here events taking place in Kansas city are shown. The event's name, address and description is displayed.   
![User's Current Location](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB6/Documentation/MyLocation.png)   
![Events](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB6/Documentation/Event1.png)   
![](https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/blob/master/LAB6/Documentation/Event2.png)   

Test Cases:  
These  test cases were ran suing karma/jasmine.

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Sr. No</b></th>
    <th class="tg-yw4l"><b>Test Case</b></th>
    <th class="tg-yw4l"><b>Expected Outcome</b></th>
    <th class="tg-yw4l"><b>Actual Outcome</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">Successful Login on entering username and password</td>
    <td class="tg-yw4l">On clicking Login button it should successfully be redirected to home page</td>
    <td class="tg-yw4l">Successful login</td>
  </tr>
  <tr>
    <td class="tg-yw4l">2</td>
    <td class="tg-yw4l">Email Validation</td>
    <td class="tg-yw4l">Registration will be done only if the email address is valid</td>
    <td class="tg-yw4l">Successful Registration</td>
  </tr>
 <tr>
    <td class="tg-yw4l">3</td>
    <td class="tg-yw4l">Unsuccessful Login</td>
    <td class="tg-yw4l">User should not be able to login if his credentials do not match </td>
    <td class="tg-yw4l">Successful</td>
  </tr>
<tr>
    <td class="tg-yw4l">4</td>
    <td class="tg-yw4l">Home Page Validations</td>
    <td class="tg-yw4l">Validations done at home page </td>
    <td class="tg-yw4l">Successful</td>
  </tr>
</table>   

Source code link:  
https://github.com/fatemahasta/CS5551_fatemahasta_labassignments/tree/master/LAB6/Source/MashUpApp
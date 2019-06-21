**Introduction**

The software solution I am looking to develop is a movie ticket booking site for a movie cinema, helping the business
to expand, to allow for online bookings.

**Business Scenario**

A local cinema wants to add the option for customers to purchase tickets online, due to customers suggesting it is eas-
ier than using their current booking methods.

Customers will be able to book tickets in their own time over the internet, which customers feel is much easier than
ringing the cinema or going there physical, given the cinemas limited opening hours.

The cinema feels this will increase revenue, since the energy required to book tickets is significantly decreased, given they can easily know what movies are currently showing, when they are showing and if there are any seats left.

This will hopefully cause customers to choose to go to the cinema more frequently.

Currently the cinema has a binder of paper sheet to note which seats to a session have been sold, which has caused
patrons of the cinema to spend a sub optimal amount of time waiting, while cinema staff check what seats are availa-
ble. This online system will allow staff (as well as customers) to see what seats are currently available, with staff being
able to use the system to mark seats as taken if a customer is booking over the phone or in person, meaning that the
system will reflect the current number of available seats, for all booking methods, remain consistent.

**1. Software Requirements**

**1.1 Requirements Justification**

F1. User of the systems can log into the system

F2. User account can be created

F3. Admins can view all users

F4. Admins can define the list of display user by the user type and name/email

F5. Admins can edit users, i.e. change their role of users (i.e. to employee or admin from customer), etc

F6. Admin can delete user

F7. Admins can change ticket pricing and type of tickets (i.e. child, adult, concession)

F8. Admins can view all ticket types

F9. Admins can delete ticket types

F10. Admins can add cinemas, and update change attributes (i.e number of rows, row length)

F11. Admins can view all cinemas

F12. Admins can delete cinemas

F13. Cinema Employees can add and update a movie to the system

F14. Cinema Employees can add and update showing of a specific movie

F15. Cinema Employees can delete movies

F16. Cinema Employees can delete showings

F17. Cinema Employees can view all movies

F18. Cinema Employees can view all showings

F19. Showings can be refined by all, past, today, future

F20. Movies can be refined by name

F21. Customers can purchase tickets, either choosing to “pay online” or pay in person

F22. Customers will receive an email when their account is created or modified

F23. Customers will receive an email of their order summary and their ticket

F24. Customer can view their tickets online

F25. Customers can update their personal contact and payment information

F26. Users can change their password

F27. Admins can update users and delete users

F28. User can view currently showing movies and their session times

F29. Employees can reserve tickets

F30. Employees can update reserved tickets

F31. Employees can delete reserved tickets

F32. Employees can view all reserved tickets

F33. Employees can view bookings

F34. Employees can edit bookings

F35. Employees can delete bookings
 
**1.2 Functionality and Technology Matrix**

The following table shows the relevant technologies discussed in this subject that could be used to implement the
functionalities as suggested in the Functionalities section above.

| Functionality | Related Technology discussed in this subject |
| ------------- | -------------------------------------------- |
| F1 | User accounts will utilize the JDBC Realm to store log in details and a SQL database table will store personal information i.e. contact details about customers. |
| F2 | User creation will occur through a web page. The page contains a number of custom validation, for fields such as email and phone. When a user account is created, it is added to the file realm and any contact information is stored in a JavaDB Database table, all user login details will stored in the file realm in encrypted form. All of the fields will be validated using a number of different validation methods. |
| F3  | Information for all of the solution users is stored on the solution’s JavaDB database, for a simple select all query is sent to the server for the user table and all of user are returned, to a web page. |
| F4 | Ajax will be used to submit a string to the server (from a form on the page), and the data from the input string be placed in a sql query, that will refine the database entries returned to the page. |
| F5 | All user information is stored on the JDBC database, so any modification of user attributes will occur through a web page form, with all the existing data being sent to the form, and all modified database being sent back to the database, through the entity manager. There is a get variable in the url that will defines the user id of the user that is to be modified. |
| F6 | The deletion process occurs through a web page, with the user account to be deleted being defined through a get variable in the url. When the deletion action is called, a method will run on the business server that calls the deletion action on the user table, through the database entity manager, for the user with the given input id. |
| F7 | All ticket type information is stored on the JDBC database, so any modification of user attributes will occur through a web page form, with all the existing data being sent to the form, and all modified database being sent back to the database, through the entity manager. There is a get variable in the url that will defines the ticket type id of the ticket type that is to be modified. |
| F8 | Information for all of the various ticket type is stored on the solution’s JavaDB database, for a simple select all query is sent to the server for the ticket type table and all of ticket type are returned, to a web page. |
| F9 | The deletion process occurs through a web page, with the ticket type account to be delete being defined through a get variable in the url. When the deletion action is called, a method will run on the server that call the deletion action on the ticket type table, for the ticket type with the given input id. |
| F10 | All data regarding the cinema is stored in the solution database. Users will fill out various forms on solution web pages and submit the forms, allow methods on the server, that will with update or create database entries. |
| F11 | Information for all of the various user is stored on the solution’s JavaDB database, for a simple select all query is sent to the server for the user table and all of user are returned, to a web page. |
| F12 | The deletion process occurs through a web page, with the cinema to be deleted being defined through a get variable in the url. When the deletion action is called, a method will run on the business server that calls the deletion action on the cinemas table, for the cinema with the given input id. |
| F13 | All data regarding a movie is stored in the solution database. Users will fill out various forms on solution web pages and submit the forms, allow methods on the server, that will with update or create database entries that represent the movie data entered. |
| F14 | All data regarding a given showing is stored in the solution database. Users will fill out various forms on solution web pages and submit the forms, allow methods on the server, that will with update or create database entries that represent the showing data entered. On the forms the movie converted class is used, given that the movie dtos are used as inputs. |
| F15 | The deletion process occurs through a web page, with the user account to be deleted being defined through a get variable in the url. When the deletion action is called, a method will run on the business server that calls the deletion action on the movies table, through the database entity manager, for the moviewith the given input id. Only users with roles of Admin or Employee can access these functions and the pages that they are called from. |
| F16 | The deletion process occurs through a web page, with the user account to be deleted being defined through a get variable in the url. When the deletion action is called, a method will run on the business server that calls the deletion action on the showings table, through the database entity manager, for the showing with the given input id. Only users with roles of Admin or Employee can access these functions and the pages that they are called from. |
| F17 | Information for all of the solution movies is stored on the solution’s JavaDB database, for a simple select all query is sent to the server for the user table and all of user are returned, to a web page. |
| F18 | Information for all of the solution showings is stored on the solution’s JavaDB database, for a simple select all query is sent to the server for the user table and all of user are returned, to a web page. |
| F19 | An ajax request will be sent to the web server, with a string in the request sent specifying the time frame in which they wish to view. A switch statement on the server will call a specific query on the database, through the entity manager. The EJB method will then return a list of DTOs returned, representing the database entries, which will then be displayed on the page. |
| F20 | An ajax request will be sent to the web server, with a string in the request sent specifying the name of the film/s in which they wish to view. A switch statement on the server will call a specific query on the database, through the entity manager. The EJB method will then return a list of DTOs returned, representing the database entries, which will then be displayed on the page. |
| F21 | Users can choose a movie session, input a number of tickets that they desire. This selection is stored in the solution’s stateful EJB, and retrieved when they move to the booking confirmation screen, where the details of their booking a displayed.Based on where the user select “Pay now” or “Pay later”, the user’s booking is created then, with paid = false, or they are sent to another page, where any payment authentication WOULD occur, and then the booking entry is added, with paid = true. The email address of the currently logged in user is attached to the booking, through using a request to the FacesContext. The ticket type converter class is used, since the ticket type input has actual dtos are values. |
| F22 | Once a user account is successfully created, the javamail API is used to send the user an email notifying them of this action |
| F23 | Once an order is confirmed, the javamail API is used to send the user an email notifying them of this action |
| F24 | Customers are able to view their tickets online, through a web link. The tickets will be generated from data present in the database, which is accessed from stateless javabeans and entity classes that represent the database tables. |
| F25 | Users can change their personal information, using a form, which is prefilled with their current information. All of the fields will be validated using a number of different validation methods, matching the validation of the user creation page. |
| F26 | Users can update their password, first they will need to enter in their current password, then their new password twice, to ensure this is what they want the password changed to. If all of the validation checks pass on the form, the JDBC Realm data will be updated to reflect the change, using a remote interface for the solution EJB, to perform this operation. |
| F27 | Admins are able to access the update and delete methods through a set of web pages. The pages request the various users from the database, through a get variable in the url, which has the user’s id in it. When the user pressed the submit button, a remote methods is called on the EJB, through it’s remote interface, with the entity manager being utilized to perform the update or delete action on the database. |
| F28 | Information regarding sessions and movies will be taken from the various JavaDB tables, using entity classes and stateless javabean to execute the various database functions. These data will be sent from the method to a web page, where the user can view the information |
| F29 | Very similar to the booking process, a cinema staff member will select a session and enter the number and types of tickets. However the booking isn’t linked to a user entry, instead there is a separate booking name and booking phone number that is associated with the entry. The reservation booking process still uses the stateful EJB to hold the booking information throughout the process. |
| F30 | All data regarding a given reserved booking is stored in the solution database. Users will fill out various forms on solution web pages and submit the forms, allow methods on the server, that will with update or create database entries that represent the reserved booking data entered. |
| F31 | The deletion process occurs through a web page, with the reserved ticket to be deleted being defined through a get variable in the url. When the deletion action is called, a method will run on the business server that calls the deletion action on the cinemas table, for the reserved ticket with the given input id.
| F32 | Information for all of the solution reserved ticket is stored on the solution’s JavaDB database, for a simple select all query is sent to the server for the user table and all of reserved tickets are returned, to a web page.
| F33 | Information regarding a given user booking will be taken from the various JavaDB tables, using entity classes and stateless javabean to execute the various database functions. These data will be sent from the method to a web page, where the user can view the information. Employees will be able to view all of the solution bookings, or individual user bookings on a separate page, with the specified booking that is to be access being defined by a get variable in a page url. |
| F34 | All data regarding a given booking is stored in the solution database. Users will fill out various forms on solution web pages and submit the forms, allow methods on the server, that will with update or create database entries that represent the booking data entered.
| F35 | The deletion process occurs through a web page, with the cinema to be deleted being defined through a get variable in the url. User of the employee of admin type (specified in the database) can perform this aciton. When the deletion action is called, a method will run on the business server that calls the deletion action on the cinemas table, for the cinema with the given input id. |


**2. Software Design**
1. An overall architecture of your software (e.g. is it a 3-tier system or 4-tier system) – What are they? What are
their responsibilities?

The system that was developed was a 3 tier system, with these tier being:

- Web Tier
- Business Tier
- Data Store Tier

The Data Store Tier stores all of the data for every aspect of the solution, with a number of related tables.
The Business tier main performs operations with the data base, running query on the database for CRUD (create, read,
update, delete) operations.

The business tier is made up of 3 enterprise java bean, which allow user to communicate with the database.
The web tier, sends data for the solution to users and allows them to interface with the solution.
The web server calls method on the web server to display various data and perform certain actions.

_Basic Diagram of Structure:_
![](https://i.imgur.com/r1uK4gB.png)
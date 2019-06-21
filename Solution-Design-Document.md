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

2. What are the software components in each tier? What are the roles and responsibilities of each of these compo-
nents in each tier?
![](https://i.imgur.com/elq0zlt.png)

**Web Browser:**

Displays web pages from server

**Web Pages:**

Displays content to users and allow users to call various actions.

**Converter Classes**:

All objects (in this case DTOs that represent various entity objects) to be found by id or have their id displayed.
It is necessary for forms, that use a list of dto as values in a drop down select input (for example)

Example from solution:

`<h:selectOneMenu id="ticket"`

`value="#{bookingManagedBean.ticket_type}"`

`validator="#{bookingManagedBean.getCurrentPrice}"`

`converter="TicketTypeConverter">`

`<f:selectItems value="#{displayDataManagedBean.getTicketTypes()}" var="t"`

`itemValue="#{t}" itemLabel="#{t.typeName}"/>`

`<f:attribute name="num_tickets" value="#{bookingManagedBean.num_tickets}"/>`

`<f:ajax render="@this price"/>`

`</h:selectOneMenu>`

In the example, all of the solution ticket type are returned from the database, then the use can choose an option from
the list, with each of the options actually being Ticket Type DTOs.

**Login Actions**

Allows for basic user actions, such as logging out, and providing a user appropriate main menu (based on the role of
the currently logged in user).

**Mail Actions**

Allows emails to be sent to a given user address, triggered by actions with the solution. This is helpful for alert users to various actions that have be performed by their account.

**MailAuthenticator**
A class used for authenticating the user name and password for the email server, that the mail actions utilizes.

**DTO**

Are data transfer object that contain data from the database entity classes, each of which represent different data-
base entries. All of the database tables that are utilized by the solution have their own DTO to represent them.

**Entity Classes**

Classes which represent database table entries, various private fields for each of the fields that are present in the database. All of the tables that are used in the solution are represented by their own entity class, which was directly created from the solution database schema.

**Solution Façade**

A Stateless EJB that interacts directly with the solution data store, and it direct responsible for all of the solution database actions.
The EJB contains a number of queries that will be called by the solution, that will refine the data returned by the solution based on the parameters defined the query.

**SoltuionManagedBean:**

Allows access to the core business functions, abstracting the details of how these functions occur, by operating in
front of the SolutionFacade bean. If a given function on the SolutionFacade bean needs to be called, it must be called
from the SolutionManagedBean.

**BookingBean:**

The bookingbean class is a stateful EJB, which holds all a customer’s current orders. This allows for better reliability in the solution, reducing the risk that a given order will be lost whilst a user is moving between the various booking screens.

**SolutionmanagedBeanRemote:**

The interface allows access to the methods within the EJB to clients outside of the business server, meaning that the
web server (or potentially other tiers that implements the interface) can access the EJB.

**SolutionFacadeLocal:**

The interface allows access to the methods within the EJB for all clients within the business server, meaning that access is restricted to the business server and cannot be accessed remotely.

**BookingBeanRemote:**

Provides access to the EJB for clients that are not within the Business Server.

**DBServer**

The JavaDB server that holds of the solution data. The database is sent various queries to retrieve various data or perform various actions on the data stored on the database.


***

An explanation of why you made such design choice. Why it is a good one? Or, an explanation that this is not a
good design but to implement a better one needs mastering more advanced Enterprise Development program-
ming techniques ...

The design choice is likely fine for the solution, given that it allows the various tiers of the solution to be clearly separated and the design allows for an appropriate amount of abstraction between components.
The only major issue with the solution design is the use of a stateful bean to keep track of a given user’s booking
throughout the booking process.

Stateful bean are not appropriate due to how resource intensive they are, which a much better option being a
fast database, that could store transaction data.

This would mean these bookings that are currently being made could be persistently stored, which is a dramatic
improvement over Stateful beans, which are no persistent data stores.

Example of architecture with Database instead of stateful bean:
![](https://i.imgur.com/4I4y1mF.png)

Of course methods for the solution would have added and existing methods would have to be modified, but the
general solution structure likely wouldn’t have to be modified too dramatically.

However, managing an implementing this database would likely require significant reworking of the solution, and
given that the stateful EJB is able to perform well enough, the solution is likely fine in its current state.

**3. Sample Coding**
![](https://i.imgur.com/B11qpuf.png)
![](https://i.imgur.com/ZWtu2y1.png)
![](https://i.imgur.com/PGouLtI.png)
![](https://i.imgur.com/eizVCWq.png)
![](https://i.imgur.com/dj0ipNl.png)
![](https://i.imgur.com/IRDS2sj.png)

**4. Software Testing Results**

Comprehensive testing was conducted for the whole solution, with special consideration being taken to ensure that all
of the solution forms had appropriate validation and were able to cope with bad/incorrect user input.

The functioning of the system is largely dependent on the database receiving good data (which comes from the input
forms), meaning that the testing required for the actually business tier was less involved. However, comprehensive testing still needed to occur, checking that database entries with the same ID didn’t already exist, if an entry was to be added, or if an update action were to occur, that an entry with the given ID, DID exist.

Here is an example of the testing that I conducted on the booking process:

| Test | Input Data | Result | Expected |
| ---- | ---------- | ------------------------ | -------- |
Request booking for sessionthat doesn’t exist url: | bookTicket.xhtml?showing_id=10000 | Blank page displayed | YES |
| Access page while not logged in | (not logged in) | Logging screen called, page data not displayed | YES |
| Order no tickets | Enter 0 tickets for order | Validation error displayed | YES |
| Order 5 tickets | Enter 5 ticket for order | No error display | YES |
| Order 1000 tickets | Enter 1000 tickets for order | No validation error initially displayed, however on next page submit button disappears and “NO TICKETS LEFT!” message appears | YES |
| Order “A” ticket | Enter “A” for number of tickets | Booking fails, due to input not being a number | YES |
| Select no option for how to pay | Select neither of the “pay online” or “pay in person” radio buttons | Validation error display | YES |
| seatAvaliableMethod, input session id that doesn’t exist | seatAvaliableMethod, input session id that doesn’t exist | 0 returned | YES |
| Go through order process, and enter a number of tickets and session, for a given user of a database entry that already exists. | Enter a number of tickets and session, for a given user of a database entry that already exists. | Booking Failed | YES |
| Go through order process, and enter details into form to create a unique booking entry | enter details into form to create a unique booking entry | Booking Success | YES |

***

Here is an example of testing for the add user form

| Test | Input Data | Result | Expected |
| ---- | ---------- | ------ | -------- |
| Input all blank values | All blank values | Validation errors for all fields| YES |
| Password and confirm password values don't match | Password and confirm password value don't match | Validation error, input must match | YES | 
| input words into email field | Input words into email field | Form doesn’t submit, validation error, email must be in correct format | YES |
| Input words into phone number field | Input words into phone number field | Form doesn’t submit, phone number must be incorrect format | YES |
| Input phone number that is too short into phone number field | Input phone number that is too short into phone number field | Form doesn’t submit, phone number must be incorrect format | YES |
| Input phone number that is too long into phone number field | Input phone number that is too long into phone number field | Form doesn’t submit, phone number must be incorrect format | YES |
| Input email address that already exist in solution | Input email address that already exist in solution | User creation failed | YES | 
| Input unique email and correct field data into form | Input unique email and correct field data into form | Form submits, user successfully created | YES |

Testing like the testing listed above occur across the whole solution.
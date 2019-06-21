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
# DOCUMENTATION
* User Documentation
-Installation: 
* Required Software(Recommended): Eclipse Neon (Neon.3 Release (4.6.3)) whit Window-builder installed - Wampserver 3.1.3. 
## Configuration
### System Documentation:
  1. Install Eclipse Neon: [Installation Tutorial](https://www.youtube.com/watch?v=9EghTHWx1Ng)
  2. Install Wampserver: [Installation Tutorial](https://www.youtube.com/watch?v=olszRVbc0rk)
  3. Install Window-Builder for Neon: [Installation Tutorial](https://www.youtube.com/watch?v=eUBqwY1Hd7k)
  4. Initialize Wampserver >> Click on the tray icon >> and click on phpMyAdmin >> Login (User: root - Password: "Leave it Empty") click on Go.  
![](https://i.imgur.com/fwEyPZw.png)
![](https://i.imgur.com/7OalVna.png)
![](https://i.imgur.com/jongUWa.png)
  5. Go to the repository and download the Database file = `douglascarrental.sql`. This file in inside the Data Base branch on the repository.  

  6. Go back to phpMyAdmin page: Click import >> Choose the file from your PC >> and click on Go on the Bottom of the page >> after that the Database will be added to your database list and will be ready for use.  
![](https://i.imgur.com/HWnIfww.png)
  7. Now download the repository that you will find in: https://github.com/r1chardnguy3n/DouglasCarRental - And open it in your eclipse.
![](https://i.imgur.com/B64qRcl.png)
![](https://i.imgur.com/cQgppYs.png)
![](https://i.imgur.com/N4Tgeut.png)
  8. Take both of the jar files that are found inside the folder and installed on the project >> Right Click over project folder in Eclipse >> Properties >> Java build path >> Libraries Tab >> Add External Jars >> Select each Jar file >> Open >> Apply >> OK.
  9. Program Should be Working now, just click on Start the green round Button on Eclipse.  

  10. Go to register tap and enter the required information to create a new user.  

  11. Go to Login and use the information you just used to create your account(Email / Password).  

  12. If the information entered is correct the program will let you login and use the other features included, otherwise it will not let the user in.  


## Javadocs
* RegisterAndLogin.java: Is the main java file on it you will not only find the GUI but also the code for the login and register.  
* User.java: Is a Class that holds User information and retrieve it to the RegistrationAndLogin file.
* UserManagement.java: In this file you will find everything related to the query and the retrieving from the database.
* DouglasCarRentalMain.java: This is a quite simple Welcome window, it purpose will be to hold the main page of the program after a successful login.
* MySQLConexion.java: This is a connection file between the MySQL DB and the java project.

## References
* https://www.youtube.com/channel/UCwyiVarjQrkypXSFBLglzGQ/videos
* https://www.youtube.com/channel/UCnTRoRTUqFaYJrfqpA9dgpA/search?query=Tutorial+Java+y+MySQL
* https://www.youtube.com/watch?v=4B0XNThjO0E
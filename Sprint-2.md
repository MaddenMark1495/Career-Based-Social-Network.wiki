#Sprint 2

##Sprint 2 Milestones

####General

#####Updated Requirements Analysis and System Design 
[Requirements Analysis ](https://github.com/MaddenMark1495/Career-Based-Social-Network/blob/master/ReqsSprintDocs/Requirement%20Analysis%20and%20System%20Design-2.pdf)



####User Interface

- Sign-in and Registering page
- User Home Page
- Profile Editing page
- Profile View Page
- Search Page
- Job View Page
- Company View Page
- Group View Page
- University View Page

#####Interactive UI element 

Above are the different types of screens that a user will be able to see.
On the first page, which is the main page, signing in with a correct username and password by clicking the sign in button will take you to the second page. The second page is the version of your profile page that acts as your home page. To edit the profile, a user clicks the edit profile link from the nav bar to access the third page which allows users to edit all of their details. A user is then able to view the actual profile page by pressing the view profile link on the navigation bar, taking you to the fourth page. After signing into an account, a user is able to use the search bar. This takes the user to the fifth page, allowing them to see the search results. Clicking on one of the search results takes you to either a job opening page or one of the three organization pages to view all of its information.


Sign-in and Registering Page:
Username text field for containing the username.
Password text field for containing the password.
Sign in button is for submitting the username and password via SQL and PHP.
Four text fields contain first name, last name, username and password are required element for register new account.
Clicking Join button to submit the account information to database.
Duplicate Interactive UI element:
Since there are many duplicate buttons, I’ll only describe the duplicate button one time in order to make the description clear. These button appear in all the pages below.
Homepage button will lead user return to the homepage.
Searching bar contains the search keywords.
User info button will display user information in database after click.
Add photo button will read a photo file locally.
Share update button will update the user information.
Edit profile button is switch to the profile editing page.
View profile button is switch to profile view page.
Connection button is to see the account connection.
Group button is to view the groups are connected to the account.
User Home Page:
 Update photo button sends update query to the database in order to update the photo.
 Update status button sends update query to the database in order to update the status information.

Profile Editing Page:
Full name, occupation, city, states, school, summary, experience, education and skills text field contain the text will pass to the database via SQL.
Update Info and Update button will send query order to database to update the information.

Profile View Page:
The four text fields display the summary, background,recommendations, followed group information about this account user.

Search Page:
Home, search,account setting, edit profile, view profile,connections and groups button which are the same to the previous page.
The listed button in the left side of the page will display the results which only contain selected keyword.
Next page button will display the next nine.
View button will turn into job, company, group or university view page.

Job View Page:
The main content in the page is the description for the job in the text area in the page which is not editable for user.
Apply button will send request or notification to the specific user who post the job.
Save button will save the information of employer into database for checking later.

Company View Page:
Follow button will save the company information to the account, it can be implemented by store an ID of the company into the account database. 


Group View Page:
Text field displays the information about the group.
Join button will send a request to the administrator or any authorized people of the group, after the administrator or the authorized people accept the request, the user will be in the group.

University View Page:
Text field display the information such as website, contact email, phone number and  address about the university.
Follow button will save the company information to the account, it can be implemented by store an ID of the company into the account database. 

####Database

#####DDL

[Database Creation SQL](https://github.com/MaddenMark1495/Career-Based-Social-Network/blob/master/DDL/LinkedOut.sql)

[INSERT Statements](https://github.com/MaddenMark1495/Career-Based-Social-Network/blob/master/DDL/LO-Inserts.sql)

[UPDATE Statements](https://github.com/MaddenMark1495/Career-Based-Social-Network/blob/master/DDL/LO-Updates.sql)

[DELETE Statements](https://github.com/MaddenMark1495/Career-Based-Social-Network/blob/master/DDL/LO-Deletes.sql)


####Testing 


[Testing Document](https://github.com/MaddenMark1495/Career-Based-Social-Network/wiki/Testing-Document)


#####Unit Test

For Model:Database Testing

Check the ERD of the database, find out anything incorrect with relationship.
Insert, delete, edit data for the cell of each table in database.
Using SQL to output the data in the database.

For Controller: PHP code

Using php compiler to find the main problem of the code.
Writing the test function to check each function output correctly.
Using framework such as PHPUnit to help with unit test.
Input data into database from website and check that it was stored properly.


#####Integration Testing 

This test is to test program components integrate and interact as expected. We will use Bottom Up Testing to perform integration testing. Bottom-up testing is an approach to integrated testing where the lowest level components are tested first, then used to facilitate the testing of higher level components. The process is repeated until the component at the top of the hierarchy is tested. All the bottom or low-level modules, procedures or functions are integrated and then tested. After the integration testing of lower level integrated modules, the next level of modules will be formed and can be used for integration testing.
        	We may make the integration testing after every Unit Testing.
        	We need to make some components integrated. For example, PHP integrates with database, PHP integrates with HTML, various function integrates with database in HTML, functional requirements integrate with non-functional requirements.




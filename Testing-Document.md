# Testing
## User Acceptance Test
###Content
####Functional requirements:
* User can create accounts
* User can set up account type
* User can edit account profile
* User can post jobs:
* User can post job descriptions/requirements
* User can make jobs displayed on the job board:
* User can make the posted jobs sorted by time/type
* User can save Jobs 
* User can send Resume
####Non-functional requirements:
* User can has identification number
* User can receive email notifications
* User can search by university
* User can search by interests 
* User can search by location
* User can  review/edit resume online
* User can review/edit job descriptions 
* User can post comments to company
* User can post comments to person

####User Requirements
* The software needs to limit what users can or cannot see based on their being logged in or not and/or linked with someone or not. 
* Use $_SESSION variables to track users’ status across application usage. 
* Data - usernames, hashed passwords, links table (“friends”). 
* The software needs to provide registered users the ability to post resume-like work experience and education information. 
* Work experience table
* Education table
* The software needs to allow user to search jobs.
* The job information table
* The software needs to allow to use part of functionality without login


####System Requirements
* MySQL Database
* Web server with PHP enabled
* Javascript Libraries - jQuery, D3.js
* HTML, CSS





Testing Scenarios

[Testing Scenarios table](http://i.imgur.com/Us2qAAz.png?1)


##Unit Test

###For Model:Database Testing

Check the ERD of the database, find out anything incorrect with relationship.
Insert, delete, edit data for the cell of each table in database.
Using SQL to output the data in the database.

###For Controller: PHP code

Using php compiler to find the main problem of the code.
Writing the test function to check each function output correctly.
Using framework such as PHPUnit to help with unit test.


##Regression testing

Regression testing is a type of software testing that verifies that software that was previously developed and tested still performs correctly after it was changed or interfaced with other software. Changes may include software enhancements, patches, configuration changes, etc. During regression testing new software bugs or regressions may be uncovered. Sometimes a software change impact analysis is performed to determine what areas could be affected by the proposed changes. These areas may include functional and nonfunctional areas of the system. --Wikipedia

###Testing plan:
	Determining what is changed in the code and what is that changed mean to implement in the view. Run the program to check whether the implementation is the same as expect. Do the regression testing every time fix a bug or make enhancement to the code.




Integration testing
 
This test is to test program components integrate and interact as expected. We will use Bottom Up Testing to perform integration testing. Bottom-up testing is an approach to integrated testing where the lowest level components are tested first, then used to facilitate the testing of higher level components. The process is repeated until the component at the top of the hierarchy is tested. All the bottom or low-level modules, procedures or functions are integrated and then tested. After the integration testing of lower level integrated modules, the next level of modules will be formed and can be used for integration testing.
 
        	We may make the integration testing after the Unit Testing.
 
        	We need to make some components integrated. For example, PHP integrates with database, PHP integrates with HTML, various function integrates with database in HTML, functional requirements integrate with non-functional requirements.
        	
        	Verification tests:	Unit Testing
Regression testing
Integration testing
 
        	Validation tests:     	User acceptance testing
                                            	
 
        	
                                	
 
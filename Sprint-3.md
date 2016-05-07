#Sprint 3

##Sprint 3 Milestones

###Data Visualization
Data Visualization
We are planning on using the number of profile views users receive to create a “Top 10” chart.  If a user is not in the “Top 10” they will also see their personal rank.  Rather than running a script that blindly increments profile_view whenever a profile page is viewed we will want to check to make sure that the logged in user doesn’t match the profile being viewed.  This way a person cannot game the system by repeatedly viewing their own profile.  The “Top 10” will be a separate page in the app which queries the database to build the list.  Users will also be able to click on “Top 10” users to go view their profile.

###Edge Cases

Case 1:  There are no registered users to the app.
	In its current form the app will be completely secured behind login.  Therefore this case doesn’t matter because the pages cannot be accessed without logging in which requires being registered.  If there are no registered users at some point in time, it won’t matter because there would be no way to access any other pages of the app.

Case 2:  A user has no linked contacts.
	After logging in, a user can look at their list of linked contacts.  If they have none, they will simply get a friendly message that they don’t have any connections yet and some instruction to help them get started finding people to connect with.

Case 3:  Too many users accessing app simultaneously.
	The database currently has a limit of 4 simultaneous connections.  This is the free version of the MySQL DB through Microsoft Azure because it wouldn’t let us upgrade to the next tier (with a limit of 10 connections) without adding a credit card.  If more users are trying to use the app than the database can accept connections from, all users over the limit will not get connected to the database and will just see empty pages.  Besides the connection limit, the size of the database is extremely limited (0.02 GB) in the free version.
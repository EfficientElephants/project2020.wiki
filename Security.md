## Authentication

### Process
Setting up a secure authentication system for users had been one of our major struggles. We originally started with coding a system using bcrypt hashing. This worked perfectly fine. There was a page to signup and login, however, we were missing a page to change passwords. If a user forgot their password, well tough luck they would have to make a new account. Realizing this was an awful user experience, we had two options, find a way to verify users to reset passwords or switch to Google OAuth. We picked the latter. Already having our database setup and a lot of our app done it was difficult integrating OAuth into our app. Shortly after struggling for a week or two we tried the other option. We added the nodemailer module to help send verification links to users to reset passwords (If you user nodemailer in the future be sure to check your junk mail for the sent emails). This worked perfectly.

### Tools
* Bcrypt - hash passwords to store in DB and create a secure way to reset passwords
* Nodemailer - send verification links

### Other
React features - Private routes to protect certain routes from non-users. Only users that are logged in can access the app otherwise they are directed to the login page. 
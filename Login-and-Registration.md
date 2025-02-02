First I created the initial registration page by using phpMyAdmin to hold the tables for the users.
I then allowed them to create their accounts using the registration form.
I then hashed the passwords and connected the database to the registration form to the users table so a new column is made when users input their details.
Next I made the login page by making a new form for users to enter their details. 
The database is then queried to see if there is a user with the entered details in the columns of the table.
If there is a column, it is matched with the database and the user will be allowed to log in and a session is created.
Once that session is created, it is active until the user logs out (Destroys the connection).


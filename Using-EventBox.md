### How to use EventBox?

Requirements:

- You must know how to set server locally.
If you do not have any, there are free local server that you can find in web
	- WAMP server - http://www.wampserver.com/en/
	- XAMPP server - https://www.apachefriends.org/index.html	
- You must know Phpmyadmin
- You must have a browser

You must run your local server first.

There is a .sql file found in the sql directory.

Go to phpmyadmin by typing the text below in your browser

         localhost/phpmyadmin/

You must import the .sql file found in the sql directory in your database.

Learn how to import http://www.inmotionhosting.com/support/website/phpmyadmin/import-database-using-phpmyadmin.

After importing the .sql file

Create a folder named "EventBox" in your server root directory

	- if you use wamp (go to C:\wamp\www)
	- if you use xampp (go to C:\xamp\htdocs)

Copy the files gound in src directory and paste it in EventBox folder.

Root the url of EventBox in your browser

	   localhost/eventbox/

and Sign in in your default account

	Username: User001
	Password: Userpass001
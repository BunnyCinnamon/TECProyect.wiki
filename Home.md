##Welcome to the TECProyect wiki!

###If you dont have the database then you cant test this fully functioning...

To begin with:
- 1.- Start MYSQL Command Line Client
- 2.- Copy and paste contents of text file
- 3.- ???
- 4.- Let MYSQL do the thing
- 5.- Profit

Then you want to change the BD.properties file:
- ip_address=localhost --> *IP Address of your database, if its hosted in your own computer use localhost, if not... :(*
- db_name=Biblioteca --> *Name of Data Base, wich is Biblioteca in the text file.*
- user=root --> *User for your MYSQL Command Line Client.*
- password=2688164 --> *Password for your MYSQL Command Line Client.*
- port_service=3306 --> *Change this to whathever your MYSQL port uses, I use 3308, but 3306 is more common.*
- driver=com.mysql.jdbc.Driver --> *Dont change this*
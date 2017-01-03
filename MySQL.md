To develop this project, we create a MySQL DataBase using XAMPP.

1.	Create Data Base: 
a.	Since phpMyAdmin, have a graphic environment we went to the tap “Create New DataBase”
b.	We gave the name: db_warehouse; db is for DataBase and warehouse for the project name; This way, the name of the database can tell us that it is a database from project Warehouse.
c.	Select the button “Create”.
2.	Create Tables:
a.	After creating the database, phpMyAdmin ask for the name of first table. We gave the name: t_sex; t is for table and sex is for sex of the style of cloth.
b.	Select the number of columns that this table will have, in this case will be 3.
c.	Select the button “Go”.
3.	Create the columns of the Table:
a.	We need to provide the name of each column, for this table we have: id_sex, sex and sex_logo; id stands for the identification number, sex for the name of the sex (Man, Woman or Unisex) and logo for the image location we are using to show in the webpage.
b.	Also, we need to give the type of value each column, id_sex is Int (Integer Number), sex is Varchar(6) (Variable-Length: 6) and sex_logo is Varchar(150) (In sex_logo we are storing the Image location, no the image itself). 
c.	Then we need to specify the Primary Key of this table which is id_sex, by clicking in phpMyAdmin the option Index and choosing from the list: PRIMARY.




d.	as we can see in the next image:
![](https://postimg.org/image/vpsc8u86x/)
db_warehouse Structure.

Taking care of the normalization of the database by creating proper relational keys.


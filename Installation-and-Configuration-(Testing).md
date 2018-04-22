# **Setup Instructions**
* Clone this project repository in a local directory.
* Open Intellij IDEA (recommended) or STS.

![](https://github.com/AkshatShukla/cs5200_spring2018_DBMS_Project/blob/master/Screenshots/Screen%20Shot%202018-04-22%20at%206.59.50%20PM.png)

* Click on import project and select the _moovi_ folder.

![](https://github.com/AkshatShukla/cs5200_spring2018_DBMS_Project/blob/master/Screenshots/Screen%20Shot%202018-04-22%20at%207.00.32%20PM.png)

* Import this as a _Maven Project_. Click next.

![](https://github.com/AkshatShukla/cs5200_spring2018_DBMS_Project/blob/master/Screenshots/Screen%20Shot%202018-04-22%20at%207.00.44%20PM.png)

* Leave the default settings as it is. Click next.

![](https://github.com/AkshatShukla/cs5200_spring2018_DBMS_Project/blob/master/Screenshots/Screen%20Shot%202018-04-22%20at%207.00.56%20PM.png)

![](https://github.com/AkshatShukla/cs5200_spring2018_DBMS_Project/blob/master/Screenshots/Screen%20Shot%202018-04-22%20at%207.01.08%20PM.png)

* Click finish and the project now opens up, loading the dependencies.

![](https://github.com/AkshatShukla/cs5200_spring2018_DBMS_Project/blob/master/Screenshots/Screen%20Shot%202018-04-22%20at%207.01.30%20PM.png)

***

# **Schema Creation and Running**
* Open MySQL Workbench and on your localhost, create the schema named _**moovi**_.
* In the project, navigate to moovi>src>resources>application.properties and enter your localhost username and password to access the schema you created in the step before.

![](https://github.com/AkshatShukla/cs5200_spring2018_DBMS_Project/blob/master/Screenshots/Screen%20Shot%202018-04-22%20at%207.14.12%20PM.png)

* Run the MooviApplication file. This will populate the moovi schema in the localhost with all the required tables.
* Go to MySQL Workbench and refresh the schema. Create a new query:

INSERT INTO \`moovi\`.\`user\`
(`dtype`,
`dob`,
`email`,
`first_name`,
`last_name`,
`password`,
`username`)
VALUES
("Admin","22-04-2018","admin@gmail.com","admin","admin","admin","admin");

* Open your browser and enter URL as: 
> https://localhost:8080/

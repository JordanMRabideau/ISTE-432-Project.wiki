Following is the steps for installation:

## Database

### Requirements
* MySQL 8.0+

### Setup
The first step in installation is to download and setup the database. The database we used is MySQL 8.0 which can be found [here](https://dev.mysql.com/downloads/installer/). After downloading the appropriate MySQL installation, follow the steps in the downloaded wizard to complete your MySQL installation. 

After MySQL has been installed, download and run the following SQL [script](https://github.com/JordanMRabideau/ISTE-432-Project/blob/main/dump/create_databasev8.sql).<br>
Once the database has been created, source the "preliminary_data" script found in the same directory


## API

### Requirements
* Node.js

### Setup
Once the database has been initialized and populated with data, pull down a copy of the API code found [here](https://github.com/JordanMRabideau/ISTE-432-Project). While in the API's root directory, install all dependencies by running
```bash
npm i
```

Create a .env file with the following format:
```
STATUS=DEVELOPMENT
HOST=**The database host, defaults to 'localhost'**
USER=**Your database username, defaults to 'root'**
PORT=**The port you'd like the server to run on, defaults to 3000**
PASSWORD=**Your MySql password**
```

Once your .env file has been created, run
```bash
npm run start
```
in your terminal.

## Front-End

### Admins
Open index.html from the admin repository and log in.<br>
Professor Zilora's log-in:
* Member ID: 01
* Password: zilora01

### Clients / Voters
Open index.html from the Front-End repository
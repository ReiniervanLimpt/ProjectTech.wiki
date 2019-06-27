# built using nodejs

## Foodlove
In the current version of foodlove users can register by submitting their favourite food and place to eat, passwords are hashed for safety and reasons. All data is stored in the cloud. Users can use the filter option in matches to look for someone who enjoys eating the selected cuisine.
***


## required packages
* Express
>  Express is used for serving up webpages through HTTP requests, it is also used for assigning user sessions to users who are logged in allowing them to see other registered users.

* express-session
>  after logging in users are assigned a session (cookie) identifying them as the user they are logged in as 

* bodyparser
>  Extracts the data from forms submitted by a POST requests, it parses the data into useable data in my database.

* mongoDB
>  MongoDB is the database in which i store my data, after having it run locally for a while i have now made a collection on a mongoDB Atlas cloud server

* argon2
>  Argon2 hashes the passwords of users registering to the webapp, the hash is later used to check if the password matches the one the user submits while logging in.
***


## how to install Foodlove

1: make sure you have **node** installed. install mongoDB using `brew install mongodb`

2: clone the repo by typing this in your **terminal**: `git clone https://github.com/ReiniervanLimpt/ProjectTech.git`

3: install the application with `npm install`

4: create the .env file, this file stores your valuable information to connect to databases.
create by typing `touch .env`
_the code for running a local database is commented out, to run locally it needs the .env file which requires the following fields_

* `DB_HOST=// [localhost]`
* `DB_USER=// [root]`
* `DB_NAME=// [your db name]`
* `DB_PASSWORD=// [your db password]`
* `SESSION_SECRET= [your session secret]`

***

My webapp is deployed with a database stored on mongoAtlas, this is a cloud service allowing the db to be accessed from everywhere. To access your atlas db i would recommend adding 2 more values in the .env file, for instance:

* `DB_ATLAS_USER= [incorporate this username in the connection url to your MongoClient (process.env.DB_ATLAS_USER)]`
* `DB_ATLAS_PASSWORD= [incorporate this password in the connection url to your MongoClient (process.env.DB_ATLAS_PASSWORD)]`
* `your connection string would lookg like this:` 
> "mongodb+srv://" + process.env.DB_ATLAS_USER + ":" + process.env.DB_ATLAS_PASSWORD + "@foodlove-i09d7.mongodb.net/test?retryWrites=true&w=majority"

![database structuur_Tekengebied 1](https://user-images.githubusercontent.com/36195440/60253820-12a48400-98cd-11e9-85cf-032cfafcee30.png)


I used the following tutorial to host my database: https://codeforgeek.com/mongodb-atlas-node-js/


***


5: make the directory in which you will place your database: `mkdir db`, open mongo for connections: `mongod --dbpath db`
if everything goes right the terminal should read: waiting for connections on port <your specified port>
(from backend-lecture-4 slides)

6: Foodlove is now ready to use, write `npm start` and visit your localhost in the browser!

** included files

![structure_Tekengebied 1](https://user-images.githubusercontent.com/36195440/58917014-87006300-8725-11e9-8cc6-54ffac917305.png)





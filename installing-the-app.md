# guide to app install

### To use this app,you need to have 'node.js' and 'git' installed on your device.

clone this repository to your local folder

```bash
https://github.com/ashleyKeuning/Matching-App.git 
```

install the packages
```bash
npm install 
```

to run the server
```bash
npm start 
```
 and go to http://localhost:3000

you are now able to use the app 

## database

create a database with:

Database name is profielen

Collection Name is profiel and likes

and add [this Json](https://github.com/ashleyKeuning/Matching-App/blob/main/profielen.json) file to the database

## .env 
Create a .env in your matching-app dictionary via your text editor and paste the following code in the .env file
``` bash
mongodb+srv://ashley:<password>@cluster0.le4yq.mongodb.net/myFirstDatabase?retryWrites=true&w=majority 
```
enter your password inside the <> and remove the <> and replace "myFirstDatabase with the database name "profielen"


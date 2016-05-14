# CountryCity API
CountryCity API is a REST API to get names of all the countries in the world. It can also be used to get names of all the cities in a country.

### Installing the API
- Download the countrycity API using [composer](https://getcomposer.org/download/) by executing the command below.
```
composer global require codeyeah/countrycity "master-dev"
```
- Install the countrycity API using by executing the command below.
```
composer create-project codeyeah/countrycity countrycity "master-dev" --prefer-dist
```
- Download and install MongoDB from [here](https://www.mongodb.org/downloads#production)
- Start MongoDB server by executing the below command.
```
mongod --dbpath {countrycityapipath}/data/db
```
- Install MongoDB pecl extension by following installation instruction from [here](http://php.net/manual/en/mongodb.installation.php)
- You are all set.

### Get All Countries
```
/get/countries/
```

### Get All Cities in a Country
```
/get/cities/{countryName}
```

### Error Format
```json
{"error":"true", "message": "error message here"}
```                

Stack:
- React Expo
- Google Maps API
- PostgREST
- PostgreSQL

** Google Map API is not in the Git repository due to it required linking with bank accounts **
* This may result in the physical application to not work without Google API code, to see usage refer to video demonstration in interactive prototype 5.1.
* If user have Google map api, remove the usage of .env file (not supported with expo) replace API placeholder with your own. 

To run our app:
- Clone git
- npm install
- npx expo start

## Database Schema Design
The database schema being used for the semi-functional prototype is hosted on UQ Zones, using a PostgREST API. PostgreSQL is the DBMS being used for this prototype. Please see the following image to see the relationships between our database tables.
![image](https://github.com/user-attachments/assets/45787d42-c5b6-4326-a56b-ee054240f95a)

## Google Maps API 
Geo fetching was used for physical screen. Without Google map API key, the map screen will not work. API keys are not in the git hub due to privacy as it can be misused, providing a lack of data security and promoting unethical use.


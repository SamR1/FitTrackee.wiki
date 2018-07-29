This application is written in Python (API) and Javascript (client):
- API:
  - Flask
  - [gpxpy](https://github.com/tkrajina/gpxpy) to parse gpx files
  - [staticmap](https://github.com/komoot/staticmap) to generate a static map image from gpx coordinates
  - [python-forecast.io](https://github.com/ZeevG/python-forecast.io) to fetch weather data from [Dark Sky](https://darksky.net) (former forecast.io)
- Client:
  - React/Redux
  - [Leaflet](https://leafletjs.com/) to display map
  - [Recharts](https://github.com/recharts/recharts) to display charts with elevation and speed  

Sports and weather icons are made by Freepik from www.flaticon.com.


### Prerequisites
* PostgreSQL database
* Python 3.6+
* [Yarn](https://yarnpkg.com) and [serve](https://github.com/zeit/serve)
* API key from [ThunderForest](http://thunderforest.com)
* API key from [Dark Sky](https://darksky.net/dev) [not mandatory]

### Installation 
The following steps describe an installation on Linux systems (tested on Debian and Arch).  
On other OS, some issues can be encountered and adaptations may be necessary.

#### Dev environment
- Clone this repo:
```bash
$ git clone https://github.com/SamR1/FitTrackee.git
$ cd FitTrackee
```

- Create the database:
```bash
$ psql -U postgres
psql (10.4)
Saisissez « help » pour l'aide.

postgres=# \i fittrackee_api/db/create.sql
psql:fittrackee_api/db/create.sql:1: NOTICE:  database "fittrackee" does not exist, skipping
DROP DATABASE
psql:fittrackee_api/db/create.sql:2: NOTICE:  database "fittrackee_test" does not exist, skipping
DROP DATABASE
CREATE DATABASE
CREATE DATABASE
CREATE ROLE
GRANT
GRANT
postgres=# \q
```

- Update **Makefile.config.yml** file if needed and copy/paste the **ThunderForest** and **Dark Sky** API keys value in **Makefile.custom.config.yml** file (see example) 

- Install Python virtualenv, React and all related packages and initialize the database:
```bash
$ make install-dev
$ make init-db
```

- Start the server and the client:
```bash
$ make serve
```
Open http://localhost:3000 and login (the email is `admin@example.com` and the password `mpwoadmin`) or register

#### Prod environment
- Download the last release (for now it is the beta release v0.1):
```bash
$ wget https://github.com/SamR1/FitTrackee/archive/v0.1.0-beta.tar.gz
$ tar -xzf v0.1.0-beta.tar.gz
$ mv FitTrackee-0.1.0-beta FitTrackee
$ cd FitTrackee
```

- Create the database:
```bash
$ psql -U postgres
psql (10.4)
Saisissez « help » pour l'aide.

postgres=# \i fittrackee_api/db/create.sql
psql:fittrackee_api/db/create.sql:1: NOTICE:  database "fittrackee" does not exist, skipping
DROP DATABASE
psql:fittrackee_api/db/create.sql:2: NOTICE:  database "fittrackee_test" does not exist, skipping
DROP DATABASE
CREATE DATABASE
CREATE DATABASE
CREATE ROLE
GRANT
GRANT
postgres=# \q
```

- Update **Makefile.config.yml** file if needed and copy/paste the **ThunderForest** and **Dark Sky** API keys value in **Makefile.custom.config.yml** file (see example) 

- Install Python virtualenv, React and all related packages and initialize the database:
```bash
$ make install
$ make init-db
```

- Build the client:
```bash
$ make build-client
```

- Start the server and the client:
```bash
$ make run
```
Open http://localhost:3000, log in as admin (the email is `admin@example.com` and the password `mpwoadmin`) and change the password

### Upgrade
`TODO`
# 04-Kubernetes
The documentation is available in German under [doc/Lab04 - Kubernetes.pdf](./doc/Lab04%20-%20Kubernetes.pdf).

# Resources
This project contains the following resources for students:
- K8s Lab: api und web container images and temporary deploy token to access registry images
  - Deploy token 2024: 
    - username: cldinf-hs24
    - password: gldt-Xit4vurMv-sCir_BByyL

  - web: registry.gitlab.ost.ch:45023/ins-stud/cldinf/resources/web:1.0.1
  - api: registry.gitlab.ost.ch:45023/ins-stud/cldinf/resources/api:1.0.1

*Simple three tier application using new technologies.*
# Three Tier Application
Simple three tier application. The web application requests the api, which then makes a query to the connected database system. The application can only work if all components are configured correctly.
```
  ┌──────────────┐       ┌──────────────┐      ┌──────────────┐
  │              │       │              │      │              │
  │              │       │              │      │              │
  │              │       │              │      │              │
  │     web      ├──────►│     api      ├─────►│   database   │
  │              │       │              │      │              │
  │              │       │              │      │              │
  │              │       │              │      │              │
  └──────────────┘       └──────────────┘      └──────────────┘
```
## Web
Simple web application written with NodeJS. The application starts the webserver on port `8080` by default.

### Configuration
The web application can be configured with several environment variables listed below:
|Env Variable|Description|Mandatory|
|---|---|---|
|PORT|Listening Port|No|
|MODULE_NAME|Module Name|Yes|
|GROUP_NAME|Group Name|Yes|
|API_HOST|API Host Address|Yes|
|API_PORT|API Host Port|Yes|

## API
Simple api application written in Go. The application starts the webserver on port `8000`.

|Path|Description|
|---|---|
|`/time`|Makes a query to get the time from the connected database.|
|`/healthz`|Delivers a response which indicates the health of the application.|

### Configuration
The api application can be configured with several environment variables or directly over dedicated files. Dedicated files will have precedence over the Environment variables.

The following environment variables can be used:
|Env Variable|Description|Mandatory|
|---|---|---|
|PG_USER|PostgreSQL User|Yes (one of PG_USER or PG_USER_FILE)|
|PG_USER_FILE|Path to file containing PostgreSQL User|Yes (one of PG_USER or PG_USER_FILE)|
|PG_PASSWORD|PostgreSQL Password|Yes (one of PG_PASSWORD or PG_PASSWORD_FILE)|
|PG_PASSWORD_FILE|Path to file containing PostgreSQL Password|Yes (one of PG_PASSWORD or PG_PASSWORD_FILE)|
|PG_DATABASE|PostgreSQL Database|Yes (one of PG_DATABASE or PG_DATABASE_FILE)|
|PG_DATABASE_FILE|Path to file containing PostgreSQL Database|Yes (one of PG_DATABASE or PG_DATABASE_FILE)|
|PG_HOST|PostgreSQL Host Address (IP or DNS)|Yes (one of PG_HOST or PG_HOST_FILE)|
|PG_HOST_FILE|Path to file containing PostgreSQL Host Address (IP or DNS)|Yes (one of PG_HOST or PG_HOST_FILE)|
|PG_PORT|PostgreSQL Host Port|No (defaults to: `5432`)|
|LOG_PATH|Log File Path|No (defaults to: `/tmp/cldinf-tta.log`)|
|DEBUG|Boolean Value|No (when set to true all logs will be printed to `stdout`)|

As an alternative to passing sensitive information via environment variables, `_FILE` may be appended to some of the previously listed environment variables, causing the initialization script to load the values for those variables from files present in the container.
Currently, this is only supported for:
- `PG_USER`
- `PG_PASSWORD`
- `PG_DATABASE`
- `PG_HOST`

## Database
For the database a single `PostgreSQL` database is used.  

Have a look at the [Docker Hub](https://hub.docker.com) for the current tags and images.
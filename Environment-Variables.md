## What is .env
- https://dev.to/jakewitcher/using-env-files-for-environment-variables-in-python-applications-55a1

## TT .env
### Sample
 - https://github.com/mraniki/tt/blob/main/config/env.sample

### Details
variable for log level change (DEBUG|INFO|WARNING)
* LOGLEVEL
variable for log level change (DEBUG|INFO|WARNING)

* DB_URL
Variable for loading a remote config which can be useful in some PaaS cloud platform deployment. Check https://github.com/ripienaar/free-for-dev#paas

* TK
* CHANNEL_ID
Variables for bot parameter (TG/DISCORD only)

* PORT=8080
* HOST=0.0.0.0
Variables for FAST API webserver port and IP 

* TOKENLIST='https://raw.githubusercontent.com/mraniki/tokenlist/main/testnet.json'
Variable for custom testnet tokenlist
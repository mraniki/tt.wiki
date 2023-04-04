## What is .env
- https://dev.to/jakewitcher/using-env-files-for-environment-variables-in-python-applications-55a1

## TT .env
### Sample
 - https://github.com/mraniki/tt/blob/main/config/env.sample

### Details
* LOGLEVEL

variable for log level change (DEBUG|INFO|WARNING)

* DB_URL

Variable for loading a remote config which can be useful in some PaaS cloud platform deployment. Check https://github.com/ripienaar/free-for-dev#paas

* TK
* CHANNEL_ID

Variables for bot parameter (TG/DISCORD only)

* PORT
* HOST

Variables for FAST API webserver port and IP 

* TESTTOKENLIST

Variable for a custom testnet tokenlist following tokenlist.org format
example:
 - https://raw.githubusercontent.com/mraniki/tokenlist/main/testnet.json

* TOKENLIST

Variable for custom tokenlist following tokenlist.org format
example: 
 - https://raw.githubusercontent.com/viaprotocol/tokenlists/main/all_tokens/all.json
 - https://raw.githubusercontent.com/mraniki/tokenlist/main/all.json
## Name and Location
Config is name db.json and must be located in config folder
Sample: https://github.com/mraniki/tt/blob/main/config/sample_db.json

## Global
This part cover generic parameters:
* defaultenv: name of the messaging platform nickname being used for the bot start. the name must be listed in the bot part of the config
* defaultex: Exchange being loaded as default value, the exchange must be listed in the DEX or CEX config part
* defaulttestmode: Boolean to launch in sandbox / testnet mode or not 

```    "global":
    {
        "1":
        {
            "defaultenv": "TALKY01",
            "defaultex": "huobi",
            "defaulttestmode":"False"
        }
    },
```
## Bot
This part cover, the messaging platform bot config:
* service: name of the messaging platfrom where the bot has been created, value expected: matrix, tgram, telethon and discord
* token: bot token created (e.g. Xgewt543S1243645646O)
* channel: channel id for the bot (e.g. telegram -1045234285689)
* env: nickname of the bot details which can be use in the global config, this is useful if you have multiple bots.
* hostname: required for matrix bot
* user: required for matrix bot
* pass: required for matrix bot
* webhook_id: required for discord bot
* webhook_token:required for discord bot
* api_id: required for telethon bot
* api_hash: required for telethon bot

```
    "bot":
    {
        "0":
        {
            "service":"tgram",
            "token": "abc",
            "channel": "abc",
            "env": "TALKY01",
            "hostname":"",
            "user": "",
            "pass": "",
            "webhook_id":"",
            "webhook_token":"",
            "api_id":"",
            "api_hash":""
        },
```

## CEX
CEFI information of your exchange, refer to [CCXT documentation](https://docs.ccxt.com/)
* name: CCXT id of the CEFI exchange, refer to https://docs.ccxt.com/#/Exchange-Markets for you exchange id (e.g. Binance id is `binance`)
* api: API key of your CEFI exchange
* secret: API secret of your CEFI exchange
* password: API password of your CEFI exchange (for some exchange such as Kucoin)
* testmode: Boolean to define sandbox (test) status of the configuration
* defaultType: market type. Value must be `spot`, `future`, `margin`, `swap` and `option`
* ordertype: order type, Value can be `market`, `limit` or undefined/None/null
```
        "1":
        {
            "name": "huobi",
            "api": "abc",
            "secret": "abc",
            "password": "",
            "testmode": "False",
            "defaultType": "future",
            "ordertype": "MARKET"
        }
```

## DEX

```
    "dex":
    {
        "1":
        {
            "name": "pancake",
            "walletaddress": "abc",
            "privatekey": "abc",
            "version": "uni_v2",
            "networkprovider": "bsc-dataseed.binance.org",
            "router": "0x10ED43C718714eb63d5aA57B78B54704E256024E",
            "testmode": "False",
            "abiurl":"https://api.bscscan.com/api",
            "abiurltoken":"abc",
            "basesymbol":"BUSD",
            "gasLimit":"300000",
            "gasPrice":"5",
            "chainId":"56"
        },
```

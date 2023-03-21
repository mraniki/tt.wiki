## Part 0 Name and Location
Config is name db.json and must be located in config folder
Sample: https://github.com/mraniki/tt/blob/main/config/sample_db.json

## Part 1 Global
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
## Part 2 Bot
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
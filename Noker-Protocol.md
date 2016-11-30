This page describes the protocol which is used in the communication between the **server** and **bot**.

# Registration
## Game-server endpoints:
### register
Content:
```
{
hostname: ...,
port: ...,
playerName: ...
}
```
* If playerName is not set in register then a new name is generated and send back to the bot.
* If playerName is a duplication then a new name is generated/altered and send back to the bot.
* If hostname or port is not correct, then the player will be anyway registered.
* If hostname or port is missing then this message will be ignored.

## Bot endpoints

### /info
Content:
```
{
"Registration confirmed",
playerName: ...,
(maybe here a seed)
}
```

### /error
Content:
```
{
"Registration closed"
}
```

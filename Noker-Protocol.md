This page describes the protocol which is used in the communication between the **server** and **bot**. Messages from both sides send its messages to specific REST endpoints at the other end.

* [Registration events](https://github.com/Zuehlke/HouseOfCards/wiki/Noker-Protocol#registration-events)
* [Game events](https://github.com/Zuehlke/HouseOfCards/wiki/Noker-Protocol#game-events)

# Registration events

Preconditions:

1. Registration is open.

## Game-server endpoints
### /register
Content:
```
{
    hostname: "...",
    port: ...,
    playerName: "..."
}
```
Use-cases:

1. If playerName is not set in register then a new name is generated and send back (via **/registration_info**) to the bot.
1. If playerName is a duplication then a new name is generated/altered and send back (via **/registration_info**) to the bot.
1. If hostname or port is missing then this message will be ignored. (Null or empty doesnt matter)
1. If hostname or especially port (0-65'535) is not correct, then the registration will be ignored.
1. If hostname seems correct (no validation possible) and port is correct, then the player will be registered.
1. If registration is closed, then 3 and 4 will be still checked and in a valid case a message to the bot-endpoint **/error** will be send.

## Bot endpoints

### /registration_info
Content:
```
{
    infoMessage: "Registration confirmed",
    playerName: ...,
    uuid: "123e4567-e89b-..."
}
```

### /error
Content:
```
{
    errorMessage: "Registration closed"
}
```
# Game events

Preconditions:

1. Registration is closed.
2. Game started.

## Game-server endpoints
### /set
Content:
```
{
    uuid: "123e4567-e89b-...",
    amount: 25
}
```

### /fold
Content:
```
{
    uuid: "123e4567-e89b-..."
}
```

## Bot endpoints

### /match_started
Content:
```
{
    match_players: [{
        name: "player1",
        stack: 200
    }, {
        name: "player2",
        stack: 200
    }, {
        name: "player3",
        stack: 200
    }],
    dealer: "player1",
    your_money: 200
}
```

### /round_started
Content:
```
{
    round_number: 1,
    round_players: [{
        name: player1,
        stack: 200
    }, {
        name: player2,
        stack: 200
    }],
    round_dealer: "player1"
}
```

"round_dealer" is used when the actual dealer has folded in the first round.

### /yourturn
Content:
```
{
    minimum_set: 42,
    maximum_set: 200,
    pot: 320,
    your_cards: [7],
    active_players: [{
        name: player1,
        stack: 200
    }, {
        name: player2,
        stack: 200
    }]
}
```

### /player_set
Content:
```
{
    player: "player1",
    amount: 25
}
```

### /player_folded
Content:
```
{
    player: "player1"
}
```

### /round_finished
Content:
```
{
    NO CONTENT
}
```

### /showdown
Content:
```
{
    cards: [{
        player1: [6, 8]
    }, {
        player2: [11, 13]
    }]
}
```

Use-cases:

1. Showdown is only send when after the second round there is more than one round_player left.

### /match_finished
Content:
```
{
    pot: 840,
    winners: [player1]
}
```

Use-cases:

1. If a player that is not the active player sends a message, that message is ignored. -> no response.
1. If the active player sends an invalid message (invalid set amount or unknown message) then the player automatically folds (too low amount or too high amount doesn't matter).
1. If the active player does not response after a predefined period of time, the player automatically folds.
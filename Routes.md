_Note: The following requests will assume that **access-token**, **client**, **uid** and **expiry** is set in the request header unless stated otherwise._

## Users
    GET      /users                       
    GET      /users/:id
    PATCH    /users/:id
    PUT      /users/:id

## Weapons
    GET      /weapons
    POST     /weapons?name='plastic bowl'
    PATCH    /weapons/:id
    PUT      /weapons/:id
    DELETE   /weapons/:id

## Places
    GET      /places
    POST     /places?name='somewhere-over-the-rainbow'
    GET      /places/:id
    PATCH    /places/:id
    PUT      /places/:id
    DELETE   /places/:id

## Rounds
    GET      /game/rounds
    POST     /game/rounds?user_ids=[x,y,z]
    GET      /game/rounds/:id
    PATCH    /game/rounds/:id
    PUT      /game/rounds/:id
    DELETE   /game/rounds/:id

## Players
    GET      /game/rounds/:round_id/players
    GET      /game/players/:id

## Kills
    PUT      /game/kills/:id/confirm
    PUT      /game/kills/:id/oppose
    GET      /game/rounds/:round_id/kills
    POST     /game/rounds/:round_id/kills?victim_id=x

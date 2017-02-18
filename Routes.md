_Note: The following requests will assume that **access-token**, **client**, **uid** and **expiry** is set in the request header unless stated otherwise._

## Users
    GET      /users
    GET      /users/:id
    PATCH    /users/:id
    PUT      /users/:id

`GET /users` _is [ransackable](https://github.com/activerecord-hackery/ransack) on username, first_name, last_name and email_
## Weapons
    GET      /weapons
    POST     /weapons?name='plastic bowl'
    PATCH    /weapons/:id
    PUT      /weapons/:id
    DELETE   /weapons/:id

`GET /weapons` _is [ransackable](https://github.com/activerecord-hackery/ransack) on name_
## Places
    GET      /places _[ransackable](https://github.com/activerecord-hackery/ransack) on name_
    POST     /places?name='somewhere-over-the-rainbow'
    GET      /places/:id
    PATCH    /places/:id
    PUT      /places/:id
    DELETE   /places/:id

`GET /places` is [ransackable](https://github.com/activerecord-hackery/ransack) on name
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

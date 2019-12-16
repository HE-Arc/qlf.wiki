# API - Routes

## User

| Route          | Method | Description              | Input                                                                  | Output         |
|----------------|--------|--------------------------|------------------------------------------------------------------------|----------------|
| user           | GET    | Returns the user info    |                                                                        | The user info  |
| changeName     | POST   | Update the username      | The new username                                                       | Request status |
| changePassword | POST   | Update the user password | The current password, the new password , the new password confirmation | Request status |

## Game

| Route        | Method       | Description                             | Input            | Output                          |
|--------------|--------------|-----------------------------------------|------------------|---------------------------------|
| games        | GET          | Returns all the games                   |                  | All the games                   |
| games/{game} | GET          | Returns the game                        | The game         | The game info                   |
| games        | POST         | Creates a new game                      | The game inputs  | Request status                  |
| games/{game} | PUT or PATCH | Updates the game                        | The game         | Request status                  |
| getGamesUser | GET          | Returns the games belonging to the user |                  | The games belonging to the user |
| joinGame     | POST         | The user joins the game                 | The game to join | Request status                  |

## Gamesheet

| Route                  | Method | Description                | Input         | Output             |
|------------------------|--------|----------------------------|---------------|--------------------|
| gamesheets             | GET    | Returns all the gamesheets |               | All the gamesheets |
| gamesheets/{gamesheet} | GET    | Returns the gamesheet      | The gamesheet | The gamesheet info |
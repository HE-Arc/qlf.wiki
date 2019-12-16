# API - Routes

## User

| Route          | Method | Description              | Input                                                                  | Output         |
|----------------|--------|--------------------------|------------------------------------------------------------------------|----------------|
| user           | GET    | Returns the user info    |                                                                        | The user info  |
| changeName     | POST   | Update the username      | The new username                                                       | Request status |
| changePassword | POST   | Update the user password | The current password, the new password , the new password confirmation | Request status |
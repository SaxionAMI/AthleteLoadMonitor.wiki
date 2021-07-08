- [User](#user)
- [Club](#club)
- [Team](#team)
- [Trainer](#trainer)
- [Player](#player)
- [Image](#image)
- [Menu](#menu)

## User

**Login**

| URL | /api/auth/login |
| --- | --- |
| Method | POST |
| Secured | No |
| Content-type | application/json |
| Request body | { "email": "email@email.com", "password": "password" } |
| Response | { "access_token": "UsImlhdCI6MTYxNzI5..." } |
| Response codes | 200, 401 |
| Description | Authenticates user. Returns acess_token that can be used to access protected endpoints |

**User info**

| URL | /api/auth/user |
| --- | --- |
| Method | GET |
| Secured | Yes |
| Response | { "_id": "6065fd755f08ae1fd8245fb1", "club_ids": ["6065fd81df65fc2d6f9bd72a"], "team_ids": ["6065fd81df65fc2d6f9bd72a"], "email": "email@email.com", "image_url": "http://localhost:5000/api/image/defaultavatar.png", "role": 0} |
| Response codes | 200, 401, 500 |
| Description | Provides information about the authenticated user. |

**Edit user**

| URL | /api/user |
| --- | --- |
| Method | PUT |
| Secured | Yes |
| Request params | - |
| Content-type | multipart/form-data |
| Request body | user_id: textpassword: textimage: file |
| Response | { "updated ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 200, 401, 500 |
| Description | Updates information of the user. Password or image file. |

## Club

**Create club**

| URL | /api/club |
| --- | --- |
| Method | POST |
| Secured | Yes, only with the administrator role |
| Request params | - |
| Content-type | multipart/form-data |
| Request body | name: textimage: file |
| Response | { "created ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 201, 401, 500 |
| Description | Creates a new club in the system. |

**Delete club**

| URL | /api/club |
| --- | --- |
| Method | DELETE |
| Secured | Yes, only with the administrator role |
| Request params | club_id |
| Response | { "deleted ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 200, 401, 500 |
| Description | Deletes club in the system based on the provided id. |

**Update club**

| URL | /api/club |
| --- | --- |
| Method | PUT |
| Secured | Yes, only with the administrator role |
| Request params | - |
| Content-type | multipart/form-data |
| Request body | _id: textname: textimage: file |
| Response | { "updated ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 200, 401, 500 |
| Description | Updates information of the club. |

**Get all clubs**

| URL | /api/club/all |
| --- | --- |
| Method | GET |
| Secured | Yes, only with the administrator role |
| Request params | - |
| Response | [{ "_id": "6065fd755f08ae1fd8245fb1", "image_url": "http://localhost:5000/api/image/defaultteam.png", "name": "clubName" }] |
| Response codes | 200, 401, 500 |
| Description | Provides all clubs in the system. |

**Create club admin**

| URL | /api/club/admin |
| --- | --- |
| Method | POST |
| Secured | Yes, only with the administrator role |
| Request params | - |
| Content-type | multipart/form-data |
| Request body | email: textclub_id: textimage: file |
| Response | { "created ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 201, 401, 500 |
| Description | Creates a new club admin in the system and sends an email with a password to the newly created user. |

**Delete club admin**

| URL | /api/club/admin |
| --- | --- |
| Method | DELETE |
| Secured | Yes, only with the administrator role |
| Request params | user_id |
| Response | { "deleted ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 200, 401, 500 |
| Description | Deletes club admin in the system based on the provided id. |

**Get all club admins**

| URL | /api/club/admin/all |
| --- | --- |
| Method | GET |
| Secured | Yes, only with the administrator role |
| Request params | user_id |
| Response | [{ "_id": "6065fd755f08ae1fd8245fb1", "club_ids": [ "6065fd81df65fc2d6f9bd72a"], "team_ids": ["6065fd81df65fc2d6f9bd72a"], "email": "email@email.com", "image_url": "http://localhost:5000/api/image/defaultavatar.png", "role": 1 }] |
| Response codes | 200, 401, 500 |
| Description | Provides a list of all admins of the specified club. |

**Reset club admin password**

| URL | /api/club/admin/reset |
| --- | --- |
| Method | PUT |
| Secured | Yes, only with the administrator role |
| Request params | user_id |
| Response | { "updated ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 200, 401, 500 |
| Description | Resets the password of the club admin and sends a new password to the email of the user. |

## Team

**Create team**

| URL | /api/team |
| --- | --- |
| Method | POST |
| Secured | Yes, only with the club administrator role |
| Request params | - |
| Content-type | multipart/form-data |
| Request body | name: textimage: file |
| Response | { "created ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 201, 401, 500 |
| Description | Creates a new team for the club. |

**Delete team**

| URL | /api/team |
| --- | --- |
| Method | DELETE |
| Secured | Yes, only with the club administrator role |
| Request params | team_id |
| Response | { "deleted ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 200, 401, 500 |
| Description | Deletes team from the club based on the provided id. |

**Update team**

| URL | /api/team |
| --- | --- |
| Method | PUT |
| Secured | Yes, only with the club administrator role |
| Request params | - |
| Content-type | multipart/form-data |
| Request body | _id: textname: textimage: file |
| Response | { "updated ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 200, 401, 500 |
| Description | Updates information of the team. |

**Get all teams of the club**

| URL | /api/team/all |
| --- | --- |
| Method | GET |
| Secured | Yes, only with the club administrator role or club trainer role |
| Request params | - |
| Response | [{ "_id": "6065fd755f08ae1fd8245fb1", "image_url": "http://localhost:5000/api/image/defaultteam.png", "name": "clubName", "player_ids: [ "6065fd755f08ae1fd8245fb1"] }] |
| Response codes | 200, 401, 500 |
| Description | Provides all teams of the club. |

## Trainer

**Create trainer**

| URL | /api/trainer |
| --- | --- |
| Method | POST |
| Secured | Yes, only with the club administrator role |
| Request params | - |
| Content-type | multipart/form-data |
| Request body | email: textimage: file |
| Response | { "created ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 201, 401, 500 |
| Description | Creates a new trainer for the club. And sends an email with its password to the provided email address. |

**Delete trainer**

| URL | /api/trainer |
| --- | --- |
| Method | DELETE |
| Secured | Yes, only with the club administrator role |
| Request params | user_id |
| Response | { "deleted ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 200, 401, 500 |
| Description | Deletes trainer from the club based on the provided id. |

**Get all trainers of the club**

| URL | /api/trainer/all |
| --- | --- |
| Method | GET |
| Secured | Yes, only with the club administrator role |
| Request params | - |
| Response | [{ "_id": "6065fd755f08ae1fd8245fb1", "club_ids": [ "6065fd81df65fc2d6f9bd72a"], "team_ids": ["6065fd81df65fc2d6f9bd72a"], "email": "email@email.com", "image_url": "http://localhost:5000/api/image/defaultavatar.png", "role": 2 }] |
| Response codes | 200, 401, 500 |
| Description | Provides all trainers of the club. |

**Reset trainer's password**

| URL | /api/trainer/reset |
| --- | --- |
| Method | PUT |
| Secured | Yes, only with the club administrator role |
| Request params | user_id |
| Response | { "updated ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 200, 401, 500 |
| Description | Resets password of the trainer. Sends email to the user with a new password |

**Connect trainer to the club**

| URL | /api/trainer/connect |
| --- | --- |
| Method | PUT |
| Secured | Yes, only with the club administrator role |
| Request params | user_idteam_id |
| Response | { "msg ": "success"} |
| Response codes | 200, 401, 500 |
| Description | Connects the trainer to the team of the club. |

**Disconnect trainer to the club**

| URL | /api/trainer/disconnect |
| --- | --- |
| Method | PUT |
| Secured | Yes, only with the club administrator role |
| Request params | user_idteam_id |
| Response | { "msg ": "success"} |
| Response codes | 200, 401, 500 |
| Description | Disconnects the trainer from the team of the club. |

## Player

**Create player**

| URL | /api/player |
| --- | --- |
| Method | POST |
| Secured | Yes, only with the club administrator role or trainer role |
| Request params | - |
| Content-type | multipart/form-data |
| Request body | name: textimage: fileposition: textteam_id: text |
| Response | { "created ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 201, 401, 500 |
| Description | Creates a new player and connects it to the team |

**Delete player**

| URL | /api/player |
| --- | --- |
| Method | DELETE |
| Secured | Yes, only with the club administrator role or trainer role |
| Request params | player_id |
| Response | { "deleted ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 200, 401, 500 |
| Description | Deletes a player in the system based on the provided id with all training data associated with him. |

**Update player**

| URL | /api/player |
| --- | --- |
| Method | PUT |
| Secured | Yes, only with the club administrator role or trainer role |
| Request params | - |
| Content-type | multipart/form-data |
| Request body | _id: textname: textposition: textimage: file |
| Response | { "updated ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 200, 401, 500 |
| Description | Updates information of the player. |

**Get all players of the team**

| URL | /api/player/team/all |
| --- | --- |
| Method | GET |
| Secured | Yes, only with the club administrator role or trainer role |
| Request params | team_id |
| Response | [{ "_id": "6065fd755f08ae1fd8245fb1", "image_url": "http://localhost:5000/api/image/defaultteam.png", "name": "clubName" "position": striker }] |
| Response codes | 200, 401, 500 |
| Description | Provides all players of the team. |

**Change player's team**

| URL | /api/player/changeTeamPlayer |
| --- | --- |
| Method | PUT |
| Secured | Yes, only with the club administrator role or trainer role |
| Request params | - |
| Content-type | multipart/form-data |
| Request body | old_team_id: textnew_team_id: textplayer_id: text |
| Response | { "success ": "6065fd755f08ae1fd8245fb1"} |
| Response codes | 200, 401, 500 |
| Description | Changes team of the player. |

**Add name variation**

| URL | /api/player/add-name-variation |
| --- | --- |
| Method | PUT |
| Secured | Yes, only with the club administrator role or trainer role |
| Request params | - |
| Content-type | application/json |
| Request body | { "player_id": "6065fd755f08ae1fd8245fb1", "name": "alternative name"} |
| Response | {} |
| Response codes | 200, 401, 500 |
| Description | Adds alternative name to the player and checks if a player with an additional name has unmapped training. If it does that reimports unmapped data. |



**Get player's training**

| URL | /api/player/trainings |
| --- | --- |
| Method | GET |
| Secured | Yes, only with the club administrator role or trainer role |
| Request params | player_id |
| Response | [{ "_id":"60d8781d5ded20e398ffcfbc", "Duration_min":0.0, "Had_to_stop":false, "No_exercises":0, "p_RPE":2.7705086039907543, "Player_id":"60d4954288ed987b91ad20bd", "player_name":"Daron Dupler", "Rpe":0, "Timestamp":1537005599999, "Was_absent":false}] |
| Response codes | 200, 401, 500 |
| Description | Returns all training records of the player. |

**Get player training averages**

| URL | /api/player/averages |
| --- | --- |
| Method | GET |
| Secured | Yes, only with the club administrator role or trainer role |
| Request params | player_id |
| Response | { "_id":"60d4954288ed987b91ad20bd", "avg_rpe":1.329479768786127} |
| Response codes | 200, 401, 500 |
| Description | Returns average values of ML trainable fields. |




**ML field configuration**

| URL | /api/ml/configuration |
| --- | --- |
| Method | GET |
| Secured | Yes, only with the club administrator role or trainer role |
| Request params | - |
| Response | [{ "actual":"rpe", "average":"avg_rpe", "label":"RPE", "predicted":"p_RPE"}] |
| Response codes | 200, 401, 500 |
| Description | Returns available machine learning configurations |

## Image

**Get image**

| URL | /api/image/<filename> |
| --- | --- |
| Method | GET |
| Secured | No |
| Request params | - |
| Response | File |
| Response codes | 200, 401, 500 |
| Description | Provides specified image file |



## Menu

**Get menu**

| URL | /api/menu |
| --- | --- |
| Method | GET |
| Secured | Yes |
| Request params | - |
| Response | [{"icon": "people", "path": "/home", "title": "Clubs" }, <br/>{"icon": "people", "path": "/club-admin", "title": "Club admin" }, <br/>{ "icon": "add", "path": "/add-club", "title": "Add club" }, <br/>{"icon": "add", "path": "/add-club-admin", "title": "Add club admin" }]|
| Response codes | 200, 401, 500 |
| Description | Provides menu options based on the current user's role |
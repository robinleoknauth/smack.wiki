
# Routes

## Frontend Routes

/ -> root

/sing_up -> sign up page

/sign-in -> sign in page

/channel/:channel_id -> navigate to channel


## API endpoints

### users

GET /api/users -> returns user

POST /api/users -> sign up

PATCH /api/users/:user_id -> updates user

DELETE /api/users/:user_id -> deletes user

### session

POST /api/session -> logs in

DELETE /api/session -> logs out

### channels

GET /api/channels/:channel_id -> returns channel

POST /api/channels -> creates channel

PATCH /api/channels/:channel_id -> updates channel

DELETE /api/channels/:channel_id -> deletes channel


### Channel Users 

GET /api/channels/:channel_id/users -> returns all usesr of this channel

PATCH /api/channels/:channel_id -> subscribe user to channel


### DMs

POST /api/messages - creates message

DELETE /api/messages/:message_id - deletes message


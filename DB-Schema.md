## DB Schema

### Users Table

- **username:**  string, not null, unique
- **session token** string, not null
- **password digest** string, not null
- **image_url**  string, not null


### Channels Table
- **id:** integer, not null, primary key
- **name:** string, not null, indexed, unique
- **description:** string

### ChannelSubscriptions
- **user_id:** integer, not null, indexed, (foreign_key)
- **channel_id:** integer, not null, indexed, (foreign_key)

### DirectMessages Table
- **author_id**: integer, not null, indexed, (foreign_key)
- **channel_id:** integer, not null, indexed, (foreign_key)
- **body:** string
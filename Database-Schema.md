# Dissonance Database Schema

## `Users`

| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| username      | string      |   not null, add index, unique |
| session_token | string      |    not null, add index, unique |
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

## `Friends - UsertoUserJoinTable`

| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| user_id    | integer     |   not null, add index, foreign key |
| friend_id | integer     |    not null, add index, foreign key |
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

*user_id and friend_id is unique

## `Server`
| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| name      | string      |   not null, add index unique |
| owner_id | integer     |    not null, add index|
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

## `UserServerJoinTable`

| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| user_id    | integer      |   not null, add index, foreign key |
| server_id | integer     |    not null, add index, foreign key |
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

*user_id and server_id is unique

## `TextChannels`
| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| name    | string      |   not null |
| server_id | integer     |    not null, add index, foreign_key |
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

## `TextChannelServer - TextChannelServerJoinTable` - for Direct Messages
| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| server_id    | integer      |   not null, add index, foreign_key |
| text_channel_id | integer     |    not null, add index, foreign_key |
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

*server_id and text_channel_id are unique

## `Messages`
| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| body     | text | not null |
| author_id    | integer  |   not null, add index, foreign_key |
| textChannel_id | integer |    not null, add index, foreign_key |
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

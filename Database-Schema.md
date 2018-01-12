# Dissonance Database Schema

## `Users`

| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| username      | string      |   not null, add index, unique |
| session_token | string      |    not null, add index, unique |
| password_digest | string      |    not null |
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

## `Friends - UsertoUserJoinTable`

| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| user_one    | integer     |   not null, add index, foreign key |
| user_two | integer     |    not null, add index, foreign key |
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

  * index on [user_one, user_two]
  * user_one references Users
  * user_two references Users

## `Servers`
| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| name      | string      |   not null, add index unique |
| owner_id | integer     |    not null, add index|
| direct_message| boolean | not null |
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

  * owner_id references Users

## `UserServerJoinTable`

| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| user_id    | integer      |   not null, add index, foreign key |
| server_id | integer     |    not null, add index, foreign key |
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

  * index on [user_id, server_id is unique]
  * user_id references Users
  * server_id references Servers

## `TextChannels`
| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| name    | string      |   not null |
| server_id | integer     |    not null, add index, foreign_key |
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

  * server_id references Servers

## `TextChannelServerJoinTable - for Direct Messages`
| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| server_id    | integer      |   not null, add index, foreign_key |
| text_channel_id | integer     |    not null, add index, foreign_key |
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

  * index on [server_id, text_channel_id]
  * server_id references Servers

## `Messages`
| Column        | Data Type         | Details  |
| :------------- |:-------------| :-----|
| id     | integer | not null, primary key |
| body     | text | not null |
| author_id    | integer  |   not null, add index, foreign_key |
| text_channel_id | integer |    not null, add index, foreign_key |
| created_at | dateTime      |    not null |
| updated_at | dateTime      |    not null |

  * polymorphic
  * author_id references Users
  * text_channel_id references TextChannels

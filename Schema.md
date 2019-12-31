**Database Schema**

**Users**

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|id | integer | not null, primary key|
|username   | string    |not null, indexed, unique|
| email | string | not null, indexed, unique |
|password_digest| string| not null|
|session_token| string| not null|
|created_at| datetime | not null|
|updated_at| datetime | not null|

index on username, unique: true
index on email, unique: true
index on session_token, unique: true

**Playlists**

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|id| integer| not null, primary key|
|user_id| integer| not null, foreign key|

user_id references users

**Follows**

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|id| integer| not null, primary key|
|user_id| integer| not null, foreign key|
|host_id| integer| not null, foreign key|

user_id references users
host_id references users

**Tracks**

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|id| integer| not null, primary key|
|user_id| integer| not null, foreign key|




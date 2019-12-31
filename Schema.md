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

**Channels**

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|id| integer| not null, primary key|
|host_id| integer| not null, foreign key|
|created_at| datetime | not null|
|channel_name| string | not null|
|workspace_id| integer | not null, foreign key|

host_id references users
workspace_id references workspaces



**Workspaces**

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|id| integer| not null, primary key|
|host_id| integer| not null, foreign key|
|created_at| datetime| not null|

host_id references users

**Files**

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|id| integer| not null, primary key|
|user_id| integer| not null, foreign key|




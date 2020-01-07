belongs to associations, bullet point indices
# **Database Schema**

# ``` users ```

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|``` id ```| integer | not null, primary key|
|``` username ```  | string    |not null, indexed, unique|
|``` email ```| string | not null, indexed, unique |
|``` password_digest ```| string| not null|
|``` session_token ```| string| not null|
|``` name ```| string | not null |
|``` created_at ```| datetime | not null|
|``` updated_at ```| datetime | not null|

+ index on ```username, unique: true```

+ index on ```email, unique: true```

+ index on ```session_token, unique: true```

+ ``` users ``` has many ``` channels ```

+ ``` users ``` has many ``` workspaces ```

+ ``` users ``` has many ``` messages ```

# ``` channels ```

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|``` id ```| integer| not null, primary key|
|``` host_id ```| integer| not null, foreign key|
|``` created_at ```| datetime | not null|
|``` channel_name ```| string | not null|
|``` channel_topic ```| string | not null|
|``` private_message ```| integer | not null |
|``` workspace_id ```| integer | not null, foreign key|

+ ``` host_id ``` references ``` users ```

+ ``` private_messages: ``` 1 if true, 0 if false

+ ``` workspace_id ``` references ``` workspaces ```

+ ``` channels ``` has many ``` workspaces ```

+ ```channels ``` belongs to ``` users ```

+ ``` channel ``` belongs to ``` workspace ```

+ ``` channel ``` has many ```messages ```



# ``` workspaces ```

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|``` id ```| integer| not null, primary key|
|``` host_id ```| integer| not null, foreign key|
|``` workspace_name ```| string | not null, unique|
|``` created_at ```| datetime| not null|

+ ``` host_id ``` references ``` users ```
+ index on ```workspace_name, unique: true```

# ``` workspace_memberships ```

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|``` id ```| integer| not null, primary key|
|``` user_id ```| integer | not null, foreign key|
|``` workspace_id ```| integer | not null, foreign key|

+ ``` user_id ``` references ``` users ```

+ ``` workspace_id ``` references ``` workspace ```

# ``` channel_memberships ```

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|``` id ```| integer| not null, primary key|
|``` user_id ```| integer | not null, foreign key|
|``` channel_id ```| integer | not null, foreign key|

+ ``` user_id ``` references ``` users ```

+ ``` channel_id ``` references ``` channels ```

# ``` messages ```

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|``` id ```| integer| not null, primary key|
|``` body ```| string | not null |
|``` user_id ```| integer | not null, foreign key|
|``` channel_id ```| integer | not null, foreign key|
|``` workspace_id ```| integer | not null, foreign key|
|``` created_at ```| datetime | not null|
|``` updated_at ```| datetime | not null|

+ ``` user_id ``` references ``` users ```

+ ``` channel_id ``` references ``` channels ```

+ ``` workspace_id ``` references ``` workspaces ```

+ ``` messages ``` belongs to ``` users ```

# ``` files ```

|Column Name| Data Type | Details|
|-----------|-----------|--------|
|``` id ```| integer| not null, primary key|
|``` user_id ```| integer| not null, foreign key|

+ ``` user_id ``` references ```users ```



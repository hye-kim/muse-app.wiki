## `users`

| **Column Name**  | **Data Type** | **Details**                   |
| ---------------- | ------------- | ----------------------------- |
| `id`             | integer       | serial, not null, primary key |
| `username`       | string(25)    | not null, unique              |
| `email`          | string(50)    | not null, unique              |
| `about`          | text          | not null                      |
| `hashedPassword` | string.binary | not null                      |
| `profilePic`     | text          | not null                      |

- A `user` **.hasMany** `annotations`
- A `user` **.hasMany** `comments`
- A `user` **.hasMany** `votes`

## `poets`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `name`          | string(100)   | not null                      |
| `profilePic`    | string(255)   | not null                      |

- A `poet` **.hasMany** `poems`

## `poems`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `title`         | string(255)   | not null                      |
| `body`          | text          | not null                      |
| `poet_id`       | integer       | not null, foreignKey          |

- A `poem` **.belongsTo** a `poet`
- FOREIGN KEY `poet_id` REFERENCES `poet(id)`

## `annotations`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `body`          | text          | not null                      |
| `user_id`       | integer       | not null, foreignKey          |
| `poem_id`       | integer       | not null, foreignKey          |

- An `annotation` **.belongsTo** a `user`
- An `annotation` **.belongsTo** a `poem`
- FOREIGN KEY `user_id` REFERENCES `users(id)`
- FOREIGN KEY `poem_id` REFERENCES `poems(id)`

## `comments`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `body`          | text          | not null                      |
| `user_id`       | integer       | not null, foreignKey          |
| `poem_id`       | integer       | not null, foreignKey          |

- A `comment` **.belongsTo** a `user`
- A `comment` **.belongsTo** a `poem`
- FOREIGN KEY `user_id` REFERENCES `users(id)`
- FOREIGN KEY `poem_id` REFERENCES `poems(id)`

## `votes`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `vote`          | integer       | not null, foreignKey          |
| `user_id`       | integer       | not null, foreignKey          |
| `poem_id`       | integer       | not null, foreignKey          |

- A `user` **.hasMany** `followedUserId`
- A `followedUserId` **.belongsTo** `user`
- FOREIGN KEY `userId` REFERENCES `Users(id)`
- FOREIGN KEY `followedUserId` REFERENCES `Users(id)`

<!--
TODO: either create multiple tables for votes or use polymorphic associations for votes and annotations/comments
-->

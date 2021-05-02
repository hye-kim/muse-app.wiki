## `users`

| **Column Name**  | **Data Type** | **Details**                   |
| ---------------- | ------------- | ----------------------------- |
| `id`             | integer       | serial, not null, primary key |
| `username`       | string(30)    | not null, unique              |
| `email`          | string(256)   | not null, unique              |
| `hashedPassword` | string.binary | not null                      |
| `about`          | text          |                               |
| `picture`        | text          |                               |

- A `user` **.hasMany** `annotations`
- A `user` **.hasMany** `comments`
- A `user` **.hasMany** `annotation_votes`
- A `user` **.hasMany** `comment_votes`

## `poets`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `name`          | string(100)   | not null                      |
| `picture`       | string(256)   | not null                      |

- A `poet` **.hasMany** `poems`

## `poems`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `title`         | string(256)   | not null                      |
| `body`          | text          | not null                      |
| `view_count`    | integer       | not null                      |
| `poet_id`       | integer       | not null, foreignKey          |

- A `poem` **.belongsTo** a `poet`
- FOREIGN KEY `poet_id` REFERENCES `poet(id)`

## `annotations`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `body`          | text          | not null                      |
| `start_pos`     | integer       | not null                      |
| `end_pos`       | integer       | not null                      |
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

## `annotation_votes`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `vote`          | integer       | not null                      |
| `user_id`       | integer       | not null, foreignKey          |
| `annotation_id` | integer       | not null, foreignKey          |

- An `annotation_vote` **.belongsTo** a `user`
- An `annotation_vote` **.belongsTo** an `annotation`
- FOREIGN KEY `user_id` REFERENCES `users(id)`
- FOREIGN KEY `annotation_id` REFERENCES `annotations(id)`

## `comment_votes`

| **Column Name** | **Data Type** | **Details**                   |
| --------------- | ------------- | ----------------------------- |
| `id`            | integer       | serial, not null, primary key |
| `vote`          | integer       | not null                      |
| `user_id`       | integer       | not null, foreignKey          |
| `comment_id`    | integer       | not null, foreignKey          |

- A `comment_vote` **.belongsTo** a `user`
- A `comment_vote` **.belongsTo** a `comment`
- FOREIGN KEY `user_id` REFERENCES `users(id)`
- FOREIGN KEY `comment_id` REFERENCES `comments(id)`

<!--
TODO: either create multiple tables for votes or use polymorphic associations for votes and annotations/comments
-->

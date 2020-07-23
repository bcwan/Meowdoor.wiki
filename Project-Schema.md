# Database Schema
---
## **`users`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| username      | string        | not null, indexed, unique  |
| email         | string        | not null, indexed, unique  |
| reputation    | integer       | not null                   |
| session_token | string        | not null, indexed, unique  |
| password_digest | string      | not null                   |
| created_date  | datetime      | not null                   |
| updated_date  | datetime      | not null                   |

* index on **`username, unique: true`**
* index on **`email, unique: true`**
* index on **`session_token, unique: true`**

## **`questions`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| title         | string        | not null                   |
| user_id       | integer       | not null, indexed          |
| colony_id     | integer       | can be null                |
| description   | string        | not null                   |
| solved        | boolean       | not null                   |
| created_date  | datetime      | not null                   |
| updated_date  | datetime      | not null                   |

* index on **`user_id`**
* **`user_id`** references **`users`**

## **`answers`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| question_id   | integer       | not null, indexed          |
| description   | string        | not null                   |
| user_id       | integer       | not null, indexed          |
| created_date  | datetime      | not null                   |
| updated_date  | datetime      | not null                   |

* index on **`question_id`**
* index on **`user_id`**
* **`question_id`** references **`questions`**
* **`answerer_id`** references **`users`**

## **`colonies`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| colony_name   | string        | not null                   |
| user_id       | integer       | not null                   |
| health        | integer       | not null                   |
| location      | integer       | not null                   |
| active        | boolean       | not null                   |

* **`user_id`** references **`users`**

## **`cats`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| colony_id     | integer       | not null                   |
| name          | string        | not null                   |
| user_id       | integer       | not null                   |
| health        | integer       | not null                   |
| type          | string        | not null                   |
| description   | string        | not null                   |
| age           | integer       | not null                   |
| gender        | integer       | not null                   |

* **`colony_id`** references **`colonies`**
* **`user_id`** references **`users`**

## **`comments`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| colony_id     | integer       | can be null                |
| user_id       | integer       | not null, primary key      |
| description   | string        | not null                   |
| created_date  | datetime      | not null                   |
| updated_date  | datetime      | not null                   |

* **`colony_id`** references **`colony_id`**
* **`user_id`** references **`users`**

## **`upvotes`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| comment_id    | integer       | can be null                |
| colony_id     | integer       | can be null                |
| question_id   | integer       | can be null                |
| answer_id     | integer       | can be null                |
| user_id       | integer       | not null                   |

* **`question_id`** references **`questions`**
* **`answer_id`** references **`answers`**
* **`comment_id`** references **`comments`**
* **`colony_id`** references **`colonies`**
* **`user_id`** references **`users`**
* can refer only to either a comment, answer, colony, or question, not two or more

## **`downvotes`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| comment_id    | integer       | can be null                |
| question_id   | integer       | can be null                |
| answer_id     | integer       | can be null                |
| user_id       | integer       | not null                   |
| colony_id     | integer       | can be null                |

* **`question_id`** references **`questions`**
* **`answer_id`** references **`answers`**
* **`comment_id`** references **`comments`**
* **`user_id`** references **`users`**
* **`colony_id`** references **`colonies`**
* can refer only to either a comment, answer, colony, or question, not two or more

***





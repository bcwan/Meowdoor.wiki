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
| description   | string        | not null                   |
| solved        | boolean       | not null                   |
| created_date  | datetime      | not null                   |
| updated_date  | datetime      | not null                   |

* index on **`user_id`**
* **`user_id`** references **`users`**

***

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

## **`tags`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, indexed          |
| tag_name      | string        | not null                   |

* index on **`tag_id`**

## **`associations`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, indexed          |
| tag_id        | integer       | not null                   |
| question_id   | integer       | not null                   |

* index on **`tag_id`**
* **`question_id`** references **`questions`**
* **`tag_id`** references **`tags`**

## **`comments`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| question_id   | integer       | can be null                |
| user_id       | integer       | not null, primary key      |
| answer_id     | integer       | can be null                |
| contents      | string        | not null                   |
| created_date  | datetime      | not null                   |
| updated_date  | datetime      | not null                   |

* index on **`question_id, unique: true`**
* **`question_id`** references **`questions`**
* **`answer_id`** references **`answers`**
* **`user_id`** references **`users`**
* can only either be referring to a question or an answer

## **`upvotes`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| comment_id    | integer       | can be null                |
| question_id   | integer       | can be null                |
| answer_id     | integer       | can be null                |
| user_id       | integer       | not null                   |

* **`question_id`** references **`questions`**
* **`answer_id`** references **`answers`**
* **`comment_id`** references **`comments`**
* **`user_id`** references **`users`**
* can refer only to either a comment, answer, or question, not two or more

## **`downvotes`**
***

| Column Name   | Data Type     | Details                    |
| ------------- |-------------  | -----------------------    |
| id            | integer       | not null, primary key      |
| comment_id    | integer       | can be null                |
| question_id   | integer       | can be null                |
| answer_id     | integer       | can be null                |
| user_id       | integer       | not null                   |

* **`question_id`** references **`questions`**
* **`answer_id`** references **`answers`**
* **`comment_id`** references **`comments`**
* **`user_id`** references **`users`**
* can refer only to either a comment, answer, or question, not two or more

***





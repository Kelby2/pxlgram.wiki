## Users
|Column Name|Data Type|Details|
|-|-|-|
username | string | null: false
fullname | string | null: false
email | string | null: false
session_token | string | null: false
password_digest | string | null: false
bio | text | optional
timestamp | datetime

## Photos
|Column Name|Data Type|Details|
|-|-|-|
author_id | integer | null: false
caption | string
timestamp | datetime

## Follows
|Column Name|Data Type|Details|
|-|-|-|
follower_id | integer | null: false
user_followed_id | integer | null: false
timestamp | datetime

## Likes
|Column Name|Data Type|Details|
|-|-|-|
liker_id | integer | null: false
liked_photo_id | integer | null: false
timestamp | datetime

## Comments
|Column Name|Data Type|Details|
|-|-|-|
author_id | integer | null: false
body | string | null: false
timestamp | datetime
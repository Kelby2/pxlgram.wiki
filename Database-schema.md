## Users
|Column Name|Data Type|
|-|-|
username | string
fullname | string
email | string
avatar_source_url | string
session_token | string
password_digest | string
timestamp | datetime

## Photos
|Column Name|Data Type|
|-|-|
author_id | integer
caption | string
image_source_url | string
timestamp | datetime

## Follows
|Column Name|Data Type|
|-|-|
follower_id | integer
user_followed_id | integer
timestamp | datetime

## Likes
|Column Name|Data Type|
|-|-|
liker_id | integer
liked_photo_id | integer

## Comments
|Column Name|Data Type|
|-|-|
author_id | integer
body | string
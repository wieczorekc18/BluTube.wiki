# Database Schema

## Users
| Column name     	| Data type 	| Can be Null? 	| Indexed? 	| Unique? 	| Primary key? 	|
|-----------------	|-----------	|--------------	|----------	|---------	|--------------	|
| id              	| integer   	| false        	| false    	| false   	| true         	|
| username        	| string    	| false        	| true     	| true    	| false        	|
| email           	| string    	| false        	| true     	| true    	| false        	|
| password_digest 	| string    	| false        	| false    	| false   	| false        	|
| session_token   	| string    	| false        	| true     	| true    	| false        	|
| created_at      	| datetime  	| false        	| false    	| false   	| false        	|
| updated_at      	| datetime  	| false        	| false    	| false   	| false        	|

## Videos
| Column name 	| Data type 	| Can be Null? 	| Indexed? 	| Primary key? 	|
|-------------	|-----------	|--------------	|----------	|--------------	|
| id          	| integer   	| false        	| false    	| true         	|
| Uploader_id 	| integer   	| false        	| true     	| false        	|
| video_tag_id  | integer      	| true        	| true     	| false        	|
| Title       	| string    	| false        	| true     	| false        	|
| Description   | text    	| true        	| false     	| false        	|
| Length      	| time      	| true        	| false    	| false        	|
| Thumb_URL     | string      	| true        	| false    	| false        	|
| Views      	| integer      	| true        	| false    	| false        	|
| created_at  	| datetime  	| false        	| false    	| false        	|
| updated_at  	| datetime  	| false        	| false    	| false        	|


notes
* uploader_id is a foreign key that references the users table
* views defaults to 0

## Likes
| Column name 	| Data type 	| Can be Null? 	| Indexed? 	| Primary key? 	|
|-------------	|-----------	|--------------	|----------	|--------------	|
| id          	| integer   	| false        	| false    	| true         	|
| author_id   	| integer   	| false        	| true     	| false        	|
| likable_id    | integer   	| false        	| true     	| false        	|
| likable_type  | string   	| false        	| true     	| false        	|
| liked?      	| boolean   	| false        	| false    	| false        	|
| created_at  	| datetime  	| false        	| false    	| false        	|
| updated_at  	| datetime  	| false        	| false    	| false        	|

notes
* author_id is a foreign key pointing to the users table
* likable is a reference allowing for a polymorphic association to both videos and comments
* likable must be declared in the migration as polymorphic: true

## VideoTags

| Column name 	| Data type    	   | Can be Null? 	| Indexed? 	| Primary key? 	|
|-------------	|--------------	   |--------------	|----------	|--------------	|
| id          	| integer      	   | false        	| false    	| true         	|
| video_id    	| integer      	   | false        	| true     	| false        	|
| tag_id        | array of strings | false         	| true     	| false        	|
| created_at  	| datetime  	   | false        	| false    	| false        	|
| updated_at  	| datetime  	   | false        	| false    	| false        	|

notes
* this is a join table allowing for many tags or keywords to be associated with many videos

Tags

| Column name 	| Data type    	   | Can be Null? 	| Indexed? 	| Primary key? 	|
|-------------	|--------------	   |--------------	|----------	|--------------	|
| id          	| integer      	   | false        	| false    	| true         	|
| video_tag_id  | integer      	   | false        	| true     	| false        	|
| created_at  	| datetime  	   | false        	| false    	| false        	|
| updated_at  	| datetime  	   | false        	| false    	| false        	|

* tags are keywords that categorize a video.
* Users can choose a limited number of tags from a drop down menu when they are uploading or updating a video post
* video_tag_id is a foreign key pointing to the video_tags table

## Comments
| Column name       	| Data type 	| Can be Null? 	| Indexed? 	| Primary key? 	|
|-------------------	|-----------	|--------------	|----------	|--------------	|
| id                	| integer   	| false        	| false    	| true         	|
| author_id         	| integer   	| false        	| true     	| false        	|
| video_id          	| integer   	| false        	| true     	| false        	|
| body              	| time      	| false        	| false    	| false        	|
| parent_comment_id 	| integer   	| true         	| true    	| false        	|
| created_at        	| datetime  	| false        	| false    	| false        	|
| updated_at        	| datetime  	| false        	| false    	| false        	|

notes
* author_id is a foreign key pointing to the users table
* video_id is a foreign key pointing to the videos table
* parent_comment_id is an optional foreign key that points to the comments table if the given comment is replying to another comment


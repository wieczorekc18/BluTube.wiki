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
| Title       	| string    	| false        	| true     	| false        	|
| Description   | text    	| true        	| false     	| false        	|
| Length      	| time      	| false        	| false    	| false        	|
| created_at  	| datetime  	| false        	| false    	| false        	|
| updated_at  	| datetime  	| false        	| false    	| false        	|


notes
* uploader_id is a foreign key that references the users table

## Likes
| Column name 	| Data type 	| Can be Null? 	| Indexed? 	| Primary key? 	|
|-------------	|-----------	|--------------	|----------	|--------------	|
| id          	| integer   	| false        	| false    	| true         	|
| author_id   	| integer   	| false        	| true     	| false        	|
| video_id    	| integer   	| false        	| true     	| false        	|
| liked?      	| boolean   	| false        	| false    	| false        	|
| created_at  	| datetime  	| false        	| false    	| false        	|
| updated_at  	| datetime  	| false        	| false    	| false        	|

notes
* author_id is a foreign key pointing to the users table
* video_id is a foreign key pointing to the videos table

## Tags

| Column name 	| Data type    	   | Can be Null? 	| Indexed? 	| Primary key? 	|
|-------------	|--------------	   |--------------	|----------	|--------------	|
| id          	| integer      	   | false        	| false    	| true         	|
| video_id    	| integer      	   | false        	| true     	| false        	|
| tags        	| array of strings | true         	| true     	| false        	|

notes
* tags are keywords that categorize a video uploader's can choose a limited number of tags from a drop down menu when they are uploading or updating a video post
* video_id is a foreign key pointing to the videos table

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


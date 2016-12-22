[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

Yeah there is some plan to this madness. Meirlbot uses a MongoDB non-relational database for storing information. This database is basically an organized mess of json documents organized into collections. 

## Overall Organization
There is only one database used for meirlbot: `meirlbot_mongodb`

There is only one collection called `redditPost`

## Collection Schema

### redditposts
|      Keyword      |      Type       |        Use        |
|-------------------|-----------------|-------------------|
| ID                | MongoDB Object  | MongoDB use only  |
| redditId  | String  | Tracking the ID used by Reddit to refer to specific posts |
| upvotes | Int | The number of upvotes the post has |
| upvoteTrend | Int | The number of times the upvotes have gone up in a row |
| memeFlag | Boolean | True if the post should be made into a meme! |
| imageUrl | String | The URL to the image from the post |
| imageLocation | String | The local file system location for the downloaded image |
| memeLocation | String | The location of the created meme on the local filesystem |

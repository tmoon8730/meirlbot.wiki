[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

Yeah there is some plan to this madness. Meirlbot uses a MongoDB non-relational database for storing information. This database is basically an organized mess of json documents organized into collections. 

## Overall Organization
There is only one database used for meirlbot: `meirlbot_mongodb`

There are two different collections used: `redditposts`(Used primarily in MemeCreator) and `upvoteposts`(Used primarily in MemeTrend)

## Collection Schema

### upvoteposts 
|      Keyword      |      Type       |        Use        |
|-------------------|-----------------|-------------------|
| ID                | MongoDB Object  | MongoDB use only  |
| lastUpdate        | String (Datetime)| Last time the item was updated, easier than using the built in MongoDB method |
| redditId          | String          | The id associated with the referenced reddit post |
| upvote            | Int             | The number of upvotes the associated reddit post has as of the last check|
| upvoteTrend       | Int             | The number of times that the upvotes have gone up as checked. If the upvote goes down then the upvoteTrend is reset to 0. If the trend goes below -5 then the entry is deleted |
| url               | String          | The url of the image associated with the reddit post |
### redditposts
|      Keyword      |      Type       |        Use        |
|-------------------|-----------------|-------------------|
| ID                | MongoDB Object  | MongoDB use only  |
| lastUpdate        | String (Datetime)| Last time the item was updated, easier than using the built in MongoDB method |
| redditId          | String          | The id associated with the referenced reddit post |
| upvote            | Int             | The number of upvotes the associated reddit post has as of the last check|
| url               | String          | The url of the image associated with the reddit post |
| localFile         | String          | The local path to the downloaded image |
| updateFlag        | Boolean         | A boolean as to if the entry needs to be updated |
| createdMemeFlag   | Boolean         | Wether or not a meme has been created with this image |
| createdMemeLocal  | String          | The local file path to the created meme |

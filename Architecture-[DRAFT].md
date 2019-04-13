# MoodyTunes Architecture

This page will document the architecture of the mtdj project, namely the database schema and application design. This will assist in understanding the organization of the codebase and explain the way MoodyTunes is designed.
 
### Database Schema
- [PosgreSQL](https://www.postgresql.org/)

MoodyTunes uses a number of database tables to track the state of users in the site. The schema generally is meant to map votes on songs for an emotion to a user of the site.

**Emotion**

The fundamental table in the site is the `Emotion` table. This table stores the various emotions we have supported for our site. The schema is as follows:

```
STRING name
FLOAT energy
FLOAT valence
```

- MoodyUser
- UserEmotion
- Song
- UserSongVote


### Emotional Calculation
How valence and energy are used

What the Spotify integration gives us


### Application Logic
How browse playlists are generated

How UserEmotion boundaries are calculated


### Server Logic
What backend endpoints are exposed

How to interact with them

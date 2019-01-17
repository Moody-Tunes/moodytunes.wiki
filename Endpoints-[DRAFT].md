# accounts

## /accounts/analytics/

Allowed methods: GET
Serializer: AnalyticsSerializer

```
GET /accounts/analytics/?emotion=HPY
GET /accounts/analytics/?emotion=HPY&genre=hiphop
```

Required params:
- emotion (str) Primary key value for an emotion in our system

Optional params:
- genre (str) Spotify category to filter requests by


# tunes

## /tunes/browse/

Allowed methods: GET
Serializer: SongSerializer

```
GET /tunes/browse/?emotion=HPY
GET /tunes/browse/?emotion=HPY&genre=hiphop
GET /tunes/browse/?emotion=HPY&jitter=.75
```

Required params:
- emotion (str) Primary key value for an emotion in our system

Optional params:
- genre (str) Spotify category to filter requests by
- jitter (float [0-1]) Amount of outliers in playlist

## /tunes/vote

Allowed methods: POST, DELETE

```
POST /tunes/vote/
{"emotion": "HPY", "song_code": "spotify:song:code", "vote": true}

DELETE /tune/vote/
{"emotion": "HPY", "song_code": "spotify:song:code"}
```

[POST] Required params:
- emotion (str) Primary key value for an emotion in our system
- song_code (str) Spotify song code for a record in our system
- vote (bool) Denotes whether or not user upvoted the song as making them feel the desired emotion

[DELETE] Required params:
- emotion (str) Primary key value for an emotion in our system
- song_code (str) Spotify song code for a record in our system

## /tunes/playlist/

Allowed methods: GET
Serializer: SongSerializer

```
GET /tunes/playlist/?emotion=HPY
GET /tunes/playlist/?emotion=HPY&genre=hiphop
```

Required params:
- emotion (str) Primary key value for an emotion in our system

Optional params:
- genre (str) Spotify category to filter requests by

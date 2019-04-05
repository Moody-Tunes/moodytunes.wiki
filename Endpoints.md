This page outlines the REST endpoints exposed by the mtdj application. These views are meant to be consumed by whatever framework we decide to use for the front end and return data necessary for site operation.

All endpoints are protected by the `rest_framework.permissions.IsAuthenticated` permission class. Every request to this endpoint should have a valid session passed in the request. This prevents anonymous requests to the various endpoints, mostly for two reasons. One is that we don't want random people banging on our API, the other is that most endpoints are working in the context of a particular user and this type of permission class works well for that use case.

All endpoints that accept data do so using JSON format. You must specify `application/json` as the request content type.

All endpoints that return data do so using JSON format. You can view each of the specified serializer classes to see what the format of the data would be along with the type for each object in the response.

# accounts

## /accounts/analytics/

Allowed methods: GET

Serializer: AnalyticsSerializer

```
GET /accounts/analytics/?emotion=HPY
GET /accounts/analytics/?emotion=HPY&genre=hiphop
```

Required params:
- emotion (str) Short name for an emotion in our system

Optional params:
- genre (str) Spotify category to filter songs by

Example Response:

```json
{
    "emotion": "HPY",
    "emotion_name": "Happy",
    "genre": "hiphop",
    "energy": 0.57,
    "valence": 0.61,
    "total_songs": 1
}
```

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
- emotion (str) Short name for an emotion in our system

Optional params:
- genre (str) Spotify category to filter songs by
- jitter (float [0-1]) Amount of "randomness" in the playlist. A higher value will include songs that are beyond the users boundaries for that emotion

Example Response:

```json
[
    {
        "artist": "Mr President",
        "name": "Night Time",
        "genre": "funk",
        "code": "spotify:track:2zOdVxcYXq7i04m7gnrsr0"
    },
    {
        "artist": "Blackalicious",
        "name": "Make You Feel That Way",
        "genre": "hiphop",
        "code": "spotify:track:4TlYG3mKosVWfGbb9VfDh3"
    }
]
```

## /tunes/vote/

Allowed methods: POST, DELETE

```
POST /tunes/vote/
{"emotion": "HPY", "song_code": "spotify:song:code", "vote": true}

DELETE /tune/vote/
{"emotion": "HPY", "song_code": "spotify:song:code"}
```

[POST] Required params:
- emotion (str) Short name for an emotion in our system
- song_code (str) Spotify song code for a record in our system
- vote (bool) Denotes whether or not user upvoted the song as making them feel the desired emotion

[DELETE] Required params:
- emotion (str) Short name for an emotion in our system
- song_code (str) Spotify song code for a record in our system

## /tunes/playlist/

Allowed methods: GET

Serializer: SongSerializer

```
GET /tunes/playlist/?emotion=HPY
GET /tunes/playlist/?emotion=HPY&genre=hiphop
```

Required params:
- emotion (str) Short name for an emotion in our system

Optional params:
- genre (str) Spotify category to filter songs by

## /tunes/options

Allowed methods: GET

Serializer: OptionSerializer

```
GET /tunes/options/
```

This page outlines the REST endpoints exposed by the mtdj application. These views are meant to be consumed by whatever framework we decide to use for the front end and return data necessary for site operation.

## Authentication

All endpoints are protected by the `rest_framework.permissions.IsAuthenticated` permission class. Every request to this endpoint should have a valid sessionid passed in the request cookies. This prevents anonymous requests to the various endpoints, mostly for two reasons. One is that we don't want random people banging on our API, the other is that most endpoints are working in the context of a particular user and this type of permission class works well for that use case.

## Throttling

All endpoints have a 5 requests/second throttle for all users. This is implemented to prevent a (D)DOS attack by a malicious user sending a large number of requests, overwhelming the server and preventing proper site traffic.

## Request/Response Content Type

All endpoints that accept data do so using JSON format. You must specify `application/json` as the request content type.

All endpoints that return data do so using JSON format. You can view each of the specified serializer classes to see what the format of the data would be along with the type for each object in the response.

# accounts

## /accounts/analytics/

Allowed methods: GET

Serializer: AnalyticsSerializer

```
GET /accounts/analytics/?emotion=HPY
GET /accounts/analytics/?emotion=HPY&genre=hiphop
GET /accounts/analytics/?emotion=HPY&context=WORK
GET /accounts/analytics/?emotion=HPY&genre=hiphop&context=WORK
GET /accounts/analytics/?emotion=HPY&artist=Madlib
```

Required params:
- emotion (str) Code name for an emotion in our system

Optional params:
- genre (str) Spotify category to filter voted songs
- context (str) Vote context codeword to filter voted songs
- artist (str) Artist of songs to filter voted songs

Example Response:

```json
{
    "emotion_name": "Happy",
    "energy": 0.57,
    "valence": 0.61,
    "danceability": 0.57,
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
GET /tunes/browse/?emotion=HPY&limit=20
GET /tunes/browse/?emotion=HPY&context=WORK
GET /tunes/browse/?emotion=HPY&artist=Madlib
```

Required params:
- emotion (str) Short name for an emotion in our system

Optional params:
- genre (str) Spotify category to filter songs by
- jitter (float [0-1]) Amount of "randomness" in the playlist. A higher value introduces greater variety of song attributes returned
- limit (int) Number of songs to return in playlist. Note that the endpoint may return fewer tracks if there were fewer tracks return from query for songs
- context (str) Vote context codeword to filter previously voted songs
- artist (str) Artist of songs to filter voted songs

Example Response:

```json
[
    {"code": "spotify:track:2zOdVxcYXq7i04m7gnrsr0"},
    {"code": "spotify:track:4TlYG3mKosVWfGbb9VfDh3"}
]
```

## /tunes/browse/last/

Allowed methods: GET

```
GET /tunes/browse/last/
```

Serializer: LastPlaylistSerializer

Required Params:
- None

Optional Params:
- None

Returns 404 if no cached playlist is found for the user

Example response:

```json
{
  "emotion": "HPY",
  "context": "WORK",
  "description": "Working on codes",
  "playlist": [
    {"code": "spotify:track:2zOdVxcYXq7i04m7gnrsr0"},
    {"code": "spotify:track:4TlYG3mKosVWfGbb9VfDh3"}
  ]
}
```

## /tunes/vote/

Allowed methods: POST, DELETE

```
POST /tunes/vote/
{"emotion": "HPY", "song_code": "spotify:track:2zOdVxcYXq7i04m7gnrsr0", "vote": true}

POST /tunes/vote/
{"emotion": "HPY", "song_code": "spotify:track:2zOdVxcYXq7i04m7gnrsr0", "vote": true, "context": "WORK", "description": "Working on codes"}

DELETE /tune/vote/
{"emotion": "HPY", "song_code": "spotify:track:2zOdVxcYXq7i04m7gnrsr0"}

DELETE /tune/vote/
{"emotion": "HPY", "song_code": "spotify:track:2zOdVxcYXq7i04m7gnrsr0", "context": "WORK"}
```

[POST] Required params:
- emotion (str) Short name for an emotion in our system
- song_code (str) Spotify song code for a record in our system
- vote (bool) Denotes whether or not user upvoted the song as making them feel the desired emotion

[POST] Optional params:
- context (str) Context value for vote. Must be one of `UserSongVote.CONTEXT_CHOICES` constants
- description (str) Description of context for vote

[DELETE] Required params:
- emotion (str) Short name for an emotion in our system
- song_code (str) Spotify song code for a record in our system

[DELETE] Optional params:
- context (str) Context value for votes on song to delete. Must be one of `UserSongVote.CONTEXT_CHOICES` constants


Example Response:

Both methods return empty bodies. A POST request returns a 201 on success, DELETE request returns 200 on success

## /tunes/vote/info/

Allowed methods: GET

Serializer: VoteInfoSerializer

```
GET /tunes/vote/info/?emotion=HPY&song_code=spotify:track:2zOdVxcYXq7i04m7gnrsr0
```

Required params:
- emotion (str) Short name for an emotion in our system
- song_code (str) Spotify song code for a record in our system

Example Response:

```json
{"contexts": ["WORK", "PARTY"]}
```

## /tunes/playlist/

Allowed methods: GET

Serializer: PlaylistSerializer

```
GET /tunes/playlist/?emotion=HPY
GET /tunes/playlist/?emotion=HPY&genre=hiphop
GET /tunes/playlist/?emotion=HPY&context=WORK
GET /tunes/playlist/?emotion=HPY&artist=Madlib
```

Required params:
- emotion (str) Short name for an emotion in our system

Optional params:
- genre (str) Spotify category to filter songs by
- context (str) Vote context codeword to filter voted songs
- artist (str) Artist of songs to filter voted songs

Example Response:
- We use paging for results that include more than 10 songs. The `next` value will contain the URL of the next batch of records, and `previous` will contain the URL of the previous batch.

```json
{
  "count": 16,
  "next": "https://moodytunes.us/tunes/playlist/?context=RELAX&emotion=MEL&page=2",
  "previous": null,
  "results": [
    {
      "song": {"code": "spotify:track:3TB1vpDEG4Z8cYgLwrgEYL"},
      "context": "RELAX",
      "description": "Chillin"
    }
  ]
}
```

## /tunes/options

Allowed methods: GET

Serializer: OptionSerializer

```
GET /tunes/options/
```

Required Params:
- None

Optional Params:
- None

Example Response:

```json
{
    "emotions": [
        {
            "name": "Melancholy",
            "code": "MEL"
        },
        {
            "name": "Calm",
            "code": "CLM"
        },
        {
            "name": "Happy",
            "code": "HPY"
        },
        {
            "name": "Excited",
            "code": "EXC"
        }
    ],
    "genres": [
        "latin",
        "punk",
        "classical",
        "hiphop",
        "funk",
        "party",
        "chill",
        "rock"
    ],
    "contexts": [
        {
            "name": "-----------",
            "code": ""
        },
        {
            "name": "Listening to music at a party",
            "code": "PARTY"
        },
        {
            "name": "Listening to music to relax",
            "code": "RELAX"
        },
        {
            "name": "Listening to music while working on a task",
            "code": "WORK"
        },
        {
            "name": "Doing something else",
            "code": "OTHER"
        }
    ]
}
```

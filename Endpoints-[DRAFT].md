# tunes

## /tunes/browse

Allowed methods: GET

```
GET /tunes/browse?emotion=HPY
GET /tunes/browse?emotion=HPY&genre=hiphop
GET /tunes/browse?emotion=HPY&jitter=.75
```

Required params:
- emotion (str) Primary key value for an emotion in our system

Optional params:
- genre (str) Spotify category to filter requests by
- jitter (float [0-1]) Amount of outliers in playlist


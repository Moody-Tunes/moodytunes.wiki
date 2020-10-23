Django offers a built in way to call functions at various points during the course of interacting with the site. These hooks are known as [signals](https://docs.djangoproject.com/en/2.1/topics/signals/) and you can use them to add customized logic when certain events happen in Django. Note that these functions are called SYNCHRONOUSLY; they are not added to a message queue or delayed. If your signal is doing a lot of complicated logic it might make more sense to write a celery task to perform the logic and simply have the signal fire off a task when executed.

While this API allow us to abstract some of the logic we use in our application, it also can be a snag since it hides some of the logic we use in our application. This document is meant to capture what signals are currently in place around mtdj so we can have a sense for what functionality is already covered by a signal.

### accounts/
[create_user_emotion_records](https://github.com/Moody-Tunes/moodytunes/blob/master/apps/accounts/signals.py#L12)

- Called when a `MoodyUser` record is saved
- Creates a `UserEmotion` record for each `Emotion` we have in our database for the new user if the user is created

[update_user_attributes](https://github.com/Moody-Tunes/moodytunes/blob/master/apps/accounts/signals.py#L25)

- Called when a `UserSongVote` record is saved
- Updates the `UserEmotion` record attributes for the user for the emotion if the song made the user feel the desired emotion (user upvoted the song)
- Updates the `UserEmotion` record attributes for the user for the emotion if the vote has been "deleted"

[update_spotify_top_artists](https://github.com/Moody-Tunes/moodytunes/blob/master/apps/accounts/signals.py#L39)

- Called when a `SpotifyUserAuth` record is created
- Updates the `SpotifyUserData` top_artists with the user's top Spotify artists
- IMPORTANT: Needs the 30 second countdown before calling task to ensure the `SpotifyUserAuth` record is created. Because the auth record is created in a transaction, we need to ensure the record is actually created before calling the task
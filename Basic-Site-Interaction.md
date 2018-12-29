This page will document the flow of MoodyTunes and how the site is intended to be used. The outline will follow a typical user through usage of the site and explain the interaction between the user and application.

TODO: Build mockup of what these pages should look like

## 1) Browsing Songs

As a user, I want to browse songs and evaluate them on whether or not they make me feel a desired emotion to build a playlist of songs for a particular emotion and narrow my window 

When the user navigates to the browse page, they are prompted to select an emotion and optional genre to filter songs by. On submission, they are presented with a list of Spotify play buttons that have a valence and energy within the boundaries of the user's UserEmotion record for that emotion. They can click on the play button to listen to a preview of the track, and optionally authenticate with Spotify to hear the entire song.

There will also be buttons visually marked as Yes/No next to each button for the user to click to register a vote for that song. If a user votes positively on the song, the user's boundaries for that emotion are recalculated to factor in the vote. The play button will then be removed from the list of Spotify play buttons.

## 2) Browsing Playlists

As a user, I want to view playlists of songs I've voted as making me feel a certain emotion so I can feel that emtoion

When the user navigates to the browse page, they are prompted to select an emotion and optional genre to filter songs by. On submission, they are presented with a list of Spotify play buttons that the user has previously voted as making them feel the desired emotion. The user is also presented a visual graphic of their boundaries for that emotion, what their energy/valence for that emotion is, and where the songs they are seeing lie on the graph. This page should explain how we track user votes across the system and calculate their emotion boundaries based on songs they have previously voted on.



This page will document the flow of MoodyTunes and how the site is intended to be used. The outline will follow a typical user through usage of the site and explain the interaction between the user and application.

TODO: Build mockup of what these pages should look like

## 1) Browsing Songs

As a user, I want to browse songs and evaluate them on whether or not they make me feel a desired emotion to build a playlist of songs for a particular emotion

The browse page is used to build playlists of songs that a user identifies with a particular emotion. We save songs the user upvotes to their playlist for the emotion and recalculate the attributes used to determine what songs the user receives when browsing for their chosen emotion.

When the user navigates to the browse page, they are prompted to select an emotion and optional genre to filter songs by. On submission, they are presented with a list of Spotify play buttons that can be clicked to play a preview of the track.

There will also be buttons visually marked as Yes/No next to each button for the user to click to register a vote for that song. If a user votes positively on the song, the user's attributes for that emotion are recalculated to factor in the vote. This allows us to refine the way we suggest songs to users when they request songs for a certain emotion by updating the criteria used in generating the selection of songs.

## 2) Exploring Playlists

As a user, I want to view playlists of songs I've voted as making me feel a certain emotion so I can experience that emotion

When the user navigates to the browse page, they are prompted to select an emotion and optional genre to filter songs by. On submission, they are presented with a list of Spotify play buttons that the user has previously voted as making them feel the desired emotion.

The user is also presented a chart of their attributes for that emotion, displaying where their energy/valence for that emotion lie. This widget demonstrates how we track user votes across the system and calculate their emotion boundaries based on songs they have previously voted on to better suggest songs for them in the future.

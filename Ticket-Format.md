Note: this guide use the content of [#2](https://github.com/Moody-Tunes/moodytunes/issues/2) to demonstrate a real ticket following this format.

### 1. Blocking Tickets
Any ticket(s) that are blocked or blocking this ticket. Blocks goes first, followed by blocked by.

```
BLOCKS #ticket_number
BLOCKED BY #ticket_number
```

### 2. Description
Short explanation of what the ticket is meant to solve/accomplish. Plain English preferred here, speak in high level
concepts with focus on the desired outcome of this ticket.

> Once the database is built, we can write a script that will pull songs from Spotify's API. This script will fetch a reasonable number of songs from Spotify, parse the response for the needed information, and create song records from the data. This should be written as a management command, to allow for access to Django's model library and settings configuration.


### 3. Additional Background
Any relevant information/planning notes/questions. Give context in this section and potential suggested
solutions. Note the corresponding work need not follow the suggested implementation to the letter if it still
accomplishes the desired outcome

> Previously we've gathered songs from playlists, I think we can use the same approach here. For a number of genres in a collection, fetch a batch of songs from a random playlist and save those. We should be sure to keep track of how many songs we create and limit to a configurable amount. Additionally, it might make sense to have some backoff between making requests to Spotify to avoid going over a rate limit.
>
> The data we retrieve should be full: any songs without sentiment and valence should not be saved to the database. This can help to keep our data properly in order and avoid the issue of a nullable field.
>
> Keys must be kept secure. Configure with environment variables or personal settings file.
>
> Offer ability to run command from admin interface. We can use django-admincommand to accomplish this.


### 4. Deliverables
Include concrete product this story should produce


> Deliverables
> - Management command to create Song instances from Spotify API
> - Proper unit test coverage


Additional information (documentation, testing notes, design decisions) should be included as a comment on the ticket with the proper header
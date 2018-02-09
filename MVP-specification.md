This is the specification for the "minimum viable product" - all features below must be in place before a full public launch can take place.

**Do not proceed with any work until I've confirmed we have the all clear from Spotify to continue development, or we've found a different, and willing, provider**

### Pages
- Homepage. We don't want the game to start immediately so we need a screen to introduce what the game is and have a call to action to sign up
- Login / Register. Standard e-mail address / password method, plus Socialite-integrated logins for Facebook, Twitter, Google and Spotify (assuming we continue with their API). Hopefully we can design away that they are obviously Laravel or maybe drop them in from the top of the screen as a modal instead? There can also be a play as a guest option where, once they register, their progress is saved into their account somehow.
- Playlist selector. The first version of the game will pull in multiple Spotify playlists
- Game screen. This will show a timer, the three current answers, progress through the current playlist and (maybe - in fact, this is a requirement of the Spotify API at least) a list of previous answers with artist, track name and album / single art. I'm imagining it as a series of cards fading down and away as if on a circular rotation
- Leaderboards. One for each playlist plus a global leaderboard totting up all the scores.

### Playlists

- UK Top 50
- Every UK Number One Ever
- Decade specific playlists
- Genre specific playlists
- _Any other suggestions?_

### Gameplay flow

- A song is selected at random from the playlist
    - It must be a song that hasn't already been selected in the last X songs (X differs according to the size of the source playlist)
    - It must also be a song with a valid preview URL otherwise we can't play the clip
- Two other songs are selected to be the wrong answers
    - These CAN be songs we've seen before, but hopefully not recently
- The page loads the preview clip, displays the answers and begins to play. There is no visible audio player, this is done in the background
- The player will then click their answer. This will cause a POST request to be sent to the server with their answer code and elapsed time in the clip
- _If they are correct_ then they are awarded points based on how quickly they answered. This starts at 10 points and drops by a point every 3 seconds
- _If they are wrong_ then they are DEDUCTED points according to the same rules. This will prevent rapid guessing or spamming one particular answer button
- The player's answer, right/wrong and response time are stored in the database
- The loop then repeats until all songs in the playlist have been played. The user cannot play a playlist again once completed until we have refreshed it overnight

### Leaderboards

- There will be a global leaderboard tracking player performance across all songs
- Each leaderboard will also have it's own leaderboard which is cleared when the playlists are refreshed overnight
- The leaderboards will be sorted by points. Ties will be split by average response time (quickest first) and then percentage of correct answers

### Development considerations

- Consider upgrading core to Laravel 5.6
- TDD. I will not deploy a release unless all tests are passing. I guess we're going to have to learn....
- No jQuery - vanilla or Vue only
- Would prefer to avoid a layout framework if possible but would accept Bootstrap or Bulma. Wanted to try building it using CSS Grid but may be too soon
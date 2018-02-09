This is the specification for the "minimum viable product" - all features below must be in place before a full public launch can take place.

**Do not proceed with any work until I've confirmed we have the all clear from Spotify to continue development, or we've found a different provider**

### Pages
- Homepage. We don't want the game to start immediately so we need a screen to introduce what the game is and have a call to action to sign up
- Login / Register. Standard e-mail address / password method, plus Socialite-integrated logins for Facebook, Twitter, Google and Spotify (assuming we continue with their API). Hopefully we can design away that they are obviously Laravel or maybe drop them in from the top of the screen as a modal instead? There can also be a play as a guest option where, once they register, their progress is saved into their account somehow.
- Playlist selector. The first version of the game will pull in multiple Spotify playlists
- Game screen. This will show a timer, the three current answers, progress through the current playlist and (maybe) a list of previous answers with artist, track name and album / single art. I'm imaginging it as a series of cards fading down and away as if on a circular rotation
- Leaderboards. One for each playlist plus a global leaderboard totting up all the scores.

### Playlists

- UK Top 50
- Every UK Number One Ever
- Decade specific playlists
- _Any other suggestions?_
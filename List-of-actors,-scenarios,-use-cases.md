**Preliminary list of actors, scenarios, and use cases**

**List of Actors**

- Logged in user
- Guest user (not logged in)
- Spotify API
- Family/Friends\*\*

<code></code>

**List of Scenarios**

- A guest user looks up a song to find information just on that song
  - Collect guest users request from interface and pass that to the API to find information on the users input.
  - Potentially also start collecting a list of similar songs.
  - Return the collected information back to the interface
  - Have the data displayed neatly to the guest user
- A guest user looks up a song to find songs which are similar based on the feature they are interested in.
  - Collect guest users request from interface and pass that to the API to find information on the users input.
  - Start collecting a list of similar songs.
  - Returning the similar songs while still searching
  - Potentially start playing the first song returned while searching
  - Have the data displayed neatly to the guest user with the interface
- A guest user enters 1 or more songs to compare based on some property to get information on similarities
  - Collect guest users request from interface if the input includes multiple tracks then compare them based on the users given audio property
  - Start collecting a list of similar songs.
  - Returning the similar songs while still searching
  - Potentially start playing the first song returned while searching
  - Have the data displayed neatly to the guest user with the interface
- A user logs into their Spotify account to find information on a song from their playlists, favorites, recent, search, etc.
  - The user pushes the login button and is linked to the Spotify authentication system, whatever that might be, and is returned to our logged in interface
  - The logged in user is displayed options to select their playlists, favorites, recently played songs, etc.
  - If the user selects a song from their playlists, favorites, recently played songs then find similar songs for these songs
  - If the user searches for a song/s then compare the input song/s
  - Start collecting a list of similar songs.
  - Returning the similar songs while still searching
  - Potentially start playing the first song returned while searching
  - Have the data displayed neatly to the guest user with the interface
- A logged in user gets information on their listening habits (top artists, top tracks, average bpm favorites, etc.)
  - Collect listening habit information on the logged in user
  - Allow the user to find display the information for top artists, top tracks, etc.
- A logged in user gets information on their friends&#39; playlists, and favorites.
  - Give the logged in user an option to view their friend&#39;s playlists and favorites and allow the user to search for information, or similar songs, as that they find here.
- A logged in user gets similar songs for a song/s in a friend&#39;s playlist, etc.
  - See above

<code></code>

**Use Case 000 Log into Spotify**

**Primary Actors:**

- Guest
- Member
- Spotify API

**Preconditions:**

- Must not be logged in
- Must have already registered for Spotify

**Basic Event Flow:**

1. The Guest clicks log in
2. The Guest is presented with Spotify authentication forms
3. The Member is returned to the logged in (Members) home screen
4. The Member can now use the features of the application which require a Spotify membership

<code></code>

**Use Case 001 Find basic information on a given song (Guest/Member)**

**Primary Actors:**

- Guest
- Member
- Spotify API

**Preconditions:**

- Must not be logged in

**Basic Event Flow:**

1. The guest enters a song, or multiple, into the search form
2. Collect the users input
3. Pass to the Spotify API
4. Return the collected information back to the interface
5. Also collect list of similar songs (not necessary for this use case but probably should be done)
6. Interface displays the song information neatly back to the guest

<code></code>

**Use Case 002 Find similar songs for a given song (Guest/Member)**

**Primary Actors:**

- Guest
- Member
- Spotify API

**Preconditions:**

- Must not be logged in

**Basic Event Flow:**

1. The guest enters a song into the search form, as well as search filters (desired audio property for example 120 bpm)
2. Collect the users input
3. Pass to API
4. Begin searching for similar songs with respect to the desired audio property
5. Display the search results as they are found, concurrently
6. Return basic information on the given song
7. Display all the song information and similar song list neatly back to the guest with the interface
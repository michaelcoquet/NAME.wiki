**Preliminary list of actors, scenarios, and use cases**

**List of Actors**

- Member: A user who has logged in with their Spotify account credentials. They must already have a Spotify account (free or premium). 
- Guest: A user who has not logged in with their Spotify account credentials. They either do not have a Spotify account or have not provided their Spotify log-in information to our system.
- Spotify API: Can be used to search the Spotify database, return information about specific tracks, and get playlists, top tracks, and recently played tracks from logged in Members. Documentation can be found [here](https://developer.spotify.com/documentation/web-api/).
- Genius API: Can be used to get full lyrics for tracks. Documentation can be found [here](https://docs.genius.com/). 
- Family/Friends: Can view track similarities and add to lists collectively. May be comprised of multiple Guests, Members, or both. 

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
- A guest user enters 2 or more songs to compare based on some property to get information on similarities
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

**Use Case 000 Log into Spotify**

Primary Actors:

- Guest
- Member
- Spotify API

Preconditions:

- Must not be logged in
- Must have already registered for Spotify

Basic Event Flow:

1. The Guest clicks log in
2. The Guest is presented with Spotify authentication forms
3. The Member is returned to the logged in (Members) home screen
4. The Member can now use the features of the application which require a Spotify membership

**Use Case 001 Find basic information on a given song (Guest/Member)**

Primary Actors:

- Guest
- Member
- Spotify API

Preconditions:

- Must only search for a single track

Basic Event Flow:

1. The guest enters a song, or multiple, into the search form
2. Collect the users input
3. Pass to the Spotify API
4. Return the collected information back to the interface
5. Also collect list of similar songs (not necessary for this use case but probably should be done)
6. Interface displays the song information neatly back to the guest

**Use Case 002 Find similar songs for a given song (Guest/Member)**

Primary Actors:

- Guest
- Member
- Spotify API

Preconditions:

- Must only search for a single track

Basic Event Flow:

1. The guest enters a song into the search form, as well as search filters (desired audio property for example 120 bpm)
2. Collect the users input
3. Pass to API
4. Begin searching for similar songs with respect to the desired audio property
5. Display the search results as they are found, concurrently
6. Return basic information on the given song
7. Display all the song information and similar song list neatly back to the guest with the interface

**Use Case 003 Compare 2 or more songs for similarity (Guest/Member)**

Primary Actors:

- Guest
- Member
- Spotify API

Preconditions:

- Must search for/select 2 or more songs

Basic Event Flow:

1. Collect users request from interface if the input includes multiple tracks then continue otherwise follow use case 002
2. Allow the user to select a property/properties they wish to compare
3. Display the information on how similar the songs are in which ways neatly to use, possibly in the form a similarity score

**Use Case 004 Find information on a song from a playlist, favorite, or recently played list (Member)**

Primary Actors:

- Member
- Spotify API

Preconditions:

- Must be logged in
- Must have one of the following lists within members Spotify account: playlist, favorite, recently played

Basic Event Flow:

1. Collect users request from interface if the input includes multiple tracks then continue otherwise follow use case 002
2. Allow the user to select a property/properties they wish to compare
3. Display the information on how similar the songs are in which ways neatly to use, possibly in the form a similarity score

**Use Case 005 Find information on a song from a playlist, favorite, or recently played list (Member)**

Primary Actors:

- Member
- Spotify API

Preconditions:

- Must be logged in
- Must have one of the following lists within members Spotify account: playlist, favorite, recently played

Basic Event Flow:

1. Collect users request from interface if the input includes multiple tracks then continue otherwise follow use case 002
2. Allow the user to select a property/properties they wish to compare
3. Display the information on how similar the songs are in which ways neatly to use, possibly in the form a similarity score
4. Start collecting a list of similar songs.
5. Returning the similar songs while still searching
6. Potentially start playing the first song returned while searching
7. Have the data displayed neatly to the guest user with the interface

**Use Case 007 Get information on listening habits (Member)**

Primary Actors:

- Member
- Spotify API

Preconditions:

- Must be logged in
- Must have one of the following lists within members Spotify account: playlist, favorite, recently played

Basic Event Flow:

1. Member clicks a button/tab to get listening habit data (top artists, top tracks, average bpm favorites, etc.)
2. Collect the data from the members Spotify account using the API
3. Display the data neatly to the user

- A logged in user gets information on their friends&#39; playlists, and favorites.

**Use Case 008 Get information on a friend&#39;s playlists, favorites, etc. (Member)**

Primary Actors:

- Member
- Friend
- Spotify API

Preconditions:

- Must be logged in
- Must have 1 or more friends
- Friend must have a least one playlist, favorite, recently played list

Basic Event Flow:

1. Member clicks a button/tab to get their friends list
2. Member clicks a specific friend from their list of friends
3. Retrieve data on the friends listening habits (if this does not violate privacy and is possible)
4. Display retrieved data neatly to the user

**Use Case 009 Get similar tracks to a track from a friend&#39;s playlists, favorites, etc. (Member)**

Primary Actors:

- Member
- Friend
- Spotify API

Preconditions:

- Must be logged in
- Must have 1 or more friends
- Friend must have a least one playlist, favorite, recently played list

Basic Event Flow:

1. Member clicks a button/tab to get their friends list
2. Member clicks a specific friend from their list of friends
3. Retrieve data on the friends listening habits (if this does not violate privacy and is possible)
4. Display retrieved data neatly to the user
5. Follow Use Case 005
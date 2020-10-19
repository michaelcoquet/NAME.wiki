## Actors

- Member: A user who has logged in with their Spotify account credentials. They must already have a Spotify account (free or premium). 
- Guest: A user who has not logged in with their Spotify account credentials. They either do not have a Spotify account or have not provided their Spotify log-in information to our system.
- Spotify API: Can be used to search the Spotify database, return information about specific tracks, and get playlists, top tracks, and recently played tracks from logged in Members. Documentation can be found [here](https://developer.spotify.com/documentation/web-api/).
- Genius API: Can be used to get full lyrics for tracks. Documentation can be found [here](https://docs.genius.com/). 
- Friends: Must have a Spotify account (free or premium). Friends can give other Members access to their playlists/top songs/ etc. so that the Members can get information on their Friends listening habits.  

## Scenarios

**Must Have Scenarios**

- A Guest user logs in
- A Guest or Member (from this point on, User = Guest or Member) searches for a track 
- A User enters a track with no filters
- A User enters a track with some filters (bpm, whatever other audio\_features)
- A User enters multiple tracks with no filters
- A User enters multiple tracks with some filters
- Return similar tracks without filters
- Return similar tracks with filters set
- Compare the similarity of 2 or more tracks
- Display a Spotify Member's listening habits
- A Member searches for similar tracks based on existing Spotify playlists
- A Member searches for similar tracks based on their most played Spotify songs
- A Member searches for similar tracks based on recently played Spotify songs

**Should have Scenarios**

- A Member creates a playable Spotify playlist based on search results
- A User clicks lyrics button(possibly a button)
- A User views properties of lyrics
- A User compares the lyrics properties of 2 or more songs
- A Member logs in and is immediately presented with their last created playlist
- A User listens to music while the search is running
- A Member accesses a family/friend group to share songs
- A Member views Friends listening habits
- A Member gets similarity score for Friends
- A Member searches for similar tracks based on their Friends listening habits
- A User saves song data or new song lists to be accessed later

**Could Have Scenarios:**
- A User enters albums, genres, or artists with no filters
- A User enters albums, genres, or artists with some filters (bpm, key, etc.)
- Compare similarity for two or more albums, genres, or artists
- Return similar tracks based on albums, artists, or genres without filters
- Return similar tracks based on albums, artists, or genres with filters
- A User makes fancy plots of song similarity data
- A User uses a ML algorithm to classify which genre a given song belongs to based on one or more filters (bpm, key, etc.) 

## Use Cases

**Must Have Use Cases:**

| **Use Case ID** | **Use Case Description** |
| --- | --- |
| 000 | Login to spotify account |
| 001 | Find basic information for song(s) |
| 002 | Enter song(s) and get similar song list |
| 003 | Compare two or more songs for similarity |
| 004 | Compare two or more songs from a Member&#39;s Spotify playlist, top songs, or recently played songs |
| 005 | Find information on a song from a playlist, favorite, or recently played list (Member) |
| 006 | Get information on listening habits (Member)|
| 017 | Get a new list of similar songs based on a Member's Spotify playlist, top songs, or recently played songs |

**Should Have Use Cases:**

| **Use Case ID** | **Use Case Description** |
| --- | --- |
| 007 | Get information on a group playlist (Member) |
| 008 | Get similar tracks to a track from a friend&#39;s playlists, favorites, etc. (Member) |
| 009 | Add a Spotify playlist to a Members account based on search results |
| 010 | Get lyrics for a song |
| 011 | Analyze lyrics of a song |
| 012 | Compare lyrics of songs |
| 013 | Create a friend group |
| 014 | Add/ remove friends from a group |
| 015 | Get a groups listening habits information |
| 016 | Compare members of a friend group |
| 018 | Edit Group | 
| 019 | Save playlist locally (Guest) |
| 020 | Manage latest playlist (Member) |
| 021 | Edit latest playlist (Member) |
| 022 | Edit group playlist (Member) | 
| 023 | Get sharable Account ID (Member) |


**Use Case 000 Login to Spotify account**

Primary Actors:

- Guest
- Member
- Spotify API

Preconditions:

- Must not be logged in
- Must have already registered for Spotify
- Network connection is active

Basic Event Flow:

1. The Guest clicks log in
2. The Guest is presented with Spotify authentication forms
3. The Member is validated and returned to the logged in (Members) home screen
4. The Member can now use the features of the application which require a Spotify membership to be linked

Alternative Flow:

3a. The Guest was not validated successfully  
  &nbsp;&nbsp;&nbsp;3a1. An error message is displayed  
  &nbsp;&nbsp;&nbsp;3a2. The Guest can re-enter username and password, or return to home screen 

**Use Case 001 Find basic information for song(s)**

Primary Actors:

- Guest
- Member
- Spotify API

Preconditions:

- Network connection is active

Basic Event Flow:

1. The user enters a song
2. Collect the users input
3. Pass to the Spotify API
4. Return the collected information back to the interface
6. Interface displays the song information neatly back to the guest

Alternative Flow:

1a. The user enters multiple songs  
    &nbsp;&nbsp;&nbsp;1a1. Follow basic flow steps 2-6, but with multiple songs passed to Spotify  
3a. Spotify was unable to find the song  
    &nbsp;&nbsp;&nbsp;3a1. Display an error message to the user  
    &nbsp;&nbsp;&nbsp;3a2. If multiple songs were entered, continue searching the other songs  

**Use Case 002 Enter song(s) and get similar song list**

Primary Actors:

- Guest
- Member
- Spotify API

Preconditions:

- Network connection is active

Basic Event Flow:

1. The user enters a track
2. User chooses search filters (desired audio\_features)
3. Collect the users input, pass to Spotify API 
4. Search the API for new tracks that conform to the filters and are similar to the given song
5. Display the search results as they are found, concurrently
6. Return basic information on the given track
7. Display all the track information and similar track list

Alternative Flow:

1a. The user enters multiple tracks   
    &nbsp;&nbsp;&nbsp;1a1. Follow basic flow steps 2-7, but with multiple tracks  
2a. The user chooses no search filters   
    &nbsp;&nbsp;&nbsp;2a1. Follow basic flow steps 3-7, using all possible features  
3a. The entered song was not valid/ not found in Spotify's library  
    &nbsp;&nbsp;&nbsp;3a1. Display an error message to the user  
    &nbsp;&nbsp;&nbsp;3a2. If multiple songs were entered, continue passing the other songs to Spotify  



**Use Case 003 Compare two or more songs for similarity**

Primary Actors:

- Guest
- Member
- Spotify API

Preconditions:

- Network connection is active
- Must enter 2 or more tracks

Basic Event Flow:

1. User enters songs
2. Collect info from API on all the entered songs
3. Determine an overall similarity score (possibly)
4. User selects which audio property, possibly multiple, they wish to see a comparison for (maybe assign a score for each one, or have various metrics such as mean, median, std\_dev, or both)
5. Display

Alternative Flow:

1a. Only one song is entered  
     &nbsp;&nbsp;&nbsp;1a1. Prompt user to enter more songs or cancel  
2a. One of the entered songs was not valid/ in Spotify's library  
     &nbsp;&nbsp;&nbsp;2a1. Display error message  
     &nbsp;&nbsp;&nbsp;2a2. If at least two songs are valid, continue with the valid songs  

**Use Case 004 Compare two or more songs from a Member&#39;s Spotify playlist, top songs, or recently played songs**

Primary Actors:

- Member
- Spotify API

Preconditions:

- Must be logged in
- Must have one of the following lists within members Spotify account: playlist, favorite, recently played

Basic Event Flow:

1. Member selects their account
2. Member selects 1, or possibly more, of their song lists (playlist, top songs, recently played, etc)
3. Member selects 2 or more songs from the chosen list(s) to be compared
4. Follow use case 003, 2-5

**Use Case 005 Find information on a song from a playlist, favorite, or recently played list (Member)**

Primary Actors:

- Member
- Spotify API

Preconditions:

- Must be logged in
- Must have one of the following lists within members Spotify account: playlist, favorite, recently played

Basic Event Flow:

1. Member selects their account
2. Member selects 1, or possibly more, of their song lists (playlist, top songs, recently played, etc)
3. Member selects 1 of the songs from their list(s)
4. Follow use case 001, Basic Flow: 2-6

**Use Case 006 Get information on listening habits (Member)**

Primary Actors:

- Member
- Spotify API

Preconditions:

- Must be logged in
- Must have one of the following lists within members Spotify account: playlist, favorite, recently played

Basic Event Flow:

1. Member selects their account
2. Member selects account stats
3. Collect the data from the members Spotify account using the API
4. Display the data neatly to the user

**Use Case 007 Get information on a friend&#39;s playlists, favorites, etc. (Member)**

Primary Actors:

- Member
- Friend
- Spotify API

Preconditions:

- Must be logged in
- Must have 1 or more friends
- Group must have a least one playlist

Basic Event Flow:

1. Member clicks a Group
2. Member is taken to that Group's home page
3. Member selects a playlist, and "get song stats" 
4. Follow Use Case 004, steps 2-4

**Use Case 008 Get similar tracks to a track from a friend&#39;s playlists, favorites, etc. (Member)**

Primary Actors:

- Member
- Friend
- Spotify API

Preconditions:

- Must be logged in
- Must have 1 or more friends
- Friend must have a least one playlist, favorite, recently played list

Basic Event Flow:

1. Member clicks a Group
2. Member is taken to that Group's home page
3. Member selects "create new playlist" 
4. Member selects a playlist from their friends list(s)
5. Member adds one or more songs from this playlist
6. Follow Use Case 002, Basic Flow: 2-7

Alternative Flow:

5a. Member also adds their own searched songs to the list 
    &nbsp;&nbsp;&nbsp;5a1.Follow Use Case 002 steps 1-2
    &nbsp;&nbsp;&nbsp;5a2.Follow step 6 of basic flow

**Use Case 009 Add a Spotify playlist to a Members account based on search results**

Primary Actors:

- Member
- Spotify API

Preconditions:

- Must be logged in

Basic Event Flow:

1. Follow Use Case 002, Basic Flow 1-7
2. Click Save
3. Create a new playlist in Member's Spotify account through Spotify API
4. Ask Member for a title for their new playlist
5. Automatically import displayed songs into playlist

Alternate Flow:

1a. Go to latest playlist page, click save playlist to Spotify 
    &nbsp;&nbsp;&nbsp;1a1. Follow basic flow steps 2-4

**Use Case 010 Get lyrics for a song**

Primary Actors:

- Member or Guest
- Spotify API

Preconditions:

- Must have a network connection

Basic Event Flow:

1. The user enters a song
2. Collect the user's input
3. Pass to the Genius API
4. Return the collected information back to the interface
5. Interface displays the lyrics in an easy-to-read fashion

Alternative Flow:

3a. Genius is not able to find the song

   &nbsp;3a1. Display an error message to the user


**Use Case 011 Analyze lyrics of a song**

Primary Actors:

- Member or Guest
- Spotify API

Preconditions:

- Must have a network connection

Basic Event Flow:

1. Follow Use Case 010, Basic Flow 1-4
2. Analyze the lyrics for number of words, number of syllables, rhyme scheme, etc.
3. Display that information back to the user, along with the lyrics

**Use Case 012 Compare lyrics of songs**

Primary Actors:

- Member
- Friend
- Spotify API

Preconditions:

-must enter 2 or more songs

Basic Event Flow:

1. user enters 2 songs
2. Get lyrics info for songs
3. Select parameters to compare
4. Display comparison data

Alternative Flow:

1a. user enters only one song

&nbsp;&nbsp;&nbsp;1a1. Prompt user to enter a second song

2a. Song lyrics not found

&nbsp;&nbsp;&nbsp;2a1. Display error message

3a. No parameters chosen

&nbsp;&nbsp;&nbsp;3a1. Follow basic flow steps 3-4 using all comparisons

**Use Case 013 Create a friend group**

Primary Actors:

- Member
- Friend
- Spotify API

Preconditions:

- Must be logged in

Basic Event Flow:

1. Member clicks button to create group
2. Member is prompted to create a name for the group
3. Member enters friend IDs
4. Friends are added to the group
5. Group is created

Alternative Flow:

2a. Friend ID not found  
    &nbsp;&nbsp;&nbsp;2a1. Display error message, prompt to re-enter ID


3a. User enters no friends

&nbsp;&nbsp;&nbsp;3a1. Follow basic flow, but group is created with only user as a member

**Use Case 014 add/remove friends from group**

Primary Actors:

- Member
- Friend
- Spotify API

Preconditions:

- Must be logged in
- Must be a member of a group

Basic Event Flow:

1. Member selects a group
2. Member selects "Edit Group"
3. Member enters new Friend ID(s)
4. Friends are added to the group

Alternative Flow:

3a. Friend ID not found  
    &nbsp;&nbsp;&nbsp;3a1. Display error message, prompt to re-enter ID  
3b. Member removes existing friend instead of entering a new ID
    &nbsp;&nbsp;&nbsp;3b1. Prompt with "are you sure?"
    &nbsp;&nbsp;&nbsp;3b2. Remove friend from group



**Use Case 015 Get a groups listening habits information**

Primary Actors:

- Member
- Friend
- Spotify API

Preconditions: 

- Must be logged in
- Must have one or more friends
- Must be a member of a group with 1 or more other members

Basic Event Flow:

1. Member selects a friend group
2. Select listening habits
3. Return interesting information

**Use Case 016 Compare members of a friend group**

Primary Actors:

- Member
- Friend
- Spotify API

Preconditions:

- Must be logged in
- Must have one or more friends
- Must be a member of a group with 1 or more other members

Basic Event Flow:

1. Member selects their account
2. Member selects a friend group
3. Member selects some or all of the friends in a group
4. Member selects compare
5. Return interesting information

**Use Case 017 Get a new list of similar songs based on a Member's Spotify playlist, top songs, or recently played songs**

Primary Actors:

- Member
- Spotify API

Preconditions:

- Must be logged in
- Must have one of the following lists within members Spotify account: playlist, favorite, recently played

Basic Event Flow:

1. Member selects their account
2. Member selects one, or possibly more, of their song lists (playlist, top songs, recently played, etc)
3. Member selects some or all of the songs in their chosen playlist to be considered in the similarity search
4. Member chooses search filters (desired audio features)
5. Follow Use Case 002, steps 4-7

Alternative Flow: 

4a. The Member chooses no search filters  
&nbsp;&nbsp;&nbsp;4a1. Follow Basic Flow steps 3-5, using all possible features

**Use Case 018 Edit Group**

Primary Actors:

- Member
- Spotify API

Preconditions: 

- Must be logged in
- Must be a Member of a group 

1. Member selects the group 
2. Member selects "Edit title"
3. Member adds/ removes friends
4. Member deletes the whole group 

Alternate flow: 

2a. The Member is not the Group owner  
    &nbsp;&nbsp;&nbsp;2a1. Display message that only the owner may edit the title   
3a. The Member is the Group owner  
    &nbsp;&nbsp;&nbsp;3a1. Follow Use Case 014   
3b. The Member is not the Group owner   
    &nbsp;&nbsp;&nbsp;3b1. Display message that only the owner may edit members   
4a. The Member is not the Group owner   
    &nbsp;&nbsp;&nbsp;4a1. Show "leave group" option instead  

**Use Case 019 Save Playlist locally (Guest)**

Primary Actors:

- Guest

Preconditions:

- Must have created a playlist already (see Use Case 002

1. Go to Create Playlist Page (assuming one has already been created) 
2. Click Save
3. List of songs will download locally as a .txt file 


**Use Case 020 Manage latest playlist (Member)**

Primary Actors: 

- Member
- Spotify API

Preconditions: 

- Must be logged in 
- Must have at least one Spotify playlist 

1. Create new playlist from existing Spotify playlist (see Use Case 009)
2. Save new playlist in Latest Playlist page
3. Add to Persistent storage
4. Get song info and comparison stats 

**Use Case 021 Edit latest playlist (Member)**

Primary Actors: 

- Member
- Spotify API

Preconditions:

- Must be logged in
- Must have an existing Latest Playlist 

1. Go to latest playlist page
2. Click edit 
3. Edit popup window presented
4. Edit title 
5. Remove individual songs
6. Save result back to latest playlist page

**Use Case 022 Edit Group playlists**

Primary Actors:

- Member
- Friend

Preconditions:

- Must be logged in
- Must be a member of the Group 
- Must have at least one created group playlist 

1. Go to Group page
2. Click on desired playlist 
3. Click Edit 
4. Edit popup window presented 
5. Edit title 
6. Remove individual songs or delete playlist 
7. Save result 
8. Return to Group page 

**Use Case 023 Get shareable Account ID (Member)**

Primary Actors: 

- Member 
- Spotify API

Preconditions: 

- Must be logged in 

1. Click Get shareable account ID
2. Present consent page as popup window
3. Collect account ID from Spotify API
4. Present account ID to Member
5. Copy account ID to clipboard
6. Close popup window 
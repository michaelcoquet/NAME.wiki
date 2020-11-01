# Quality Assurance Strategies

Put our strategies for QA here: e.g. at least three group members must approve merge requests, we must run the full test suite before pushing, etc. 

# Test Plan 

##  End-to-end Tests

The end-to-end tests must be run manually, as they must test that all parts of our system are working as expected (including the GUI). It would be difficult to capture all the possible interactions with our system in one single series of steps, so we have broken these tests up into a few tests which should capture different large scale interactions with our system. These tests are constructed to correspond with our [storyboards](../Design/Storyboards)

**TestID: Sys01** 
- Description: A Guest user opens our app for the first time. They try all the possible Guest functionality, including creating a playlist, comparing songs, and getting song info. This test should also explore all sub features related to the main Guest functionality: for example, adding one or more filters to the playlist, removing all or some songs before searching, saving the playlist to the computer. For completeness, this test should also be run multiple times with different orders for the main features.
- Steps: Test as much of the Guest functionality as possible, in different combinations. For example, open the app and create a playlist, then compare songs, then get song info, then go back and create a new playlist. Close the app, and repeat but with a different order: get song info, then compare songs, then create a playlist. 
- Expected results: See the Home Page Storyboards for how the Guest functionality should look. 

## Integration Tests

Our integration tests will test how multiple classes function together, and so they cannot (in most cases), be easily automated. However, we will be able to follow our unit test approach when testing a method from a class that uses methods from other classes to work. This is in contrast to the strict unit testing below, which should mock out any methods that are not part of the current class that is being tested. These simple integration tests will still be run using the same list of dictionaries and test driver approach, but will not mock out methods defined in other classes.

These simple integration tests are listed in the following table: 

put it here once we've finished working on the unit tests

For more complicated unit tests, a simple call to a single method and an assertion will not suffice. These will need to have multiple steps, to test the more complicated relationships between different classes. Therefore, these more complicated integration tests will be defined as functions, where each function comprises the series of steps to be run with a final assertion or assertions at the end to check that everything behaved as expected. 

The following is a list of more complicated integration tests that we expect to run: 

**TestID: Int01**  
- Description: 
- Steps: 
- Expected result(s)

Finally, we also need to test the integration between our GUI and methods. These tests will be run manually after all the unit tests and coded integration tests have been run and have passed, as at this point we're really just checking that the GUI communicates with the rest of the code properly.

The following is a list of the manual integration tests that we expect to run: 

**TestID: Gui01**
- Description: 
- Steps:
- Expected result(s)

## Unit Tests

Ideally we should have at least one unit test for every method in every class, though more complicated/ important methods might require multiple unit tests. The following tables (organized by class) outline the expected unit tests that should be run for each method. This is based upon our domain model classes and methods (see [the full model](../Design/Domain-Model) for more detail). 

### Tests for the User class

| Test ID | Method            | Test Description | 
| ------- | ----------------- | ---------------- | 
| User01  | hasSpotifyAccount() | Check if the method returns True when the user has linked their Spotify account this session |
| User02  | hasSpotifyAccount() | Check if the method returns False when the user has not linked their Spotify account | 
| User03  | isGuest() | Check if the method returns True when the user is not logged in to Spotify | 
| User04  | isGuest() | Check if the method returns False when the user is logged in to Spotify | 

### Tests for the Guest class 

| Test ID | Method            | Test Description | 
| ------- | ----------------- | ---------------- | 
| Guest01 | saveTempPlaylist() | Check if the method correctly saves the current playlist to a local file | 

### Tests for the Query class

| Test ID | Method | Test Description |
| --- | --- | --- |
| Query01 | getQuery() | Check if the method passes when valid input is entered |
| Query02 | getQuery() | Check if the method fails or responds appropriately when invalid input is entered |
| Query03 | setFilters() | Check that the filter list is not updated when no filters are selected |
| Query04 | setFilter() | Check if the filter list is updated correctly when one filter is selected |
| Query05 | setFilter() | Check if the filter list is updated correctly when multiple filters are selected |
| Query06 | setFilter() | Check if the filter list is updated correctly when one filter is deselected | 
| Query07 | setFilter() | Check if the filter list is updated correctly when multiple filters are deselcted |
| Query08 | searchQuery() | Check if the search returns expected results given valid input |
| Query09 | searchQuery() | Check if the search fails or returns an appropriate error message for invalid input |

### Tests for Playlist class

| Test ID | Method | Test Description |
| --- | --- | --- |
| Playlist01 | getSongs() | Check if method is returning a list of songs from the selected playlist |
| Playlist02 | getSongs() | Check if the method is returning the correct number of songs based on the size of the playlist |
| Playlist03 | updatePlaylistName() | Check if the method is correctly updating the name of the playlist |
| Playlist04 | updatePlaylistName() | Check if the method responds appropriately when the new name for the playlist contains legal values |
| Playlist05 | updatePlaylistName() | Check if the method responds appropriately when the new name for the playlist contains illegal values |
| Playlist06 | addSongs() | Check if method is correctly adding the song to the playlist |
| Playlist07 | addSongs() | Enter a song that is already in the playlist, and check that this method does not add it again |
| Playlist08 | addSongs() | Check if the size of the playlist is updated upon adding a new song |
| Playlist09 | removeSong() | Check if the song is correctly removed from the playlist |
| Playlist10 | removeSong() | Check that no songs were removed if the song specified for removal is not in the playlist |
| Playlist11 | removeSong() | Check if the size of the playlist is being updated upon removing a song |
| Playlist12 | getSongFeatures() | Check if the method is returning the correct set of data for each song in the playlist |
| Playlist13 | getSongSimilarity() | Check if the method conducted a correct comparison between exactly two songs |
| Playlist14 | getSongSimilarity() | Check if method is correctly comparing more than two songs |
| Playlist15 | savePlaylist() | Check if playlist is correctly saved or updated |

### Tests for Song class

| Test ID | Method | Test Description |
| --- | --- | --- |
| Song01 | getSongName() | Check if method is correctly returning the correct song name |
| Song02 | getSongDetails() | Check if method is returning the correct details of the song |

### Tests for SongDetails class

| Test ID | Method | Test Description |
| --- | --- | --- |
| SongDetails01 | getDuration() | Check if method is returning the correct duration of the given song |
| SongDetails02 | getKey() | Check if the method is returning the correct key of the given song |
| SongDetails03 | getTempo() | Check if the method is returning the correct tempo of the given song |
| SongDetails04 | getSongID() | Check if the method is returning the correct id of the given song |

### Tests for Album class

| Test ID | Method | Test Description |
| --- | --- | --- |
| Album01 | getAlbumID() | Check if method is returning the correct album ID |
| Album02 | getAlbumName() | Check if method is returning the correct album name |

### Tests for Artist class

| Test ID | Method | Test Description |
| --- | --- | --- |
| Artist01 | getArtistID() | Check if method is returning the correct artist ID |
| Artist02 | getArtistName() | Check if method is returning the correct artist name |

### Tests for Member class

| Test ID | Method | Test Description |
| --- | --- | --- |
| Member01 | createGroup() | Check if method is correctly creating a group for the member (saves to persistent storage) |
| Member02 | getAccountID() | Check if method is returning the correct account ID of the member |
| Member03 | getGroupList() | Check if method is returning the list of groups that the members are currently in |
| Member04 | getPlaylist() | Check if the method is returning the correct playlists of the member |
| Member05 | getPlaylist() | Check that the method returns an empty list if the member has no playlists |
| Member06 | getListeningHabits() | Check if the method is returning the correct statistics about the member's listening habits |
| Member07 | getListeningHabits() | Check if the method returns a meaninful message/result if there is not enough account activity to collect listening habits |


### Tests for Group class

| Test ID | Method | Test Description |
| --- | --- | --- |
| Group01 | getGroupID() | Check if method is returning the correct group ID |
| Group02 | getMembers() | Check if method is returning the correct list of members of the selected group |
| Group03 | searchMember() | Check if the method returns None if the searched member is not in the group |
| Group04 | searchMember() | Check if method correctly returns the searched member when they are a part of the group |
| Group05 | inviteToGroup() | Check if the method is correctly sending an invite to another member |
| Group06 | inviteToGroup() | Check if the method responds appropriately when the member to be invited doesn't exist or the member ID is invalid |
| Group07 | getGroupHabits() | Check if the method is returning the correct data set for the group's listening habits |
| Group08 | getGroupHabits() | Check if the method returns a meaninful result for insufficient data |
| Group09 | removeMember() | Check that no members are removed if the specified member is not in the group |
| Group10 | removeMember() | When the member specified is in the group, check if the method correctly removes the member from a group |
| Group11| removeMember() | Check that persistent storage info is updated when a member is removed | 
| Group12 | getGroupOwner() | Check if method is returning the correct group owner of the group |
| Group13 | getPlaylist() | Check that nothing is returned when there are no group playlists |
| Group14 | getPlaylist() | Check if method is correctly returning the correct playlist of the group when one exists |
| Group15 | createPlaylist() | Check if the method is correctly creating a playlist object |
| Group16 | createPlaylist() | Check if the newly created playlist is visible to all members of the group |
| Group17 | analyzeGroupHabits() | Check that data on group habits is returned (likely more detail will be added to this test later) |

### Tests for Lyrics class

| Test ID | Method | Test Description |
| --- | --- | --- |
| Lyrics01 | getLyrics() | Check if method is returning the correct lyrics of the selected song |
| Lyrics02 | getLyrics() | Check the method returns None when the song does not have lyrics |
| Lyrics03 | getNumWords() | Check if the method is returning the correct number of words |
| Lyrics04 | getNumChorus() | Check if the method is returning the correct number of chorus |
| Lyrics05 | getNumChorus() | Check the method returns 0 when there is no chorus |
| Lyrics06 | getNumVerse() | Check if method is correctly returning the correct number of verses |
| Lyrics07 | getVariability() | Check if method is returning the correct variability |
| Lyrics08 | analyzeLyrics() | Check that data on lyrics similarity is being returned (likely more detail will be added to this test later) |

### Tests for Genius API class

| Test ID | Method | Test Description |
| --- | --- | --- | 
| Genius01 | search() | Check that the method returns the correct song lyrics back from the Genius API | 
| Genius02 | search() | Check that no lyrics are returned if the song is an instrumental | 
| Genius03 | seearch() | Check that a meaninful message is returned if the given song cannot be found in the Genius API database | 

### Tests for the Spotify API class 

| Test ID | Method | Test Description | 
| --- | --- | --- | 
| Spotify01 | getSongID() | Given a valid song, check this returns the correct song ID | 
| Spotify02 | getSongID() | Given invalid input, check this returns None | 
| Spotify03 | getArtistID() | Given a valid artist, check this returns the correct artist ID | 
| Spotify04 | getArtistID() | Given invalid input, check this returns None |
| Spotify05 | getAlbumID() | Given a valid album, check this returns the correct album ID | 
| Spotify06 | getAlbumID() | Given invalid input, check this returns None | 
| Spotify07 | getUserID() | Check this returns the current Member user ID | 
| Spotify08 | getUserID() | If a Guest, check this returns None | 
| Spotify09 | songAudioFeatures() | Check this returns a json formatted list of audio features for a given song ID | 
| Spotify10 | songAudioAnalysis() | Check this returns a json formatted list of audio analysis results for a given song ID | 


# notes as I'm doing this: 
- shouldn't the linkAccount feature be a part of the guest class, not the member class?  
- I feel like we should have a more explicit link between playlists/songs and the Spotify API class
- Same thing for Member





# Quality Assurance Strategies

1. At least three group members must review and approve merge requests.
2. Before initiating a merge request, the full automated unit and integration test suite must be run. Additionally, at least some manual integration testing should be run, and if significant changes have been made, or important modules have been changed, manual integration tests must be run. 
3. A linter must be used to ensure all code is conforming to the code convention standard. 
4. The chosen linter must be the same across all group members.
5. The version of Python must be the same across all group members, and module versions must also be the same. 
6. End-to-end testing must be run at least once a week. 
7. All group members must report at least twice a week on progress, as well as any blockers/ issues they are facing so we may address these issues as a group. 


# Test Plan 

Overview: We will be using Pytest for all of our unit tests, as well as the integration tests that don't also involve testing the GUI. For examples and instructions on how to run Pytest, see the testing folder in our repository and read the README.md file for instructions on how to run the test suite. The end-to-end tests will all be run manually, and so will the integration tests that involve the GUI. Note that the following plan includes tests we expect for the most important features, as well as the current expected structure of our classes/ methods. It is highly likely that some things may change once we start to code, and therefore some of these tests may be edited, deleted, and new tests may be added. 

Tests will be run in the following order: Unit, Automated Integration, Manual Integration, Manual End-To-End

##  End-to-end Tests

The end-to-end tests must be run manually, as they must test that all parts of our system are working as expected (including the GUI). The following is a list of the most important features and interactions the user would have with our app, which should inform how we conduct the end-to-end tests: 

1. User must open the app and view the Home page
2. User must be able to close the app
3. User must be able to click the Link to Spotify button
4. User must be able to click the create playlist button
5. User must be able to click the compare songs button
6. User must be able to click the get song info button
7. User must be able to enter songs to search
8. User must be able to set specific filters
9. User must be able to add/ remove songs from their working search list
10. User must be able to create a similarity playlist
11. User must be able to save the playlist they create locally
12. User must be able to get song stats on the playlist they create
13. The system must generate a meaninful song comparison page
14. The system must generate meaninful information about a single song
15. User must be able to link their Spotify account
16. Once an account is linked, the link account button must become the Member menu
17. Members must be able to click on each button within the Member menu
18. Members must be able to unlink their Spotify account 
19. Members must be able to return to the Home pages
20. Members must be able to see their last created playlist
21. Members must be able to edit their last created playlist
22. Members must be able to get song similarity results for their last created playlist
23. Members must be able to save their last created playlist to Spotify
24. Members must be able to view all their existing Spotify playlists
25. Members must be able to create a new playlist based on their existing playlists
26. Members must be able to select filters when creating their new playlists
27. Members must be able to get song similarity results for their existing Spotify playlists
28. Members must be able to get song info for each song in their existing Spotify playlists
29. Members must be able to get information on their listening habits
30. Members must be able to create a new Group (create name, add members) 
31. Members must be able to view a list of the existing Groups they belong to
32. Members must be able to edit the Group if they are the Group owner (e.g. change name, add or remove members) 
33. Members must be able to leave the Group if they are not the Group owner
34. Members must be able to delete the Group if they are the Group owner 
35. Members must be able to get their Spotify Account ID to share with friends
36. Members must be able to view Group playlists
37. Members must be able to create new Group playlists based on the Group members' existing Spotify playlists
38. Members must be able to edit Group playlists
39. Members must be able to save Group playlists
40. Members must be able to get statistics on the Group's listening habits
41. Members must be able to log out
42. Once logged out, the Member menu must go back to the link account button

Note that some of these features may require multiple steps. If this is the case, then each of these substeps should also be explored during testing. 

At some point before the final product is released, we must run through all of the above steps in as many configurations as possible (different orders each time!). Also note that once the User has logged in as a Member, test 19 implies that we must re-run tests 1-15, but as a logged in Member, as they should all still work.

Because these tests must be done manually, we will not run through the full list upon every merge request. However, after significant changes to a class has been made, all the relevant steps from the above list should be run (in multiple orders) to test that the class is working as expected within the system.

For example, after making significant changes to the Guest class, tests 1-15 should be run.

For the Member class, at least tests 15-29, 41, and 42 should be run, but if time all tests could be run. 

For the Group class, tests 30-40 should be run. 

For details on what the expected result for each test should be, consult the more granular integration and unit tests below, as well as the [storyboards](../Design/Storyboards). 

## Integration Tests

Our integration tests will test how multiple classes function together. In some cases, this includes tests that were previously mocked out in our unit testing, since some methods required function calls to other classes. As part of our integration tests, we will run the same tests again but without mocks.

These simple integration tests are listed in the following tables: 

### Query + Spotify API and Genius API 

| Test ID | Method | Description |
| --- | --- | --- |
| IntQuery08 | searchQuery() | Run searchQuery, which should call the getSongID() and search() methods from the Spotify and Genius API classes respectively. Should have the same expected result as the unit test for  Query08 |
| IntQuery09 | searchQuery() | Same as Query09, but without mocks for getSongID() and search() | 

### Playlist + Spotify API 

| Test ID | Method | Description | 
| --- | --- | --- | 
| IntPlaylist01 | getSongs() | If the selected playlist is a Member's Spotify playlist, actually call the appropriate methods from the Spotify API class to get the list of songs back, and run as in the Playlist01 test |
| IntPlaylist02 | getSongs() | Same as Playlist02, but actually calling the methods from the Spotify API class | 
| IntPlaylist12 | getSongFeatures() | Same as Playlist12, but actually call songAudioFeatures()/songAudioAnalysis() from the Spotify API on each song in the playlist | 
| IntPlaylist13 | getSongSimilarity() | Same as Playlist13, but actually call songAudioFeatures()/songAudioAnalysis() from the Spotify API class | 
| IntPlaylist14 | getSongSimilarity() | Same as Playlist14, but actually call songAudioFeatures()/songAudioAnalysis() from the Spotify API class |

### Song + SongDetails 

| Test ID | Method | Description | 
| --- | --- | --- | 
| IntSong02 | getSongDetails() | Same as Song02, but actually call any of the necessary methods from the SongDetails class | 

### SongDetails + Spotify API

| Test ID | Method | Test Description |
| --- | --- | --- |
| IntSongDetails01 | getDuration() | Same as SongDetails01, but actually call songAudioFeatures() from the Spotify API class |
| IntSongDetails02 | getKey() | Same as SongDetails02, but actually call songAudioFeatures() from the Spotify API class  |
| IntSongDetails03 | getTempo() | Same as SongDetails03, but actually call songAudioFeatures() from the Spotify API class |
| IntSongDetails04 | getSongID() | Same as SongDetails04, but actually call songAudioFeatures() from the Spotify API class |

### Album + Spotify API

| Test ID | Method | Test Description |
| --- | --- | --- |
| IntAlbum01 | getAlbumID() | Same as Album01, but actually call getAlbumID from the Spotify API class |
| IntAlbum02 | getAlbumName() | Same as Album02, but actually call getAlbumID from the Spotify API class |

### Artist + Spotify API 

| Test ID | Method | Test Description |
| --- | --- | --- |
| IntArtist01 | getArtistID() | Same as Artist01, but actually call getArtistID from the Spotify API class |
| IntArtist02 | getArtistName() | Same as Artist02, but actually call getArtistID from the Spotify API class |

### Member + Spotify API

| Test ID | Method | Test Description | 
| --- | --- | --- | 
| IntMember02 | getAccountID() | Same as Member02, but actually call getUserID() from the Spotify API class |
| IntMember04 | getPlaylist() | Same as Member04, but actually call getUserPlaylist() from the Spotify API class |
| IntMember05 | getPlaylist() | Same as Member05, but actually call getUserPlaylist() from the Spotify API class |
| IntMember06 | getListeningHabits() | Same as Member06, but actually call the relevant methods from the Spotify API class |
| IntMember07 | getListeningHabits() | Same as Member07, but actually call the relevant methods from the Spotify API class |

### Group + Spotify API

| Test ID | Method | Description | 
| --- | --- | --- | 
| IntGroup07 | getGroupHabits() | Same as Group07, but actually call the relevant methods from the Spotify API class |
| IntGroup08 | getGroupHabits() | Same as Group08, but actually call the relevant methods from the Spotify API class |
| IntGroup17 | analyzeGroupHabits() | Same as Group 17, but actually call the relevant methods from the Spotify API class |

### Lyrics + Genius API 

| Test ID | Method | Description |
| --- | --- | --- |
| IntLyrics01 | getLyrics() | Same as Lyrics01, but actually call search() from the Genius API |
| IntLyrics02 | getLyrics() | Same as Lyrics02, but actually call search() from the Genius API |

We will also need integration tests for more complicated methods/ actions, i.e. for methods that require multiple different classes to work or for actions that would require the user to interact with multiple different classes. 

The following is a list of these more complicated integration tests that we expect to run: 

**TestID: Int01**  
- Description: Test the createPlaylist() method in the Member class, that it effectively collects songs from existing Spotify playlists, that the user can select filters via the Query class, and that the Spotify API class will return a new playlist. 
- Steps: Run the createPlaylist() method, specifying a specific existing Member playlist, as well as specific filters. This test should be repeated with different playlists/ filters. 
- Expected result(s): A new playlist should be created. Check that this new playlist does not contain any songs from the Member's existing Spotify library

**TestID: Int02**  
- Description: Test the createPlaylist() method in the Group class, that it effectively collects songs from existing Spotify group member's playlists, that the user can select filters via the Query class, and that the Spotify API class will return a new playlist. 
- Steps: Create a group and populate it with a few example members. Then run the createPlaylist() method, specifying specific existing Member playlists to base the new playlist on, as well as specific filters. This test should be repeated with different playlists/ filters.  
- Expected result(s): A new playlist should be created. Check that this new playlist does not contain any songs from the any of the members' existing Spotify libraries. 

**TestID: Int03**
- Description: Test the linkAccount() method in the user class. Specifically, that it communicates effectively with the Spotify API class and calls the setUserType() method from the User class to update whether the user is now considered a Guest or Member. 
- Steps: Test two versions: First, start with the User type as a Guest, and then call linkAccount(). Alternatively, start as a Member and then call linkAccount(). 
- Expected result(s): In the first case, the user should be taken to an authentication page, and the User class type should be updated to Member. In the second case, the User class type should be updated to Guest. 

**TestID: Int 04**
- Description: Test that the Member and Group classes behave nicely together. Specifically, create a new group and check that it has been added via getGroupList(). Then edit the group, and check that the changes have been saved via getGroupList(). 
- Steps: Run createGroup(), getGroupList(), editGroupName(), and finally getGroupList() again. This test should also be repeated with editing Group Members via inviteToGroup() and removeMember().  
- Expected result(s): After getGroupList() is called, the new group should be added to the list. After it is called a second time, the relevant changes from editing the group should appear. 

**TestID: Int 05**
- Description: Test that the Playlist and Song classes behave nicely together. Specifically, check that for each song in a playlist the Song, SongDetails, Album, and Artist class return appropriate information, and that everything still works once a song has been deleted. 
- Steps: Given an instance of the Playlist class, run getSongs(), and for each song run getSongName() and getSongDetails(), as well as getArtistName(), getAlbumName(), etc. Then use removeSong() to remove one of the songs, and repeat. This test could also be expanded to include methods from the Lyrics class. 
- Expected result(s): Each method should return appropriate data for each song in the playlist, and after a song has been removed, they should all still work as expected. 

Finally, we also need to test the integration between our GUI and methods. These tests will be run manually after all the unit tests and coded integration tests have been run and have passed, as at this point we're really just checking that the GUI communicates with the rest of the code properly.

The following is a list of the manual integration tests that we expect to run: 

**TestID: Gui01**
- Description: Test that all the buttons on the home page work. 
- Steps: Click on each button on the home page. Ensure that each is responsive, and if it should call a backend function, that that function is indeed called and produces the expected output.
- Expected result(s): Consult the [storyboards](../Design/Storyboards) page for what the visual results should be. If something was supposed to be saved to persistent storage or as a local file, check that it has indeed been saved. 

**TestID: Gui02**
- Description: Test how the GUI behaves when logging in/out of a Spotify account. 
- Steps: Log in to Spotify. Ensure that the menu is updated to include Member functionality, and that the user can actually interact with and use these features without error. Check that the user can also still interact with the Guest pages. Log out, and check that the Member functionality is no longer accessible. 
- Expected results(s): Pages should be updated to reflect User type. Ensure that the methods work as expected once the login/ logout process has occurred. 

**TestID: Gui03**
- Description: Test that all the buttons on the Member pages work. 
- Steps: Click on each button on the Member pages, and ensure they are responsive and that the methods that may be called work as expected.
- Expected result(s): Consult the [storyboards](../Design/Storyboards). Check that if persistent storage was supposed to be updated, that it actually was updated. 

**TestID: Gui04**
- Description: Test that all the buttons on the Groups pages work.
- Steps: Click on each button on the Groups pages, and ensure they are responsive and that the methods they call work as expected. 
- Expected result(s): As before, consult the [storyboards](../Design/Storyboards), and check storage. 

## Unit Tests

Ideally we should have at least one unit test for every method in every class, though more complicated/ important methods might require multiple unit tests. The following tables (organized by class) outline the expected unit tests that should be run for each method. This is based upon our domain model classes and methods (see [the full model](../Design/Domain-Model) for more detail). 

Also, note that some of the methods tested here may call functions from other classes in order to run. For a strict unit test approach, these methods from other classes should be mocked out. During our integration tests however, mocks will not be used. See the table of integration tests above to reference which of the unit tests here require mocks. 

### Tests for the User class

| Test ID | Method            | Test Description | 
| ------- | ----------------- | ---------------- | 
| User01  | setUserType() | Check if the method updates User type to "Member" when the user links their Spotify account |
| User02  | setUserType() | Check if the method updates User type to "Guest" when the user unlinks their Spotify account | 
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
| Query04 | setFilters() | Check if the filter list is updated correctly when one filter is selected |
| Query05 | setFilters() | Check if the filter list is updated correctly when multiple filters are selected |
| Query06 | setFilters() | Check if the filter list is updated correctly when one filter is deselected | 
| Query07 | setFilters() | Check if the filter list is updated correctly when multiple filters are deselcted |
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
| Genius03 | search() | Check that a meaninful message is returned if the given song cannot be found in the Genius API database | 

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
| Spotify11 | getUserPlaylists() | Check this returns a list of all the Member's Spotify playlists | 
| Spotify12 | getUserPlaylists() | Check this returns None when the Member has no playlists | 
| Spotify13 | addUserPlaylist() | Test this actually added the given playlist to the Member's Spotify account | 


# notes as I'm doing this: 
- shouldn't the linkAccount feature be a part of the guest class, not the member class?  
- I feel like we should have a more explicit link between playlists/songs and the Spotify API class
- Same thing for Member
- change hasSpotifyAccount to setUserType() because that's a more clear name
- we also need to add more to the Spotify API class, like getUserPlaylists(), addUserPlaylist(), and probably login()
- I don't think we need the verifyLink() method
- The Guest class needs a createPlaylist() method. Or else the User class needs it, and both Member and Guest can inherit from it



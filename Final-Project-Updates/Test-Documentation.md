# Test Plan 

Overview: We used Pytest for all of our unit tests, as well as the integration tests that don't also involve testing the GUI. For examples and instructions on how to run Pytest, see the testing folder in our repository and read the README.md file for instructions on how to run the test suite. The end-to-end tests were all run manually, as were the integration tests that involve the GUI. 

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

## Automated Integration Tests and Unit Tests 

Initially we had planned to mock out API calls as well as calls to methods from other classes. However, due to time constraints we decided to not use any mocks, and therefore some tests only have integration tests. All of our automated tests can be found in the unit_test.py file under our testing folder. 

The following is a list of all the automated tests for our app: 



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
| Query03 | update_filter_list() | Check that the filter list is not updated when no filters are selected |
| Query04 | update_filter_list() | Check if the filter list is updated correctly when one filter is selected |
| Query05 | update_filter_list() | Check if the filter list is updated correctly when multiple filters are selected |
| Query06 | update_filter_list() | Check if the filter list is updated correctly when one filter is deselected | 
| Query07 | update_filter_list() | Check if the filter list is updated correctly when multiple filters are deselcted |
| Query08 | search_single_song() | Check if the search returns expected results given valid input |
| Query09 | search_single_song() | Check if the search fails or returns an appropriate error message for invalid input |
| Query10 | get_song_info() | Tests that the query returns song info for the specified filters in the filter list | 
| Query11 | get_similarity_score() | Tests that the method returns a similarity score between 0 and 1 for different numbers of filters | 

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
| SongDetails01 - SongDetails013| checks attributes directly | Checks that the song details object stores all the expected values correctly. Each test id would correspond to each individual attribute we store, but basically it's all the same test | 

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
| Spotify03 | get_artist() | Given a valid artist id, check this returns the correct artist object| 
| Spotify05 | get_album() | Given a valid album id, check this returns the correct album object |  
| Spotify07 | get_user_id() | Check this returns the current Member user ID | 
| Spotify08 | get_user_id() | If a Guest, check this returns None | 
| Spotify11 | get_member_playlists() | Check this returns a list of all the Member's Spotify playlists | 
| Spotify13 | add_member_playlist() | Test this actually added the given playlist to the Member's Spotify account | 
| Spotify14 | link_spotify_account() | Tests that we can get back spotify credentials when a user tries to link their account | 
| Spotify15 | search_songs() | Tests that the method returns an empty list for the found songs when Spotify couldn't find any results. Has some subtests for when the user has linked their account or not | 
| Spotify16 | search_songs() | Tests that the method returns a non-empty list of songs when Spotify should have been able to find the songs. Also has some subtests for logged in/ not logged in users | 
| Spotify18 | get_recently_played_songs() | Tests that the method returns a list of recently played songs as song objects | 
| Spotify19 | get_top_songs() | Tests that the method returns a list of top songs as song objects | 
| Spotify20 | refresh_auth_token() | Tests that the authorization still works correctly after the auth token has been refreshed | 
| Spotify21 | get_top_artists() | Since our testing account was too new to have a list of top artists, this tests that it returns an empty list when no artists are found. Manual tests were done for other accounts to make sure it works when there are top artists |
| Spotify22 | get_song_genres() | Tests that song genres are returned back as a list of strings, and that the results are reasonable | 


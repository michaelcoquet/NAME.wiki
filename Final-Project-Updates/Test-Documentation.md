# Test Plan 

Overview: We used Pytest for all of our unit tests, as well as the integration tests that don't also involve testing the GUI. For examples and instructions on how to run Pytest, see the testing folder in our repository and read the README.md file for instructions on how to run the test suite. The end-to-end tests were all run manually, as were the integration tests that involve the GUI. 

##  End-to-end Tests

During our end-to-end tests, all of these features were checked to ensure that things behaved as expected:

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
13. The system must generate a meaningful song comparison page
14. The system must generate meaningful information about a single song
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

### Tests for the User class

| Test ID | Method            | Test Description | 
| ------- | ----------------- | ---------------- | 
| User01  | setUserType() | Check if the method updates User type to "Member" when the user links their Spotify account |
| User02  | setUserType() | Check if the method updates User type to "Guest" when the user unlinks their Spotify account | 
| User03  | isGuest() | Check if the method returns True when the user is not logged in to Spotify | 
| User04  | isGuest() | Check if the method returns False when the user is logged in to Spotify | 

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
| Playlist01 | checks attributes directly | Check if a list of songs can be retrieved from the selected playlist |
| Playlist02 | checks attributes directly | Check if the correct number of songs can be retrieved based on the size of the playlist |
| Playlist03 | update_playlist_name() | Check if the method is correctly updating the name of the playlist |
| Playlist04 | update_playlist_name() | Check if the method responds appropriately when the new name for the playlist contains legal values |
| Playlist06 | add_song() | Check if method is correctly adding the song to the playlist |
| Playlist08 | add_song() | Check if the size of the playlist is updated upon adding a new song |
| Playlist09 | remove_song() | Check if the song is correctly removed from the playlist |
| Playlist11 | remove_song() | Check if the size of the playlist is being updated upon removing a song |
| Playlist12 | get_song_features() | Check if the method is returning the correct set of data for each song in the playlist |

### Tests for Song class

| Test ID | Method | Test Description |
| --- | --- | --- |
| Song01 | checks attributes directly | Check if method is correctly returning the correct song name |

### Tests for SongDetails class

| Test ID | Method | Test Description |
| --- | --- | --- |
| SongDetails01 - SongDetails013| checks attributes directly | Checks that the song details object stores all the expected values correctly. Each test id would correspond to each individual attribute we store, but basically it's all the same test | 

### Tests for Album class

| Test ID | Method | Test Description |
| --- | --- | --- |
| Album01 | checks attributes directly | Check if method is returning the correct album ID |
| Album02 | checks attributes directly | Check if method is returning the correct album name |

### Tests for Artist class

| Test ID | Method | Test Description |
| --- | --- | --- |
| Artist01 | checks attributes directly | Check if method is returning the correct artist ID |
| Artist02 | checks attributes directly | Check if method is returning the correct artist name |

### Tests for Lyrics class

| Test ID | Method | Test Description |
| --- | --- | --- |
| Lyrics01 | get_lyrics() | Check if method is returning the correct lyrics of the selected song |
| Lyrics02 | get_lyrics() | Check the method returns None when the song does not have lyrics |
| Lyrics03 | get_num_words() | Check if the method is returning the correct number of words |
| Lyrics04 | get_num_chorus() | Check if the method is returning the correct number of chorus |
| Lyrics05 | get_num_chorus() | Check the method returns 0 when there is no chorus |
| Lyrics06 | get_num_verse() | Check if method is correctly returning the correct number of verses |
| Lyrics07 | get_variability() | Check if method is returning the correct variability |

### Tests for Genius API class

| Test ID | Method | Test Description |
| --- | --- | --- | 
| Genius01 | search_for_lyrics() | Check that the method returns the correct song lyrics back from the Genius API | 
| Genius02 | search_for_lyrics() | Check that no lyrics are returned if the song is an instrumental | 
| Genius03 | search_for_lyrics() | Check that a meaninful message is returned if the given song cannot be found in the Genius API database | 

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

There were some tests that we had initially planned to automate (e.g. song similarity stuff) but we ended up just doing manual and integration tests for these instead, since it was a lot easier to just see the results for different Spotify accounts and examples. The following is a list of the manual tests we ran: 

**TestID: Int01**  
- Description: Test creating a playlist from the Member home page, that it effectively collects songs from existing Spotify playlists, that the user can select filters via the Query class, and that the Spotify API class will return a new playlist. 
- Steps: Log in and go to the Member home page on the gui. Then go to the member playlists page, and specify a specific existing Member playlist, as well as specific filters. Press the create similar playlist button. This test should be repeated with different playlists/ filters. 
- Expected result(s): A new playlist should be created and displayed. 

**TestID: Int02**  
- Description: Test creating a new playlist in the Group class, that it effectively collects songs from existing Spotify group member's playlists, that the user can select filters via the Query class, and that the Spotify API class will return a new playlist. 
- Steps: Create a group and populate it with a few example members. Select a Member's playlist to base the new playlist on, as well as specific filters. This test should be repeated with different playlists/ filters.  
- Expected result(s): A new playlist should be created. 

**TestID: Int03**
- Description: Test the linkAccount() method in the user class. Specifically, that it communicates effectively with the Spotify API class and updates whether the user is now considered a Guest or Member. 
- Steps: From the GUI, test logging in and logging out. Try this when the account has not yet been authorized, when the account has been authorized, try cancelling the process from within the browser popup, etc.
- Expected result(s): When login is successful, the member menu should replace the login button. 

**TestID: Int04**
- Description: Test that the Member and Group classes behave nicely together. Specifically, create a new group and check that it has been added to the database. Then edit the group, and check that the changes have been saved. 
- Steps: From the GUI, login and create a new group. Populate the group with some examples, check mongodb for results, and then edit members and again check the changes were saved. 
- Expected result(s): The new group should be added to the database. After it is called a second time, the relevant changes from editing the group should appear.

**TestID: Int05**
- Description: Test that the song similarity and GUI work together. In particular, that a similar song playlist is created and contains reasonable songs, and that it all gets displayed to the GUI correctly.
- Steps: From the GUI Home page, add some songs and press the similar songs button. 
- Expected result(s): A list of reasonable songs should be returned in the same window. 

**TestID: Int06**
- Description: Test that the group functionality all works correctly and is displayed properly in the GUI. This includes ensuring that new groups can be added, that playlists can be collected for group members, and that similar playlists can be generated for these. 
- Steps: From the GUI, log in and then navigate to the groups page. Create a new group or click on an existing one, and try out adding new members and collecting their playlist info to create new playlists. 
- Expected result(s): Group features should correctly be accessed and displayed.

**TestID: Int07**
- Description: Test that the persistent storage works correctly with the rest of the app. Basically, that group info is saved here correctly, as well as Member ids, etc.
- Steps: Manually try using our app with different Spotify accounts, create groups, etc. and ensure that our database gets updated with the new info appropriately
- Expected result(s): The database contains all the new info when a Member logs in or updates their groups from our app.

The following is a list of planned manual tests that we ran:  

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



# User Documentation

### As-Built Product Description

**NAME (Nearly Analogous Music Engine)** is a piece of software to compare and discover new songs using the Spotify API. **NAME** helps the user find other similar songs to the ones they are interested in, as well as detailed info about their favorite songs. We feel that Spotify's current "radio" system is sorely lacking, and wanted to provide a better way to find lists of songs which are similar in various aspects (key, tempo, valence, energy, etc.) and provide the user with a more in-depth way to unearth new tunes. Our project is accessible to anyone who is interested in learning more about their musical taste and the qualities of the songs they are interested in, whether or not they have a Spotify account already. Therefore, our project is targeted towards anyone who wants a more transparent way to explore and discover new music.

**NAME** provides users with a platform to learn more about the songs they like, and have precise control over how they can discover new songs. With an easy to use GUI and an understandable feature set, users can quickly start exploring their musical taste. The driving force behind **NAME** is its commitment to user-driven control: Spotify's current song recommendation system provides users with no insight into how the music they are interested in is related to the songs Spotify recommends. From our app, users can search for new similar song lists by selecting specific filters (tempo, key, energy), and they can visualize the results and compare how similar the new songs are with our compare songs feature. Users can also search for more detailed information about particular songs they are interested in, and can get back song lyrics from the Genius API as well. 

Users don't need to have a Spotify account to use these features, but if they want, they can link an existing Spotify account through our app, which provides even more ways to learn about their musical taste. Once an account has been linked, users can retrieve information about their existing Spotify playlists (such as detailed song information for each song and an overall similarity score), as well as learn about their listening habits on Spotify, including their most recently played tracks, top tracks, top artists, and top five genres. Users can also generate new similar playlists from existing Spotify playlists, and save the new playlists they create to their Spotify account. 

Users who have logged into Spotify through our app also have the option to create groups and add their friends (assuming their friends have also allowed our app access to their Spotify accounts). In these groups, users can add new playlists that can be accessed by all group members, thus providing a way to build and share playlists together.  

### Usage Instructions

To start our program, run the name.py file from the command line. This will open up the GUI to the home page: 

![HomePageScreenshot](uploads/99d30d5e8debb3623cba81c1de2b8954/HomePageScreenshot.png)

From here, you can navigate to any of the other guest features via the top row of buttons. N.A.M.E. will also go back to the home page, which is especially useful when on the Member pages. On this home page, you can add songs to create a similarity playlist: 

![SelectSongScreenshot](uploads/b1fb9460ba6a3250c22d9132614e4531/SelectSongScreenshot.png)

Select the desired song from Spotify to proceed. If no song matches, just select one anyway and then use the remove or remove all button to delete it and search again. At this point, you can press the find similar songs button to get back a new list of similar songs. 

The compare songs page follows a similar format: 

![CompareSongsScreenshot](uploads/5b307ae9c1d9a6a33da87d07068c9486/CompareSongsScreenshot.png)

Enter at least two songs, and click the get stats button to go to this page that displays the similarity score and song stats for the entered songs: 

![CompareSongsResultScreenshot](uploads/235a575fb5d5150014207395b1baedaf/CompareSongsResultScreenshot.png)

To leave this screen, either press start over or N.A.M.E. to return to the create playlist home screen. 

For the get song info page, again enter a song in the search bar and select one of the songs that appears in the popup: 

![GetSongInfoScreenshot](uploads/b389da9e65c17a6904f8cead4b7ca7a2/GetSongInfoScreenshot.png)

After selecting a song, the following page will be displayed: 

![GetSongInfoResultsScreenshot](uploads/d80d0549ef03c67907a87947beaf881f/GetSongInfoResultsScreenshot.png)

Either press the start over button to clear the search and return to the previous page, or simply use the search bar to type in a new song to get its song info. 

To link a Spotify account, click on the login button. Once the account has been linked, the button will change to the My Account menu: 

![MemberMenuScreenshot](uploads/64089097fd0c00d87d8fd1f803869268/MemberMenuScreenshot.png)

From here, you can navigate to the member home page or the group pages, as well as get your sharable account id to share with others so they can add you to groups. 

![MemberHomeScreenshot](uploads/6b89fe8b9cdda9cfb0d06c74e8e585c7/MemberHomeScreenshot.png)

This is the member home page. From here you can see any songs searched for or playlists created from the guest pages initially, unless you have already created a new playlist from your Spotify playlists. By selecting one of the existing songs and clicking get song info, song information can also be returned from this page. Playlists generated to this page can also be saved directly to spotify. Any existing playlist can be edited by clicking the edit button, which will take you to this screen: 

![MemberEditPlaylistScreenshot](uploads/6b9379d7ec6c965fae1a6a9b40fdedd2/MemberEditPlaylistScreenshot.png)

From here a similar playlist can be generated, and songs can be added or removed. 

Similar songs can also be generated from existing Spotify playlists. To do that, from the Member home page navigate to all playlists: 

![AllPlaylistsScreenshot](uploads/f48ad87beca82c37bff8b6dd52dccc07/AllPlaylistsScreenshot.png)

Select one of the playlists (it will highlight in blue) and then similar songs can be generated via the find similar songs to this playlist button. Alternatively, you can get song details and playlist similarity by clicking the playlist similarity analysis button. 

To save a created playlist to Spotify, on the Member home page click save to Spotify, and the following page will pop up: 

![SaveToSpotifyScreenshot](uploads/89d79009d88e20e85147d9d46fc655b2/SaveToSpotifyScreenshot.png)

Here you can name the playlist and save it to your Spotify account. 

Finally, when logged in you can access the Groups:

![GroupMenu](uploads/787ddc58689308f15733e999b4e9b5c8/GroupMenu.png)

Existing groups may be selected, or a new group may be created. After clicking create group, the following page will be displayed where you can add members via their Spotify id's and change the name of the group.

![CreateGroupScreenshot](uploads/cb80fd2fea179aad9046c76468cb289c/CreateGroupScreenshot.png)

After the group has been created, you will be taken to that group's home page: 

![SelectedGroupScreenshot](uploads/3ed44aa67fc69723ed2f372362681896/SelectedGroupScreenshot.png)

To edit the existing playlist, click edit playlist. To edit the group details, click edit group (from here members can be added or removed, and the group name changed). To view all the existing playlists for the group, click on working playlist. Finally, to create a new playlist click on new playlist. This can then optionally be saved to the group playlists via the save to group button on the group home page. 


### As-Built Requirements

We met nearly all of our must have requirements, except for the following minor changes: 

- We got rid of the must have requirement to display information hierarchically (e.g. if they selected the tempo filter, sort through all the songs they entered and then organize how the songs are displayed based on their tempo). We didn't feel like this was actually a very useful feature, and probably would be more confusing then beneficial. 
- Similarly, we did not implement any song reductions before hand in the similar song search (e.g. if the user selected tempo as the filter, first narrow down the songs in the list that have a similar tempo and then search only based on those songs). Again, we felt like this feature wasn't very beneficial and somewhat deceptive, since then not all of the entered songs would technically count in the similarity search. 
- We decided to only allow similar song searches from existing Spotify playlists, not frequently played songs. This was simply due to time constraints, and could theoretically be implemented in the future
- Our goal of songs returned under 2 minutes was almost met: in some cases this is true, but it is not guaranteed. However, we did add threading so that the user could do other things in our app while they wait for the similar song playlist to be returned
- In terms of security, we didn't do anything in our system to add to the existing security features of Spotify and MongoDB. So to some extent things are still reasonably secure, but probably could be more secure. 

We also partially added the following should have requirements: 
- Partially implemented the friends/ group mode (groups can be created and edited and friends can share playlists they build over the groups, but no information about the groups' listening habits are displayed) 

We did not add any could have requirements, but we did end up adding a few things not originally specified: 
- In the song info display, also display the song's lyrics
- In the Member listening habits display, also display the top five genres for their top songs 
- In the similarity search, if genres can be found for the entered songs, take these into consideration so the search results are more relevant

# Programmer Documentation

### Compilation Instructions

For instructions on how to build and run our app, see the [README](https://git.cs.usask.ca/CMPT370-01-2020/group5/-/blob/master/README.md)

We used the following third party libraries: 

- [spotipy](https://spotipy.readthedocs.io/en/2.16.1/) version 2.16.1. This was used to access the [Spotify Web API](https://developer.spotify.com/documentation/web-api/). 
- [lyricsgenius](https://pypi.org/project/lyricsgenius/) version 2.0.2. This was used to access the [Genius API](https://docs.genius.com/). 
- [numpy](https://numpy.org/) version 1.19.3. This was used to help with our similarity score calculations.
- [pymongo](https://pymongo.readthedocs.io/en/stable/) version 3.11.2. This was used so we could set up a database with [MongoDB](https://www.mongodb.com/)
- [dnspython](https://www.dnspython.org/) version 2.0.0. This module was required to use pymongo. 

### Testing Documentation and Instructions

For instructions on running our automated tests, see [our testing README](https://git.cs.usask.ca/CMPT370-01-2020/group5/-/blob/master/name/testing/README.md)

For the automated tests, we ensured the following classes were completely or nearly completely tested: 
- SpotifyAPIManager
- GeniusAPIManager
- Lyrics
- Query
- Song
- Album
- Artist
- Playlist
- SongDetails

We felt that these classes were both essential to our app's functionality as well as fairly easy to test in an automated test suite, which is why we focused on including these tests.

For the classes not tested automatically, we ran manual tests through the GUI to ensure we didn't have any errors or unreasonable results returned. In some cases, this was simply easier than trying to set up automated tests (for example, for the SongSimilarity and CheckingSongSimilarity classes, it was much easier to test things within the GUI since we could easily type in songs we knew and decide if the output displayed was reasonable). Additionally, it was easier to use the MongoDB interface to view our database and ensure that our storage was working as expected. However, in some cases it was more due to time constraints: for example, the Group class likely could and should be added to our automatic test suite eventually. This would be easy enough to do, as it would be simply a matter of adding a few more functions to the unit_test.py file. We also would have liked to have more strict unit testing via mocks, but after briefly looking into it we decided that it would take too much time to figure out and set up. It should be easy enough to add that testing in the future, since this was really just a time constraint. Another thing that would be useful to set up in the future would be some kind of automated tests for the GUI (clicking random buttons in random orders for example). Likely there is a Python module out there that could be used to accomplish this, but again we simply didn't have the time to look for one and try to set it up. We also didn't necessarily test every possible interaction with our system. For example, we all use Windows and couldn't test how our program behaved on other operating systems. Likewise, we don't know how our program would handle all edge cases: Spotify accounts that are too new to have any recent songs for example, or accounts with no created playlists. Additionally, we did not test the behaviour of the similarity search from huge playlists (100 or more songs). We would likely need to create more testing accounts to fully test these edge cases, which was something we just didn't have time for: instead, we focused on testing the most relevant and standard user interactions and Spotify account types to ensure that those all worked as expected. 

The only third-party library we used for testing was [pytest](https://docs.pytest.org/en/stable/). Specifically, we used version 6.1.2. 

We did deviate slightly from our original test plan as we added/ changed some of the original methods. For an updated test document that outlines exactly how we tested our system, see our [test documentation](../Final-Project-Updates/Test-Documentation) page. 

### As-Built-Design

#### Changes from Milestone 2

Changes to the original Milestone 2 deliverables are discussed and shown on their respective pages linked below.

[Updated System Architecture Details and Component Diagrams](../Final-Project-Updates/Updated-System-Architecture-Details)

[Updated Domain Model](../Final-Project-Updates/Updated-Domain-Model)

[Updated Sequence Diagrams](../Final-Project-Updates/Updated-Interaction-Diagrams)

[Updated Persistent Storage Details](../Final-Project-Updates/Updated-Persistent-Storage-Details)

[Updated Storyboards](../Final-Project-Updates/Updated-Storyboards)

### Known Bugs, Incomplete Features, and Workarounds

bug reports:

- depending where the cursor is when you click the search button for a song search it can open in unreachable spots

  - workaround: do calculations when you open the popup to make sure it wont be hidden of screen

- you can click the login button while logging in and basically log in twice

  - workaround: disable the login button until the login thread returns

- the popup windows seem to popup in strangely random spots on screen

  - workaround: use the same mechanism to make the popups open on the curson unless your close to the 
edge of the screen 

- the logout button doesnt log you out on spotify.com if you wanted to switch accounts you'd have to go to 
spotify.com and click sign out

  - workaround: unknown, there must be some way to do this in the spotify API but we were unable to 
find the solution

- if you push the menu button and keep it open while logging it you'll get blank menu items

  - workaround: same as second known issue

- you can delete the owner of the group

  - workaround: this will require refactoring persistent_storage.py to store the members better

- the managing of the groups is very primitive and untested and very likely doesnt track the members 
properly

  - workaround: same as previous

- You need to close the app and reopen it to have a newly created group show up in the group home page

  - workaround: unknown, the group must be added to both the list of users group and dropdown items 
after creating but it seems to be very difficult to find where this happens

- The working playlist option no longer shows up in the playlist select dropdown on a group home page this was needed to save new playlists to a group entry in mongodb

  - workaround: figure out how to properly use tkinter optionmenu widgets

- The edit group page will save a new entry to the database when save instead of overwritting the old 
entry which will make unnecessary entries in our database

  - workaround: again with a refactor/redesign of the persistent_storage.py class would solve these 
issues. Basically do a check in mongodb for the given group, return that group replace the data and 
overwrite that entry in mongodb

- pushing the remove/remove all button wont actually remove them from the group member list in the 
database see previous known issue

  - workaround: this is the exact same problem as above just manifested differently the 
persistent_storage was decided to use mongodb in the last couple days before due date so another week 
would have had this section polished

- the done button on the edit group playlist page returns to the previous page as normal until a similar 
song search is completed then it wont return to the previous page anymore

  - workaround: this is a strange bug that has been very difficult to track down

- occasional 404 printouts which dont actually break the search

  - workaround: does this really need a workaround?

- deleting members from the group doesnt seem to do anything

  - workaroud: again a refactor/redesign of the storing/retrieving of group information from mongodb 
would likely solve most of the group issues

- there is never any check done to see whether a member of a group is the owner or not, since only the 
owner should have priviledge to invite/remove members to the group

  - workaround: as soon as a user enters the group edit screen you check the group owner id from 
mongdb against the current users id and dont allow them only read priviledge here

- declining an invitation should remove the invitee from the invite list so they dont get invited again

  - workaround: finish the function in name_frame.py

- once groups are created, they cant be deleted

 - workaround: none for now, this just didn't get implemented

- there is a small chance that obscure songs or a list of obscure songs that aren't very similar will take an unreasonable amount of time to complete a similarity song search. This likely happens when Spotify can't find any genre info about the songs. 

 - currently if this happens, just close the app and start it up again. In the future we would improve the similarity search so that this doesn't happen

- occasionally the Genius API will return lyrics in a weird format (not lyrics at all, but other data). Again, this tends to happen with obscure songs

 - currently no workaround for this is known 

Summary: 

In general, most of our bugs were for the group feature, which is something that we didn't get to fully implement as we wanted. This is simply due to time constraints, and most of the bugs should be fixable in the future. To avoid most of these bugs, just be careful when using the group features, and restarting the app should generally solve most problems.





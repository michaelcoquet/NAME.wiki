# User Documentation

### As-Built Product Description

**NAME (Nearly Analogous Music Engine)** is a piece of software to compare and discover new songs using the Spotify API. **NAME** helps the user find other similar songs to the ones they are interested in, as well as detailed info about their favorite songs. We feel that Spotify's current "radio" system is sorely lacking, and wanted to provide a better way to find lists of songs which are similar in various aspects (key, tempo, valence, energy, etc.) and provide the user with a more in-depth way to unearth new tunes. Our project is accessible to anyone who is interested in learning more about their musical taste and the qualities of the songs they are interested in, whether or not they have a Spotify account already. Therefore, our project is targeted towards anyone who wants a more transparent way to explore and discover new music.

**NAME** provides users with a platform to learn more about the songs they like, and have precise control over how they can discover new songs. With an easy to use GUI and an understandable feature set, users can quickly start exploring their musical taste. The driving force behind **NAME** is its commitment to user-driven control: Spotify's current song recommendation system provides users with no insight into how the music they are interested in is related to the songs Spotify recommends. From our app, users can search for new similar song lists by selecting specific filters (tempo, key, energy), and they can visualize the results and compare how similar the new songs are with our compare songs feature. Users can also search for more detailed information about particular songs they are interested in, and can get back song lyrics from the Genius API as well. 

Users don't need to have a Spotify account to use these features, but if they want, they can link an existing Spotify account through our app, which provides even more ways to learn about their musical taste. Once an account has been linked, users can retrieve information about their existing Spotify playlists (such as detailed song information for each song and an overall similarity score), as well as learn about their listening habits on Spotify, including their most recently played tracks, top tracks, top artists, and top five genres. Users can also generate new similar playlists from existing Spotify playlists, and save the new playlists they create to their Spotify account. 

If we get it done, write about group stuff here. 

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

![MemberMenuScreenshot](uploads/2bb1117b82ea8257f035fbc56b970d01/MemberMenuScreenshot.png)

This is the member home page. From here you can see any songs searched for or playlists created from the guest pages initially, unless you have already created a new playlist from your Spotify playlists. To do that, click on the all playlists button, which will display a list of all your Spotify playlists: 

Add the rest once we clean up the gui buttons

### As-Built Requirements

We met nearly all of our must have requirements, except for the following minor changes: 

- We got rid of the must have requirement to display information hierarchically (e.g. if they selected the tempo filter, sort through all the songs they entered and then organize how the songs are displayed based on their tempo). We didn't feel like this was actually a very useful feature, and probably would be more confusing then beneficial. 
- Similarly, we did not implement any song reductions before hand in the similar song search (e.g. if the user selected tempo as the filter, first narrow down the songs in the list that have a similar tempo and then search only based on those songs). Again, we felt like this feature wasn't very beneficial and somewhat deceptive, since then not all of the entered songs would technically count in the similarity search. 
- We decided to only allow similar song searches from existing Spotify playlists, not frequently played songs. This was simply due to time constraints, and could theoretically be implemented in the future
- Our goal of songs returned under 2 minutes was almost met: in some cases this is true, but it is not guaranteed. However, we did add threading so that the user could do other things in our app while they wait for the similar song playlist to be returned
- In terms of security, we didn't do anything in our system to add to the existing security features of Spotify and MongoDB. So to some extent things are still reasonably secure, but probably could be more secure. 

We also partially added the following should have requirements: 
- Partially implemented the friends/ group mode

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


**Domain Model**: Several classes had to be added to the Domain Model. A GUI class was added as the original model was designed before we decided to add a GUI interface. The former Member() and Guest() classes were merged into a single User() class. It no longer made sense to have Members and Guests separate with how the User was implemented by the GUI. A class for calculating the song similarity was created, SongSimiliarty(), as the process to calculate the similarity was much more complicated than initially planned. A helper class, CheckingSongSimilarity(), was also created to aid in this function. A class for persistent storage was created. This change was necessary as we completely revamped how our storage would work and managing all the group storage features was a complicated issue.

**System Architecture Details**: With the addition of a GUI implemented using TKinter, a Event-Based system architecture was incorporated into our program to handle the GUI. The backend classes remained designed in an Object-Oriented programming style. 

**Component Diagrams**: Changes to the component diagram reflect the same changes made to the Domain Model. With the merging of the Guest and Member roles into a Single User it was no longer necessary to have two separate interface components. A new component to represent the GUI interface was added, as when the original diagram was made we were not planning on having a GUI yet. The compare lyrics component was removed as this feature was dropped in order to save time. A secondary diagram was made to show how the program interacts with other components over the internet.

**Persistent Storage Details**: The persistent storage system was completely revamped. It would have been nearly impossible to implement our group features using a local JSON file so instead it was decided to pursue an online database solution. We went with MongoDB to implement our database as it was relatively simple to set up and fulfilled its role adequately.

**Sequence Diagrams**: All sequence diagrams were remade and expanded upon. The initial diagrams were lacking and changes based on feedback from Milestone 2 were incorporated to make them better and more clear. Changes were also necessary to accomodate the updates to our program flow with the incorporation of a GUI.

**Storyboards**: No changes to the Storyboards were deemed necessary. 

##### Links to updated Milestone 2 documentation with more details on changes:

[Updated System Architecture Details and Component Diagrams](../Final-Project-Updates/Updated-System-Architecture-Details)

[Updated Domain Model](../Final-Project-Updates/Updated-Domain-Model)

[Updated Sequence Diagrams](../Final-Project-Updates/Updated-Interaction-Diagrams)

[Updated Persistent Storage Details](../Final-Project-Updates/Updated-Persistent-Storage-Details)

### Known Bugs, Incomplete Features, and Workarounds


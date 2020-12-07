# User Documentation

### As-Built Product Description

### Usage Instructions

### As-Built Requirements

# Programmer Documentation

### Compilation Instructions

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

For the classes not tested automatically, we ran manual tests through the GUI to ensure we didn't have any errors or unreasonable results returned. In some cases, this was simply easier than trying to set up automated tests (for example, for the SongSimilarity and CheckingSongSimilarity classes, it was much easier to test things within the GUI since we could easily type in songs we knew and decide if the output displayed was reasonable). Additionally, it was easier to use the MongoDB interface to view our database and ensure that our storage was working as expected. However, in some cases it was more due to time constraints: for example, the Group class likely could and should be added to our automatic test suite eventually. This would be easy enough to do, as it would be simply a matter of adding a few more functions to the unit_test.py file. We also would have liked to have more strict unit testing via mocks, but after briefly looking into it we decided that it would take too much time to figure out and set up. It should be easy enough to add that testing in the future, since this was really just a time constraint. Another thing that would be useful to set up in the future would be some kind of automated tests for the GUI (clicking random buttons in random orders for example). Likely there is a Python module out there that could be used to accomplish this, but again we simply didn't have the time to look for one and try to set it up. 

The only third-party library we used for testing was [pytest](https://docs.pytest.org/en/stable/). Specifically, we used version 6.1.2. 

We did deviate slightly from our original test plan as we added/ changed some of the original methods. For an updated test document that outlines exactly how we tested our system, see our [test documentation](../Final-Project-Updates/Test-Documentation) page. 

### As-Built-Design

### Known Bugs, Incomplete Features, and Workarounds


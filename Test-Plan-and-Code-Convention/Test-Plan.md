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

Ideally we should have at least one unit test for every method in every class, though more complicated/ important methods might require multiple unit tests. The following tables (organized by class) outline the expected unit tests that should be run for each method. This is based upon our domain model classes and methods (see [the full model](../Design/Domain-Model) for more detail. 

# Tests for the User class

| Test ID | Method            | Test Description | 
| ------- | ----------------- | ---------------- | 
| User01  | hasSpotifyAccount() | Check if the method returns True when the user has linked their Spotify account this session |
| User02  | hasSpotifyAccount() | Check if the method returns False when the user has not linked their Spotify account | 
| User03  | isGuest() | Check if the method returns True when the user is not logged in to Spotify | 
| User04  | isGuest() | Check if the method returns False when the user is logged in to Spotify | 

# Tests for the Guest class 

| Test ID | Method            | Test Description | 
| ------- | ----------------- | ---------------- | 
| Guest01 | saveTempPlaylist() | Check if the method correctly saves the current playlist to a local file | 


# notes as I'm doing this: 
- shouldn't the linkAccount feature be a part of the guest class, not the member class?  





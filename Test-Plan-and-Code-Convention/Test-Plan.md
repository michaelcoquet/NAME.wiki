# Quality Assurance Strategies

Put our strategies for QA here: e.g. at least three group members must approve merge requests, we must run the full test suite before pushing, etc. 

# Test Plan 

##  End-to-end Tests

## Integration Tests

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





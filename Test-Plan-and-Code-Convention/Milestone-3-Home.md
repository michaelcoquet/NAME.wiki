## Milestone 3: Test Plan and Code Convention

[Test Plan](../Test-Plan-and-Code-Convention/Test-Plan) (includes QA strategies)

[Code Convention](../Test-Plan-and-Code-Convention/Code-Convention)

[Proof of Concept Code](https://git.cs.usask.ca/CMPT370-01-2020/group5/-/tree/testing/testing)

### Meetings: 

[Meeting Minutes for October 20](../Meetings/Meeting-Minutes:-2020-10-20) (Meeting to discuss what to expect for Milestone 3)

[Meeting Minutes for October 25](../Meetings/Meeting-Minutes:-2020-10-25) (Meeting to decide testing strategy) 

[Meeting Minutes for October 27](../Meetings/Meeting-Minutes:-2020-10-27) (Meeting to discuss unit and integration tests and code convention)

[Meeting Minutes for October 30](../Meetings/Meeting-Minutes:-2020-10-30) (Progress report and meeting with TA) 

### Notes: 

We still need to update our integration diagrams based on the feedback from Milestone 2, however, when writing out our test plan we realized we needed to make some modifications to the Domain model first. These changes are listed here as a reference, which will be updated in the Domain model as soon as possible.

- the linkAccount feature should be a part of the guest class, not the member class 
- we should have a more explicit link between playlists/songs, Member, and the Spotify API class
- change hasSpotifyAccount to setUserType() because that's a more clear name for what the method does
- we also need to add more to the Spotify API class, like getUserPlaylists(), addUserPlaylist(), and probably login()
- I don't think we need the verifyLink() method
- The Guest class needs a createPlaylist() method. Or else the User class needs it, and both Member and Guest can inherit from it
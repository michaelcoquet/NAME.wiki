## System Architecture Details

We decided to go with an Object-Oriented Programming style for our architecture design. We chose this style because of the natural way our program is hierarchical. For example, songs build playlists, playlists build a member's database, etc. In addition, it is the style of programming our team is the most comfortable with.

A ***Guest*** is a person who uses our application without logging into Spotify. They have access to the ***Guest Interface***, which gives them the ability to query a playlist of 25 similar songs from a single song or multiple and to store that playlist as a list of strings in a downloadable text file. The guest interface also allows a guest to enter two or more songs and compare them based on certain characteristics. It also allows them to enter one song, and receive information about that song and the song’s lyrics. 

A ***Member*** is a person who uses our application after logging into Spotify. They have access to the ***Member Interface***, which allows them to do all of the same queries that the guest interface allows, plus some extra features. The member interface also allows members to create groups with other members and join groups when they are invited. They are also able to create playlists and add them automatically to their Spotify account. As an extra feature, their Saved Songs playlist in Spotify will be saved to their profile and we will assure that none of their saved songs will be suggested as songs for when they query a playlist.

A ***Playlist*** is a list of songs that is created from the song info of one or more songs. It can be saved as a text list of titles or in a member’s Spotify account. In the persistent storage, it is saved as a list of unique song IDs. We pull information from the Spotify API to compare songs and create a playlist. Creation of a playlist is the default home page for our application.

A ***Song*** is what makes up the Spotify API’s database. Our application uses song data in many ways. One is in the aforementioned creation of playlists. Users can also pull song data and compare two or more songs directly. Users can also get information from one song directly displayed to them, in addition to the lyrics of that song. Song data is also used to calculate listening habits for members and groups.
Lyrics are the words of a song. They are pulled from the Genius API and are displayed when a user asks for the information for a specific song.

A ***Group*** is made up of two or more members. Playlists can be shared within a group and they can be created with the cumulative data from a group’s listening habits. Groups can also view their listening habits, much like individual users. Groups are created by members when they share their unique ID associated with the Spotify API with each other. Group information is stored in our persistent storage.

The ***Persistent Storage*** is where member and group information is stored. Member’s Spotify created playlists and their last created playlist on our application are stored uniquely to each member. In addition, groups are stored with their created playlists on our application.


## UML Component Diagrams
<!--- ![ComponentDiagram3](uploads/6fd876afa98e0737be24d2ba1052c6e6/ComponentDiagram3.PNG) --->
![ComponentDiagram4](uploads/02ba7f6701e30a897fb626ac65ad37db/ComponentDiagram4.PNG)

## Updated diagrams

Many changes to our project's components were made which necessitated an update to the component diagram. The separate Guest and Member interfaces were merged into a single User interface as there was no longer a necessity to distinguish between the two. A GUI was added which the user uses to interface with the program. The compare lyrics component was removed as it was decided the feature would be removed for the sake of time and it was not necessary for comparing songs in the end. A secondary diagram was made to show how the program interacts with other components over the internet. We changed out persistant storage component from a local JSON file to an online solutution using MongoDB.

![newDiagram](uploads/3e6afbd501751b005c92800ebd43d435/newDiagram.PNG)
![serverDiagram](uploads/9634a934f357969f467dcde30c1f3263/serverDiagram.PNG)
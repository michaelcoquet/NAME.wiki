# Project Description

#### At a Glance
**NAME (Nearly Analogous Music Engine)** is a piece of software to compare songs using the Spotify API. **NAME** will help the user find other similar songs to the ones they are interested in, as well as detailed info about their favorite songs. We feel that Spotify's current "radio" system is sorely lacking, and would like to be able to have a better way to find lists of songs which are similar in various aspects (genre, artist, album, tempo, total number of bars, etc) and provide the user with a more in-depth way to unearth new tunes. We want our project to be accessible to anyone who is interested in learning more about their musical taste and the qualities of the songs they are interested in, whether or not they have a Spotify account already. Therefore, our project is targeted towards anyone who wants a more transparent way to explore and discover new music.

#### A Closer Look
At minimum, we want **NAME** to provide users with a platform to learn more about the songs they like, and have precise control over how they can discover new songs. Our goal is to produce software that has an easy to use GUI and an understandable feature set, so users can quickly start exploring their musical taste. The driving force behind **NAME** is its commitment to user-driven control: Spotify's current song recommendation system provides users with no insight into how the music they are interested in is related to the songs Spotify recommends. **NAME** will provide users with the insight that Spotify is lacking, showing them the musical characteristics of the songs they like (such as tempo, key, and time signature) and allowing them to search for similar songs based on the musical features of their choice. We want our software to be accessible to anyone, so all users will be able to enter in songs manually and receive song information or new recommended song lists. Existing Spotify members will also be able to retrieve information directly from their accounts, and get analysis results or similar song lists from existing playlists, top tracks, or recently played songs. We also want to minimize the time taken to perform searches and song analysis, and therefore we will construct **NAME** to return a list of new songs in under 2 minutes. Note that **NAME** will be a desktop application, with a simple and intuitive GUI that the user should be able to master in at most two hours of use. 

Ideally, **NAME** should provide actual playlists or soundbytes instead of a list of songs, so users can listen to recommended tunes directly from our app. We would also like to utilize the Genius API to compare songs based on lyrics, since the Spotify API currently does not provide access to song lyrics. Additionally, we want our users to be able to share the musical data they discover on our app with their friends, and find new music recommendations together. Providing users an option to save their playlists would also be ideal. For users with a Spotify account, we plan to allow them to save created playlists directly to their Spotify account (as well as save their most recent playlist to our system in persistent data storage, so they can easily pick up where they left off). Users without an existing Spotify account will still be able to save lists of songs locally as a .txt file, however no persistent data from their sessions on **NAME** will be saved.

Future goals for **NAME** include searching for new songs by albums, artists, or genres, as well as comparing full albums, artists, or genres against each other. An ambitious goal is to utilize machine learning to classify individual songs by genre, since the Spotify API only provides genre information for artists or albums rather than for individual songs. 

# Requirements List

Note: **F** is used to label our functional requirements, and **NF** is used to label our non-functional requirements. 

### Must Have  

*   (**F**) User can search for a song and display detailed data about that song 
*   (**F**) Compare two or more songs based on specific qualities (genre, artist, album, etc)
*   (**F**) After entering one song, the user has the ability to generate a list of similar songs based on some or all of these specific qualities (i.g. just genre, just artist, just tempo, or a mix of these)
*   (**F**) The user should also be able to generate a list of similar songs after entering two or more songs as an input
*   (**F**) Create a GUI that gives the user an easy-to-use experience to search for songs and display results
*   (**NF**) The user will be able to learn the full GUI functionality within at most 2 hours of use
*   (**F**) When entering multiple songs, give the user an option to display information hierarchically (e.g. First check which songs in a list have a slow tempo, then display information for only those songs)
*   (**F**) When generating a list of similar songs from a multiple song input, allow the user to first provide their own constraints (e.g. Only use songs from the input list that have a tempo over 120bmp when searching for similar songs)
*   (**F**) Allow users to log in to a Spotify account, and compare songs from their existing Spotify playlists
*   (**F**) Allow logged in users to generate a list of similar songs based on an existing Spotify playlist or their frequently played songs, (again with the ability to choose which song qualities they want to consider)
*   (**F**) Display detailed data about a logged in user's general listening habits (top artists or top tracks, for example)
*   (**NF**) The program returns a list of songs in under 2 minutes
*   (**NF**) The program returns at least 25 songs per search, with an option to restart the search for a new 25 songs
* (**NF**) When users enter their Spotify login credentials, our system will ensure proper security measures are in place to protect their data

### Should Have

*   (**F**) Rather than just a list of songs, an actual playlist or soundbytes of songs will be generated
*   (**F**) Use lyrics API to compare songs based on properties of their lyrics
*   (**F**) When the user logs in, access their recently played songs and automatically start generating a list based on that
*   (**F**) Have some form of entertainment going while a user is searching for songs, whether that is an interesting loading screen or a song playing or something else
*   (**F**) An option for a Friends/Group mode where users can share songs and playlists and create lists based on a group listening habit
*   (**F**) Along with the Friends/Group mode, allow users to create an account which can save songs and playlists and give info on user listening habits
*   (**NF**) Along with account creation, create the required security features, such as hashing user's passwords

### Could Have

*  (**F**) Search by artist or album, and compare the song data from one album to another, or one artist to another
*   (**F**) Display and compare song data from specific genres rather than a list of songs
*   (**F**) Let the user make fancy plots of the similarites between different songs
*   (**F**) Use machine learning to predict what genre a song should belong to

## Technology

*   Python
*   Spotify API
*   Genius API
*   GUI library (tkinter/PyQt)

## Group Members

*   Elizabeth Reid <emr237@mail.usask.ca>
*   Sean Warren <smw279@mail.usask.ca>
*   Benjamin Camplin <bec284@usask.ca>
*   Laurence Craig Garcia <lsg913@usask.ca>
*   Michael Coquet <mic224@usask.ca>

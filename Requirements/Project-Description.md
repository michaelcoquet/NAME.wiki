**NAME (Nearly Analogous Music Engine)** is a piece of software to compare songs using the Spotify API. **NAME** will help the user find other similar songs to the ones they are interested in, as well as detailed info about their favorite songs. We feel that Spotify's current "radio" system is sorely lacking, and would like to be able to have a better way to find lists of songs which are similar in various aspects (genre, artist, album, tempo, total number of bars, etc) and provide the user with a more indepth way to unearth new tunes. We want our project to be accessible to anyone who is interested in learning more about their musical taste and the qualities of the songs they are interested in, whether or not they have a Spotify account already. Therefore, our project is targeted towards anyone who wants a more transparent way to explore and discover new music.  

### Must Have  

*   User can search for a song and display detailed data about that song
*   Compare two or more songs based on specific qualities (genre, artist, album, etc)
*   After entering one song, the user has the ability to generate a list of similar songs based on some or all of these specific qualities (i.g. just genre, just artist, just tempo, or a mix of these)
*   The user should also be able to generate a list of similar songs after entering two or more songs as an input
*   Create a GUI that gives the user an easy-to-use experience to search for songs and display results
*   When entering multiple songs, give the user an option to display information hierarchically (e.g. First check which songs in a list have a slow tempo, then display information for only those songs)
*   When generating a list of similar songs from a multiple song input, allow the user to first provide their own constraints (e.g. Only use songs from the input list that have a tempo over 120bmp when searching for similar songs)
*   Allow users to log in to a Spotify account, and compare songs from their existing Spotify playlists
*   Allow logged in users to generate a list of similar songs based on an existing Spotify playlist or their frequently played songs, (again with the ability to choose which song qualities they want to consider)
*   Display detailed data about a logged in user's general listening habits (top artists or top tracks, for example)
*   The program returns a list of songs in under 2 minutes
*   The program returns at least 25 songs per search, with an option to restart the search for a new 25 songs
* When users enter their Spotify login credentials, our system will ensure proper security measures are in place to protect their data

### Should Have

*   Rather than just a list of songs, an actual playlist or soundbytes of songs will be generated
*   Use lyrics API to compare songs based on properties of their lyrics
*   When the user logs in, access their recently played songs and automatically start generating a list based on that
*   Have some form of entertainment going while a user is searching for songs, whether that is an interesting loading screen or a song playing or something else
*   An option for a Family/Group mode where users can share songs and playlists and create lists based on a group listening habit
*   Along with the Family/Group mode, allow users to create an account which can save songs and playlists and give info on user listening habits
*   Along with account creation, create the required security features, such as hashing user's passwords

### Could Have

*   Search by artist or album, and compare the song data from one album to another, or one artist to another
*   Display and compare song data from specific genres rather than a list of songs
*   Let the user make fancy plots of the similarites between different songs
*   Use machine learning to predict what genre a song should belong to

### Technology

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

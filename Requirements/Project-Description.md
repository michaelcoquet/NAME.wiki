<html>
    <body>
        <p>
            <strong><em>NAME (Nearly Analogous Music Engine) </em></strong>is a piece of software to compare songs using the Spotify API. <strong><em>NAME </em></strong>will help the user find other similar songs to the ones they are interested in, as well as detailed
            info about their favorite songs. We feel that Spotify&#x27;s current &quot;radio&quot; system is sorely lacking, and would like to be able to have a better way to find lists of songs which are similar in various aspects (genre,
            artist, album, tempo, total number of bars, etc) and provide the user with a more indepth way to unearth new tunes. We want our project to be accessible to anyone who is interested in learning more about their musical taste and the qualities of the songs they are interested in, whether or not they have a Spotify account already. Therefore, our project is targeted towards anyone who wants a more transparent way to explore and discover new music. <br />
        </p>
        <h3>Must Have<br /></h3>
        <ul role="list">
            <li>User can search for a song and display detailed data about that song</li>
            <li>Compare two or more songs based on specific qualities (genre, artist, album, etc)</li>
            <li>After entering one song, the user has the ability to generate a list of similar songs based on some or all of these specific qualities (i.g. just genre, just artist, just tempo, or a mix of these)</li>
            <li>The user should also be able to generate a list of similar songs after entering two or more songs as an input</li>
            <li>Create a GUI that gives the user an easy-to-use experience to search for songs and create playlists</li>
            <li>When entering multiple songs, give the user an option to display information hierarchically (e.g. First check which songs in a list have a slow tempo, then display information for only those songs) </li>
            <li>When generating a list of similar songs from a multiple song input, allow the user to first provide their own constraints (e.g. Only use songs from the input list that have a tempo over 120bmp when searching for similar songs)</li>
            <li>Allow users to log in to a Spotify account, and compare songs from their existing Spotify playlists</li>
            <li>Allow logged in users to generate a list of similar songs based on an existing Spotify playlist, (again with the ability to choose which song qualities they want to consider)</li>
            <li>Display detailed data about a logged in user's general listening habits (top artists or top tracks, for example)</li>
            <li>The program returns a list of songs in under 2 minutes</li>
            <li>The program returns 25 songs per search, with an option to restart the search for a new 25 songs</li>
        </ul>
        <h3>Should Have</h3>
        <ul role="list">
            <li>Rather than just a list of songs, an actual playlist or soundbytes of songs will be generated</li>
            <li>Use lyrics API to compare songs based on properties of their lyrics</li>
            <li>When the user logs in, access their recently played songs and automatically start generating a list based on that</li>
            <li>Have some form of entertainment going while a user is searching for songs, whether that is an interesting loading screen or a song playing or something else</li>
            <li>An option for a Family/Group mode where users can share songs and playlists and create lists based on a group listening habit</li>
            <li>Along with the Family/Group mode, allow users to create an account which can save songs and playlists and give info on user listening habits</li>
            <li>Along with account creation, create the required security features, such as hashing user's passwords</li>
        </ul>
        <h3>Could Have</h3>
        <ul role="list">
            <li>Search by artist or album, and compare the song data from one album to another, or one artist to another</li>
            <li>Display and compare song data from specific genres rather than a list of songs</li>
            <li>Let the user make fancy plots of the similarites between different songs</li>
            <li>Use machine learning to predict what genre a song should belong to</li>
        </ul>
        <h3>Technology</h3>
        <ul role="list">
            <li>Python</li>
            <li>Spotify API</li>
            <li>GUI library (tkinter/PyQt)</li>
        </ul>
        <h2>Group Members</h2>
        <ul role="list" class="list">
            <li>Elizabeth Reid &lt;emr237@mail.usask.ca&gt;</li>
            <li>Sean Warren &lt;smw279@mail.usask.ca&gt;</li>
            <li>Benjamin Camplin &lt;bec284@usask.ca&gt;</li>
            <li>Laurence Craig Garcia &lt;lsg913@usask.ca&gt;</li>
            <li>Michael Coquet &lt;mic224@usask.ca&gt;</li>
        </ul>
    </body>
</html>

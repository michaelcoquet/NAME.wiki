## Domain Model 

![NAME-uml](uploads/7bdba94af622312a89f509a825352ede/NAME-uml.png)

A **User** is a person who uses our system. They are either a member or a guest.

A **Guest** is an extension of a User.

A **Member** is also an extension of a User.

A **Group** is a collection of Members.

A **Song** is collected from the Spotify API.

An **Artist** is a creator of a song.

A **Playlist** is a collection of songs.

An **Album** is a collection of songs made by a particular artist.

**Lyrics** are the words to a song.

**Song Details** are the features of a song, including the tempo, genre, danceability, etc.

A **Query** is a call to an API for information. The information could be about a song, an artist, a user etc. 

The **Spotify API** is where we receive our information about songs and users who have logged into Spotify.

The **Genius API** is where we receive the lyrics of songs.
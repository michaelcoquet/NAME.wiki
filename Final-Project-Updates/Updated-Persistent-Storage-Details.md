## Persistent Storage Details

*In Milestone 2, we believed we could save any necessary persistent storage locally in a JSON file. However, because of the addition of the group feature and the realization that information would have to be passed from user to user, we decided to set up a database. We set one up with mongodb, and it is working quite well, with very few hiccups.*

**Guests**: For our guests, which are users who are not logged into Spotify, we made the decision to save their songs that they generated via similarity score to a text file locally on their computer. The class to achieve this is set up, unfortunately, we have not had the opportunity to attach this functionality to our GUI, so it is a known bug.

**Members**: As previously mentioned, Members are users who have logged into Spotify. They have access to the last playlist they created before logging out of the app. They also have the ability to save any playlists they choose to their Spotify account. Saving to a member's Spotify account only requires they be logged in, so nothing has to get entered into persistent storage. However, we must save the current playlist in persistent storage every time they create a new playlist. We have the backend class to achieve this set up, but it is also not attached to our GUI, so it is a known bug. Either way, a member is set up in persistent storage thusly:

```Javascript
{
    _id: ObjectId("Assigned by mongodb")
    spotify_id: "the user's spotify username"
    current_playlist:
    {
        playlist_name: "Currrent Playlist"
        playlist_owner: 
        {
            id: "the owner's spotify username"
        }
        playlist_id: "temp_id"
        playlist_size: the number of songs in the playlist
        songs:
        {
            0:
            {
                song_name: "the name of the song"
                album_details:
                {
                    name: "the name of the album"
                    id: "the spotify generated id of the album"
                    total_tracks: the number of tracks in the album
                    album_type: "the spotify assigned album type"
                }
                song_artist:
                {
                    0:
                    {
                        id: "the spotify assigned artist id"
                        name: "the name of the artist"
                    }
                    ...
                }
                id: "the spotify assigned id of the song
                song_details:
                { 
                    ; this is simply the spotify json for song_details
                    ; I have included an example
                    danceability:0.791
                    energy:0.91
                    key:11
                    loudness:-3.105
                    mode:1
                    speechiness:0.0752
                    acousticness:0.0499
                    instrumentalness:0.00419
                    liveness:0.0703
                    valence:0.964
                    tempo:119.947
                    type:"audio_features"
                    id:"7nMwW8hKct1yCCOpaNmMaY"
                    uri:"spotify:track:7nMwW8hKct1yCCOpaNmMaY"
                    track_href:"https://api.spotify.com/v1/tracks/7nMwW8hKct1yCCOpaNmMaY"
                    analysis_url:"https://api.spotify.com/v1/audio-analysis/7nMwW8hKct1yCCOpaNmMaY"
                    duration_ms:149400
                    time_signature:4
                }
            1:
                ...
            }
        }
    }
}
```

**Groups**: Groups are objects made up of members and playlists. They have a name created by a member, the member who created the group is assigned as the owner and a group keeps track of all members in it and all members who were invited to it. It also keeps track of all the playlists created by the group. Therefore, the group is set up in persistent storage thusly:

```Javascript
{
    _id: ObjectId("Assigned by mongodb")
    group_id: an integer
    group_name: "the name of the group"
    owner_id: "the spotify username of the owner of the group"
    member_list:
    {
        0: "the spotify username of a member"
        ...
    }
    invite_list:
    {
        0: "the spotify username of an invited member"
        ...
    }
    playlists:
    {
        0: a playlist json set up like current_playlist of a member
        ...
    }
}
```
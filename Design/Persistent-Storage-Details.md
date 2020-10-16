## Persistent Storage Details

**Guests**: When a Guest uses our system, they will not have access to any data from their previous sessions. They can still save any "playlists" that they create during a session locally (for a guest, a playlist will be saved to their local computer as a list of songs in a .txt file). 

**Members**: When a Member uses our system, they will have access to playlists they created in previous sessions. Group information will also be stored for Members (what groups they belong to, and any playlists created in each group will also be saved). Like Guests, members can also save playlists. However, rather than saving a list of songs as a .txt file to their local computer, when a Member saves a playlist it will be added to their Spotify account. 

Therefore, all persistent storage requirements apply only to Members, and each entry in the dataset will be structured as follows: 

    {
        encrypted_Spotify_ID: "a string with the Member's encrypted Spotify account ID" 
        playlists: [
                   {title: "a string with the playlist's title
                    songs: [
                           {spotifySongID: "a string with the unique Spotify song ID"
                            songTitle: "a string with the human readable song title"
                           },
                           {spotifySongID: "a string with the unique Spotify song ID"
                            songTitle: "a string with the human readable song title"
                           }
                           ]
                   },
                   {title: "a string with the playlist's title
                    songs: [
                           {spotifySongID: "a string with the unique Spotify song ID"
                            songTitle: "a string with the human readable song title"
                           },
                           {spotifySongID: "a string with the unique Spotify song ID"
                            songTitle: "a string with the human readable song title"
                           }
                           ]
                   }
                   ]
        groups: [
                {
                groupID: "an integer" 
                name: "a string with the name of the group" 
                members: [
                         {
                         memberID: "string of the Spotify account ID for this group member" 
                         },
                         {
                         memberID: "string of the Spotify account ID for this group member"
                         }
                         ]
                groupOwner: "a string with the Spotify account ID for the group owner" 
                playlists: [
                           {title: "a string with the playlist's title
                           songs: [
                                  {spotifySongID: "a string with the unique Spotify song ID"
                                   songTitle: "a string with the human readable song title"
                                  },
                                  {spotifySongID: "a string with the unique Spotify song ID"
                                   songTitle: "a string with the human readable song title"
                                  }
                                  ]
                            },
                            {title: "a string with the playlist's title
                            songs: [
                                   {spotifySongID: "a string with the unique Spotify song ID"
                                    songTitle: "a string with the human readable song title"
                                   },
                                   {spotifySongID: "a string with the unique Spotify song ID"
                                    songTitle: "a string with the human readable song title"
                                   }
                                   ]
                            }
                          ]
                },
                {same for group2, etc.}
                ]
    
    }
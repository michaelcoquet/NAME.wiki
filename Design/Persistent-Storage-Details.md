## Persistent Storage Details

Note: Add what Ben said, plus something to save the last saved playlist


**Guests**: When a Guest uses our system, they will not have access to any data from their previous sessions. They can still save any "playlists" that they create during a session locally (for a guest, a playlist will be saved to their local computer as a list of songs in a .txt file). 

**Members**: When a Member uses our system, they will have access to the last playlist they created in a previous session, as well as any playlists they chose to save to their Spotify account. Group information will also be stored for Members (what groups they belong to, and any playlists created in each group will also be saved). Like Guests, members can also save playlists. However, rather than saving a list of songs as a .txt file to their local computer, when a Member saves a playlist it will be added to their Spotify account. Once again, note that the Member playlists saved in persistent storage include pre-existing playlists on the Member's Spotify account, as well as the last playlist they created with our app (which may not have been saved to their Spotify account). This will allow us to quickly check their existing playlists so that we don't repeat songs they may already know when we create a new playlist for them. However, note that the stored Group playlists are not pre-existing playlists from the Member and/or Friends' Spotify accounts, but rather the new playlists they have created through our app. 

Therefore, all persistent storage requirements apply only to Members, and each entry in the dataset will be structured as follows: 

    {
        encrypted_Spotify_ID: "a string with the Member's encrypted Spotify account ID"  
        playlists: [
                   {title: "Special Identifier: Last Created Playlist"  + "a string with the playlist's title" 
                    songs: [
                           {spotifySongID: "a string with the unique Spotify song ID"
                            songTitle: "a string with the human readable song title"
                           },
                           {spotifySongID: "a string with the unique Spotify song ID"
                            songTitle: "a string with the human readable song title"
                           }
                           ]
                   },
                   {title: "a string with the playlist's title"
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
                         memberID: "string of the encrypted Spotify account ID for this group member" 
                         },
                         {
                         memberID: "string of the encrypted Spotify account ID for this group member"
                         }
                         ]
                groupOwner: "a string with the encrypted Spotify account ID for the group owner" 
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
                            {same thing for any other songs}
                          ]
                },
                {same for group2, etc.}
                ]
    
    }

Note that we plan to use JSON to store our data, however if needed we would adapt this structure into a SQL database. 
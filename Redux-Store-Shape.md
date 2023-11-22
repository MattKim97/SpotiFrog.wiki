```JavaScript
store = {
    session: {
        // user: null if no user
        user: {
          albums: [],
          email: str,
          id: int,
          lastPageUrl: str,
          playlists: [],
          profilePictureUrl: str,
          songs: [],
          songsLiked: [],
          username: str,
        }
    },
    albums: {
        // id: {albumCover, artist, id, name, releaseDate, userId}
    },
    playlists: {
        // id: {createdAt, description, id, name, owner, playlistCover, userId, songs(if detailed)}
    },
    songs: {
        // id: {albumId, albumName, albumTrackNumber, artist, id, lyrics, mp3, name, playlistIds, playtimeLength, uploadedAt, userId, userLikes}
    },
    audioPlayer: {}
}
```
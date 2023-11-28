### Redux store layout

```js
store = {
 session:
  {
    user: null |
     {
        id: id,
        username: username,
        email: email,
        profilePictureUrl: profilePictureUrl,
        lastPageUrl: lastPageUrl,
        playlists: [playlistIds],
        albums: [albumIds],
        songs: [songIds],
        songsLiked: [songIds]
     }
  }
 albums:
  {
    id: id,
    name: name,
    albumCover: albumCover,
    userId: userId,
    artist: user.username,
    releaseDate: releaseDate,
    songs: [songIds]
  }
 playlists:
  {
    id: id,
    name: name,
    userId: userId,
    playlistCover: playlistCover,
    description: description,
    createdAt: createdAt,
    owner: username,
    songs: [songIds]
  }
 songs:
  {
    id: id,
    userId: userId,
    albumId: albumId,
    albumName: album.name | 'Solo Single',
    name: name,
    mp3: mp3,
    uploadedAt: timestamp,
    playtimeLength: playtimeLength,
    albumTrackNumber: albumTrackNumber,
    lyrics: lyrics,
    userLikes : len(userLikes),
    artist: user.username,
    playlistIds: [playlistIds]
  }
 audio:
  {
    songs: [],
    ids: [],
    track: 0,
    isPlaying: false,
    isPaused: false,
    isById: null,
    song: null,
    url: '',
    player: null,
    inner: null
  }
}
```
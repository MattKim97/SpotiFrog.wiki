All back-end routes begin with "/api". 
All Models returned are transformed into dictionaries (the equivalent of a JS POJO).

- User - User routes begin with "/api/users"
    - "/api/users/" GET
        - returns a list of all users
    - "/api/users/<int:userId>" GET
        - returns a specific user
    - "/api/users/<int:userId>/albums' GET
        - returns all albums of a given user
    - "/api/users/<int:userId>/playlists' GET
        - returns all playlists of a given user
    - "/api/users/<int:userId>/songs" GET
        - returns all songs of a given user

- Songs - Song routes begin with "/api/songs"
    - "/api/songs/" GET
        - returns all songs
    - "/api/songs/<int:songId>"
        - GET returns song with the given id
        - PUT updates and returns the given song
        - DELETE deletes the song and returns its id
    - "/api/songs/new" POST
        - creates and returns new song
    - "/api/songs/<int:songId>/likes"
        - POST creates a like between the user and the given song
        - DELETE removes the "like" between a user and the given song

* Playlists - Playlist routes begin with "/api/playlists"
    - "/api/playlists/" GET
        - returns all playlists
    - "/api/playlists/<int:playlistId>"
        - returns the specified playlist
    - "/api/playlists/new" POST
        - creates and returns a playlist
    - "/api/playlists/<int:playlistId>" PUT
        - PUT updates and returns the specified playlist
        - DELETE deletes a playlist and returns the id

* AUTH routes begin with "/api/auth"
    - "/api/auth" GET Base route confirms current user has successfully logged in or not.
    - "/api/auth/login" POST
        logs in a user
    - "/api/auth/logout" GET
        logs out the user
    - "/api/auth/signup" POST
        If successful, creates a new user and logs them in
    - "/api/auth/unauthorized" GET
        Returns an error message for Flask login failure

* Albums routes begin with "/api/albums"
    - "/api/albums/" returns all albums
    - "/api/albums/<int:id>" GET
        Return a specifc album
    - "/api/albums/new" POST
        Create and return a new album
    - "/api/albums/<int:albumId>/songs/<int:songId>"
        - PUT Add a song to the given album
        - PATCH REmove the song from that album
    - "/api/albums/<int:id>"
        - DELETE an album
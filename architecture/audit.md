# Architecture Audit

## Component Traceability

| Component                   | ER Entity | FR | Process / Action |
|-----------------------------|-------------------|---|---|
| Auth Interface              | User, UserSession | FR-01, FR-02 | User registration and login |
| Artist Profile Interface    | Artist, Track, Album | FR-11, FR-12, FR-13, FR-14 | Artist profile and content management |
| Followed Artists Interface  | User, Artist, ArtistFollower | FR-15, FR-16, FR-17 | Following and unfollowing artists |
| Track Player Interface      | Track, Artist | FR-03, FR-04 | Music playback |
| Playlist Interface          | Playlist, Track, PlaylistTrack | FR-05, FR-06, FR-07, FR-08, FR-09, FR-10 | Playlist management |
| Session Controller          | User, UserSession | FR-01, FR-02 | Authentication request processing |
| Artist Controller           | Artist, Track, Album | FR-11, FR-12, FR-13, FR-14 | Artist content management requests |
| Followed Artists Controller | User, Artist, ArtistFollower | FR-15, FR-16, FR-17 | Follow/unfollow request processing |
| Playback Controller         | Track | FR-03, FR-04 | Playback request processing |
| Playlist Controller         | Playlist, Track, PlaylistTrack | FR-05, FR-06, FR-07, FR-08, FR-09, FR-10 | Playlist management requests |
| Auth Service                | User, UserSession | FR-01, FR-02 | User authentication and session creation |
| Artist Service              | Artist, Track, Album, ArtistMonthlyStats | FR-11, FR-12, FR-13, FR-14 | Publishing music and updating artist statistics |
| Followed Artists Service    | User, Artist, ArtistFollower | FR-15, FR-16, FR-17 | Managing artist subscriptions |
| Playlist Service            | Playlist | FR-05, FR-06, FR-09 | Creating and deleting playlists |
| Playlist Track Service      | Playlist, Track, PlaylistTrack | FR-07, FR-08, FR-10 | Managing tracks inside playlists |
| Track Streaming Service     | Track | FR-03, FR-04 | Retrieving and streaming audio files |
| User Repository             | User | - | Saving and retrieving user data |
| Artist Repository           | Artist | - | Saving and retrieving artist profiles |
| Album Repository            | Album | - | Saving and retrieving albums |
| Track Repository            | Track | - | Saving and retrieving track metadata |
| Artist Follower Repository  | ArtistFollower | - | Saving and retrieving artist followers |
| Playlist Repository         | Playlist | - | Saving and retrieving playlists |
| Playlist Track Repository   | PlaylistTrack | - | Saving and retrieving playlist tracks and their positions |
| Artist Stats Repository     | ArtistMonthlyStats | - | Updating and retrieving listening statistics |
| Session Repository          | UserSession | - | Creating, validating and deleting sessions |
| PostgreSQL Database         | All persistent entities | - | Persistent data storage |
| Auth Provider               | - | FR-01, FR-02 | Third-party authentication |
| Cloud Storage               | - | FR-03, FR-14 | Uploading and retrieving audio files |

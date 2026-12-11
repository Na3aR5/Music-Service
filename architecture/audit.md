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
| Monthly Stats Controller    | Artist, ArtistMonthlyStats | FR-18 | Calculate stats request processing |
| Playback Controller         | Track | FR-03, FR-04 | Playback request processing |
| Playlist Controller         | Playlist, Track, PlaylistTrack | FR-05, FR-06, FR-07, FR-08, FR-09, FR-10 | Playlist management requests |
| Auth Service                | User, UserSession | FR-01, FR-02 | User authentication and session creation |
| Artist Service              | Artist, Track, Album, ArtistMonthlyStats | FR-11, FR-12, FR-13, FR-14 | Publishing music and updating artist statistics |
| Followed Artists Service    | User, Artist, ArtistFollower | FR-15, FR-16, FR-17 | Managing artist subscriptions |
| Monthly Stats Service       | Artist, ArtistMonthly Stats | FR-18 | Calculates artist's monthly stats |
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
| Cloud Storage               | - | FR-03, FR-14 | Uploading and retrieving audio files |
| Monthly Statistics Scheduler | - | FR-18 | Scheduling artist's monthly statistic |

## Dependencies

| Dependency | Purpose |
|---|---|
| Auth Interface → Session Controller | Sends registration and login requests |
| Artist Profile Interface → Artist Controller | Sends artist profile and publishing requests |
| Followed Artists Interface → Followed Artists Controller | Sends follow/unfollow requests |
| Track Player Interface → Playback Controller | Sends playback commands |
| Playlist Interface → Playlist Controller | Sends playlist management requests |
| Session Controller → Auth Service | Delegates authentication operations |
| Artist Controller → Artist Service | Delegates artist management and publishing |
| Followed Artists Controller → Followed Artists Service | Delegates follow/unfollow operations |
| Monthly Stats Controller → Monthly Stats Service | Delegates stats calculating |
| Playback Controller → Playback Service | Delegates playback operations |
| Playlist Controller → Playlist Service | Delegates playlist operations |
| Playlist Service → Playlist Track Service | Delegates playlist track management |
| Auth Service → User Repository | Accesses user data |
| Auth Service → Session Repository | Manages sessions |
| Artist Service → Artist Repository | Accesses artist profiles |
| Artist Service → Track Repository | Manages track metadata |
| Artist Service → Album Repository | Manages album metadata |
| Artist Service → Cloud Storage | Stores uploaded audio files |
| Followed Artists Service → Artist Follower Repository | Manages artist-follow relationships |
| Monthly Stats Service → Artist Repository | Requests artist info |
| Monthly Stats Service → ArtistMonthlyStats | Manages artist monthly stats |
| Playlist Service → Playlist Repository | Manages playlists |
| Playlist Track Service → Playlist Track Repository | Manages playlist tracks |
| Track Streaming Service → Track Repository | Retrieves track metadata |
| Track Streaming Service → Cloud Storage | Retrieves audio files |
| Playback Service → Artist Stats Repository | Updates listening statistics |
| Playback Service → Track Streaming Service | Requests audio streaming |
| All Repositories → PostgreSQL Database | Reads and writes persistent data |



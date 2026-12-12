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
| User Repository             | User | FR-01, FR-02 | Saving and retrieving user data |
| Artist Repository           | Artist | FR-11, FR-12 | Saving and retrieving artist profiles |
| Album Repository            | Album | FR-13 | Saving and retrieving albums |
| Track Repository            | Track | FR-14 | Saving and retrieving track metadata |
| Artist Follower Repository  | ArtistFollower | FR-15, FR-16, FR-17 | Saving and retrieving artist followers |
| Playlist Repository         | Playlist | FR-05, FR-06, FR-07, FR-08, FR-09, FR-10 | Saving and retrieving playlists |
| Playlist Track Repository   | PlaylistTrack | FR-07, FR-08, FR-10 | Saving and retrieving playlist tracks and their positions |
| Artist Stats Repository     | ArtistMonthlyStats | FR-18 | Updating and retrieving listening statistics |
| Session Repository          | UserSession | FR-01, FR-02 | Creating, validating and deleting sessions |
| PostgreSQL Database         | All persistent entities | All functional requirements | Persistent data storage |
| Cloud Storage               | - | FR-03, FR-14 | Uploading and retrieving audio files |
| Monthly Statistics Scheduler | - | FR-18 | Scheduling artist's monthly statistic |

## Dependencies

| Dependency | Purpose |
|---|---|
| Auth Interface → Session Controller | Sends registration and login requests |
| Artist Profile Interface → Artist Controller | Sends artist profile and music publishing requests |
| Followed Artists Interface → Followed Artists Controller | Sends follow/unfollow requests |
| Track Player Interface → Playback Controller | Sends playback commands |
| Track Player Interface → Track Streaming Service | Receives audio stream |
| Playlist Interface → Playlist Controller | Sends playlist management requests |
| Session Controller → Auth Service | Delegates authentication and session management |
| Artist Controller → Artist Service | Delegates artist profile and music publishing operations |
| Followed Artists Controller → Followed Artists Service | Delegates follow/unfollow operations |
| Monthly Stats Controller → Monthly Stats Service | Delegates monthly statistics calculation |
| Playback Controller → Playback Service | Delegates playback operations |
| Playlist Controller → Playlist Service | Delegates playlist management operations |
| Monthly Statistics Scheduler → Monthly Stats Controller | Triggers monthly statistics calculation |
| Playlist Service → Playlist Track Service | Delegates playlist track management |
| Auth Service → User Repository | Accesses user data |
| Auth Service → Session Repository | Creates and manages user sessions |
| Artist Service → Artist Repository | Accesses artist profiles |
| Artist Service → Track Repository | Manages track metadata |
| Artist Service → Album Repository | Manages album metadata |
| Artist Service → Cloud Storage | Uploads audio files |
| Followed Artists Service → User Repository | Retrieves user data |
| Followed Artists Service → Artist Repository | Retrieves artist data |
| Followed Artists Service → Artist Follower Repository | Manages artist-follow relationships |
| Monthly Stats Service → Artist Repository | Retrieves artist information |
| Monthly Stats Service → Artist Stats Repository | Stores and retrieves monthly statistics |
| Playlist Service → Playlist Repository | Creates and deletes playlists |
| Playlist Service → Track Repository | Validates tracks added to playlists |
| Playlist Track Service → Playlist Repository | Accesses playlists when managing their tracks |
| Playlist Track Service → Track Repository | Retrieves track information |
| Playlist Track Service → Playlist Track Repository | Adds, removes, and reorders playlist tracks |
| Playback Service → Track Streaming Service | Requests audio streaming |
| Playback Service → Artist Stats Repository | Updates listening statistics |
| Track Streaming Service → Track Repository | Retrieves track metadata and storage references |
| Track Streaming Service → Cloud Storage | Retrieves audio files |
| User Repository → PostgreSQL Database | Reads and writes user data |
| Session Repository → PostgreSQL Database | Reads and writes user session data |
| Artist Repository → PostgreSQL Database | Reads and writes artist data |
| Album Repository → PostgreSQL Database | Reads and writes album data |
| Track Repository → PostgreSQL Database | Reads and writes track metadata |
| Artist Follower Repository → PostgreSQL Database | Reads and writes artist-follow relationships |
| Playlist Repository → PostgreSQL Database | Reads and writes playlist data |
| Playlist Track Repository → PostgreSQL Database | Reads and writes playlist track data |
| Artist Stats Repository → PostgreSQL Database | Reads and writes artist monthly statistics |

## Acceptance Criteria
- All of the components are resposible for some of the functional requirements.
- All of the dependencies are consistent with provided/required interfaces in spec.md.
- Component diagram are consistent with all components and their dependencies.
- Component diagram has in/out ports on system boundaries.
- This model is consistent with all previous models:
  - With data model: all entities are consistent with all components
  - With use case model: all functional requirements are covered by components defined in this model
  - With sequence model: sequence model of playlist management is consistent with components defined in this model
  - With activity model: activity model of playlist management is consistent with the definition of this model.

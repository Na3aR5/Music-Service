# Specification

## UI

UI-Components:
- `Auth Interface` - interface for registration and login
- `Artist Profile Interface` - interface, for managing uses's artist profile. Also manages track and albums publishing
- `Followed Artists Interface` - interface, for managing uses's followed artists.
- `Track Player Interface` - playback management interface
- `Playlist Interface` - playlist management interface

## API

Components, that accept UI queries and pass them into the server:
- `Session Controller` - component, that handles user registration and login queries
- `Artist Controller` - component, that handles tracks and albums publishing by specific artist and manages artist profile
- `Followed Artists Controller` - component, that handles follow/unfollow artist queries
- `Monthly Stats Controller` - component, that handles artist's statistic calculation query
- `Playback Controller` - component, that handles tracks playback (play, pause, next/previous track, set volume)
- `Playlist Controller` - component, that handles all operations, related to playlists (create, delete, add/remove track from playlist, change tracks order)

## Services

Server-side business services that implement application logic and process requests received from API controllers:
- `Auth Service` - service that handles user registration and login using credentials only (email and password for login; name, email, and password for registration). It also creates and manages user sessions.
- `Artist Service` - service that manages artist profiles and handles track and album publishing.
- `Followed Artists Service` - service that handles artist follow and unfollow operations.
- `Monthly Stats Service` - service that calculates monthly artist statistics and stores the results.
- `Playlist Service` - service that handles playlist creation and deletion. It delegates playlist track operations to Playlist Track Service.
- `Playback Service` - service that handles playback operations, including playing, pausing, stopping, skipping to the next or previous track, and volume control.
- `Playlist Track Service` - service that manages tracks within playlists, including adding, removing, and reordering tracks.
- `Track Streaming Service` - service that retrieves audio files from Cloud Storage and streams audio data to the Track Player Interface.

## Data Access

Repositories responsible for accessing and managing persistent application data:

- `User Repository` - provides access to registered user data.
- `Artist Repository` - provides access to artist profiles.
- `Album Repository` - provides access to published albums.
- `Track Repository` - provides access to published track metadata.
- `Artist Follower Repository` - provides access to artist follower relationships.
- `Playlist Repository` - provides access to user playlists.
- `Playlist Track Repository` - provides access to tracks belonging to playlists and their positions.
- `Artist Stats Repository` - provides access to monthly artist statistics.
- `Session Repository` - provides access to user sessions stored in the database.

## Database
Chosen database is `PostgreSQL`, that stores users, artists, tracks, albums, playlists, artist stats and sessions.

## External Integrations

- `Cloud Storage` - external storage system used for storing and retrieving audio files.
- `Monthly Statistics Scheduler` - external system that triggers monthly artist statistics processing.
- `PostgreSQL Database` - persistent data storage

## Component Interfaces

| Component                    | Provided Interface         | Required Interface  |
|------------------------------|----------------------------|---------------------|
| Cloud Storage                | IStorage                   | -                   |
| Monthly Statistics Scheduler | -                          | IMonthlyStatsAPI    |
| PostgreSQL Database          | IDatabase                  | -                   |
| Auth Interface               | -                          | ISessionAPI         |
| Artist Profile Interface     | -                          | IArtistAPI          |
| Followed Artists Interface   | -                          | IArtistFollowersAPI |
| Track Player Interface       | -                          | IPlaybackAPI, IAudioStream |
| Playlist Interface           | -                          | IPlaylistAPI        |
| Session Controller           | ISessionAPI                | IAuthentication     |
| Artist Controller            | IArtistAPI                 | IArtistManagement   |
| Followed Artists Controller  | IArtistFollowersAPI        | IArtistFollowersManagement |
| Monthly Stats Controller     | IMonthlyStatsAPI           | IMonthlyStatsManagement |
| Playback Controller          | IPlaybackAPI               | IPlaybackManagement |
| Playlist Controller          | IPlaylistAPI               | IPlaylistManagement |
| Auth Service                 | IAuthentication            | IUserRepository, ISessionRepository |
| Artist Service               | IArtistManagement          | IArtistRepository, ITrackRepository, IAlbumRepository, IStorage |
| Followed Artists Service     | IArtistFollowersManagement | IUserRepository, IArtistRepository, IArtistFollowerRepository |
| Monthly Stats Service        | IMonthlyStatsManagement    | IArtistRepository, IArtistStatsRepository |
| Playlist Service             | IPlaylistManagement        | IPlaylistRepository, ITrackRepository, IPlaylistTrackManagement |
| Playlist Track Service       | IPlaylistTrackManagement   | IPlaylistRepository, ITrackRepository, IPlaylistTrackRepository |
| Playback Service             | IPlaybackManagement        | ITrackStreaming, IArtistStatsRepository |
| Track Streaming Service      | ITrackStreaming, IAudioStream | ITrackRepository, IStorage |

All of the repositories provide `I_XXX_Repository` interface, and all of them require `IDatabase` interface. <br>

## System Boundary

### Inside System
- UI Components:
  - Auth Interface
  - Artist Profile Interface
  - Track Player Interface
  - Playlist Interface
  - Followed Artists Interface
- API Components:
  - Session Controller
  - Artist Controller
  - Playback Controller
  - Playlist Controller
  - Followed Artists Controller
  - Monthly Stats Controller
- Business Services
  - Auth Service
  - Artist Service
  - Playback Service
  - Playlist Service
  - Playlist Track Service
  - Track Streaming Service
  - Followed Artists Service
  - Monthly Stats Service
- Data Access Components:
  - User Repository
  - Session Repository
  - Artist Repository
  - Album Repository
  - Track Repository
  - Playlist Repository
  - Playlist Track Repository
  - Artist Stats Repository
  - Artist Follower Repository
- PostgreSQL Database

### Outside System
- Cloud Storage
- Monthly Statistics Scheduler
- PostgreSQL Database

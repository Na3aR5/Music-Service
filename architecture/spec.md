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

Server services, that accept client queries and execute them:
- `Auth Service` - service, that execuctes user registration and login using credentials only (email, name, password)
- `Artist Service` - service, that executes tracks and albums publishing, manages artist profile
- `Followed Artists Service` - service, that executes follow/unfollow artist queries
- `Monthly Stats Service` - service, that calculates artist's monthly statistic
- `Playlist Service` - service, that executes all playlist management queries (creation, deletion)
- `Playback Service` - service, that executes all playback relative queries (stop, play, next/previous track)
- `Playlist Track Service` service, that manages playlists' tracks specifically (track addition / removal, tracks position management)
- `Track Streaming Service` - service, that streams track playback data, which `Track Player Interface` should accept

## Data Access

Repositories to access data:
- `User Repository` - repository, that provides access to manage registrated users
- `Artist Repository` - repository, that provides access to manage existing user's artist profiles
- `Album Repository` - repository, that provides access to manage artist's published albums
- `Track Repository` - repository, that provides access to manage artist's published tracks
- `Artist Follower Repository` - repository, that provides access to manage artists followers
- `Playlist Repository` - repository, that provides access to manage user's playlists
- `Playlist Track Repository` - repository, that provides access to playlists' tracks specifically
- `Artist Stats Repository` - repository, that provides access to manage artist's listen statistics
- `Session Repository` - repository, that provides access to manage sessions between client and server

## Database
Chosen database is `PostgreSQL`, that stores users, artists, tracks, albums, playlists, artist stats and sessions.

## External Integrations

- `Cloud Storage` - track files storing
- `Monthly Statistics Scheduler` - schedules calculation of artist's monthly statistic

## Component Interfaces

| Component                    | Provided Interface         | Required Interface  |
|------------------------------|----------------------------|---------------------|
| <<external>> Cloud Storage                | IStorage                   | -                   |
| <<external>> Monthly Statistics Scheduler | -                          | IMonthlyStatsAPI    |
| PostgreSQL Database          | IDatabase                  | -                   |
| Auth Interface               | -                          | ISessionAPI         |
| Artist Profile Interface     | -                          | IArtistAPI          |
| Followed Artists Interface   | -                          | IArtistFollowersAPI |
| Track Player Interface       | -                          | IPlaybackAPI        |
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
| Playlist Service             | IPlaylistManagement        | IPlaylistRepository, ITrackRepository, IPlaylistTrackRepository, IPlaylistTrackManagement |
| Playlist Track Service       | IPlaylistTrackManagement   | IPlaylistRepository, ITrackRepository, IPlaylistTrackRepository |
| Playback Service             | IPlaybackManagement        | ITrackStreaming, IArtistStatsRepository |
| Track Streaming Service      | ITrackStreaming            | ITrackRepository, IStorage |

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

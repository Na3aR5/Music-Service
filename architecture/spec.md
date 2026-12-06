# Specification

## UI

UI-Components:
- `Auth Interface` - interface for registration and login
- `Artist Profile Interface` - interface, for managing uses's artist profile. Also manages track and albums publishing 
- `Track Player Interface` - playback management interface
- `Playlist Interface` - playlist management interface

## API

Components, that accept UI queries and pass them into the server:
- `Session Controller` - component, that handles user registration and login queries
- `Artist Controller` - component, that handles tracks and albums publishing by specific artist and manages artist profile
- `Playback Controller` - component, that handles tracks playback (play, pause, next/previous track, set volume)
- `Playlist Controller` - component, that handles all operations, related to playlists (create, delete, add/remove track from playlist, change tracks order)

## Services

Server services, that accept client queries and execute them:
- `Auth Service` - service, that executes user registration and login. Also creates sessions
- `Artist Service` - service, that executes tracks and albums publishing, manages artist profile, updates artist's listen statistic
- `Playlist Service` - service, that executes all playlist specific queries
- `Track Streaming Service` - service, that streams track playback data, which `Track Player Interface` should accept

## Data Access

Repositories to access data:
- `User Repository` - repository, that provides access to manage registrated users
- `Artist Repository` - repository, that provides access to manage existing user's artist profiles
- `Album Repository` - repository, that provides access to manage artist's published albums
- `Track Repository` - repository, that provides access to manage artist's published tracks
- `Playlist Repository` - repository, that provides access to manage user's playlists
- `Artist Stats Repository` - repository, that provides access to manage artist's listen statistics

## Database
Chosen database is `PostgreSQL`, that stores users, artists, tracks, albums, playlists and artist stats.

## External Intergrations

- `Auth Provider` - authorization through third-party accounts
- `Cloud Storage` - track files storing

## Component Interfaces

| Component               | Provided Interface  | Required Interface |
|-------------------------|---------------------|--------------------|
| Auth Provider           | IAuthProvider       | -                  |
| Cloud Storage           | IStorage            | -                  |
| PostgreSQL Database     | IDatabase           | -                  |
| Session Controller      | ISessionAPI         | REST API           |
| Artist Controller       | IArtistAPI          | REST API           |
| Playback Controller     | IPlaybackAPI        | REST API           |
| Playlist Controller     | IPlaylistAPI        | REST API           |
| Auth Service            | IAuthentication     | IUserRepository, IAuthProvider |
| Artist Service          | IArtistManagement   | IArtistRepository, ITrackRepository, IAlbumRepository, IArtistStatsRepository |
| Playlist Service        | IPlaylistManagement | IPlaylistRepository, ITrackRepository |
| Track Streaming Service | ITrackStreaming     | ITrackRepository, IStorage |

All of the repositories provide `I_XXX_Repository` interface, and all of them require `IDatabase` interface. <br>
Note: `REST API` as required interface for all controllers means that these specific controllers only send or recieve server GET/POST messages, but not executing operations.
Corresponding services are reponsible for executing operations and they have specific required interfaces.

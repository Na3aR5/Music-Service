# Specification

## UI

UI-Components:
- `Auth Interface` - interface for registration and login
- `Artist Profile Interface` - interface, for managing uses's artist profile
- `Music Player Interface` - playback management interface
- `Playlist Interface` - playlist management interface

## API

Components, that accept UI queries and pass them into the server:
- `Session Controller` - component, that handles user registration and login queries, stores session token
- `Artist Controller` - component, that handles tracks and albums publishing by specific artist
- `Playback Controller` - component, that handles tracks playback (play, pause, next/previous track, set volume)
- `Playlist Controller` - component, that handles all operations, related to playlists (create, delete, add/remove track from playlist, change tracks order)

## Services

Server services, that accept client queries and execute them:
- `Auth Service` - service, that executes user registration and login. Also creates sessions
- `Artist Service` - service, that executes tracks and albums publishing, updates artist's followers statistic
- `Playlist Service` - service, that executes all playlist specific queries
- `Track Streaming Service` - service, that streams track playback data, which `Playback Controller` should accept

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
| Auth Service            | IAuthentication     | IUserRepository    |
| Artist Service          | IArtistManagement   | IArtistRepository, ITrackRepository, IAlbumRepository, IArtistStatsRepository |
| Playlist Service        | IPlaylistManagement | IPlaylistRepository, ITrackRepository |
| Track Streaming Service | ITrackStreaming     | ITrackRepository |

All of the repositories provide `I_XXX_Repository` interface, and all of them require `IDatabase` interface.

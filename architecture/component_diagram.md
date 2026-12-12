@startuml MusicPlatformArchitecture

title Music Platform - UML Component Diagram

left to right direction
skinparam componentStyle uml2
skinparam packageStyle rectangle
skinparam shadowing false
skinparam linetype ortho

' ==================================================
' EXTERNAL SYSTEMS
' ==================================================

component "Web Browser /\nHTTP Client" <<external>> as Browser
component "PostgreSQL Database" <<external>> as DB
component "Cloud Storage" <<external>> as Storage
component "Monthly Statistics\nScheduler" <<external>> as Scheduler

' ==================================================
' SYSTEM BOUNDARY
' ==================================================

component "Music Platform System" as MPS {

    ' --------------------------------------------------
    ' SYSTEM BOUNDARY PORTS
    ' --------------------------------------------------

    portin "HTTP In" as HTTP_IN
    portin "Scheduler HTTP In" as SCHEDULER_IN
    portout "Database Out" as DB_OUT
    portout "Cloud Storage Out" as STORAGE_OUT

    ' --------------------------------------------------
    ' UI LAYER
    ' --------------------------------------------------

    package "UI" {

        component "Auth Interface" as AuthUI
        component "Artist Profile Interface" as ArtistUI
        component "Followed Artists Interface" as FollowedUI
        component "Track Player Interface" as PlayerUI
        component "Playlist Interface" as PlaylistUI
    }

    ' --------------------------------------------------
    ' API LAYER
    ' --------------------------------------------------

    package "API" {

        component "Session Controller" as SessionController
        component "Artist Controller" as ArtistController
        component "Followed Artists Controller" as FollowedController
        component "Monthly Stats Controller" as StatsController
        component "Playback Controller" as PlaybackController
        component "Playlist Controller" as PlaylistController
    }

    ' --------------------------------------------------
    ' SERVICES LAYER
    ' --------------------------------------------------

    package "Services" {

        component "Auth Service" as AuthService
        component "Artist Service" as ArtistService
        component "Followed Artists Service" as FollowedService
        component "Monthly Stats Service" as StatsService
        component "Playlist Service" as PlaylistService
        component "Playlist Track Service" as PlaylistTrackService
        component "Playback Service" as PlaybackService
        component "Track Streaming Service" as StreamingService
    }

    ' --------------------------------------------------
    ' DATA ACCESS LAYER
    ' --------------------------------------------------

    package "Data Access" {

        component "User Repository" as UserRepo
        component "Session Repository" as SessionRepo
        component "Artist Repository" as ArtistRepo
        component "Album Repository" as AlbumRepo
        component "Track Repository" as TrackRepo
        component "Artist Follower Repository" as FollowerRepo
        component "Playlist Repository" as PlaylistRepo
        component "Playlist Track Repository" as PlaylistTrackRepo
        component "Artist Stats Repository" as StatsRepo
    }

    ' ==================================================
    ' PROVIDED / REQUIRED INTERFACES
    ' ==================================================

    interface "ISessionAPI" as ISessionAPI
    interface "IArtistAPI" as IArtistAPI
    interface "IArtistFollowersAPI" as IFollowersAPI
    interface "IPlaybackAPI" as IPlaybackAPI
    interface "IPlaylistAPI" as IPlaylistAPI
    interface "IMonthlyStatsAPI" as IStatsAPI

    interface "IStorage" as IStorage
    interface "IDatabase" as IDatabase

    interface "IAudioStream" as IAudioStream

    ' --------------------------------------------------
    ' UI -> API INTERFACES
    ' --------------------------------------------------

    SessionController - ISessionAPI
    AuthUI ..> ISessionAPI : requires

    ArtistController - IArtistAPI
    ArtistUI ..> IArtistAPI : requires

    FollowedController - IFollowersAPI
    FollowedUI ..> IFollowersAPI : requires

    PlaybackController - IPlaybackAPI
    PlayerUI ..> IPlaybackAPI : requires

    PlaylistController - IPlaylistAPI
    PlaylistUI ..> IPlaylistAPI : requires

    StatsController - IStatsAPI

    ' --------------------------------------------------
    ' AUDIO STREAM INTERFACE
    ' --------------------------------------------------

    StreamingService - IAudioStream
    PlayerUI ..> IAudioStream : requires

    ' --------------------------------------------------
    ' EXTERNAL INTEGRATION INTERFACES
    ' --------------------------------------------------

    Storage - IStorage
    ArtistService ..> IStorage : requires
    StreamingService ..> IStorage : requires

    DB - IDatabase
    UserRepo ..> IDatabase : requires
    SessionRepo ..> IDatabase : requires
    ArtistRepo ..> IDatabase : requires
    AlbumRepo ..> IDatabase : requires
    TrackRepo ..> IDatabase : requires
    FollowerRepo ..> IDatabase : requires
    PlaylistRepo ..> IDatabase : requires
    PlaylistTrackRepo ..> IDatabase : requires
    StatsRepo ..> IDatabase : requires

    ' ==================================================
    ' UI -> API DEPENDENCIES
    ' ==================================================

    AuthUI ..> SessionController
    ArtistUI ..> ArtistController
    FollowedUI ..> FollowedController
    PlayerUI ..> PlaybackController
    PlaylistUI ..> PlaylistController

    ' ==================================================
    ' API -> SERVICES DEPENDENCIES
    ' ==================================================

    SessionController ..> AuthService
    ArtistController ..> ArtistService
    FollowedController ..> FollowedService
    StatsController ..> StatsService
    PlaybackController ..> PlaybackService
    PlaylistController ..> PlaylistService

    ' ==================================================
    ' SERVICE -> SERVICE DEPENDENCIES
    ' ==================================================

    PlaylistService ..> PlaylistTrackService
    PlaybackService ..> StreamingService

    ' ==================================================
    ' SERVICES -> REPOSITORIES
    ' ==================================================

    AuthService ..> UserRepo
    AuthService ..> SessionRepo

    ArtistService ..> ArtistRepo
    ArtistService ..> TrackRepo
    ArtistService ..> AlbumRepo

    FollowedService ..> UserRepo
    FollowedService ..> ArtistRepo
    FollowedService ..> FollowerRepo

    StatsService ..> ArtistRepo
    StatsService ..> StatsRepo

    PlaylistService ..> PlaylistRepo
    PlaylistService ..> TrackRepo

    PlaylistTrackService ..> PlaylistRepo
    PlaylistTrackService ..> TrackRepo
    PlaylistTrackService ..> PlaylistTrackRepo

    PlaybackService ..> StatsRepo

    StreamingService ..> TrackRepo

    ' ==================================================
    ' BOUNDARY PORT CONNECTIONS
    ' ==================================================

    HTTP_IN --> SessionController
    HTTP_IN --> ArtistController
    HTTP_IN --> FollowedController
    HTTP_IN --> PlaybackController
    HTTP_IN --> PlaylistController

    SCHEDULER_IN --> StatsController

    UserRepo ..> DB_OUT
    SessionRepo ..> DB_OUT
    ArtistRepo ..> DB_OUT
    AlbumRepo ..> DB_OUT
    TrackRepo ..> DB_OUT
    FollowerRepo ..> DB_OUT
    PlaylistRepo ..> DB_OUT
    PlaylistTrackRepo ..> DB_OUT
    StatsRepo ..> DB_OUT

    ArtistService ..> STORAGE_OUT
    StreamingService ..> STORAGE_OUT
}

' ==================================================
' EXTERNAL CONNECTIONS
' ==================================================

Browser --> HTTP_IN : HTTP requests
Scheduler --> SCHEDULER_IN : Monthly trigger

DB_OUT --> DB : SQL
STORAGE_OUT --> Storage : Audio files

' ==================================================
' NOTES
' ==================================================

note bottom of SessionRepo
  Stores UserSession entities.
end note

note bottom of StatsController
  Receives monthly statistics
  calculation requests from
  the external scheduler.
end note

note bottom of StreamingService
  Provides audio stream
  to Track Player Interface.
end note

legend right
  |= Notation |= Meaning |
  | ..> | Dependency |
  | - | Provided interface |
  | ..> interface | Required interface |
  | portin | Incoming system port |
  | portout | Outgoing system port |
  | <<external>> | External component |
endlegend

@enduml

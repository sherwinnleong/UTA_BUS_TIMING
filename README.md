# TransitView

TransitView is a free iPhone app that shows every UTA bus, TRAX and FrontRunner train moving live on a 3D map of Utah, along with when it'll get to your stop. I based it on *Next Stop*, a bus app from Singapore that I really like, and built it on UTA's open data with a Supabase backend.

## Demo

![TransitView demo (2.5× speed)](images/TransitView_test_2.5x.gif)

## Functionality

You open the app and see the buses and trains around you moving on the map in 3D. They slow down and stop at each stop, then pull away again, so it actually feels like watching real busses move. Tap a stop and you get the buses coming to it. Tap a bus and you see its whole route, where it is right now and when it'll reach each stop.

There's also search, favourites (with folders), and Lock Screen cards that count down to your bus or remind you to get off at your stop.

## Diagrams

```mermaid
flowchart LR
    subgraph UTA["UTA open data (no key)"]
        RT["GTFS-Realtime<br/>Vehicles · TripUpdates · Alerts"]
        ZIP["GTFS.zip<br/>(static schedule)"]
    end
    TL["Transitland archive<br/>(backup / past schedules)"]

    subgraph SB["Supabase"]
        CRON["pg_cron<br/>every 30 s · daily"]
        POLL["Edge Function<br/>realtime-poll"]
        SYNC["Edge Function<br/>static-sync"]
        DB[("Postgres + PostGIS<br/>vehicle_positions · stop_time_updates<br/>service_alerts · routes · stops · trips")]
        ST[("Storage<br/>gtfs/ · maps/")]
    end

    subgraph MAP["Map data"]
        OFM["OpenFreeMap<br/>(roads, labels, land)"]
        BLD["utah-buildings.pmtiles<br/>(built with Planetiler from OSM)"]
    end

    subgraph APP["iOS app (SwiftUI)"]
        TT[("On-phone timetable<br/>SQLite / GRDB")]
        LV["Live vehicles +<br/>interpolation"]
        ML["MapLibre map +<br/>Metal 3D layer"]
        LA["Live Activities<br/>(Lock Screen)"]
    end

    CRON --> POLL & SYNC
    POLL -->|protobuf| RT
    POLL --> DB
    SYNC --> ZIP
    SYNC -.->|fallback| TL
    SYNC --> DB & ST
    ST -->|schedule zips| TT
    DB -->|RPC: live_vehicles, trip_predictions| LV
    TT --> LV
    LV --> ML
    LV --> LA
    OFM --> ML
    BLD -->|via Storage| ML
```


```mermaid
sequenceDiagram
    participant UTA as UTA GTFS-RT
    participant Cron as pg_cron
    participant Poll as realtime-poll
    participant DB as Supabase Postgres
    participant App as iPhone app

    loop every 30 s (:00 and :30)
        Cron->>Poll: invoke (secret header)
        Poll->>UTA: fetch Vehicles + TripUpdates + Alerts
        UTA-->>Poll: protobuf feeds
        Poll->>DB: upsert positions & predictions
    end
    loop every 30 s (:08 and :38) and after the map moves
        App->>DB: rpc live_vehicles(visible area)
        DB-->>App: vehicles + next predictions
        App->>App: snap to route shape, set pace from predictions
    end
    loop every frame (30 fps)
        App->>App: move each vehicle along its route,<br/>brake/stop at stops, draw in 3D
    end
```

### Main database tables

```mermaid
erDiagram
    FEED_VERSIONS ||--o{ ROUTES : contains
    FEED_VERSIONS ||--o{ STOPS : contains
    FEED_VERSIONS ||--o{ TRIPS : contains
    ROUTES ||--o{ TRIPS : has
    TRIPS ||--o{ STOP_TIME_UPDATES : "live predictions"
    TRIPS ||--o| VEHICLE_POSITIONS : "running on"
    ROUTES ||--o{ SERVICE_ALERTS : affects
    STOPS ||--o{ SERVICE_ALERTS : affects
```

## What I learned

UTA's live feed tells you a stop's position in the trip, but not which stop it is. They also post the new schedule about two weeks before the old one stops running, and when a bus starts a new trip, the feed often still lists the one it just finished. So I ended up keeping more than one schedule at a time, working out stops on the phone, and estimating live times myself from where the bus actually is.

Buses only report their position about every 15 seconds and my server checks every 30, so if you just plot the dots they teleport around. I need to make each bus drive along its route at a "normal" speed, and brake and stop at stops to make it feel seamless.

The roads, buildings, bus routes and bus positions all come from different places. Getting stops onto the curb, routes into the right lane, and real bus shelters took way more time than expected.

Supabase's server functions can't handle the full timetable (almost half a million rows per schedule), so the server only deals with live data and each phone builds its own timetable. Search and schedules now work offline because of that.

Transitland's free plan couldn't handle checking every minute, Supabase caps uploads at 50 MB on the free plan, and custom-styled Google Maps costs money. Planning the architecture saved me time and effort.

## Does it use AI?

No. Arrival times and bus movement come from regular code: matching GPS positions to the route, a speed model based on the timetable, and UTA's own predictions.

## How I used AI to build it

Claude was helpful for research. It checked UTA's data feeds and looked at how Next Stop builds its map. It also compared Google Maps, Mapbox and Apple Maps on price and features. I made the decisions about what the app should do and how it should look. I also did the testing and handled anything that needed my own accounts.

I used AI to write some of my codes as I am not familiar with Xcode, APIs and dealing with maps. I would describe what I wanted in the app and it will make the changes for me. I then tested it in the simulator.

## Why this project is interesting

I live in Utah and I've always wanted a transit app as nice as Singapore's *Next Stop*, where you can actually watch your bus come toward you instead of staring at a list of times. UTA puts all of its data out in the open, so this felt like a chance to build something I'd really use, and to learn live data, maps, 3D graphics and a cloud backend all in one project.

## Failover, scaling, performance, auth and concurrency

### Failover

If UTA's schedule download ever fails, the server falls back to a copy of the same feed from Transitland's archive. UTA also sometimes leaves a bus out of an update for no reason, so the server holds on to each bus and its predictions for up to 5 minutes instead of making it blink off the map.

Every phone keeps its own copy of the timetable, so stops, search and scheduled times keep working even if Supabase or the internet is down. You just lose the live part. And when UTA doesn't have a live prediction for a bus that's already running, the app estimates one from where the bus is compared with the schedule.

### Scaling

The server checks UTA once every 30 seconds in total, not once per user, and every phone reads from that same copy. More users means more cheap database reads, not more load on UTA. The app also only asks for buses in the part of the map you're looking at, and only when you're zoomed in enough to see them. The heavy stuff, building the timetable, happens on each phone rather than on the server.

Schedule files and my buildings file (38 MB) are served from Supabase Storage. If download traffic gets big, the plan is to move them to Cloudflare R2, which doesn't charge for downloads.

### Performance

Timetable lookups happen on the phone and take a few milliseconds (around 4 ms for the next departures at a stop). All the buses and trains are drawn by one custom layer, one draw call per type of vehicle, at 30 frames per second. Each route's shape is worked out once in the background and reused. The app also times its requests for a few seconds after each server update, so it never asks for data that hasn't changed yet.

### Authentication and security

The app only has Supabase's public read-only key. Every table is locked down with row-level security so the app can read but never write, and only the server functions can write, through a private schema. The scheduled jobs prove who they are with a secret stored in Supabase Vault. 

### Concurrency

The server writes with upserts (one row per bus, per trip), so if two updates overlap they can't create duplicates, and old rows get cleaned up by age. Different schedule versions are stored side by side, so a new one can be imported while the current one is still in use. On the phone, a new timetable gets built into a separate file and only swapped in once it's done, so the app never reads a half-built database. Screen updates run on the main thread, and database work runs in the background.

## Tech stack

| Part | What I used |
| --- | --- |
| iOS app | Swift, SwiftUI, ActivityKit (Lock Screen cards) |
| Map | MapLibre Native, OpenFreeMap tiles, my own Metal 3D layer |
| Buildings | OpenStreetMap → Planetiler → PMTiles in Supabase Storage |
| On-phone data | SQLite with GRDB, ZIPFoundation |
| Backend | Supabase: Postgres + PostGIS, Edge Functions (TypeScript), pg_cron, Storage, Vault |
| Data | UTA GTFS + GTFS-Realtime, Transitland as backup |

## Credits

Route and departure data provided by permission of UTA. Map data © OpenStreetMap contributors, OpenFreeMap and OpenMapTiles. Rendering by MapLibre. Inspired by *Next Stop* (Singapore).

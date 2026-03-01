## Development requirements - Game server

### SSLv2 games

**Many 2006/2007 games like FIFA WC 06, Fight Night Round 3, NFS MW 2005/5-1-0 and NBA Live 06 requires to run the [SSLv2 stunnel](https://github.com/a-blondel/ea-sslv2-stunnel) to connect, as SSLv2 isn't supported by this server**

### Platform patches

Some platforms use a proprietary connection overlay that comes on top of the EA Nation server.  
They are now shut down, so we need to either emulate them or bypass them using patches.  

Patches can be found in the `patches` folder of this project.  

- 1/ Wii - Riivolution patches

Nintendo Wi-Fi Connection (NWC) servers have been shut down, but most Wii games requires it.  

To make a game to use this server you need to enable a `Private Server` Riivolution patch when booting the game.  
You can use either `NoSSL` or `Wiimmfi` options. This server contains a built-in NWC server to be used with `NoSSL`
option if you redirect `naswii.nintendowifi.net` traffic (next chapter).  

- 2/ PS2 - DNAS  

All PS2 games requires DNAS to connect, but DNAS servers have been shut down.  

To bypass DNAS, you can either:
- Use provided [pnach patches](https://github.com/a-blondel/ea-nation-patches/tree/main/PS2/pnach)
- Use provided [Xdelta patches](https://github.com/a-blondel/ea-nation-patches/tree/main/PS2/Xdelta)
- Use [DNAS Patcher](https://www.psx-place.com/threads/dnas-net-patcher.22813/)

To enable cheats in PCSX2:
- Put the patches in the `cheats` folder at the root of `pcsx2` location
- Enable cheats in pcsx2 (`Settings > Emulation` and tick `Enable Cheats` in the `System Settings` section)


### 3/ Hosts file or DNS

In order to intercept packets from the game, you must either use a DNS server or edit your hosts file.

- Hosts file (for emulators running on your computer like PPSSPP/Dolphin)

Add the lines matching the game's domain (check `application.yml` for the game's domain) you want to work with to your hosts file (`C:\Windows\System32\drivers\etc` on Windows), e.g. :

```
127.0.0.1 pspnhl07.ea.com
127.0.0.1 pspfifa07.ea.com
127.0.0.1 pspmoh07.ea.com
127.0.0.1 wiimoh08.ea.com
127.0.0.1 pspmoh08.ea.com
127.0.0.1 naswii.nintendowifi.net
```

Note: when using WSL2 to run the server you need to set WSL2's IP in your hosts file. To do so, get the IP of your WSL2 :
```
ip addr show eth0 | grep -oP '(?<=inet\s)\d+(\.\d+){3}'
```
Set this IP in your `hosts` file and also use this IP for your `TCP_HOST_IP` environment variable (see 'Run the server' chapter).  


- DNS (for platforms like Wii/PSP)

    - Host a DNS server (i.e. dnsmasq or [Unbound](https://nlnetlabs.nl/projects/unbound/about/)) to redirect packets to
      the machine hosting the server.
    - Configure the platform (console) to use the DNS server

Unbound configuration (`service.conf`) :

```
server:
	# verbosity level 0-4 of logging
	verbosity: 1

	# On windows you may want to make all the paths relative to the
	# directory that has the executable in it (unbound.exe).  Use this.
	directory: "%EXECUTABLE%"

	# if you want to log to a file use
	logfile: "unbound.log"
	
	interface: ::1
	interface: 127.0.0.1
	interface: 192.168.1.1 # CHANGE IT !
	
	port: 53
	
	access-control: 127.0.0.0/24 allow
	access-control: 192.168.0.0/16 allow
	access-control: ::1 allow
	
	root-hints: "named.cache"
	
	local-zone: "pspmoh07.ea.com" static
	local-data: "pspmoh07.ea.com A 192.168.1.1" # CHANGE IT !
	
	local-zone: "wiimoh08.ea.com" static
	local-data: "wiimoh08.ea.com A 192.168.1.1" # CHANGE IT !
	
	local-zone: "pspmoh08.ea.com" static
	local-data: "pspmoh08.ea.com A 192.168.1.1" # CHANGE IT !
	
	local-zone: "naswii.nintendowifi.net" static
	local-data: "naswii.nintendowifi.net A 192.168.1.1" # CHANGE IT !
```

Change `192.168.1.1` to your server's IP address !

### 3/ JDK

This project runs with the `JDK 21`, download it if needed.

### 4/ Maven

If you have downloaded Intellij, Maven comes bundled with, otherwise download the latest version of Maven.

## Run the server

### Development profile

By default, the server uses a Postgres database, but you can use the embedded H2 database for development so you don't
need to install/run a database.

To do so, enable the `dev` profile when starting the server (VM Option `-Dspring.profiles.active=dev`).

The h2 console can be accessed in a browser when the server is running :

```
http://localhost:8080/h2/
```

The username and password are `sa` (see `application.yml`).

The `dev` profile also provides a set of sample data to quickly test the server. Default credentials are :

```
labeo:pass
jack:pass
gigi:pass
aaaa:aaaa
```

### 1. Build the project

**From the repository root**, run one of the following commands:

**Build all modules** (core + gameserver + bot):
```bash
mvn clean package
```

**Build gameserver only** (+ core dependency):
```bash
mvn clean package -pl gameserver -am -DskipTests
```

**Build bot only** (+ core dependency):
```bash
mvn clean package -pl bot -am -DskipTests
```

This will download dependencies, build the selected module(s), and create JAR files:
- `core/target/ea-nation-core-*.jar` (library, not executable)
- `gameserver/target/gameserver-*.jar` (executable Spring Boot JAR)
- `bot/target/ea-nation-bot-*.jar` (executable Spring Boot JAR)

### 2. Run the server

Before running the server, you need to know some environment variables:

| Variable             | Required | Default          | Description                                                  |
|----------------------|----------|------------------|--------------------------------------------------------------|
| TCP_HOST_IP          | Yes      | 127.0.0.1        | IP address to bind TCP servers                               |
| TCP_DEBUG_ENABLED    | No       | false            | Verbose TCP debug logging. Advised to enable for development |
| TCP_DEBUG_EXCLUSIONS | No       | ~png,+snp        | Exclusion filter for TCP debug                               |
| DB_URL               | Yes      | -                | JDBC URL for the database. Optional on dev profile           |
| DB_USERNAME          | Yes      | -                | Database username. Optional on dev profile                   |
| DB_PASSWORD          | Yes      | -                | Database password. Optional on dev profile                   |
| DB_PORT              | No       | 5432             | Database port. Optional on dev profile                       |
| LOGS                 | No       | -                | Log directory                                                |
| SERVER_PORT          | No       | 8080             | Local HTTP port (Spring API)                                 |
| HTTP_PORT            | No       | 80               | Exposed HTTP port (reverse proxy/tunnel)                     |
| CONTENT_URL          | No       | http://localhost | URL of EA content server (ToS, news, ...)                    |
| SSL_DEBUG_ENABLED    | No       | false            | Enable SSL debug logging                                     |
| MAIL_HOST            | No       | smtp.gmail.com   | SMTP host for sending emails                                 |
| MAIL_PORT            | No       | 587              | SMTP port                                                    |
| MAIL_USERNAME        | No       | test@example.com | SMTP username                                                |
| MAIL_PASSWORD        | No       | -                | SMTP password                                                |

**Notes:**

- Required variables depend on your configuration (e.g., DB_URL, DB_USERNAME, and DB_PASSWORD are required unless using
  the dev profile).
- Variables not set will use the default value above.
- To work on email features, either use fakeSMTP or create a Gmail account, and set the `MAIL_*` variables.

### 2.a Start the server in Intellij

Create a new Application config in Intellij and set the following entry-point (main class) :

```
eu.eahub.ServerApp
```

**Working directory**: Set to `gameserver` module directory.  

Define the environment variables matching your needs, mostly for the database if you don't use the `dev` profile, e.g. :

```
TCP_HOST_IP=127.0.0.1;TCP_DEBUG_ENABLED=true;DB_URL=jdbc:postgresql://localhost:5432/ea-nation_db;DB_USERNAME=user;DB_PASSWORD=password
```

### 2.b Start as a standalone jar

After a successful build, navigate to the module's target folder and execute the appropriate command:

**Gameserver**:
```bash
cd gameserver/target
java -DTCP_HOST_IP=127.0.0.1 -DDB_URL=jdbc:postgresql://localhost:5432/ea-nation_db -DDB_USERNAME=user -DDB_PASSWORD=password -jar gameserver-*.jar
```

**Bot**:
```bash
cd bot/target
java -DDB_URL=jdbc:postgresql://localhost:5432/ea-nation_db -DDB_USERNAME=user -DDB_PASSWORD=password -DDNS_NAME=example.com -DDISCORD_TOKEN=your_token -jar ea-nation-bot-*.jar
```

### 2.c Start with Docker

**Build images** (from repository root):

```bash
# Gameserver
docker build -f gameserver/Dockerfile -t ea-nation-gameserver:latest .

# Bot
docker build -f bot/Dockerfile -t ea-nation-bot:latest .
```

You need to start a postgres container after creating a network.  
It is advised to use a volume to persist the data of the postgres container (adapt `~/postgres_data` to your
configuration), and to automatically restart the container on OS boot.

```
docker network create mohh-network

docker pull postgres:latest

mkdir ~/postgres_data

docker run -d --restart=unless-stopped --network mohh-network \
-e POSTGRES_USER=user \
-e POSTGRES_PASSWORD=password \
-e POSTGRES_DB=mohh_db \
-p 5432:5432 \
-v ~/postgres_data:/var/lib/postgresql/data \
--name postgres \
postgres:latest
```

Then, you can start the gameserver and bot containers using the network:

**Gameserver**:
```bash
docker run -d --name ea-nation-gameserver --rm -it \
  -p 8080:8080 -p 80:80 -p 5000:5000 \
  -p 11180:11180 -p 11181:11181 -p 11190:11190 -p 11191:11191 \
  -p 21180:21180 -p 21181:21181 -p 21190:21190 -p 21191:21191 \
  -p 21170:21170 -p 21171:21171 -p 21120:21120 -p 21121:21121 \
  -e "LOGS=./logs" -e "TCP_HOST_IP=127.0.0.1" \
  -e "DB_URL=jdbc:postgresql://postgres:5432/ea-nation_db" \
  -e "DB_USERNAME=user" -e "DB_PASSWORD=password" \
  -e "CONTENT_URL=http://example.com" \
  --network mohh-network \
  ea-nation-gameserver:latest
```

**Bot**:
```bash
docker run -d --name ea-nation-bot --rm -it \
  -e "DB_URL=jdbc:postgresql://postgres:5432/ea-nation_db" \
  -e "DB_USERNAME=user" -e "DB_PASSWORD=password" \
  -e "DNS_NAME=example.com" \
  -e "DISCORD_TOKEN=your_token" \
  -e "ENABLE_BOT_ACTIVITY=true" \
  -e "ENABLE_EVENTS=true" \
  --network mohh-network \
  ea-nation-bot:latest
```

Here is how to open a bash in the containers so you can check the logs or run commands:

```bash
docker container ls
docker exec -it ea-nation-gameserver bash
docker exec -it ea-nation-bot bash
```

## Project architecture

The project is organized as a **Maven multi-module mono-repo** with three modules:

### Module Structure

```
ea-nation-server/
├── pom.xml                    # Parent POM (aggregator + dependency management)
├── core/                      # Shared library module
│   ├── pom.xml
│   └── src/main/java/eu/eahub/
│       ├── entities/          # JPA entities (core, social, stats)
│       ├── repositories/      # Spring Data JPA repositories
│       └── enums/             # Game-specific enums (maps, modes, ranks)
├── gameserver/                # Game master server (TCP/SSL + REST)
│   ├── pom.xml
│   ├── Dockerfile
│   └── src/main/
│       ├── java/eu/eahub/
│       │   ├── ServerApp.java       # Main class
│       │   ├── config/              # Game server & SSL config
│       │   ├── dirtysdk/            # EA DirtySdk protocol handlers
│       │   ├── services/            # Business logic (account, game, stats, social)
│       │   ├── steps/               # TCP packet processing pipeline
│       │   └── ws/                  # REST API controllers
│       └── resources/
│           ├── application.yml      # Game server configuration
│           └── db/changelog/        # Liquibase migrations (core/social/stats schemas)
└── bot/                       # Discord bot
    ├── pom.xml
    ├── Dockerfile
    └── src/main/
        ├── java/eu/eahub/
        │   ├── DiscordBotApp.java   # Main class
        │   ├── discord/             # Discord entities & repositories
        │   ├── listeners/           # Discord event listeners
        │   └── services/            # Bot services (polling, scoreboard, status)
        └── resources/
            ├── application.yml      # Bot configuration
            └── db/changelog/        # Liquibase migrations (discord schema)
```

### Module Responsibilities

#### **core** - Shared Data Layer
- **Purpose**: Shared library providing JPA entities, repositories, and enums
- **Package**: `eu.eahub.entities`, `eu.eahub.repositories`, `eu.eahub.enums`
- **Dependencies**: Spring Boot Data JPA, PostgreSQL, H2, Liquibase, Lombok
- **Schemas**: Defines entities for `core`, `social`, and `stats` schemas
- **Note**: Not executable - consumed as a dependency by gameserver and bot

#### **gameserver** - Game Master Server
- **Purpose**: Handles legacy EA game client connections via TCP/SSL sockets + provides REST APIs
- **Package**: `eu.eahub` (various sub-packages)
- **Main Class**: `eu.eahub.ServerApp`
- **Key Features**:
  - Multi-protocol socket server (SSL/TLS 1.2, SSLv3 with legacy ciphers)
  - DirtySdk protocol implementation (EA's proprietary game SDK)
  - Buddy server (EA Messenger)
  - HTTP tunnel for Nintendo WFC and EA ToS content
  - Account management, persona handling, game session tracking
  - Stats tracking for multiple game franchises (MoHH, FIFA, NFS, NHL, etc.)
  - Social features (friends, messages, feedback)
  - REST API for web interface
- **Database**: Manages `core`, `social`, and `stats` schemas via Liquibase
- **Ports**: Configurable per-game TCP/SSL ports (50+ games supported)

#### **bot** - Discord Bot
- **Purpose**: Discord integration for community engagement and game activity monitoring
- **Package**: `eu.eahub` (with discord-specific sub-packages)
- **Main Class**: `eu.eahub.DiscordBotApp`
- **Key Features**:
  - Real-time game server activity monitoring
  - Automated scoreboard image generation
  - Event logging (player connections, game sessions)
  - Channel subscription system
  - Bot status updates (player count, server IP)
- **Database**: Manages `discord` schema via Liquibase
- **Dependencies**: JDA (Discord API), Selenium (scoreboard screenshots), Thymeleaf (templates)

### Build System

The project uses **Maven** with Spring Boot.

- **Parent POM**: Defines common configuration and dependency versions
- **Module POMs**: Inherit from parent, declare module-specific dependencies
- **Build order**: `core` → `gameserver` & `bot` (bot and gameserver depend on core)

**Build all modules**:
```bash
mvn clean package
```

**Build specific module** (with dependencies):
```bash
mvn clean package -pl gameserver -am  # Build gameserver + core
mvn clean package -pl bot -am         # Build bot + core
```

### Database Architecture

The project uses **schema-based database organization**:

- **core**: Shared by gameserver and bot (accounts, personas, games, connections)
- **social**: Gameserver only (buddy system, messages, feedback)
- **stats**: Shared by gameserver and bot (game reports, player statistics)
- **discord**: Bot only (channel subscriptions, status messages, params)

**Migration ownership**:
- Core/social/stats migrations: `gameserver/src/main/resources/db/changelog/`
- Discord migrations: `bot/src/main/resources/db/changelog/`

### Deployment

**Docker images** are built via GitHub Actions:
- `ghcr.io/a-blondel/ea-nation-server/gameserver:latest`
- `ghcr.io/a-blondel/ea-nation-server/bot:latest`

Each Dockerfile uses multi-stage builds:
1. **Build stage**: Maven builds the specific module
2. **Runtime stage**: IBM Semeru JRE with the module's JAR


## Database

To manage the database schema, **Liquibase** is used. Each module has its own changelog:
- **Gameserver**: `gameserver/src/main/resources/db/changelog/db.changelog-master.yaml` (manages core/social/stats schemas)
- **Bot**: `bot/src/main/resources/db/changelog/db.changelog-master.yaml` (manages discord schema)

It is recommended to use a **postgres** database.  
You can install it on your machine or use a docker container (see `2.c Start with Docker` chapter for the docker setup,
but you can ignore the network part if you run the server without docker).

### Database Schemas and Tables

The project database is organized into **four schemas**, each grouping related tables:

#### **core** (managed by gameserver, used by gameserver + bot)
- `ACCOUNT`: User accounts
- `BLACKLIST`: Banned IPs
- `USER_SET`: User sessions tracking
- `USER_SET_MEMBER`: Members in user sessions
- `PERSONA`: Player personas (profiles)
- `PERSONA_CONNECTION`: Player connection history
- `GAME`: Game sessions (generic, not specific to a title)
- `GAME_CONNECTION`: Player connections to game sessions

#### **stats** (managed by gameserver, used by gameserver + bot)
- `MOHH_GAME_REPORT`: Detailed match/game reports for Medal of Honor Heroes 1 & 2
- `MOHH_PERSONA_STATS`: Cumulative player statistics for Medal of Honor Heroes 1 & 2
- `FIFA_GAME_REPORT`, `FIFA_PERSONA_STATS`: FIFA statistics
- `NFS_GAME_REPORT`, `NFS_PERSONA_STATS`: Need for Speed statistics
- `NHL_GAME_REPORT`, `NHL_PERSONA_STATS`: NHL statistics

#### **social** (managed by gameserver, used by gameserver only)
- `BUDDY`: Friend relationships
- `FEEDBACK`: Player feedback
- `FEEDBACK_TYPE`: Types of feedback
- `MESSAGE`: Private messages between players

#### **discord** (managed by bot, used by bot only)
- `CHANNEL_SUBSCRIPTION`: Discord channel subscriptions
- `DISCORD_STATUS_MESSAGE`: Status messages posted in Discord
- `PARAM`: Bot parameters (last fetch time, last known IP)

![db](https://github.com/user-attachments/assets/2c86280b-c3bf-4990-ac40-66d7aac93b7f)<br/>
*Database diagram (each schema is represented by a different color)*

Data samples are provided in the `db/samples` folder for a quick start :

- `basic.sql` (lightweight, suitable for most cases)
- `full.sql` (mainly for leaderboards testing)

The `dev` profile uses `db/changelog/db.changelog-master-populate.yaml` main file, which runs the `basic.sql` sample.

## Adding game Servers Dynamically

You can add new game servers on the fly by editing the `game.servers` section in `application.yml` file.  
Each server is described as an object with several properties. Below is a table describing the available properties,
whether they are optional, and their default values:

| Property     | Optional | Default | Description                                                                         |
|--------------|----------|---------|-------------------------------------------------------------------------------------|
| name         | No       | -       | Arbitrary game identifier following PLATFORM_GAMENAME pattern (e.g., PSP_MOH07)     |
| enabled      | Yes      | true    | Whether the server is enabled                                                       |
| sdk          | Yes      | ""      | Game SDKVERS number (for logic by SDK version)                                      |
| aries        | Yes      | true    | If true, server is Aries (EA Nation) type; false for Buddy (EA Messenger)           |
| p2p          | Yes      | true    | If true, server is P2P; false for dedicated                                         |
| ssl.enabled  | Yes      | true    | If enabled, creates SSL servers on TCP port + 1 for the following domain            |
| ssl.domain   | Yes      | -       | Domain name for SSL certificate (if applicable). Mandatory if SSL is enabled        |
| ports        | No       | -       | List of TCP ports for this game server                                              |
| ports[].port | No       | -       | TCP port number                                                                     |

**Notes:**

- Properties not set in `application.yml` will use the default values above.
- Game identification is done purely by port number - the port uniquely identifies the game server.
- The `name` property is an arbitrary identifier, typically following the pattern `PLATFORM_GAMENAME` based on the SSL domain (e.g., `PSP_MOH07` for `pspmoh07.ea.com`).
- To know the domain name of a game, open the eboot with an hex editor and search for "*ea.com" or PCAP with Wireshark.
- To get the port of the game, PCAP using Wireshark.

## TCP packets documentation

Please refer to [mohh-master-server's wiki](https://github.com/a-blondel/mohh-master-server/wiki/2.3-%E2%80%90-TCP-Packets)

## Game specific knowledge

[MoHH's dedicated server documentation](https://github.com/a-blondel/mohh-master-server/wiki/3-%E2%80%90-UHS)


## Development requirements - Discord bot

### Run

In IntelliJ IDEA, create a new `Application` run configuration.

**It is recommended to use the same persistent database (e.g., PostgreSQL) as for the game server, therefore avoid using the dev profile.**

To start with the `dev` profile (containing database samples), use the following command line argument:

```
-Dspring.profiles.active=dev
```

For the Discord bot to work, you need to define the appropriate environment variables :

- `DNS_NAME` : the DNS name of the server
- `DISCORD_TOKEN` : the token of the Discord bot
- `ENABLE_BOT_ACTIVITY` : set to `true` to enable the bot activity feature (current player count and DNS IP in bot status, and allows to send messages in Discord channels)
- `ENABLE_EVENTS` : set to `true` to enable the bot events feature (logs & scoreboard posting in Discord channels)

Otherwise, comment out the `DiscordBotService` methods.

If you don't use the `dev` profile, you have to define the following environment variables :

- `DB_URL` : the URL of the database
- `DB_USERNAME` : the username of the database
- `DB_PASSWORD` : the password of the database

The default scoreboard image is generated in the `report` directory. You can change the path using the `REPORTS_PATH`
environment variable.  

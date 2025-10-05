# Discord Bot Project

## Overview

This is a Discord bot built with discord.js v14 that provides a comprehensive set of features including an economy system, social interactions, moderation tools, gambling games, and server management. The bot uses a prefix-based command system (`.` prefix) and stores all data in JSON files within a local `./data` directory.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Bot Framework
- **Technology**: Discord.js v14 with Gateway Intents
- **Command Pattern**: Prefix-based commands using `.` as the command prefix
- **Rationale**: Discord.js v14 provides modern Discord API access with efficient event handling. Prefix commands offer simplicity and familiarity for users, though the bot could be extended with slash commands for better Discord integration.

### Data Persistence
- **Storage Solution**: File-based JSON storage
- **Location**: All data stored in `./data` directory with separate JSON files per feature
- **Data Files**:
  - `economy.json` - User balances and economy data
  - `marriages.json` - Marriage system data
  - `warnings.json` - Moderation warnings
  - `invites.json` - Invite tracking
  - `config.json` - Server configurations
  - `afk.json` - AFK status tracking
  - `blacklist.json` - Blacklisted users
  - `messages.json` - Message statistics
- **Rationale**: JSON files provide simplicity for small to medium-scale deployments without database setup overhead. However, this approach has scalability limitations and potential race conditions with concurrent writes.
- **Alternatives Considered**: Database solutions (PostgreSQL, MongoDB) would be better for production deployments with multiple servers or high user counts.
- **Pros**: Zero configuration, easy to read/debug, portable
- **Cons**: Not scalable, no transaction support, potential data corruption on crashes, slower I/O for large datasets

### Core Feature Modules

#### Economy System
- **Features**: Virtual currency with wallet/bank separation, daily rewards, work commands, pay transfers
- **Design**: User-based economy with persistent balances stored per Discord user ID
- **Integration**: Supports gambling games, marriage costs, and other economy-dependent features

#### Gambling Games
- **Supported Games**: Coinflip, Blackjack, Baccarat, Roulette, Slots, Plinko, Mines
- **Design Pattern**: Risk/reward mechanics integrated with the economy system
- **Purpose**: Provides entertainment and economy currency circulation

#### Social Features
- **Marriage System**: User pairing with persistent relationship tracking
- **AFK System**: Automatic status tracking when users are away
- **Fun Commands**: Ship compatibility, kiss interactions, yes/no oracle
- **Statistics**: Message counting per user per guild

#### Moderation Tools
- **Warning System**: Track user infractions
- **Blacklist**: Server-level user restrictions
- **Invite Tracking**: Monitor and attribute server invites
- **Permissions**: Admin-only commands (like addmoney) for server management

### Event Handling
- **Gateway Intents**: Guilds, GuildMembers, GuildMessages, GuildInvites, MessageContent, GuildModeration, GuildEmojisAndStickers
- **Rationale**: Comprehensive intent coverage enables all bot features including message content access (required for prefix commands), member tracking (for economy/stats), and moderation events
- **Consideration**: MessageContent is a privileged intent requiring verification for bots in 100+ servers

### State Management
- **In-Memory Caching**: Data loaded into memory on startup (economy, marriages, warnings, etc.)
- **Persistence Pattern**: Data saved to disk after modifications using `saveData()` helper
- **Guild Invites**: Separate Map structure (`guildInvites`) for tracking invite states
- **Trade-off**: Fast read access but requires careful write synchronization

## External Dependencies

### NPM Packages
- **discord.js** (v14.22.1): Official Discord API library providing gateway connections, event handling, and API interactions
- **ms** (v2.1.3): Time parsing utility for converting human-readable durations (e.g., "1d", "2h") to milliseconds, used for cooldowns and time-based features

### Discord API
- **Gateway Connection**: Real-time event streaming from Discord servers
- **Bot Token**: Required environment variable for authentication (not shown in code but needed for deployment)
- **API Version**: Discord API v10 (via discord.js v14)

### File System
- **Node.js fs Module**: Native file system operations for JSON data persistence
- **Directory Structure**: Automatic creation of `./data` directory on first run

### Future Considerations
- The architecture would benefit from migrating to a database (PostgreSQL recommended) for better scalability and data integrity
- Slash commands could be added alongside prefix commands for improved Discord UX
- Environment variables should be used for sensitive configuration (bot token, admin IDs)
- Consider implementing proper logging and error handling middleware
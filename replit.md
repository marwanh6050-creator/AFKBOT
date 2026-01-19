# Minecraft AFK Bot

## Overview

This is a Minecraft AFK (Away From Keyboard) bot built with Node.js and the Mineflayer library. The bot connects to a Minecraft server and performs automated tasks to keep a player active, including:

- Automatic authentication on servers with login plugins
- Anti-AFK functionality to prevent being kicked for inactivity
- Automated chat messages sent at configurable intervals
- Auto-reconnect capability when disconnected
- Pathfinding support for navigating to specific positions

The project includes a simple Express web server (port 3000) that serves as a keep-alive endpoint, commonly used when hosting on platforms like Replit to prevent the bot from sleeping.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Bot Framework
- **Technology**: Mineflayer - A high-level JavaScript API for creating Minecraft bots
- **Pathfinding**: Uses mineflayer-pathfinder plugin for navigation capabilities
- **Minecraft Data**: Uses minecraft-data package for version-specific game information

### Configuration System
- **File**: `settings.json` - Central configuration file for all bot settings
- **Structure**: Organized into sections for account credentials, server details, position targeting, and utility features
- **Flexibility**: Supports toggling features on/off and customizing delays/messages

### Web Server
- **Technology**: Express.js on port 3000
- **Purpose**: Keep-alive endpoint for hosting platforms that require HTTP activity
- **Route**: Single GET route at "/" returning a simple message

### Bot Features Architecture
1. **Auto-Auth**: Automatically runs login/register commands on servers with authentication plugins
2. **Anti-AFK**: Prevents idle timeouts through periodic actions (sneaking optional)
3. **Chat Messages**: Cycles through configured messages at set intervals
4. **Auto-Reconnect**: Automatically reconnects after disconnection with configurable delay
5. **Position Hold**: Optional pathfinding to maintain a specific coordinate position

### Entry Point
- **File**: `bot.js` - Main application file (obfuscated code)
- **Flow**: Initializes Express server, creates Mineflayer bot instance, loads plugins, and sets up event handlers

## External Dependencies

### NPM Packages
| Package | Purpose |
|---------|---------|
| `express` | Web server for keep-alive functionality |
| `mineflayer` | Core Minecraft bot framework |
| `mineflayer-pathfinder` | Navigation and movement automation |
| `minecraft-data` | Minecraft version-specific data and protocols |

### External Services
- **Minecraft Server**: Connects to configured server (default: Aternos-hosted server)
- **Authentication**: Supports Mojang/Microsoft account authentication

### Configuration Files
| File | Purpose |
|------|---------|
| `settings.json` | Bot configuration (credentials, server, features) |
| `launcher_accounts.json` | Minecraft launcher account storage (currently empty) |

### Network Requirements
- Outbound connection to Minecraft server on configured port
- Inbound HTTP on port 3000 for keep-alive server
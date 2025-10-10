# Architectural Overview

This document provides a high-level look at the technical architecture of the Cruxy bot. It is intended for developers and contributors who want to understand how the bot works "under the hood."

### Core Technologies
* **Language:** Python 3.10+
* **Framework:** `discord.py` (a modern, asynchronous library for the Discord API)
* **Asynchronous Model:** The entire bot is built on Python's `asyncio` library, allowing it to handle thousands of events concurrently without blocking.

### Core Philosophy: Modularity via Cogs
The project is built using `discord.py`'s **Cog** system. A Cog is a self-contained module (a Python class) that groups related commands, listeners, and state. This approach has several advantages:
* **Organization:** Logic is separated by domain (e.g., `moderation`, `ai_commands`), making the codebase clean and easy to navigate.
* **Scalability:** New features can be added by simply creating a new cog file, without disturbing existing functionality.
* **Hot-Reloading:** Cogs can be loaded, unloaded, and reloaded at runtime without needing to restart the entire bot, which is invaluable for development.

### Key Components

1.  **`bot.py` (The Entrypoint)**
    This is the main executable for the project. Its responsibilities are minimal and focused on initialization:
    * Loads environment variables (`DISCORD_TOKEN`, `GEMINI_API_KEY`) using `dotenv`.
    * Configures the main `Bot` object, including setting the command prefix and enabling the necessary Gateway Intents.
    * Iterates through the `cogs/` directory and loads each cog extension.
    * Handles the global `on_ready` event to sync application commands.
    * Contains the main `bot.run()` call that starts the bot's connection to Discord.

2.  **`database.py` (The Persistence Layer)**
    This file defines the `PersistentDB` class, which handles all communication with the database.
    * **Technology:** It uses **`aiosqlite`**, an asynchronous wrapper for SQLite.
    * **Why `aiosqlite`?** A standard SQLite library would be "blocking," causing the entire bot to freeze while waiting for a database query. `aiosqlite` allows the bot to perform database operations without interrupting its ability to respond to Discord events.
    * **Schema:** It manages two main tables: `warnings` for the moderation system and `user_data` for the leveling system (XP and levels).

3.  **The `cogs/` Directory (The Features)**
    * **`ai_commands.py`:** The most complex cog. It acts as the bridge to the external Google Gemini LLM. It handles advanced prompt engineering, asynchronous API calls, JSON parsing, and robust error handling to provide the core AI features.
    * **`moderation.py` & `general.py`:** These are primarily event-driven cogs. They use `on_message` listeners to react to user activity—filtering for profanity and awarding XP, respectively. They are the primary consumers of the `database.py` services.
    * **`events.py` & `scheduled_tasks.py`:** These cogs manage time-based logic. `events.py` uses `asyncio.sleep` for one-off, user-initiated delays (reminders), while `scheduled_tasks.py` uses the `discord.ext.tasks` library for recurring, automated background jobs.

### Example Data Flow: The `/level` Command
To illustrate how the components work together:
1.  A user types `/level` in Discord.
2.  The Discord Gateway sends an `Interaction Create` event to the bot.
3.  `discord.py` receives this event and identifies it as the `level` application command.
4.  It routes the interaction to the `level` function within the `General` cog (`cogs/general.py`).
5.  The function calls `await self.db.get_xp_and_level()`, passing the user's ID.
6.  This method in `database.py` executes an asynchronous `SELECT` query on the `user_data` table using `aiosqlite`.
7.  The database file (`bot_data.db`) returns the user's XP and level.
8.  The `level` function receives the data, calculates the XP needed for the next level, and formats it into a `discord.Embed`.
9.  The function calls `await interaction.response.send_message()` to send the embed back to the user through the Discord API.

### Future Architectural Vision
The long-term vision is to refactor this monolith into a **microservice architecture**. This would involve separating the core logic (AI, database) into a platform-agnostic **Core API** and turning the Discord-specific code into a simple **Adapter**. This would allow for the creation of new adapters for other platforms (Slack, Telegram) without duplicating the core business logic.
# Architectural Overview

This document provides a high-level look at the technical architecture of the Seromod bot. It is intended for developers and contributors who want to understand how the bot works "under the hood."

## Core Technologies

* **Language:** Python 3.10+
* **Framework:** `discord.py` (asynchronous Discord API library)
* **Asynchronous Model:** Python's `asyncio` enables handling thousands of events concurrently.

## Core Philosophy: Modularity via Cogs

The project uses `discord.py`'s **Cog** system. Each Cog is a self-contained module (Python class) grouping commands, listeners, and state. Advantages include:

* **Organization:** Logic separated by domain (`moderation`, `ai_commands`, etc.)
* **Scalability:** New features added by creating a new cog without affecting existing functionality.
* **Hot-Reloading:** Cogs can be loaded/unloaded/reloaded at runtime.

## Key Components

### 1. `bot.py` (Entrypoint)

* Loads environment variables (`DISCORD_TOKEN`, `GEMINI_API_KEY`) using `dotenv`.
* Configures the main `Bot` object with intents and command prefix.
* Loads all extensions from the `cogs/` directory.
* Handles the global `on_ready` event to sync commands.
* Runs the bot with `bot.run()`.

### 2. `database.py` (Persistence Layer)

* **Technology:** `aiosqlite` for async SQLite operations.
* Handles `warnings` and `user_data` tables.
* Supports moderation and leveling systems.

### 3. `cogs/` Directory (Features)

* **`ai_commands.py`:** Connects to Google Gemini, handles AI prompts, async API calls, and error handling.
* **`moderation.py`:** Detects profanity using `better_profanity`, issues warnings, and enforces punishments (mute, kick, ban with mute duration). Includes `!warnings` and `!resetwarnings` commands.
* **`general.py`:** Handles XP, levels, and general user interactions.
* **`events.py` & `scheduled_tasks.py`:** Manage one-off and recurring time-based tasks.
* **`server_edit.py`:** Manages server configurations and updates.

## Example Data Flow: The `/level` Command

1. User types `/level`.
2. Discord Gateway sends an `Interaction Create` event.
3. `discord.py` routes it to the `level` function in `general.py`.
4. The function calls `self.db.get_xp_and_level(user_id)`.
5. `database.py` executes an async `SELECT` on `user_data`.
6. Returns XP and level.
7. `level` formats an embed and sends via `interaction.response.send_message()`.

## Moderation Flow

1. Message is detected in `on_message`.
2. `better_profanity` checks content.
3. Warnings fetched from the database.
4. Depending on warning count and server settings, the bot may:

   * Mute (for configured duration)
   * Kick
   * Ban
5. Database updated with new warning count.

## Future Vision

* Refactor to **microservice architecture**:

  * Core logic (AI, DB) as a platform-agnostic **Core API**
  * Discord adapter handles platform-specific logic
* Enables multi-platform support (Slack, Telegram) without duplicating core logic.

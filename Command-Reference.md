#Seromod Bot Command Reference

This page provides a detailed list of all commands available in the Seromod bot.

---

## AI Commands (`cogs/ai_commands.py`)

### `/buildserver`

Generate an entire server layout based on a natural language theme.

* **Usage:**
  `/buildserver theme:<your_theme>`
* **Parameters:**

  * `theme` (Required): A descriptive theme for the server.
* **Workflow:**

  1. AI generates a plan including roles, categories, and channels.
  2. Bot displays a preview with "Confirm" and "Cancel" buttons.
  3. If confirmed, the bot builds the server.
* **Example:**
  `/buildserver theme:A collaborative hub for indie game developers`

### `@Seromod` Chat

Direct context-aware conversation with Seromod's AI.

* **Usage:**
  `@Seromod <your_message_or_question>`
* **Notes:** Maintains a short-term memory of the conversation in the channel.

---

## Moderation (`cogs/moderation.py`)

### Automatic Profanity Filter

Listens to messages and deletes those containing profanity. Warnings are issued, and after reaching the warning limit, the user can be muted, kicked, or banned (based on settings).

### `/set_moderation`

Set the moderation configuration for the server.

* **Usage:**
  `/set_moderation warning_limit:<number> punishment:<mute/kick/ban> mute_duration:<minutes_optional>`
* **Permissions:** Administrator
* **Notes:** The bot supports selecting the type of punishment and setting mute duration.

### `!warnings [user]`

Check a user's current warnings.

* **Usage:**
  `!warnings @User`
* **Permissions:** Kick Members

### `!resetwarnings [user]`

Reset a user's warnings to zero.

* **Usage:**
  `!resetwarnings @User`
* **Permissions:** Kick Members

---

## General Commands (`cogs/general.py`)

### `/level`

Check your current server activity level and XP.

* **Usage:**
  `/level`

### `/afk [message]`

Set an AFK message. Bot notifies others if someone mentions you.

* **Usage:**
  `/afk message:Taking a break, will be back later.`
* **Parameters:**

  * `message` (Optional) – Custom AFK message. Defaults to "I'm currently away."

---

## Event Commands (`cogs/events.py`)

### `/event`

Schedule an event and post an announcement. Sends a reminder ping shortly before.

* **Usage:**
  `/event name:<event_name> date:<YYYY-MM-DD> time:<HH:MM> description:<details>`
* **Parameters:**

  * `name` (Required)
  * `date` (Required, YYYY-MM-DD)
  * `time` (Required, HH:MM 24-hour)
  * `description` (Required)
  * `reminder_minutes` (Optional, defaults 15)
  * `ping_role` (Optional)

---

## Reaction Role Commands (`cogs/admin.py`)

### `/reactionrole`

Setup a reaction role message.

* **Usage:**
  `/reactionrole message:<text> emoji_role_pairs:<emoji1>:<role1>,<emoji2>:<role2>`
* **Permissions:** Administrator
* **Notes:** Users can react to the message to get assigned roles.

---

## Server Management Commands (`cogs/server_edit.py`)

### `/serveredit`

Edit server categories, channels, and roles dynamically.

* **Usage:**
  `/serveredit action:<create/edit/delete> target:<role/category/channel> name:<new_name>`
* **Permissions:** Administrator

### `/serverinfo`

Get detailed information about the server including member count, roles, channels, and active events.

* **Usage:**
  `/serverinfo`

---

All commands require the bot to have proper permissions in the server. Slash commands can be used by mentioning the bot and filling parameters in Discord's GUI. Prefix commands use `!` and are mainly for moderation operations.

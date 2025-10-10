# Command Reference

This page provides a detailed list of all commands available in the Cruxy bot.

---

## AI Commands (`cogs/ai_commands.py`)

### `/buildserver`
The flagship feature of Cruxy. This command generates an entire server layout based on a natural language theme.

* **Usage:** `/buildserver theme:<your_theme>`
* **Parameters:**
    * `theme` (Required): A descriptive theme for the server you want to create.
* **Workflow:**
    1.  The AI generates a plan including roles, categories, and channels with appropriate permissions.
    2.  The bot displays a preview of the plan with "Confirm" and "Cancel" buttons.
    3.  If confirmed, the bot executes the plan and builds the server structure.
* **Example:** `/buildserver theme:A collaborative hub for indie game developers`

### `@Cruxy` Chat
Engage in a direct, context-aware conversation with the bot's AI.

* **Usage:** `@Cruxy <your_message_or_question>`
* **How it works:** Simply mention the bot at the start of your message. The bot maintains a short-term memory of the conversation in that channel.

---

## Moderation (`cogs/moderation.py`)

### Automatic Profanity Filter
This feature runs automatically. It listens to all messages and will delete any containing profanity, issuing a warning to the user. After 3 warnings, the user is automatically kicked.

### `!warnings [user]`
*Note: This is a prefix command.*
Checks the current warning count for a user.

* **Usage:** `!warnings @User`
* **Permissions:** Requires "Kick Members" permission.

### `!resetwarnings [user]`
*Note: This is a prefix command.*
Resets a user's warning count to zero.

* **Usage:** `!resetwarnings @User`
* **Permissions:** Requires "Kick Members" permission.

---

## General Commands (`cogs/general.py`)

### `/level`
Check your current server activity level and XP.

* **Usage:** `/level`

### `/afk [message]`
Set an AFK message. The bot will post this message if someone mentions you. Your AFK status is removed the next time you send a message.

* **Usage:** `/afk message:Taking a break, will be back later.`
* **Parameters:**
    * `message` (Optional): The custom message to display. Defaults to "I'm currently away."

---

## Event Commands (`cogs/events.py`)

### `/event`
Schedules a new event and posts an announcement. It will also send a reminder ping shortly before the event starts.

* **Usage:** `/event name:<event_name> date:<YYYY-MM-DD> time:<HH:MM> description:<details>`
* **Parameters:**
    * `name` (Required): The name of the event.
    * `date` (Required): The date in YYYY-MM-DD format.
    * `time` (Required): The time in 24-hour HH:MM format (assumed to be UTC).
    * `description` (Required): A short description of the event.
    * `reminder_minutes` (Optional): How many minutes before the event to send a reminder. Defaults to 15.
    * `ping_role` (Optional): A role to ping in the announcement and reminder.


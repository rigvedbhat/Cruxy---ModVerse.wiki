# Cruxy Wiki - Getting Started

## For Developers (Running Locally)

### 1. Clone the Repository

```bash
git clone https://github.com/rigvedbhat/Cruxy---ModVerse.git
cd Cruxy---ModVerse
```

### 2. Set Up Python Environment

* Install Python 3.10 or higher.
* Create a virtual environment (recommended):

```bash
python -m venv .venv
```

* Activate the environment:

  * Windows: `.venv\Scripts\activate`
  * Linux/macOS: `source .venv/bin/activate`

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

If you don’t have a `requirements.txt`, run:

```bash
pip install discord.py google-generativeai aiosqlite python-dotenv better-profanity
```

### 4. Create Environment Variables

Create a `.env` file in the project root with:

```env
DISCORD_TOKEN=your_discord_bot_token
GEMINI_API_KEY=your_gemini_api_key
```

### 5. Run the Bot

```bash
python bot.py
```

You should see messages indicating the bot is connected and cogs are loaded.

---

## For General Users (Inviting & Using the Bot)

### 1. Invite Cruxy to Your Server

1. Go to the [[bot invite link](https://discord.com/oauth2/authorize?client_id=1361039241760604261&permissions=8&scope=bot)](https://discord.com/oauth2/authorize?client_id=1361039241760604261&permissions=8&scope=bot).
2. Select your server.
3. Give the bot Administrator permissions (recommended).

### 2. Enable Required Intents

* Go to **Server Settings > Roles > Cruxy**.
* Make sure **Administrator** or **Manage Roles**, **Manage Channels**, **Read Message History**, and **Send Messages** are enabled.

### 3. Using Cruxy Commands

* Cruxy uses **slash commands** and **prefix commands** (`!`) for certain admin actions.

#### Examples:

* **Build a Server:**

```
/buildserver theme: A futuristic tech startup server
```

* **Chat with AI:**

```
@Cruxy How can I engage my community better?
```

* **Schedule Event:**

```
/event name: Team Meeting date: 2025-10-15 time: 18:00 description: Weekly progress check
```

* **Check Level:**

```
/level
```

* **Admin Sync Commands (Owner only):**

```
!sync
```

---

### 4. Database Setup

* Cruxy automatically creates SQLite databases for warnings, levels, and server data.
* No manual setup required unless migrating or backing up.

### 5. Troubleshooting

* Bot not responding: Ensure intents are enabled and the bot has permissions.
* AI commands failing: Check `.env` for correct `GEMINI_API_KEY`.
* Permission errors: Ensure bot role is above all roles it needs to manage.

---

### 6. Next Steps

* Explore all `/` commands using `/help`.
* Set moderation settings with `/set_moderation`.
* Customize AI experience and server structures with `/buildserver` themes.
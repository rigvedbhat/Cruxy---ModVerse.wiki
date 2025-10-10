# Getting Started with Cruxy

This guide provides a detailed walkthrough for setting up Cruxy on your own machine for development or self-hosting.

### Step 1: Prerequisites
- **Python 3.10 or higher**.
- **Git** installed on your system.

### Step 2: Create the Discord Application
1.  Navigate to the [Discord Developer Portal](https://discord.com/developers/applications).
2.  Click **"New Application"** in the top right. Give it a name (e.g., "Cruxy Dev").
3.  Go to the **"Bot"** tab on the left-hand menu.
4.  Click **"Add Bot"** and confirm.
5.  Click **"Reset Token"** to reveal your bot's token. Copy this `DISCORD_TOKEN` and save it somewhere secure. **Do not share this token.**
6.  Scroll down to the **"Privileged Gateway Intents"** section. Enable both:
    * ✅ **SERVER MEMBERS INTENT**
    * ✅ **MESSAGE CONTENT INTENT**

### Step 3: Get Your Gemini API Key
1.  Navigate to [Google AI Studio](https://aistudio.google.com/app/apikey).
2.  Click **"Create API key in new project"**.
3.  Copy your `GEMINI_API_KEY` and save it.

### Step 4: Local Setup & Installation
1.  Clone the repository to your local machine:
    ```sh
    git clone [https://github.com/your-username/Cruxy--ModVerse.git](https://github.com/your-username/Cruxy--ModVerse.git)
    cd Cruxy--ModVerse
    ```
2.  Install the required Python libraries:
    ```sh
    pip install discord.py google-generativeai aiosqlite python-dotenv better-profanity

    ```
3.  Create a file named `.env` in the root of the project. This file stores your secret keys. Add the following lines, pasting in the keys you saved earlier:
    ```env
    DISCORD_TOKEN=PASTE_YOUR_DISCORD_TOKEN_HERE
    GEMINI_API_KEY=PASTE_YOUR_GEMINI_API_KEY_HERE
    ```

### Step 5: Invite the Bot to Your Server
1.  In the Discord Developer Portal, go to **"OAuth2" -> "URL Generator"**.
2.  Select the following scopes:
    * `bot`
    * `applications.commands`
3.  Under "Bot Permissions", select **"Administrator"**. This is the easiest way to ensure the bot has all the permissions it needs to function.
4.  Copy the generated URL at the bottom of the page, paste it into your browser, and select the server you want to add the bot to.

### Step 6: Run the Bot
You're all set! Run the main bot file from your terminal:
```sh
python bot.py
```
You should see a confirmation message in your terminal that the bot has logged in and synced its commands.


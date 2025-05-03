# ⚙️ Installation & Setup Guide — Caine

Welcome to the official setup guide for Caine, your modular, security-first Discord bot. This guide will walk you through installing and configuring the bot from scratch.

---

## 🧱 Prerequisites

**Before you begin, ensure you have the following:**

* ✅ Node.js (v18 or later) installed
* ✅ Git installed
* ✅ A Discord bot token (How to get one?)
* ✅ A .env file with your bot credentials (explained below)

---

## 🚀 1. Clone the Repository

```bash
git clone https://github.com/your-username/caine-bot.git
cd caine-bot
```

---

## 📦 2. Install Dependencies

```bash
npm install
```
If you're in development mode, you can also install optional dev tools like nodemon:
```bash
npm install --save-dev nodemon
```

---

## 🔐 3. Configure Environment Variables

Create a `.env` file in the root of the project:
```ini
# .env
DISCORD_TOKEN=your_bot_token_here
CLIENT_ID=your_application_client_id
GUILD_ID=your_testing_guild_id
```

> [!TIP]
> Never commit .env to Git. It contains sensitive keys.

---

## 📂 4. File Structure Overview

```bash
caine/
├── commands/           # Slash command modules
├── events/             # Discord.js event listeners
├── config/             # Runtime settings (e.g., raid mode)
├── utils/              # Helper utilities
├── .env                # Your secrets (not committed)
├── index.js            # Main entry point
├── deploy-commands.js  # Slash command deployment
└── package.json        # Project metadata and scripts

```

---

## 🧪 5. Run the Bot
```bash
node index.js
```

For development with hot-reloading:

```bash
npx nodemon index.js
```

---

## 🛠️ 6. Slash Command Deployment

To register commands (first run or after changes):

```bash
node deploy-commands.js
```

> [!NOTE] 
> Registers all slash commands using your `GUILD_ID`. For global deployment, remove `guild` scope.

---

## 🧼 7. (Optional) Linting & Formatting

To add ESLint:

```bash
npm install eslint --save-dev
npx eslint --init
```

To use Prettier:

```bash
npm install prettier --save-dev
npx prettier --write .
```

---

## ✅ You're Done!

Caine should now be online and responding in your server.
> 🧪 Try typing `/status` to confirm everything works!

---

## 🆘 Troubleshooting

* ❌ Bot not responding?

    * Check your token

    * Ensure the bot is added to the server with correct permissions

    * Run `deploy-commands.js` again

* ❌ Errors on launch?

    * Try `npm install` again

    * Check Node.js version (`node -v`)
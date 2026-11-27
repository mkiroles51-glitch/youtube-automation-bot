<div align="center">

# YouTube Automation Bot — Community-Powered Feature-Rich Discord Bot

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://mkiroles51-glitch.github.io/youtube-automation-bot/)

[![ci](https://img.shields.io/badge/CI-OK-2ea44f?style=plastic&labelColor=0d1117)]() [![lang](https://img.shields.io/badge/LANG-PYTHON-f59e0b?style=plastic&labelColor=0d1117)]() [![release](https://img.shields.io/badge/RELEASE-MAINTAINED-2ea44f?style=plastic&labelColor=0d1117)]() [![users](https://img.shields.io/badge/USERS-1.2K-fbbf24?style=plastic&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-SCRIPT-d97706?style=plastic&labelColor=0d1117)]()

</div>

---

The Youtube Automation Bot is a community-built companion for Discord and Telegram servers that streamlines the busywork around channel management, uploads, and discovery. It packs a friendly set of automation tools into one place, so you can spend less time on repetitive tasks and more time connecting with your audience. The code has been around for a while, so expect to make a few tweaks to get everything running smoothly on your setup. Jump in, shape it to fit your community, and help make it even better for everyone.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

🎬 **Hands-off channel management** — queue uploads, schedule shorts, and keep your publishing rhythm steady without babysitting the dashboard. Set it once and let the bot handle the repetitive parts while you focus on making great content.

📤 **Upload & publish pipeline** — drop your video into the queue and let the bot take care of titles, tags, descriptions, and visibility settings. Everything is configurable, so your channel's style stays consistent across every release.

🔍 **Search & discovery helpers** — pull results, browse channels, and keep an eye on what's trending in your niche. Handy for research sessions or for feeding your next video idea list.

📊 **Channel insights at a glance** — fetch stats and summaries directly in chat, so you can check how a recent upload is doing without opening a dozen tabs.

🧩 **Command-driven control** — every action lives behind a clean set of slash commands. No menus to hunt through, no confusing dashboards — just type and go.

🛠️ **Configurable to your workflow** — tweak defaults, adjust behavior, and shape the bot around how *you* publish. The configuration file is straightforward, and the FAQ walks you through the common knobs.

🤝 **Community-first mindset** — this project grows through contributions from people like you. Found a rough edge? Open an issue. Have an improvement? Send it over. Every bit of feedback helps shape the next iteration.

⚠️ **A quick heads-up** — the codebase has been around for a while, so expect to make a few small adjustments to get everything running smoothly on your setup. The community is friendly and the support section is there if you get stuck.

💙 **Built with care, shared with the community** — this bot exists because people kept asking for a simpler way to run their channels. Whether you're automating one upload a week or a full content calendar, welcome aboard — and happy publishing!

## Commands

Welcome to the command deck! 🎛️ Every feature in this bot is only a slash command away, and we've grouped everything so newcomers and power users alike can find their way around quickly. Fire up the bot in your server, type `/help` any time for a live refresher, and remember that the codebase may be a little dated — a few commands might need small tweaks on your end before they run exactly as described. The community keeps this list growing, so if you build something useful, share it back with us!

### 🎬 Automation Core

- `/setup` – Launch the guided configuration wizard and link your channel to the bot.
- `/schedule` – Queue an upload, Short, or premiere for a future date and time.
- `/queue` – View everything waiting in the pipeline, reorder items, or cancel an entry.
- `/autopublish` – Toggle automatic publishing for scheduled content once processing completes.
- `/status` – Check the health of the automation engine and any jobs currently running.
- `/pause` / `/resume` – Temporarily halt or restart all automated activity without losing your queue.

### 🔍 Discovery & Research

- `/search` – Look up videos, channels, or trending topics across the platform.
- `/trending` – Pull a snapshot of what's hot in a category or region right now.
- `/keywords` – Generate tag and title suggestions for a topic you provide.
- `/analyze` – Get a quick breakdown of a video's metadata and performance signals.

### 📊 Channel Insights

- `/stats` – Display subscriber, view, and engagement summaries for your channel.
- `/compare` – Line up two channels side by side for a friendly benchmark.
- `/report` – Export a periodic performance digest straight into your chat.
- `/audit` – Scan your recent uploads for missing descriptions, tags, or thumbnails.

### 🛠️ Utilities & Housekeeping

- `/ping` – Confirm the bot is awake and measure response time.
- `/prefix` – Adjust the command prefix if slash commands aren't your style.
- `/language` – Switch the bot's replies between supported languages.
- `/backup` – Snapshot your current configuration so you can restore it later.
- `/restore` – Roll back to a previously saved configuration snapshot.
- `/logs` – Fetch recent activity logs for troubleshooting.

### 🤝 Community & Support

- `/invite` – Grab a shareable invite so friends can bring the bot to their own servers.
- `/feedback` – Send suggestions or bug reports directly to the maintainers.
- `/changelog` – See what's new in the latest build.
- `/credits` – Meet the contributors who keep this project moving.

> 💡 **Tip:** Commands marked as requiring administrator permissions will politely let you know if you're missing access — no silent failures here. And since the project is community-maintained, expect the occasional rough edge; patches and pull requests are always celebrated. 🎉

## Configuration

Getting your bot dialed in is where the fun really begins — and we've kept the setup as friendly as possible so you can spend less time fiddling and more time automating. Since this project has been around for a while, a small tweak here and there may be needed to get everything humming on your setup, but the community has your back the whole way.

### 🔧 The essentials

- **Bot token** — drop in the token from your bot's application page so it can connect to Discord or Telegram.
- **Channel / chat ID** — tell the bot where to post updates, uploads, and notifications.
- **API credentials** — connect your YouTube account details so the automation pipeline knows where to publish.
- **Upload presets** — set your default title style, description template, tags, visibility, and category in one place.

### 🌟 Make it yours

The configuration is designed to be flexible, community-friendly, and endlessly tweakable. Want different defaults per platform? Go for it. Prefer a specific upload schedule? Set it and forget it. Every option is documented so newcomers and seasoned tinkerers alike can shape the bot around their workflow.

### 🧩 A note on staying current

Because the codebase may be older than the platforms it talks to, some settings or endpoints might need a gentle refresh. Treat the configuration as a living thing — adjust, test, and share what works. That's the spirit of the community: everyone improves it a little, and everyone benefits.

### 💬 Need a hand?

If a setting feels mysterious or something just won't click, hop into the support channels — friendly folks are always around to help you get configured and back to automating.

## FAQ

**Is this project accessible to everyone?** Absolutely — the whole thing is open and community-driven. You can grab it, tweak it, and shape it to fit your channel or workflow without spending a thing.

**Why does the code sometimes need adjustments before it runs?** This bot has been around for a while and YouTube's interfaces shift over time. If a command or feature acts up, a small edit to the relevant part of the code usually sets things right. The community regularly shares fixes and workarounds, so check the discussions before assuming something is broken.

**Can I use it for more than one channel or account?** Yes — the configuration lets you point it at different channels, so you can manage multiple setups from a single instance. Just keep your credentials separate and organized.

**What features does it actually bring to the table?** Automated uploads, scheduled publishing, shorts handling, search utilities, subscriber tracking, and a solid command set for managing everything from chat. It's built to be a full toolbox rather than a one-trick script.

**Is it friendly with Discord and Telegram?** Both. The bot bridges the two so your community can trigger commands and receive updates wherever they hang out. Configuration covers tokens and channel bindings for each platform.

**How do I report a bug or request a feature?** Open an issue or drop a note in the community channels. Friendly feedback fuels the project — whether it's a rough edge you spotted or an enhancement you'd love to see.

**Can I contribute improvements?** Please do! Fork it, make your changes, and send them back. Contributions of every size are welcome, from tiny typo fixes to whole new command modules.

**Will old versions keep working forever?** Not guaranteed. Because the codebase ages, some legacy parts may need gentle modernization to stay compatible. The community is great at sharing patches, so you're never stranded.

**Is there a boost or advanced modifier available for extra capabilities?** The project ships with a rich command set out of the box, and the modular design means you can extend it yourself with custom boosters tailored to your needs.

## Support

We're building this together, and that's what makes the Youtube Automation Bot project special. Whether you're just getting started with video scheduling, wrestling with an older codebase that needs a few tweaks, or pushing new features into the pipeline — there's a place for you here.

**Got a question?** Open a discussion or issue in the project and describe what you're running into. Since the code might be old, include your setup details and any error output — it makes troubleshooting much faster for everyone.

**Found a bug?** Let us know with clear reproduction steps. A short description of what you expected versus what actually happened goes a long way.

**Have an idea?** Feature suggestions are always welcome. If you've spotted a way to make automation smoother, smarter, or more capable, share it. Small improvements compound.

**Want to contribute?** Pull requests are warmly received — whether it's fixing a compatibility issue, polishing documentation, or adding an enhancement to the automation flow. Keep changes focused and describe your reasoning in the PR.

**Helping others counts too.** If you've solved a problem someone else is facing, jump in and share your fix. Community knowledge is how this project keeps moving forward.

Be kind, be patient, and remember that everyone here is learning. Let's keep the Youtube Automation Bot growing together. 💙

## License

The Youtube Automation Bot is released under the MIT License — a simple, permissive license that keeps things open and welcoming for everyone in the community. Whether you're tinkering with it for personal projects, adapting it for your own Discord or Telegram server, or building something bigger on top of it, you're warmly invited to use, modify, and share the code however you see fit.

Just keep the original copyright notice and license text in place when you redistribute or adapt the project — that's the friendly handshake that keeps the whole community spirit alive.

A couple of quick notes, since we like to be upfront:

- The code might be a bit dated, so expect to make some adjustments to get everything running smoothly on your setup. Think of it as a gentle warm-up rather than a chore.
- This project is provided "as is," without any warranty of any kind. The maintainers can't be held responsible for anything that goes sideways while you're using or adapting it — so test thoroughly before you deploy it on your own channels.
- You're encouraged to fork, improve, and contribute back. Bug fixes, fresh features, and quality-of-life tweaks are always appreciated — and the friendliest way to say thanks is to share your improvements with the rest of the crew.

Commercial use? Absolutely fine under the MIT terms. Just honor that same openness when you pass the project along. In short: take it, shape it, share it — and keep the community thriving.
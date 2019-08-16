# Requirements
  1. `git` - https://git-scm.com/downloads
  2. `node` and `npm` (v10.0.0 or higher) - https://nodejs.org
  3. Discord Canary (No Stable or PTB support)
     - Windows: https://discordapp.com/api/download/canary?platform=win
     - Linux: https://discordapp.com/api/download/canary?platform=linux
     - MacOS: https://discordapp.com/api/download/canary?platform=osx

# Installation steps
  1. `git clone https://github.com/powercord-org/powercord`
  2. `cd powercord`
  3. `npm i`
  4. `npm run plug` <sup>(Side note: if you're on Linux, you need root perms for this command)</sup>
  5. Completely kill your Discord Client (right click system tray icon -> Quit DiscordCanary)
  6. Start Discord back up and Powercord should be injected!

# Unistallation steps
  1. `npm run unplug` <sup>(Side note: if you're on Linux, you need root perms for this command)</sup>
  2. Completely kill your Discord Client (right click system tray icon -> Quit DiscordCanary)
  3. Start Discord back up and Powercord should no longer be here

Make sure to do this **before deleting Powercord files**, else you'll end up with a corrupted Discord installation!

# Installation Video
This video has been recorded on Windows, but the installation process is the same on all platforms
![video](https://cdn.discordapp.com/attachments/547839020462506014/574649391286190116/output.gif)
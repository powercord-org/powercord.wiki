The Spotify modal is a small box on top of the user information bar that'll act as a small remote control module. It aims to remove the need of having Spotify open on your monitor at all times, as you'll be able to control Spotify straight from Discord. And it gets darn close, if I have to say so myself.  

# Setup
The Spotify modal ships with Powercord by default - and will work out of the box, _to some extent_.  
By default, the modal will use Spotify access tokens provided by Discord, but unfortunately, their tokens are missing certain scopes for functionality the modal would otherwise be able to offer.  
And for that reason, by default, the Songs and Albums submenu items **will not be able to work** until you set up the custom authorization flow. You also won't be able to see privated playlists under the Playlists submenu item.  

Luckily, setting up the custom authorization flow is simple:  
1. Visit https://powercord.aetheryx.xyz/
2. Log in with Discord in the upper right hand corner
3. Go to `My Account` in the upper right hand corner and authenticate with Spotify
4. With Powercord enabled, go into User Settings -> Powercord general settings -> `Link it now` (that will get your Spotify token for you)
5. Restart your Discord client (`Ctrl`+`r`).

# Usage
When untouched, the modal looks like this:  
<img src="https://discord.coffee/0bc287.png" width="400px">

and upon hovering the bottom progress bar, a seek handle is revealed - allowing you to seek to timestamps in the song:  
<img src="https://discord.coffee/298fa5.png" width="400px">

The majority of the functionality is accessed through the right click context menu. Right clicking the modal anywhere brings up a menu:  
<img src="https://file.z0ne.moe/e7acbe.png" width="420px">

The menu suboptions are pretty self explanatory - see [this](https://discord.coffee/e9fa4e.gif) gif.  


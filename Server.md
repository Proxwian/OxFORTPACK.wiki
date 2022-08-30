# Public test server

## Joining

You can join server using OxfortPack-0.8.0 or OxfortPack-0.8.1 version via button in Multiplayer menu.
Status of the server displaying in main menu at the button "Multiplayer", also you can view number of gamers in Multiplayer menu, if server online.

## Auth

Server using offline mode by default, so we integrated new auth system in client. It does not require any third party registration or remembering any auth details/login, etc. But has one simple mechanic described below...

At first time you opened Multiplayer menu, you can see prompt for entering your unical player code (or custom uuid) used for authorization on server. You can enter your unic code, or use random generated with button "R" on the right side of input field. **WARNING! Do not tell anybody that code, if you don't want to have your account on server be stealed. Keep that code somewhere and don't lose it, you will need it when you need to reinstall client*.**

That uuid will be saved on server when you first join server with your player name. From this time, you can join server only with that unic pair: nickname-uuid, which protect your account from being stealed or griefed. 

*If you don't write down your uuid at that point and don't remember it, don't be worry - it lie down at your minecraft folder, filename is .sl_password

## Skin system

  You can set your skin using command /skin set web classic <url>, where <url> is link to image from site https://namemc.com/

  To find required link to favourite skin follow these steps:

1. Open skin web page on site https://namemc.com/minecraft-skins (for example, "https://namemc.com/skin/b2dbcf179d6af339")
2. Find blue button "Download" and right click on it
3. Press "Copy Link" (example result: "https://s.namemc.com/i/b2dbcf179d6af339.png")
4. Join server
5. Paste command in game chat /setskin <url> (example: "/setskin https://s.namemc.com/i/b2dbcf179d6af339.png")

> Also you can set player skin by player name: **/skin set mojang <nickname>**
>
> Or random: **/skin set random**

## Claim your territory

You can claim your territory using mod FTB Chunks, which protect selected chunks from being grieved and blocks all inventory interactions in it.

Number of chunks you can protect based on your Rank (see Ranks section below).

To open claiming interface, open Map (key "J" be default) and click to FTB Chunks icon on right middle side of screen. Then select chunks you want to claim with left click. Also you can remove chunk protection with right click button.

## Ranks

Ranks on server set based on your played time on server, here's a full list of them:
1) Default - Initial rank, 0 chunk, white nickname color
2) Traveller - 2 hours playtime, 1 chunk, gray nickname color
3) Nomad - 1 day playtime, 3 chunks, blue nickname color
4) Settler - 7 days playtime, 9 chunks, green nickname color
5) Feudal - 14 days playtime, 25 chunks, yellow nickname color
6) Lord - 30 days playtime, 49 chunks, purple nickname color
7) Duke - 90 days playtime, 144 chunks, cyan nickname color

## Parties

You can create party for your private territory using FTB Teams mod (icon in left upper edge of screen in inventory menu). Here you can rename your party, invite members, change party color, allies mode, join other parties using friendly interface.

## Voice chat

To use voice chat interface, press F4 (by default). Here you can create or join voice room and change voice mod settings (don't forget to enable interface elements, which disabled in pack by default). Also you can use buttons ':' and '"' to mute your own mic/voice chat sound (if enabled in menu).

## World limits

## Server rules


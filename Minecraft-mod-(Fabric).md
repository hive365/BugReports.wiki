## Installing

> ### Simple method (Vanilla)
> Download the [curseforge app](https://curseforge.overwolf.com/), Navigate to the Minecraft tab in the app. From here, click "Browse Modpacks" and search for "Hive365 Vanilla" then install and launch as you usually would.

> ### Alternate method (Modded)
> Download the latest version of the mod from the Hive365 Discord / [Curseforge page](https://www.curseforge.com/minecraft/mc-mods/hive365-radio-mod-fabric). If you are already using a Fabric modpack just plonk this mod in the mods folder, otherwise create a [FabricMC](https://fabricmc.net/use/) Minecraft instance for the correct Minecraft version, launch the game to generate the mods folder and then add the Hive365 mod into the mods folder. Make sure to also include the [FabricAPI](https://www.curseforge.com/minecraft/mc-mods/fabric-api) mod in this same folder.

**Q&A:**
* **Can I play on Forge servers with this mod installed** - No
* **I get kicked from a server with this installed? What happened?** - Some vanilla servers regretfully block users who use Fabric. This is normally for anti-cheat purposes. This is very rare though.
* **Why has the in-game music stopped?** - The Hive365 radio plugin overrides Minecraft's in-game music for obvious reasons.

## Unlocking interactions & album art
When you first start by default you will only be able to listen to the radio and view song info. To enable full functionality read through and understand our [terms and conditions](https://hive365.co.uk/terms) and then type `/hive365 accept` if you wish to accept.  
  
If you have set commands to be disabled then check out the `t&c_agreement.properties` file within the Hive365 config folder for your game instance.

## Interactions
All interactions are sent to the presenters control panel, by default your IGN is used to link these but you can disable this in the settings page by turning the `Anonymous session ID` on which will give you a unique random name.

- **Choon/Poon** - Equates to liking or disliking a song 
- **DJFtw** - You like the presenter
- **Request** - Request a song
- **Shoutout** - Send a shoutout to the presenter
- **Song URL** - Get a universal song URL for the current track if one is available

If you want to chat with the presenters or other community members feel free to jump on our discord as well (link available on the settings page)

## Volume controls
The radio player overrides the default Minecraft music so to change the volume you can simply adjust the music slider as you normally would within game

## Settings page
- **Anonymous session ID** - If enabled instead of associating interactions with your in game name it will choose a random one
- **Album Art** - Whether the mod should retrieve and display album art
- **Radio Hud** - Whether the radio hud should be displayed or not, if disabled new songs will instead show up briefly in the action bar. Commands are still available within game to use, to view them all type `/hive365`. To list information on a song use `/hive365 info`.
- **Commands** - Enable or disable commands. In general we recommend you don't touch this since there isn't a large benefit to disabling commands but if an in-game command conflicts with one from this mod such as `/reconnect` you can disable commands to fix this issue

## Help, something went wrong
If the stream drops or you get some weird issues playing audio you can press the `reconnect radio player` button. We have tried to make the mod as stable and reliable as possible but we know even in a best case scenario it is possible for it to drop out.  
  
If you cannot connect to the stream with WIFI enabled or there is an issue with GUI, commands, the mod crashes etc... you can [report this](https://github.com/hive365-bug-reports/Reports/issues/new?assignees=&labels=bug&template=bug-report--game-plugin-.md&title=) and we will try to resolve it, remember the more info you provide the easier it is for us to fix.

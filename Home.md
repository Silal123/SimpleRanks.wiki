**If you need help contact me on my socials:**
- Discord: silal
- Minecraft: Silal
- Stats: https://bstats.org/plugin/bukkit/SimpleRanks

## Features
- create custom ranks
- assign ranks to players
- custom chat format for messages
- create custom join or quit messages
- assign ranks to groups with permissions
- PlaceholderAPI support

## Commands
A list of all existent commands.

**/sr** - opens the gui if you have permission <br>
**/sr help** - show help menu <br>
**/sr gui** - opens the gui <br> 
**/sr rank create {name} {color}** - is used for rank creation! <br>
**/sr rank delete {name}** - is used to delete Ranks <br>
**/sr rank info {name}** - is used to collect the Informations of a rank <br>
**/sr rank list** - is used too lookup all Ranks <br>
**/sr rank modify {moveUp/moveDown}** - is used to set the rank position higher or lower <br>
**/sr rank modify {key} {value}** - is used for further rank Modification <br>
**/sr config {key} {value}** - is used for Default configurations <br>

**/broadcast {rank} {message}** - to broadcast a message to a specific rank

**/rank {playerName} get** - is used to get the rank of a player <br>
**/rank {playerName} set {rank}** - is used to set the rank of a player <br>
^ Optional {timer} if enabled
<br>
<br>
## Config
A guide how to write the config.json!

**DefaultConfig:** <br>
<pre>
{
  "defaultRank": "Player", //Name of the default Rank
  "defaultGroup": "Default", //Name of the default Group every Rank gets assignerd
  "rankTimer": false, //If the rank timer is enabled (/rank <name> set <rank> <timer>) <- this timer option
  "rank": {
    "chatFormat": "%rank_color%%rank_dpname% \u00268»\u0026f %player_name%\u00268:\u00267 %message% ", //Format of the chat messages
    "chatRank": true, //If the chat format is enabled
    "teamSeparator": "§7»", //The seperator in the tablist between the rank and name
    "teamRank": true, //If the rank in tab list is enabled
    "teamRankPlayerNameColor": "f", //The color of the playername in tablist
    "quitMessage": true, //It the quit message is enabled
    "quitMessageFormat": "\u0026c- %rank_color%%player_name% ", //Format of quit message
    "joinMessage": true, //If the join message is enabled
    "joinMessageFormat": "\u0026a+ %rank_color%%player_name% " //Format of the join message
  }
}
</pre>

**defaultRank** <br>
The defaut rank is automaticly created on reload/get

**rankTimer** <br>
This is used to turn on the /rank {player} set {rank} {time} <- time or turn it off

**rank.chatFormat** <br>
Is the format of messages in Chat.

How to use the Values: <br>
- {rank_color} - color of the players rank
- {rank_dpname} - is replaced with the players rank name
- {player_name} - is replaced with the players name
- {message} - is replaced with the players message

**rank.chatRank** <br>
Is a value if you want to use your custom format or not!

**rank.teamSeperator** <br>
Is a value wich u can see above a players head and in the tablist between the Rank and the name. Default: "»"

**rank.teamRank** <br>
is a value if u want the rank in tab and above a players head.
<br>
<br>
## Permissions
A list of all existent permissions.

**simpleranks.config** <br>
When you have this permission you can use the /sr config {key} {value} command!

**simpleranks.playerrank.get** <br>
When you have this permission you can get the rank of a player using /rank {playerName} get

**simpleranks.playerrank.set** <br>
When you have this permission you can set the rank of a player using /rank {playerName} set {rank}

**simpleranks.playerrank.set.all** <br>
When you have this permission you can set all ranks using /rank {playerName} set {rank}

**simpleranks.rank.create** <br>
When you have this permission you can create new ranks using /sr rank create {name} {color}

**simpleranks.rank.delete** <br>
When you have this permission you can delete ranks using /sr rank delete {rank}

**simpleranks.rank.list** <br>
When you have this permission you can see a list of all ranks using /sr rank list

**simpleranks.rank.modify** <br>
When you have this permission you can use the /sr rank modify {rank}

**simpleranks.rank.info** <br>
When you have this permission you can use the /sr rank info {rank} command to get info about a rank
## Api
Example api code:
<pre>
public final class Simplerankstest extends JavaPlugin {

    @Override
    public void onEnable() {
        RankAPI api = SimpleAPI.getApi(); // Get the api

        Player p = Bukkit.getPlayerExact("Silal");
        PlayerConfiguration config = api.getPlayer(p);
        p.sendMessage(config.getRank().color() + config.getRank().displayName());
    }

    @Override
    public void onDisable() {
        // Plugin shutdown logic
    }
}
</pre>

## Examples
**Tablist:**
<br>
![](https://github.com/Silal123/SimpleRanks/blob/master/docs/assets/tablist1.png?raw=true)

**Chat:**
<br>
![](https://github.com/Silal123/SimpleRanks/blob/master/docs/assets/chat1.png?raw=true)
<br>
![](https://github.com/Silal123/SimpleRanks/blob/master/docs/assets/chat2.png?raw=true)
<br>

**Gui:**
<br>
![](https://github.com/Silal123/SimpleRanks/blob/master/docs/assets/gui1.png?raw=true)
<br>
![](https://github.com/Silal123/SimpleRanks/blob/master/docs/assets/gui2.png?raw=true)
<br>
![](https://github.com/Silal123/SimpleRanks/blob/master/docs/assets/gui3.png?raw=true)
<br>
![](https://github.com/Silal123/SimpleRanks/blob/master/docs/assets/gui4.png?raw=true)
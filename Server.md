# Introduction to the Server :

### MasterServer :

The Master Server handle the Questions from the Clients, like Create/Join/CreateJoinRoom.
The Client connect to the Master Server with a WebSocket Connection, first at all before a Client can do anything he must authenticate him. Then the Client can say that he wanna try to "CreateJoinRoom". The MasterServer search in his List if any Server spawned with the given Context.

If their isnt any GameServer, the Master Server will spawn a new Instance of the RoomType with the given RoomName.
And if the GameServer is correctly spawned, the Master Server will let the Client know on which Port the GameServer listen.

### Construction of a GameServer Class :

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

//The Namespace must be "netwIO.Server" else the MasterServer cant read the Code.
namespace netwIO.Server
{
    public static class GlobalSettings
    {
        //GameId is the name from the Database where the Data from the Players is saved.
        public static string GameId = "GameId-12345";
        //ConnectionStrin is the Login Data to the Mysql Db.
        public static string ConnectionString = "";
    }
    //With these Attribute you can switch on which Protocol the RoomType runs. (Only Tcp at this Time avaible)
    [Settings(Protocol = ProtocolType.Tcp)]
    //"GameCode" is the RoomType which be called from Client and found by the Master Server.
    public class GameCode : BaseClass
    {
        //This Method is invoked from the MasterServer when the GameServer is spawned.
        public override void GameStarted()
        {
            Debug.Log("Game Started.");
        }
        //This Method is invoked from the MasterServer when GameServer is stopped/closed.
        public override void GameClosed()
        {
            Debug.Log("Game Closed.");
        }
        //This Method is invoked when a Player join the GameServer.
        public override void UserJoined(Player player)
        {
            Debug.Log("Player Joined : " + player.Username);
        }
        //This Method is invoked a Player left the GameServer.
        public override void UserLeft(Player player)
        {
            Debug.Log("User Left : " + player.Username);
        }
        //This Method is invoked when the Server get a Message from the Client.
        public override void OnMessage(Player player, Message m)
        {
            Debug.Log("Got Message from : " + player.Username);
        }
    }
}
```

# Inherited Methods and Functions from BaseClass

`public override void OnGameStarted()`

This Method is invoked on Game starts.


`public override void OnGameClosed()`

This Method is invoked when the Game stops.


`public override void OnPlayerJoined(Player player)`

This Method is invoked when a Players joins.


`public override void OnPlayerLeft(Player player)`

This Method is invoked when a Player left the Game.


`List<Player> Players`

With this Method you can give out every Player which is connected with the GameServer.

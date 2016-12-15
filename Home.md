## Dependencies
* [**RabbitMQ**](http://www.rabbitmq.com/download.html) as message broker middleware. Please check the RabbitMQ installation guide (note that Erlang is needed first). After installing _RabbitMQ_, you need to add user, simply run following commands in Rabbit folder 
  * `rabbitmqctl add_user DSHW2 DSHW2`  
  * `rabbitmqctl set_permissions -p / DSHW2 ".*" ".*" ".*"`  

These users with these permissions are required.  

* **[pika](http://pika.readthedocs.io/en/0.10.0/)** library. Can be installed with _pip_: `pip install pika`
* [**Pyro4**](https://pythonhosted.org/Pyro4/) library. Can be installed with _pip_: `pip install Pyro4`

## Setup
After installing dependencies and making sure that RabbitMQ service has been started, you are ready to go. Server and client can be run independently of each other. In order to play a game, at least one server needs to be started. Clients get information about available servers automatically and can join them once available.

To start a service, run following _python_ scripts:
* `server_launcher.py` - to start a new server
* `ui.py` - to start a new client

In order to play outside of localhost, the server must also provide its external IP or hostname, like so:<br/>
`raul:ds_hw2| ./server_launcher.py 192.168.0.10 82.131.xxx.xxx`<br/>
And the client must provide the IP of the server<br/>
`raul:ds_hw2| ./ui.py 82.131.xxx.xxx`<br/>

The following ports have to be forwarded:  
7777 (Pyro4 objects)  
5672 (RabbitMQ)  
## Gameplay
First of all, server(s) should be started as stated in _Setup_. When client connects he is shown a screen where he has to input his username (unique), select server and press _Connect_.<br/>
![](https://github.com/valgma/ds_hw2/blob/master/images/1.png)

After that, the player is greeted with a _lobby_ room, where he sees the other players and games. Pinkish hue on player means that they are involved in game, pinkis hue on game means it's going on and you cannot join. You have options to 
* Join existing game. Select game that is not pinkish and press _Join Game_ button.
* Create a new game. Enter name into _Game name_ box, adjust _Game size_ if desired and press _Create Game_ button.
* Leave server

![](https://github.com/valgma/ds_hw2/blob/master/images/2.png)

Once you have created the game, you should specify the desired ship configuration for the game (how many 2-5 length ships should be in the game), make sure that they fit the gameboard. Once you're happy, hit _Confirm ships_. This fixes the setup for the current game and also notifies all other players. The topmost board in the center is your board where you can place your own ships and see hits from other players. Once you have confirmed the ship configuration, you can start placing the ships on your board (other players can do so on their own boards). Make sure no ships touch each other and there are exactly required number on the board. Once atleast one other player has placed their ships and pressed _Ready_ successfully (the ship configuration must be correct) you can start the game.

![](https://github.com/valgma/ds_hw2/blob/master/images/3.png)

### Playing
The goal is to sink all other player ships and have atleast one of your own ship not sunk. 

Playing the game takes place sequentially, each player has his turn to shoot. This is indicated by text and also by orange color as his name background. When shooting, player can click on any of the other boards (as indicated by the green rectangle on top-left of the board) which will be counted as hit shot (against the player whose board it is and the coordinate the click was made on). Player will receive feedback if his shot hit, missed or sunk the enemy ship. Once the ship is sunk, it's shown for all the players. If player's ship are sunk he will still see the rest of the game played out, however he cannot participate any more nor can other target his board. Once there's only one player left the game is over. The owner of the game has option to restart.

![](https://github.com/valgma/ds_hw2/blob/master/images/4.png)

The leader (indicated by green background) can kick disconnected players out, simply enter name and click _kick_. Player can leave also, then his board is removed from the game. If the player gets simply disconnected, he can rejoin the game and continue where he left off. If the player presses _Leave game_ button, he is taken back to the lobby of the server, where he can join/create a new game.


## Requirements

The following use cases must be supported. The ones marked in bold are currently supported.

* **User starts the application and can select what game server to join**  
* **The list of game servers is collected automatically by a client application (listening to server announces)**  

* **User has to provide his nickname in order to join with the game**  
* **After nickname is specified user may select the game server to play on**  

* **Server should not allow two users using the same nickname**
* **The player should be reject from joining the game server with the message to change his nickname**

* **Once user has joined the game server, it can either create a new game session or join existing one**  

* **In case the user wants to create new game session, he/she has need to provide the desired size of the battle field, then the new game field is created and the user has to position his ships on flat map (no obstacles, just water). Once the ships are positioned, the creator player should wait for someone to join his game session. The creator player must be notified each time new player joined with his game session. Once the creator player is satisfied with the number of players who have joined, he may trigger the start of a battle.**  

We have a ready mechanic, where the players who have joined place their ships and then press ready when they are ready to start. We also made it so every player has their own sea/sea area, where they place their ships, meaning they aren't on the same field. It was not explicitly stated whether the ships were all on one field or not and this is more in line with the 2 player battleship where ships are not on a shared field. This also avoids weird situations where the only way to win would be to bomb squares where your own ship lies etc. The host can even see who is ready by the light blue background in the player box.

*  **In case users want to join the existing game session, he/she has to position his ships and wait for the master player to start the battle.**

* **Once the game session has a battle running the game server must preserve the order of players, allowing them to shoot one after the other.  Each time the shoot is committed by a player, the server must notify the next one of his turn to shoot.**

* **Once the game session has a battle running the game server has to check the end-game condition, which is the situation where all the ships standing on the battlefield belong to only one player.**

* **Once the shoot is done by player the server must check the hit-conditions**  
– **if any ships were hit it should be visible for the player who triggered the shoot**  
– **the suffering player should see his ship attacked, and he/she should see the origin (who did attack him)**  
– **the other player should not see this positive hit**  

* **Once the shoot is done by player the server must check the sink-conditions, in other words: if any ships were hit and if that hit made a ship sink (completely destroyed)**  
– **if any ships were sinked it should be visible for everyone at moment of sinking**  

* **Once the player is out of the game he can do one of the following:**  
– **leave the game session**  
– **wait till the remaining players finish the session**  

* **while waiting the player sees everything all ships of all players as well as the scores and the damaged ships (so called spectator mode)**  

* **Once the game session is finished the creator-player may restart the session.**  

*  **Player should be able to leave the game session at any moment (all his/her ships have
to be removed from the game field)**  
– **in case the creator-player is leaving the game-session the server selects the new owner among the remaining players**  
– **in case only one player is involved in the game and the others already left, the game session should end**  

* **Player should be able to disconnect and connect again without loosing his game session**  
– disconnecting should result in leaving the game session  
– **in  case  the  player  did  disconnect  without  leaving  and  he/she  is  not  connected back for long time, then the creator player has liberty to withdraw the concerned player**  
– **in case the creator player did disconnect without leaving and he/she is not connecting back long enough, the server selects the new owner among the remaining players**    
* **the previous creator-player can still connect back with lost ownership of the game session**  
– **in  case  game  session  was  finished  at  the  time  the  user  is  reconnecting,  he/she**
**should be informed and suggested to create or join another session**  

The operating systems used during testing/verification:  
Server - Debian 8 (Raul-Martin)  
Client - Lubuntu 15.10 (Raul-Martin)  
Client - Windows 10 (Lembit)  
Client - Windows 8.1 (Hiie)  
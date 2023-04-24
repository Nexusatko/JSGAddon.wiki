# AddAddress
| Usage
> /addaddress [<name>] [player-name]

| Description
> Creates a file (if it does not exist) in path /config/jsgaddon/playerlist.json and inserts nearest Stargate's address in all symbol types (MW, PG, UNI).

> How to move an added address to the main addresslist.json is documented [here] //TODO.

# Beam
| Usage
> /beam [<name>] [player-name}

| Description
> Command-based imitation of Asgard Beaming technology.

> //W.I.P

# CheckAddress
| Usage
> /checkaddress [<name>] [player-name]

| Description
> Checks a Stargate by its name from addresslist.json. The layout of information: 
![image](https://user-images.githubusercontent.com/120057869/224880909-97ada4b4-9bdb-470d-b7f7-469ee65b2368.png)

# GateControl
| Usage
> /gate [<subcategory>] [<argument>] [player-name]

| Usage - Categories
> energy, gen, iris

| Usage - Energy
> half, max, none

| Usage - gen
> Just a number of how many mobs you want in the "Random" Incoming Gen event.

| Usage - iris
> code (if not via OC), state, status, toggle, type

| Description
> GateControl services an as a fast and reliable way to handle problems with players' Stargate even from the console! 

# IrisBypass
| Usage
> /iris [player-name]

| Description
> Opens an iris of the gate on another side of the the connection near the player.
 
# Nox
| Usage
> /nox [<name>] [player-name]

| Description
> Starts a dialing sequence with any type of gate you're standing by. Stargate doesn't need to have a DHD, but if it does, it'll check for Glyph crystal. If you dial a non-group other dimension/type address with no glyph crystal present but a DHD, then it'll 100% fail. 

# Nox Reload
| Usage
> /nox-reload

| Description
> Reloads a addresslist.json in /config/jsgaddon, so you don't have to restart server every time you edit the address list. 
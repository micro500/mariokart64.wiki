### CPU Item Struct
A structure located at 0x801642D8 ((U) RAM) holds the relevant data. Entries are 16 bytes long, one entry for each of the 8 possible racers.

|Offset|Size|Description|
|---|---|---|
|0x0|h|CPU Item State|
|0x2|h|Object ID|
|0x4|h|Frame Counter|
|0x6|h|Spawn Counter|
|0x8|h|???|
|0xA|?|???|
|0xC|?|???|
|0xE|h|Timer Maximum|

Item state has 37 possible values, each with a different handler function.

|State|Handler|Description|Next States|
|---|---|---|---|
|0x00|0x8001ACAC|Idle, can spawn items||
|0x01|0x8001AD64|Single banana|0x00, 0x02, 0x22|
|0x02|0x8001AF34||0x00, 0x03|
|0x03|0x8001AFD8||0x00|
|0x04|0x8001B4AC|Green shell|0x00, 0x05|
|0x05|0x8001B528||0x00, 0x06|
|0x06|0x8001B5B8||0x00|
|0x07|0x8001B630|Red shell|0x00, 0x08|
|0x08|0x8001B6AC||0x00, 0x09|
|0x09|0x8001B738||0x00|
|0x0A|0x8001B7BC|Banana bunch|0x00, 0x0B|
|0x0B|0x8001B838||0x00, 0x0C|
|0x0C|0x8001B90C||0x00|
|0x0D|0x8001BA38|Fake item box|0x00, 0x0E|
|0x0E|0x8001BA98||0x00, 0x0F|
|0x0F|0x8001BB30||0x00|
|~~0x10~~|0x8001BE30|Invalid state||
|~~0x11~~|0x8001BE30|Invalid state||
|~~0x12~~|0x8001BE30|Invalid state||
|~~0x13~~|0x8001BE30|Invalid state||
|~~0x14~~|0x8001BE30|Invalid state||
|~~0x15~~|0x8001BE30|Invalid state||
|0x16|0x8001BC28|Lightning|0x17|
|0x17|0x8001BC64||0x00|
|~~0x18~~|0x8001BE30|Invalid state||
|0x19|0x8001BC8C|Star|0x1A|
|0x1A|0x8001BCBC||0x00|
|0x1B|0x8001BCE0|Ghost|0x1C|
|0x1C|0x8001BD10||0x00|
|0x1D|0x8001BD34|Single Mushroom|0x00|
|0x1E|0x8001BD60|Some other mushroom (double mushroom?)|0x1D|
|0x1F|0x8001BD94|Some other mushroom (triple mushroom?)|0x1E|
|0x20|0x8001BDC8|Some other mushroom (golden mushroom?)|0x21|
|0x21|0x8001BDE4|Some other mushroom (???)|0x00|
|0x22|0x8001B0EC|Single banana thrown forward|0x00, 0x23|
|0x23|0x8001B2C4||0x00, 0x24|
|0x24|0x8001B3B4||0x00|

### Frame counter

The frame counter counts up each time the main function is run. When this counter reaches 0x259 (601), the CPU can attempt to spawn an item. Since this counter ticks up at approximately 30Hz, this means every ~20 seconds a CPU can attempt to fetch a new item. This counter is reset when the CPU successfully spawns an item.

### Spawn counter

This counts the number of times the CPU has successfully spawned an item. CPUs cannot spawn an item more than 3 times per lap. This counter is reset every lap.

### Other notes

CPUs can not spawn an item too near to the beginning of the race, and this distance is different per player. The CPU's path value must be greater than (player_id * 20) + 100, so 120 for player 2, and 240 for player 8.

CPUs can not spawn an item if they are on their 4th lap or higher.

### Function 0x8001AC10
CPU item state is handled in function 0x8001AC10 ((U) RAM). This function is called from 0x80009EC8 if the global counter (0x80163378) is odd, and the player ID is even, or vice versa. The global counter increments every physics tick, so half of the players are processed per physics tick. Depending on the temporal conditions for the current course, this function is run at approximately 30Hz.

This function checks a few conditions for the player, then runs the handler for the item state the player is in (see table above).

### Item state 0
In this state the game checks if the player is eligible to attempt to spawn a new item. If so, the game first fetches a random item for the CPU. (see [Item Probabilities](Item-Probabilities)). It then uses a jump table to convert that item ID to a state ID:

|Item ID|Item|Handler|Resulting state|
|---|---|---|---|
|01|Banana|8001abb0|0x01|
|02|Banana Bunch|8001abcc|0|
|03|Green Shell|8001abcc|0|
|04|Triple Green Shell|8001abcc|0|
|05|Red Shell|8001abcc|0|
|06|Triple Red Shell|8001abcc|0|
|07|Blue Shell|8001abcc|0|
|08|Lightning|8001abb8|0x16|
|09|Fake Item Box|8001aba0|0x0D|
|0A|Star|8001abc0|0x19|
|0B|Ghost|8001aba8|0x1B|
|0C|Mushroom|8001abc8|0x1D|
|0D||8001abcc|0|
|0E|Triple Mushroom|8001abcc|0|
|0F|Golden Mushroom|8001abcc|0|

Note that item 0 will also result in state 0 outside of this jump table.

The game saves that state in memory, and the next time the item state is processed that new handler will be used.
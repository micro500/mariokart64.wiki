# Rena's notes on Cup Order array in ROM 

At `0xF37B4` in ROM is the array defining the order that tracks are played in. The track numbers are 16-bit, even though there are only 20 tracks. The array defines each cup in order (Battle Mode being a 5th cup). Changing these values changes the order they're listed on the menu and data screen and the order they're played in GP mode, but doesn't change the track names or Time Trial records displayed on the track select. For example, if Luigi Raceway is changed to Rainbow Road, it will still say Luigi Raceway on the track select screen (but with Rainbow Road's picture), and show Luigi Raceway's Time Trial records, but will load Rainbow Road. 

# Map of array in RAM:

| Course | Mushroom Cup | Flower Cup | Star Cup | Special Cup |
| - | - | - | - | - |
| 1 | 0x800F2BB4 | 0x800F2BBC | 0x800F2BC4 | 0x800F2BCC | 
| 2 | 0x800F2BB6 | 0x800F2BBE | 0x800F2BC6 | 0x800F2BCE |
| 3 | 0x800F2BB8 | 0x800F2BC0 | 0x800F2BC8 | 0x800F2BD0 |
| 4 | 0x800F2BBA | 0x800F2BC2 | 0x800F2BCA | 0x800F2BD2 |

# Information on pointer into array 

(Source: http://tasvideos.org/GameResources/N64/MarioKart64/Patches.html)

```
All Cups Tour (created by Sean Sullivan):

8128E3C6 000F
The relevant mips assembly instructions are:
8028E3B8 : LUI v1, 0x8019 <-- set v1 to be 0x80190000
8028E3BC : ADDIU v1 , v1, 0xEE0B <-- add to v1 to make it 0x8018EE0B
8028E3C0 : LB v0, 0x0000 (v1) <--read the byte from the address v1 is pointing to and store it in v0
8028E3C4 : ADDIU at, r0, 0x0003 <-- set AT = 0 + 3
8028E3CC : BNE v0, at, 0x8028E3E4 <-- if v0 is not equal to AT, then do jump to instruction 8028E3E4

So this part of the code is relevant because 0x8018EE0B is the memory address which holds the course you're currently on in your GP (0 for 1st course, 3 for 4th course, etc). So it's reading the course and then doing an if statement if you've just finished course 3 (the 4th course), which presumably triggers whether or not to end the GP. So this code just changes the instruction there at 8028E3C4 from ADDIU at,r0,0x0003 to ADDIU at,r0,0x000F (F is 15).
```

# Course values in array

| Course | Value | 
| - | - |
| Mario Raceway | 0x0000 |
| Choco Mountain | 0x0001 |
| Bowser's Castle | 0x0002 |
| Banshee Boardwalk | 0x0003 |
| Yoshi Valley | 0x0004 |
| Frappe Snowland | 0x0005 |
| Koopa Troopa Beach | 0x0006 |
| Royal Raceway | 0x0007 |
| Luigi Raceway | 0x0008 |
| Moo Moo Farm | 0x0009 |
| Toad's Turnpike | 0x000A |
| Kalimari Desert | 0x000B |
| Sherbert Land | 0x000C |
| Rainbow Road | 0x000D |
| Wario Stadium | 0x000E |
| Block Fort | 0x000F |
| Skyscraper | 0x0010 |
| Double Deck | 0x0011 |
| DK's Jungle Parkway | 0x0012 |
| Big Donut | 0x0013 |

# Triclon's cup course customizer

 https://kfkaplan.github.io/nintendo64_hacking/mario_kart_64_cup_builder.html

This is a little online javascript utility that generates Gameshark codes to customize the cups and courses in the game. It should work in any browser. It also lets you set the number of courses per cup. If you want more than 4 courses per cup, you can only play 1 cup, but you can play up to 16 courses for an All Cups Tour.
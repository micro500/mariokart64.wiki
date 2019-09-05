CPU item spawning is handled in function 0x8001AC10 ((U) RAM). This function is called from 0x80009EC8 if the global counter (0x80163378) is odd, and the player ID is even, or vice versa. The global counter increments every physics tick, so depending on the temporal settings for the current course, this function is run at approximately 30Hz.

### CPU Item Struct
A structure located at 0x801642D8 ((U) RAM) holds the relevant data. Entries are 16 bytes long, one entry for each of the 8 possible racers.

|Offset|Size|Description|
|---|---|---|
|0x0|h|CPU Item State|
|0x2|h|???|
|0x4|h|Frame Counter|
|0x6|h|Spawn Counter|
|0x8|h|???|
|0xA|?|???|
|0xC|?|???|
|0xE|h|???|

Item state has 37 possible values, each with a different handler function.

|State|Handler|Description|
|---|---|---|
|0x00|0x8001ACAC|Idle, can spawn items|
|0x01|0x8001AD64|Single banana|
|0x02|0x8001AF34||
|0x03|0x8001AFD8||
|0x04|0x8001B4AC|Green shell|
|0x05|0x8001B528||
|0x06|0x8001B5B8||
|0x07|0x8001B630|Red shell|
|0x08|0x8001B6AC||
|0x09|0x8001B738||
|0x0A|0x8001B7BC|Banana bunch|
|0x0B|0x8001B838||
|0x0C|0x8001B90C||
|0x0D|0x8001BA38|Fake item box|
|0x0E|0x8001BA98||
|0x0F|0x8001BB30||
|~~0x10~~|0x8001BE30|Invalid state|
|~~0x11~~|0x8001BE30|Invalid state|
|~~0x12~~|0x8001BE30|Invalid state|
|~~0x13~~|0x8001BE30|Invalid state|
|~~0x14~~|0x8001BE30|Invalid state|
|~~0x15~~|0x8001BE30|Invalid state|
|0x16|0x8001BC28|Lightning|
|0x17|0x8001BC64||
|~~0x18~~|0x8001BE30|Invalid state|
|0x19|0x8001BC8C|Star|
|0x1A|0x8001BCBC||
|0x1B|0x8001BCE0|Ghost|
|0x1C|0x8001BD10||
|0x1D|0x8001BD34|Single Mushroom|
|0x1E|0x8001BD60|Some other mushroom (double mushroom?)|
|0x1F|0x8001BD94|Some other mushroom (triple mushroom?)|
|0x20|0x8001BDC8|Some other mushroom (golden mushroom?)|
|0x21|0x8001BDE4|Some other mushroom (???)|
|0x22|0x8001B0EC|Single banana thrown forward|
|0x23|0x8001B2C4||
|0x24|0x8001B3B4||

### Frame counter

The frame counter counts up each time the main function is run. When this counter reaches 0x259 (601), the CPU can attempt to spawn an item. Since this counter ticks up at approximately 30Hz, this means every ~20 seconds a CPU can attempt to fetch a new item. This counter is reset when the CPU successfully spawns an item.

### Spawn counter

This counts the number of times the CPU has successfully spawned an item. CPUs cannot spawn an item more than 3 times per lap. This counter is reset every lap.

### Other notes

CPUs can not spawn an item too near to the beginning of the race, and this distance is different per player. The CPU's path value must be greater than (player_id * 20) + 100, so 120 for player 2, and 240 for player 8.

CPUs can not spawn an item if they are on their 4th lap or higher.

### Useful links

Item Probability Tables

https://docs.google.com/spreadsheets/d/1rQjYBQdrK8RI6801io_7D0tShweqjDMWyuwCn46oMyE/edit?usp=sharing

https://web.archive.org/web/20170620213131/http://origami64.net/showthread.php?tid=47
	
	
Random item query function	

https://github.com/abitalive/MarioKart64/blob/master/Notes/item_rng.txt

### CPU item select function

The following function takes the results from the random item generator function (https://github.com/abitalive/MarioKart64/blob/master/Notes/item_rng.txt), finds the corresponding CPU item state, and  stores the value for the state in $V0 for the CPU Item Struct above.

```
ROM 	 	 HEX 		ASM
//Some kind of check (has a valid item been selected by the item RNG?)			
0x0001B774	0x24CEFFFF	ADDIU $T6,$A2,0xFFFF	//CPU item spawning function jumps here from JAL 0x1AB74), $T6 = $A2 + 0x0000FFFF, it looks like this might be zeroing out the lower 16 bits?
0x0001B778	0x2DC1000F	SLTIU $AT,$T6,15 	//$AT = ($T6 < 0x000F), is this a check if $T6 is storing an item?
0x0001B77C	0xAFA40000	SW $A0,0($SP) 	//Store word  $A0 into memory location stored in stack, not sure what this does exactly, seems to not affect any of the rest of the code
0x0001B780	0x10200012	BEQ $ZERO,$AT,0x8001B7CC 	//IF $AT > 0000F it would seem this branch occurs. I'm going to assume this is a sanity to check to make sure an item value is stored in $AT
			
//Grab memory address for jump table (see below)	
0x0001B784	0x2402FFFF	ADDIU $V0,$ZERO,-1 	//Set $V0 = 0xFFFF, e.g. -1, it seems -1 means no item at all, looks like this initializes $V0 for storing the item value
0x0001B788	0x000E7080	SLL $T6,$T6,2 	//Multiply $T6 by 4
0x0001B78C	0x3C01800F	LUI $AT0X800F 	//$AT = 0x800F($T6)
0x0001B790	0x002E0821	ADDU $AT,$AT,$T6	//$AT = $AT + $T6 (unsigned)
			
//Load offset to item into $T6 from jump table (see below) and then jump there
0x0001B794	0x8C2ED3C8	LW $T6,0xD3C8($AT)	//Load word from 0xD3C8($AT) into $T6, this will be the offset for the jump
0x0001B798	0x01C00008	JR $T6	//Jump to one of the branches below
0x0001B79C	0x00000000	SLL $ZERO,$ZERO,0	//NOP,  NOTE: Putting ADDIU command in here for $V0 pre-empts the CPU firing nothing and makes the CPU fire something instead when it would normally fire nothing
			
//Grab item state value based on offset stored in $T6 from the jump table below and store item state value in $V0,  then jump to end of (note the line after each branch will execute due to branch delays slots), $V0 stores the item state value for the item that the CPU will fire			
0x0001B7A0	0x1000000A	BEQ $ZERO,$ZERO,0x8001B7CC	//$V0 = 0xD (Fake Item Box)
0x0001B7A4	0x2402000D	ADDIU $V0,$ZERO,13	
0x0001B7A8	0x10000008	BEQ $ZERO,$ZERO,0x8001B7CC	//$V0 = 0x1B (Ghost)
0x0001B7AC	0x2402001B	ADDIU $V0,$ZERO,27	
0x0001B7B0	0x10000006	BEQ $ZERO,$ZERO,0x8001B7CC	//$V0 = 0x1 (Single Banana)
0x0001B7B4	0x24020001	ADDIU $V0,$ZERO,1	
0x0001B7B8	0x10000004	BEQ $ZERO,$ZERO,0x8001B7CC	//$V0 = 0x16 (Lightning)
0x0001B7BC	0x24020016	ADDIU $V0,$ZERO,22	
0x0001B7C0	0x10000002	BEQ $ZERO,$ZERO,0x8001B7CC	//$V0 = 0x19 (Star)
0x0001B7C4	0x24020019	ADDIU $V0,$ZERO,25	
0x0001B7C8	0x2402001D	ADDIU $V0,$ZERO,29	//$V0 = 0x1D (Single Mushroom)
			
//If an item has been loaded into $V0, store it to ram (location defined in $A1), then return to previous function			
0x0001B7CC	0x04400002	BLTZ $V0,0x2	//All the above branches jump here, IF $V0 < 0 (no item from the above switch statement, skip the next two lines
0x0001B7D0	0x00000000	SLL $ZERO,$ZERO,0  	//NOP, You can replace this NOP with something that sets $V0 to make CPUs use whatever item you desire (see my CPU item modifier gameshark code)
0x0001B7D4	0xA4A20000	SH $V0,0($A1)	//If $V0 >= 0, store $V0 in memory location that is defined in $A1 
0x0001B7D8	0x03E00008	JR $RA	//Function is now done, jump back 
```

$T6 jump table

```
// t6 = index in jump table
// index * 4
0001ab88  000e7080   sll     $t6, $t6, 2

// Access 0x800ED3C8 + (index * 4)
// Jump table starts at 0x800ED3C8
0001ab8c  3c01800f   lui     $at, 0x800f  {0x800f0000}
0001ab90  002e0821   addu    $at, $at, $t6
0001ab94  8c2ed3c8   lw      $t6, -0x2c38($at)
// Jump to the address found there
0001ab98  01c00008   jr      $t6
0001ab9c  00000000   nop     

// Data at 0x800ED3C8
8001abb0
8001abcc
8001abcc
8001abcc
8001abcc
8001abcc
8001abcc
8001abb8
8001aba0
8001abc0
8001aba8
8001abc8
8001abcc
8001abcc
8001abcc
8001acac
8001ad64
8001af34
8001afd8
8001b4ac
8001b528
8001b5b8
8001b630
8001b6ac
8001b738
8001b7bc
8001b838
8001b90c
8001ba38
8001ba98
8001bb30
8001be30
8001be30
8001be30
8001be30
8001be30
8001be30
8001bc28
8001bc64
8001be30
8001bc8c
8001bcbc
8001bce0
8001bd10
8001bd34
8001bd60
8001bd94
8001bdc8
8001bde4
8001b0ec
8001b2c4
8001b3b4
```
### Triclon's CPUs use human items rom patch (v1.0)

This patch (mostly) makes CPUs use human items in GP mode.  The CPU item probabilities have been modified to use the human probability table and the CPU item select function above has been replaced by a custom function to try to match the CPU item states to the human ones as best as possible.  Now CPUs finally can fire shells!

Some limitations:
* As far as I know CPUs cannot use triple shells, so triple green and triple red shells have been replaced by single shells
* I haven't been able to map out the mushroom boosts so the triple and golden mushroom boosts have been replaced by single mushroom boosts for the CPUs.
*  As far as I know, CPUs cannot fire blue shells, so the blue shell has been replaced with a red shell.
* Normally humans are much more likely to get lightning than CPUs.  With CPUs using the human item probability table, the ones near last place get lots of lightning.  This can be annoying.  A future version of this patch might reduce the lightning probability for CPUs.

Download the patch here:

https://drive.google.com/file/d/1crM8dNk6SxkLjGWTp3SA6S75P2hIYTM4/view?usp=sharing

Below is the ASM for the patch.

Change CPU item query table to human table. Insert into ROM starting at 0x0007BB9C

| ASM | HEX | Notes|	
|-|-|-|
|ADDIU $A1,$ZERO,0 | 24050000	| |


Jump to custom CPU item select function instead of the regular in game function.  Insert into ROM starting at 0x0001B774.

| ASM | HEX | Notes|	
|-|-|-|
| J 0x0E323C | 08038C8F | Jump to custom CPU item spawning function at 0x800E323C |
| NOP	| 00000000	| |

Custom CPU item select function.  This replaces the game's CPU item select function above.  $A2 stores the result from the random item probability table and $V0 stores the CPU item state value.  This code is inserted into the code for the game's debugger.  Trying to use the debugger with this patch will probably crash the game, so don't do it.  Insert into ROM starting at 0x000E3E3C.

| ASM | HEX | Notes|	
|-|-|-|
| SLTI $A0 $A2 0x0002	| 28C40002	| If $A2 <= 0x0001, single banana |
| BNE $A0 $ZERO 0x0017	| 14800017	| |
| ORI $V0 $ZERO 0x0001	| 34020001	| |
| SLTI $A0 $A2 0x0003	| 28C40003	| If $A2 <= 0x0002, multi banana |
| BNE $A0 $ZERO 0x0014	| 14800014	| |
| ORI $V0 $ZERO 0x000A	| 3402000A	| |
| SLTI $A0 $A2 0x0005	| 28C40005	| If $A2 <= 0x0004, single green shell (replaces single and triple green shells) |
| BNE $A0 $ZERO 0x0011	| 14800011	| |
| ORI $V0 $ZERO 0x0004	| 34020004	| |
| SLTI $A0 $A2 0x0008	| 28C40008	| If $A2 <= 0x0007, single red shell (replaces single red, triple red, and single blue shells) |
| BNE $A0 $ZERO 0x000E	| 1480000E	| |
| ORI $V0 $ZERO 0x0007	| 34020007	| |
| SLTI $A0 $A2 0x0009	| 28C40009	| If $A2 <= 0x0008, lightning bolt |
| BNE $A0 $ZERO 0x000B	| 1480000B| |
| ORI $V0 $ZERO 0x0016	| 34020016	| |
| SLTI $A0 $A2 0x000A	| 28C4000A	| If $A2 <= 0x0009, fake item box |
| BNE $A0 $ZERO 0x0008	| 14800008	| |
| ORI $V0 $ZERO 0x000D	| 3402000D	| |
| SLTI $A0 $A2 0x000B	| 28C4000B	| If $A2 <= 0x000A, star |
| BNE $A0 $ZERO 0x0005	| 14800005	|
| ORI $V0 $ZERO 0x0019	| 34020019	|
| SLTI $A0 $A2 0x000C	| 28C4000C	| If $A1 <= 0x000B, ghost |
| BNE $A0 $ZERO 0x0002	| 14800002	| |
| ORI $V0 $ZERO 0x001B	| 3402001B	| |
| ORI $V0 $ZERO 0x001D	| 3402001D	| Else, single mushroom (replaces triple and golden mushrooms) |
| J 0x1ABCC	| 08006AF3	| Jump back to 0x8001ABCC |
| NOP	| 00000000	| | 

#### Gameshark codes

The following gameshark codes work for the USA/NTSC version of Mario Kart 64

CPUs endlessly spawn items galore.  By Triclon.
```
8101ACE0 2400
8101ACF0 2400
8101AD08 2400
8101AD20 2400
```

CPU Racers Never Use Items.  By Parasyte.
```
8101ACF0 1000
```


CPUs only use item ????.  By Triclon.
```
8101ABD0 2402
8101ABD2 ????

???? = 
0001 = Single Banana
0004 = Green shell
0007 = Red Shell
000A = Multibanana
000D = Fake item box
0016 = Lightning
0019 = Star
001B = Ghost
001D = Single Mushroom
001E = Some other mushroom (double mushroom?)
001F = Some other mushroom (triple mushroom?)
0020 = Some other mushroom (golden mushroom?)
0021 = Some other mushroom (???)
0022 = Single banana thrown forward
```

CPUs can fire green shells.  Not as good as the rom patch above, but it works.  By Triclon.
```
8101AB9C 2402
8101AB9E 0004
```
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

### Gameshark codes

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
# States and State Activators

Original source: http://tasvideos.org/GameResources/N64/MarioKart64.html

Players/CPUs are separated by 0DD8 or 3544 bytes in memory.  I have calculated the memory locations for all Players/CPUS.  States add together.



States:

| Player | Mem. loc. | | | | | | |
| - | - | - | - | - | - | - | - |
| Player 1 | 0F69D4 | 0F6A4C | 0F6A4D | 0F6A4E | 0F6A4F | 0F6A5A | 0F6A5B |
| Player 2 | 0F77AC | 0F7824 | 0F7825 | 0F7826 | 0F7827 | 0F7832 | 0F7833 |
| Player 3 | 0F8584 | 0F85FC | 0F85FD | 0F85FE | 0F85FF | 0F860A | 0F860B |
| Player 4 | 0F935C | 0F93D4 | 0F93D5 | 0F93D6 | 0F93D7 | 0F93E2 | 0F93E3 |
| CPU 5 | 0FA134 | 0FA1AC | 0FA1AD | 0FA1AE | 0FA1AF | 0FA1BA | 0FA1BB |
| CPU 6 | 0FAF0C | 0FAF84 | 0FAF85 | 0FAF86 | 0FAF87 | 0FAF92 | 0FAF93 |
| CPU 7 | 0FBCE4 | 0FBD5C | 0FBD5D | 0FBD5E | 0FBD5F | 0FBD6A | 0FBD6B |
| CPU 8 | 0FCABC | 0FCB34 | 0FCB35 | 0FCB36 | 0FCB37 | 0FCB42 | 0FCB43 |
| - | - | - | - | - | - | - | - |
| **Value** | **State** | - | - | - | - | - | - |
| 80 (128) | unknown | Boo active | Large feather jump active | Dazed (e.g. penguin hit) | Spin-out (hit object) | unknown | Frozen |
| 40 (64) | Spin-out swerve | Struck by lightning | "Reverse" | Stop and slowly spin out | Spin-out "WHIRRR!" | unknown | unknown |
| 20 (32) | No kart roll | Outward sliding | Draft boost | Shrooming | AB Spinning | Dripping water | Defrosting |
| 10 (16) | Bonk | unknown | Dash Zone boost (autoboost) | CPU controlled (After losing GP race) | "BOING!" speed (can slide) | Smoking | Frost (blue tint after ice breaks) |
| 08 (8) | Freeze kart in air (activates 32) | Un-flattening | Small feather jump active | Spin out (banana) | Off Ground | unknown | Stuck (out of bounds) |
| 04 (4) | Spin-out bonk (activates 8) | Flattened |unknown | Tumble rotation (momentum) | Zipper boost | unknown | Low opacity (Lakitu fade-out) |
| 02 (2) | Ghost activation smoke | Directional tumble (i.e. green shell)| Slightly off ground | Star power | 	Jumped (pressed "R") | unknown | Lakitu holding |
| 01 (1) | Big jump landing smoke | Vertical tumble (i.e. fake item box)| Wall tumble | MT boost active | Braking | Over water/ lava/ space | Water (out of bounds)|

State activators:

| Player | Mem. loc. | | | |
| - | - | - | - | - |
| Player 1 | 0F699C | 0F699D | 0F699E | 0F699F |
| Player 2 | 0F7774 | 0F7775 | 0F7776 | 0F7777 |
| Player 3 | 0F854C | 0F854D | 0F854E | 0F854F |
| Player 4 | 0F9324 | 0F9325 | 0F9326 | 0F9327 |
| CPU 5 | 0FA0FC | 0FA0FD | 0FA0FE | 0FA0FF |
| CPU 6 | 0FAED4 | 0FAED5 | 0FAED6 | 0FAED7 |
| CPU 7 | 0FBCAC | 0FBCAD | 0FBCAE | 0FBCAF |
| CPU 8 | 0FCA84 | 0FCA85 | 0FCA86 | 0FCA87 |
| - | - | - | - | - |
| **Value** | **State Activator** | - | - | - | 
| 80 (128) | unknown | Dash Zone activator | Weak shroom (unknown use) | Spinout start (save) |
| 40 (64)	| unknown | Chomp/ train/ car/ bomb hit tumble activator| Lightning hit | unknown |
| 20 (32) | unknown | Spiny/crab hit | Star | unknown |
| 10 (16) | Spinout | unknown | Small feather jump activator | unknown | 
| 08 (8) | unknown | Boat hit | Boo activator (translucent) | unknown |
| 04 (4) | Boo activator (invisible) | Holding item(s) zoom out | unknown | Green shell hit |
| 02 (2) | Start boost activator | Large feather jump activator | Shroom | Mole hit |
| 01 (1) | Shell hit | unknown | Squished | Spinout |

AI/Player States

Source: http://origami64.net/showthread.php?tid=740&pid=7252#pid7252

Setting to D0 turns on AI and human status for an AI that does not cheat and can be used as a bot in VS mode.  Turning off bit 128 "kills" a character.  Bit 1 appears to set if a player is a bomb (only loads in 3 & 4 player battle mode, otherwise player just turns invisible).

| Player | Mem. loc. |
| - | - | 
| Player 1 | 0F6990 |
| Player 2 | 0F7768 |
| Player 3 | 0F8540 |
| Player 4 | 0F9318 |
| CPU 5 | 0FA0F0 |
| CPU 6 | 0FAEC8 |
| CPU 7 | 0FBCA0 |
| CPU 8 | 0FCA78 |
| - | - |
| **Value** | **State** |
| 80 (128) | Character exist, if 0 character doesn't exist |
| 40 (64) | Character is human controlled |
| 20 (32) | Character can't move, race has not started and waiting on Lakitu 
| 10 (16) | Character is CPU controlled |
| 08 (8) | Demo / finish line camera movement  |
| 04 (4) | Unknown |
| 02 (2) | Race startup sequence drive to the starting line |
| 01 (1) | Character is invisible / a bomb |

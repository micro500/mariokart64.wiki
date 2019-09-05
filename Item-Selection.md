Function 0x8007ADA8 returns a random item ID (0-15) based on the current game mode, number of players (versus mode), and place the player is in. This function also incorporates the race timer, a button counter, and the last random item offset that was generated.

This function uses the RandomInt function to generate a psuedorandom number 0-99, which is then used to offset into a table.

Each game configuration has a different item probability table. Each table is 100 bytes long, with a different table for each place the player can be in. These place tables are right after each other in memory.

|Game Mode|Segment Addr|RAM Address|
|---|---|---|
|GP, CPU Player|0x0D008470|0x1A7DB0|
|GP, Human Player|0x0D008150|0x1A7A90|
|Versus, 2 player|0x0D008790|0x1A80D0|
|Versus, 3 player|0x0D008858|0x1A8198|
|Versus, 4 player|0x0D008984|0x1A82C4|
|Battle|0x0D008B14|0x1A8454|

The resulting item ID is fetched with: table_address + (player_place * 100) + random_number

See [Item Probabilities](Item-Probabilities) for the percentage chances of getting each item from the corresponding table.
Arrays of 8 bit integers store the scoring for VS and Battle mode.  Here I have documented all these arrays in RAM (by Triclon)

# VS mode score

The VS mode score shows how many times a player gets 1st, 2nd or 3rd place in VS mode.  The scores are stored as 8 bit integers.

2 Player VS mode score memory locations:

| Player | 1st place | 
| - | - |
| P1 | 8000031C |
| P2 | 8000031D |

3 Player VS mode score memory locations:

| Player  | 1st place | 2nd place | 3rd place |
| - | - | - | - |
| P1 | 8000031E | 8000031F | 80000320 |
| P2 | 80000321 | 80000322 | 80000323 |
| P3 | 80000324 | 80000325 | 80000326 |

4 Player VS mode score memory locations:

| Player  | 1st place | 2nd place | 3rd place |
| - | - | - | - |
| P1 | 80000327 | 80000328 | 80000329 |
| P2 | 8000032A | 8000032B | 8000032C |
| P3 | 8000032D | 8000032E | 8000032F |
| P4 | 80000330 | 80000331 | 80000332 |

# Battle mode score

The battle mode scores count how many times a player has won a battle.  Like the VS mode scores, they are simply 8 bit integers.

2 player battle mode score memory locations:

| Player | Battle ranking |
| - | - |
| P1 | 80000333 |
| P2 | 80000334 |

3 player battle mode score memory locations:

| Player | Battle ranking |
| - | - |
| P1 | 80000335 |
| P2 | 80000336 |
| P3 | 80000337 |

4 Player battle mode score memory locations:

| Player | Battle ranking |
| - | - |
| P1 | 80000338 |
| P2 | 80000339 |
| P3 | 8000033A |
| P4 | 8000033B |

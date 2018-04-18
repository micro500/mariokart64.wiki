### Segment 6 file:

Segment 6 is MIO0 encoded

|Start|End|Description|
|---|---|---|
|0x0000|0x5568|Display lists|
|0x5568|0x57B0|Unknown (path?)|
|0x57B0|0x6750|Path 0 data|
|0x6750|0x6950|Piranha plant palette|
|0x6950|0x6990|Piranha plant vertices|
|0x6990|0x6A28|Piranha plant display lists|
|0x6A28|0x6A60|Tree vertices|
|0x6A68|0x6B08|Tree display lists|
|0x6B08|0x7068|Rotating sign vertices|
|0x7068|0x9068|Rotating sign texture|
|0x9068|0x9498|Rotating sign display list|
|0x9498|0x9518|Object list: item boxes|
|0x9518|0x9570|Object list: piranha plants|
|0x9570|0x9650|Object list: trees|
|0x9650|0x97F8|Surface map table|
  
### Segment 9:

Segment 9 is not MIO0 encoded

|Start|End|Description|
|---|---|---|
|0x0000|0x01F0|Texture file list|
|0x01F0|0x0300|Section+direction table|

### Section+Direction table
The table has 17 sections.

The segment address for the table is hardcoded as follows:
```
ROM       RAM          Opcode     Instruction
0xFBE0C   0x802927FC   3C040900:  lui a0, 0x0900
0xFBE20   0x80292810   248401F0:  addiu a0, a0, 0x01F0
```

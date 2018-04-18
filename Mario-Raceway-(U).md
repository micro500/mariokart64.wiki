## Segment 6 file:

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
  
## Segment 9:

Segment 9 is not MIO0 encoded

|Start|End|Description|
|---|---|---|
|0x0000|0x01F0|Texture file list|
|0x01F0|0x0300|Section+direction table|

## Section+Direction table
The table has 17 sections.

The segment address for the table is hardcoded as follows:
```
ROM       RAM          Opcode     Instruction
0xFBE0C   0x802927FC   3C040900:  lui a0, 0x0900
0xFBE20   0x80292810   248401F0:  addiu a0, a0, 0x01F0
```

## Final display list order
The game renders the level in the following order:
1. **07003508** (_all_billboards__)
2. **07003240** (billboard_1and2__)
3. **070014A0** (Audience__)
4. Section+Direction display list
5. **07000450** (Billboards_3_)
6. **07000240** (Billboards_2_)
7. **070000E0** (Billboards_1_)
8. **07000160** (Audience_board__)

All of the segment 7 addresses in that list are hardcoded:

**07003508** (_all_billboards__)
```
ROM       RAM          Opcode     Instruction
0xFBDBC   0x802927AC   3C0F0700:  lui t7, 0x0700
0xFBDC0   0x802927B0   35EF3508:  ori t7, t7, 0x3508
```

**07003240** (billboard_1and2__)
```
ROM       RAM          Opcode     Instruction
0xFBDDC   0x802927CC   3C0C0700:  lui t4, 0x0700
0xFBDE0   0x802927D0   358C3240:  ori t4, t4, 0x3240
```

**070014A0** (Audience__)
```
ROM       RAM          Opcode     Instruction
0xFBDFC   0x802927EC   3C0F0700:  lui t7, 0x0700
0xFBE00   0x802927F0   35EF14A0:  ori t7, t7, 0x14A0
```

**07000450** (Billboards_3_)
```
ROM       RAM          Opcode     Instruction
0xFBE88   0x80292878   3C0E0700:  lui t6, 0x0700
0xFBE8C   0x8029287C   35CE0450:  ori t6, t6, 0x0450
```

**07000240** (Billboards_2_)
```
ROM       RAM          Opcode     Instruction
0xFBEA8   0x80292898   3C190700:  lui t9, 0x0700
0xFBEAC   0x8029289C   37390240:  ori t9, t9, 0x0240
```

**070000E0** (Billboards_1_)
```
ROM       RAM          Opcode     Instruction
0xFBECC   0x802928BC   3C180700:  lui t8, 0x0700
0xFBEE4   0x802928D4   371800E0:  ori t8, t8, 0x00E0
```

**07000160** (Audience_board__)
```
ROM       RAM          Opcode     Instruction
0xFBF00   0x802928F0   3C0D0700:  lui t5, 0x0700
0xFBF04   0x802928F4   35AD0160:  ori t5, t5, 0x0160
```
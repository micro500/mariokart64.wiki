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

### Segment 7:
|Seg start|Seg end|Comp Start|Comp End|Name|Calls|
|---:|---:|---:|---:|---|---|
|07:000000|07:000070|0x0|0x1B|Fence 2||
|07:000070|07:0000E0|0x1B|0x36|Fence 1||
|07:0000E0|07:0000F8|0x36|0x3D|All fences|07:000070 - Fence 1<br>07:000000 - Fence 2<br>|
|07:0000F8|07:000160|0x3D|0x53|Audience flags||
|07:000160|07:000170|0x53|0x57|Audience flags_|07:0000F8 - Audience flags<br>|
|07:000170|07:0001D8|0x57|0x6D|Billboard posts (Luigi's)||
|07:0001D8|07:000240|0x6D|0x83|Billboard posts (Koopa Air)||
|07:000240|07:000258|0x83|0x8A|Billboard Posts group 1|07:0001D8 - Billboard posts (Koopa Air)<br>07:000170 - Billboard posts (Luigi's)<br>|
|07:000258|07:0002C0|0x8A|0xA0|Billboard posts (Nintendo)||
|07:0002C0|07:000328|0xA0|0xB6|Billboard posts (Mario Star)||
|07:000328|07:0003D8|0xB6|0xF7|Billboard posts (Shot)||
|07:0003D8|07:000450|0xF7|0x117|Billboard posts (Yoshi)||
|07:000450|07:000478|0x117|0x124|Billboard Posts group 2|07:0003D8 - Billboard posts (Yoshi)<br>07:000328 - Billboard posts (Shot)<br>07:0002C0 - Billboard posts (Mario Star)<br>07:000258 - Billboard posts (Nintendo)<br>|
|07:000478|07:0004A0|0x124|0x131|Billboard posts, Audience flags, fences|07:000450 - Billboard Posts group 2<br>07:000240 - Billboard Posts group 1<br>07:000160 - Audience flags_<br>07:0000E0 - All fences<br>|
|07:0004A0|07:0004B0|0x131|0x135|Billboard posts, Audience flags, fences (2)|07:000478 - Billboard posts, Audience flags, fences<br>|
|07:0004B0|07:000588|0x135|0x18F|Pipe Inside (high poly)||
|07:000588|07:0008E8|0x18F|0x368|Pipe Outside (high poly)||
|07:0008E8|07:000900|0x368|0x36F|Pipe (high poly)|07:000588 - Pipe Outside (high poly)<br>07:0004B0 - Pipe Inside (high poly)<br>|
|07:000900|07:000A08|0x36F|0x3AD|Mushroom piece 1||
|07:000A08|07:000B10|0x3AD|0x3EB|Mushroom piece 2||
|07:000B10|07:000C18|0x3EB|0x429|Mushroom piece 3||
|07:000C18|07:000D20|0x429|0x467|Mushroom piece 4||
|07:000D20|07:000E28|0x467|0x4A5|Mushroom piece 5||
|07:000E28|07:000F30|0x4A5|0x4E3|Mushroom piece 6||
|07:000F30|07:001038|0x4E3|0x521|Mushroom piece 7||
|07:001038|07:001140|0x521|0x55F|Mushroom piece 8||
|07:001140|07:001188|0x55F|0x578|Big mushroom|07:001038 - Mushroom piece 8<br>07:000F30 - Mushroom piece 7<br>07:000E28 - Mushroom piece 6<br>07:000D20 - Mushroom piece 5<br>07:000C18 - Mushroom piece 4<br>07:000B10 - Mushroom piece 3<br>07:000A08 - Mushroom piece 2<br>07:000900 - Mushroom piece 1<br>|
|07:001188|07:001348|0x578|0x606|Audience top/sides||
|07:001348|07:0013C0|0x606|0x626|Audience board||
|07:0013C0|07:001438|0x626|0x667|Audience hat||
|07:001438|07:0014A0|0x667|0x67D|Audience hat logo||
|07:0014A0|07:0014C8|0x67D|0x68A|Audience|07:001438 - Audience hat logo<br>07:0013C0 - Audience hat<br>07:001348 - Audience board<br>07:001188 - Audience top/sides<br>|
|07:0014C8|07:001500|0x68A|0x6A3|Track 5||
|07:001500|07:001550|0x6A3|0x6CB|Track 6||
|07:001550|07:001600|0x6CB|0x72B|Track 7||
|07:001600|07:001668|0x72B|0x760|Track 8||
|07:001668|07:0016D8|0x760|0x79A|Track 4||
|07:0016D8|07:001770|0x79A|0x7ED|Track 3||
|07:001770|07:0017D8|0x7ED|0x822|Track 2||
|07:0017D8|07:001850|0x822|0x840|Track 1||
|07:001850|07:001890|0x840|0x85E|Track 9||
|07:001890|07:0018B8|0x85E|0x86D|Track 14||
|07:0018B8|07:0018E0|0x86D|0x87C|Track 15||
|07:0018E0|07:001950|0x87C|0x8B6|Track 16||
|07:001950|07:001988|0x8B6|0x8CF|Track 17||
|07:001988|07:001A08|0x8CF|0x913|Track 13||
|07:001A08|07:001A80|0x913|0x952|Track 12||
|07:001A80|07:001AF8|0x952|0x991|Track 11||
|07:001AF8|07:001B28|0x991|0x9A5|Track 10||
|07:001B28|07:001BB8|0x9A5|0x9D9|All track|07:001AF8 - Track 10<br>07:001A80 - Track 11<br>07:001A08 - Track 12<br>07:001988 - Track 13<br>07:001950 - Track 17<br>07:0018E0 - Track 16<br>07:0018B8 - Track 15<br>07:001890 - Track 14<br>07:001850 - Track 9<br>07:0017D8 - Track 1<br>07:001770 - Track 2<br>07:0016D8 - Track 3<br>07:001668 - Track 4<br>07:001600 - Track 8<br>07:001550 - Track 7<br>07:001500 - Track 6<br>07:0014C8 - Track 5<br>|
|07:001BB8|07:001C48|0x9D9|0xA06|Center brick wall 8||
|07:001C48|07:001CF8|0xA06|0xA45|Center brick wall 9||
|07:001CF8|07:001DA8|0xA45|0xA86|Center brick wall 10||
|07:001DA8|07:001E30|0xA86|0xAB0|Center brick wall 11||
|07:001E30|07:001EA8|0xAB0|0xAD0|Center brick wall 12||
|07:001EA8|07:001F30|0xAD0|0xAFA|Outer brick wall 2||
|07:001F30|07:001FB0|0xAFA|0xB1F|Outer brick wall 1||
|07:001FB0|07:002038|0xB1F|0xB49|Center brick wall 7||
|07:002038|07:0020B0|0xB49|0xB69|Center brick wall 1||
|07:0020B0|07:002138|0xB69|0xB93|Center brick wall 2||
|07:002138|07:0021C0|0xB93|0xBBD|Center brick wall 3||
|07:0021C0|07:002248|0xBBD|0xBE7|Center brick wall 4||
|07:002248|07:0022B8|0xBE7|0xC02|Center brick wall 5||
|07:0022B8|07:002340|0xC02|0xC2C|Center brick wall 6||
|07:002340|07:0023B8|0xC2C|0xC4C|Outer brick wall 3||
|07:0023B8|07:002420|0xC4C|0xC62|Outer brick wall 11||
|07:002420|07:002498|0xC62|0xC82|Outer brick wall 12||
|07:002498|07:002510|0xC82|0xCA2|Outer brick wall 13||
|07:002510|07:002588|0xCA2|0xCC2|Outer brick wall 14||
|07:002588|07:002600|0xCC2|0xCE2|Outer brick wall 15||
|07:002600|07:002680|0xCE2|0xD07|Outer brick wall 16||
|07:002680|07:0026F8|0xD07|0xD27|Outer brick wall 10||
|07:0026F8|07:002760|0xD27|0xD3D|Outer brick wall 4||
|07:002760|07:0027E8|0xD3D|0xD67|Outer brick wall 5||
|07:0027E8|07:002870|0xD67|0xD91|Outer brick wall 6||
|07:002870|07:0028F8|0xD91|0xDBB|Outer brick wall 7||
|07:0028F8|07:0029B0|0xDBB|0xDFF|Outer brick wall 8||
|07:0029B0|07:002A28|0xDFF|0xE1F|Outer brick wall 9||
|07:002A28|07:002B10|0xE1F|0xE74|All brick walls|07:0029B0 - Outer brick wall 9<br>07:0028F8 - Outer brick wall 8<br>07:002870 - Outer brick wall 7<br>07:0027E8 - Outer brick wall 6<br>07:002760 - Outer brick wall 5<br>07:0026F8 - Outer brick wall 4<br>07:002680 - Outer brick wall 10<br>07:002600 - Outer brick wall 16<br>07:002588 - Outer brick wall 15<br>07:002510 - Outer brick wall 14<br>07:002498 - Outer brick wall 13<br>07:002420 - Outer brick wall 12<br>07:0023B8 - Outer brick wall 11<br>07:002340 - Outer brick wall 3<br>07:0022B8 - Center brick wall 6<br>07:002248 - Center brick wall 5<br>07:0021C0 - Center brick wall 4<br>07:002138 - Center brick wall 3<br>07:0020B0 - Center brick wall 2<br>07:002038 - Center brick wall 1<br>07:001FB0 - Center brick wall 7<br>07:001F30 - Outer brick wall 1<br>07:001EA8 - Outer brick wall 2<br>07:001E30 - Center brick wall 12<br>07:001DA8 - Center brick wall 11<br>07:001CF8 - Center brick wall 10<br>07:001C48 - Center brick wall 9<br>07:001BB8 - Center brick wall 8<br>|
|07:002B10|07:002B98|0xE74|0xE9E|Pipe Inside (low poly)||
|07:002B98|07:002D68|0xE9E|0xF8B|Pipe outside (low poly)||
|07:002D68|07:002D80|0xF8B|0xF92|Pipe (low poly)|07:002B98 - Pipe outside (low poly)<br>07:002B10 - Pipe Inside (low poly)<br>|
|07:002D80|07:003050|0xF92|0x1115|Audience box, back of brick walls||
|07:003050|07:003060|0x1115|0x1119|Audience box, back of brick walls (2)|07:002D80 - Audience box, back of brick walls<br>|
|07:003060|07:003150|0x1119|0x114A|Billboard (Luigi's)||
|07:003150|07:003240|0x114A|0x117B|Billboard (Koopa Air)||
|07:003240|07:003258|0x117B|0x1182|Billboard group 1 (Luigi's and Koopa Air)|07:003150 - Billboard (Koopa Air)<br>07:003060 - Billboard (Luigi's)<br>|
|07:003258|07:0032F0|0x1182|0x119F|Billboard (Nintendo)||
|07:0032F0|07:003388|0x119F|0x11BC|Billboard (Mario Star)||
|07:003388|07:003460|0x11BC|0x1201|Billboard (Shot)||
|07:003460|07:003508|0x1201|0x1228|Billboard (Yoshi)||
|07:003508|07:003530|0x1228|0x1235|Billboard group 2|07:003460 - Billboard (Yoshi)<br>07:003388 - Billboard (Shot)<br>07:0032F0 - Billboard (Mario Star)<br>07:003258 - Billboard (Nintendo)<br>|
|07:003530|07:0035A8|0x1235|0x1253|Grass 11 (low poly)||
|07:0035A8|07:003630|0x1253|0x127B|Grass 10 (low poly)||
|07:003630|07:0036B0|0x127B|0x12A0|Grass 12 (low poly)||
|07:0036B0|07:003728|0x12A0|0x12C0|Grass 14 (low poly)||
|07:003728|07:003798|0x12C0|0x12D9|Grass 17 (low poly)||
|07:003798|07:003818|0x12D9|0x12FC|Grass 19 (low poly)||
|07:003818|07:0038B8|0x12FC|0x1331|Grass 13 (low poly)||
|07:0038B8|07:003950|0x1331|0x1363|Grass 7 (low poly)||
|07:003950|07:0039E8|0x1363|0x1395|Grass 1 (low poly)||
|07:0039E8|07:003AB8|0x1395|0x13E4|Grass 2 (low poly)||
|07:003AB8|07:003BB0|0x13E4|0x144C|Grass 3 (low poly)||
|07:003BB0|07:003C28|0x144C|0x146A|Grass 4 (low poly)||
|07:003C28|07:003CD8|0x146A|0x14A9|Grass 5 (low poly)||
|07:003CD8|07:003D50|0x14A9|0x14C9|Grass 6 (low poly)||
|07:003D50|07:003E00|0x14C9|0x1508|Grass 16 (low poly)||
|07:003E00|07:003E78|0x1508|0x1526|Grass 26 (low poly)||
|07:003E78|07:003EF8|0x1526|0x1549|Grass 28 (low poly)||
|07:003EF8|07:003F80|0x1549|0x1571|Grass 27 (low poly)||
|07:003F80|07:004028|0x1571|0x15A9|Grass 30 (low poly)||
|07:004028|07:0040D8|0x15A9|0x15E8|Grass 31 (low poly)||
|07:0040D8|07:004188|0x15E8|0x1627|Grass 32 (low poly)||
|07:004188|07:004210|0x1627|0x164F|Grass 33 (low poly)||
|07:004210|07:004290|0x164F|0x1674|Grass 25 (low poly)||
|07:004290|07:004348|0x1674|0x16B8|Grass 18 (low poly)||
|07:004348|07:0043C0|0x16B8|0x16D8|Grass 20 (low poly)||
|07:0043C0|07:004458|0x16D8|0x1708|Grass 21 (low poly)||
|07:004458|07:0044C0|0x1708|0x171E|Grass 22 (low poly)||
|07:0044C0|07:004540|0x171E|0x1741|Grass 23 (low poly)||
|07:004540|07:0045B0|0x1741|0x175C|Grass 24 (low poly)||
|07:0045B0|07:0046A0|0x175C|0x17B4|Not road (low poly)|07:004540 - Grass 24 (low poly)<br>07:0044C0 - Grass 23 (low poly)<br>07:004458 - Grass 22 (low poly)<br>07:0043C0 - Grass 21 (low poly)<br>07:004348 - Grass 20 (low poly)<br>07:004290 - Grass 18 (low poly)<br>07:004210 - Grass 25 (low poly)<br>07:004188 - Grass 33 (low poly)<br>07:0040D8 - Grass 32 (low poly)<br>07:004028 - Grass 31 (low poly)<br>07:003F80 - Grass 30 (low poly)<br>07:003EF8 - Grass 27 (low poly)<br>07:003E78 - Grass 28 (low poly)<br>07:003E00 - Grass 26 (low poly)<br>07:003D50 - Grass 16 (low poly)<br>07:003CD8 - Grass 6 (low poly)<br>07:003C28 - Grass 5 (low poly)<br>07:003BB0 - Grass 4 (low poly)<br>07:003AB8 - Grass 3 (low poly)<br>07:0039E8 - Grass 2 (low poly)<br>07:003950 - Grass 1 (low poly)<br>07:0038B8 - Grass 7 (low poly)<br>07:003818 - Grass 13 (low poly)<br>07:003798 - Grass 19 (low poly)<br>07:003728 - Grass 17 (low poly)<br>07:0036B0 - Grass 14 (low poly)<br>07:003630 - Grass 12 (low poly)<br>07:0035A8 - Grass 10 (low poly)<br>07:003530 - Grass 11 (low poly)<br>|
|07:0046A0|07:004780|0x17B4|0x180D|Grass 18 (high poly)||
|07:004780|07:004870|0x180D|0x1870|Grass 16 (high poly)||
|07:004870|07:004950|0x1870|0x18CB|Grass 13 (high poly)||
|07:004950|07:0049E8|0x18CB|0x18F9|Grass 19 (high poly)||
|07:0049E8|07:004A68|0x18F9|0x191E|Grass 17 (high poly)||
|07:004A68|07:004AD8|0x191E|0x1937|OOB 2 ||
|07:004AD8|07:004B50|0x1937|0x1957|Grass 15 (low poly)||
|07:004B50|07:004BB8|0x1957|0x196D|OOB 13 ||
|07:004BB8|07:004C28|0x196D|0x1986|OOB 1 ||
|07:004C28|07:004CB8|0x1986|0x19B3|Grass 8 (low poly)||
|07:004CB8|07:004D48|0x19B3|0x19E0|OOB 3 ||
|07:004D48|07:004E20|0x19E0|0x1A34|Grass 14 (high poly)||
|07:004E20|07:004EE8|0x1A34|0x1A84|Grass 5 (high poly)||
|07:004EE8|07:004F90|0x1A84|0x1ABE|Grass 4 (high poly)||
|07:004F90|07:0050E8|0x1ABE|0x1B5C|Grass 3 (high poly)||
|07:0050E8|07:005218|0x1B5C|0x1BE1|Grass 2 (high poly)||
|07:005218|07:0052B8|0x1BE1|0x1C18|Grass 1 (high poly)||
|07:0052B8|07:005368|0x1C18|0x1C57|Grass 6 (high poly)||
|07:005368|07:005408|0x1C57|0x1C8C|Grass 12 (high poly)||
|07:005408|07:0054B0|0x1C8C|0x1CC4|Grass 10 (high poly)||
|07:0054B0|07:005550|0x1CC4|0x1CF9|Grass 11 (high poly)||
|07:005550|07:005608|0x1CF9|0x1D3D|Grass 9 (high poly)||
|07:005608|07:0056F0|0x1D3D|0x1D99|Grass 7 (high poly)||
|07:0056F0|07:005768|0x1D99|0x1DB9|OOB 5||
|07:005768|07:005870|0x1DB9|0x1E25|Grass 32 (high poly)||
|07:005870|07:005970|0x1E25|0x1E8E|Grass 31 (high poly)||
|07:005970|07:005A48|0x1E8E|0x1EE4|Grass 30 (high poly)||
|07:005A48|07:005AE0|0x1EE4|0x1F12|Grass 29 (low poly)||
|07:005AE0|07:005BC8|0x1F12|0x1F70|Grass 27 (high poly)||
|07:005BC8|07:005C80|0x1F70|0x1FB2|Grass 33 (high poly)||
|07:005C80|07:005CE8|0x1FB2|0x1FC6|OOB 7||
|07:005CE8|07:005D70|0x1FC6|0x1FEE|OOB 4||
|07:005D70|07:005DF0|0x1FEE|0x2011|OOB 12||
|07:005DF0|07:005E58|0x2011|0x2025|OOB 11||
|07:005E58|07:005ED0|0x2025|0x2043|OOB 10||
|07:005ED0|07:005F88|0x2043|0x2085|Grass 28 (high poly)||
|07:005F88|07:006068|0x2085|0x20DC|Grass 23 (high poly)||
|07:006068|07:0060F0|0x20DC|0x2106|Grass 21 2 (high poly)||
|07:0060F0|07:006198|0x2106|0x2140|Grass 21 1 (high poly)||
|07:006198|07:006240|0x2140|0x217C|Grass 20 (high poly)||
|07:006240|07:0062A0|0x217C|0x218B|OOB 6||
|07:0062A0|07:006308|0x218B|0x21A1|OOB 8||
|07:006308|07:0063B0|0x21A1|0x21D9|Grass 26 (high poly)||
|07:0063B0|07:006490|0x21D9|0x2230|Grass 25 (high poly)||
|07:006490|07:006528|0x2230|0x225E|Grass 24 (high poly)||
|07:006528|07:006598|0x225E|0x2277|OOB 9 ||
|07:006598|07:006710|0x2277|0x2302|Not road (high poly)|07:006528 - OOB 9 <br>07:006490 - Grass 24 (high poly)<br>07:0063B0 - Grass 25 (high poly)<br>07:006308 - Grass 26 (high poly)<br>07:0062A0 - OOB 8<br>07:006240 - OOB 6<br>07:006198 - Grass 20 (high poly)<br>07:0060F0 - Grass 21 1 (high poly)<br>07:006068 - Grass 21 2 (high poly)<br>07:005F88 - Grass 23 (high poly)<br>07:005ED0 - Grass 28 (high poly)<br>07:005E58 - OOB 10<br>07:005DF0 - OOB 11<br>07:005D70 - OOB 12<br>07:005CE8 - OOB 4<br>07:005C80 - OOB 7<br>07:005BC8 - Grass 33 (high poly)<br>07:005AE0 - Grass 27 (high poly)<br>07:005A48 - Grass 29 (low poly)<br>07:005970 - Grass 30 (high poly)<br>07:005870 - Grass 31 (high poly)<br>07:005768 - Grass 32 (high poly)<br>07:0056F0 - OOB 5<br>07:005608 - Grass 7 (high poly)<br>07:005550 - Grass 9 (high poly)<br>07:0054B0 - Grass 11 (high poly)<br>07:005408 - Grass 10 (high poly)<br>07:005368 - Grass 12 (high poly)<br>07:0052B8 - Grass 6 (high poly)<br>07:005218 - Grass 1 (high poly)<br>07:0050E8 - Grass 2 (high poly)<br>07:004F90 - Grass 3 (high poly)<br>07:004EE8 - Grass 4 (high poly)<br>07:004E20 - Grass 5 (high poly)<br>07:004D48 - Grass 14 (high poly)<br>07:004CB8 - OOB 3 <br>07:004C28 - Grass 8 (low poly)<br>07:004BB8 - OOB 1 <br>07:004B50 - OOB 13 <br>07:004AD8 - Grass 15 (low poly)<br>07:004A68 - OOB 2 <br>07:0049E8 - Grass 17 (high poly)<br>07:004950 - Grass 19 (high poly)<br>07:004870 - Grass 13 (high poly)<br>07:004780 - Grass 16 (high poly)<br>07:0046A0 - Grass 18 (high poly)<br>|
|07:006710|07:0068B0|0x2302|0x23CF|Pipe (closed) (low poly)||
|07:0068B0|07:0068C0|0x23CF|0x23D3|Pipe (closed) (low poly) (2)|07:006710 - Pipe (closed) (low poly)<br>|
|07:0068C0|07:006928|0x23D3|0x23F8|Everything|07:0068B0 - Pipe (closed) (low poly) (2)<br>07:006598 - Not road (high poly)<br>07:0045B0 - Not road (low poly)<br>07:003508 - Billboard group 2<br>07:003240 - Billboard group 1 (Luigi's and Koopa Air)<br>07:003050 - Audience box, back of brick walls (2)<br>07:002D68 - Pipe (low poly)<br>07:002A28 - All brick walls<br>07:001B28 - All track<br>07:0014A0 - Audience<br>07:001140 - Big mushroom<br>07:0008E8 - Pipe (high poly)<br>|
|07:006928|07:006938|0x23F8|0x23FC|Everything (2)|07:0068C0 - Everything<br>|

## Section+Direction table
The table has 17 sections.

The segment address for the table (09:0001F0) is hardcoded as follows:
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

## Special level objects

### Rotating sign
There are two rotating signs. The rotating signs are treated as an object, but the coordinates for each are hardcoded:


**Sign 1 X (150 0x43160000)**
```
ROM        RAM          Opcode     Instruction
0x1071FC   0x8029DBEC   3C054316:  lui a1, 0x4316
```

**Sign 1 Y (-1300 0xC4A28000)**
```
ROM        RAM          Opcode     Instruction
0x1071F0   0x8029DBE0   3C07C4A2:  lui a3, 0xC4A2
0x1071F4   0x8029DBE4   34E78000:  ori a3, a3, 0x8000
```

**Sign 1 Z (40 0x42200000)**
```
ROM        RAM          Opcode     Instruction
0x107204   0x8029DBF4   3C064220:  lui a2, 0x4220
```

**Sign 2 X (2520 0x451d8000)**
```
ROM        RAM          Opcode     Instruction
0x107230   0x8029DC20   3C05451D:  lui a1, 0x451D
0x107234   0x8029DC24   34A58000:  ori a1, a1, 0x8000
```

**Sign 2 Y (1240 0x449b0000)**
```
ROM        RAM          Opcode     Instruction
0x107244   0x8029DC34   3C07449B:  lui a3, 0x449B
```

**Sign 2 Z (0 0x00000000)**
```
ROM        RAM          Opcode     Instruction
0x10723C   0x8029DC2C   24060000:  addiu a2, r0, 0
```

The sign's dlist draws the sign at the origin. The game adds a matrix transform before this dlist which translates and rotates the vertices to be in the correct location.

TODO: Detail the pieces in the display list

The sign's main dlist (06:009330) is hardcoded:
```
ROM        RAM          Opcode     Instruction
0x10C0B4   0x802A2AA4   3C0A0601:  lui t2, 0x0601
0x10C0B8   0x802A2AA8   254A9330:  ori t2, t2, 0x9330
```

### Trees
Trees have a display list and vertices contained in segment 6. The texture is located at 03:009000. This address is coded in the display list:
```
06:006AA8: FD500000 03009000
```

The display list draws a rectangle based at the origin. The vertices for this rectangle are located at (06:006A28). That address is coded in the display list:
```
06:006AE0: 0400103F 06006A28
```

The segment address for the tree dlist (06:006A68) is hardcoded:
```
ROM        RAM          Opcode     Instruction
0x1028D8   0x802992C8   3C180600:  lui t8, 0x0600
0x1028F0   0x802992E0   27186A68:  addiu t8, t8, 0x6A68
```

Segment 6 also has a list of coordinates of where to put the trees in the level. The segment address for this list (06:009570) is hardcoded:
```
ROM        RAM          Opcode     Instruction
0x1071CC   0x8029DBBC   3C040601:  lui a0, 0x0601
0x1071D4   0x8029DBC4   24849570:  addiu a0, a0, -0x6a90
```

### Piranha plants
Piranha plants are rendered from a display list in segment 6. The texture is animated from a bank of textures starting at (XXXXX). The textures are in the YYYY format which require a palette. This palette is loaded from segment 6. The segment address for the palette (06:006750) is coded in the dlist:
```
06:0069D8: FD100000 06006750
```

The display list draws a rectangle based at the origin. The vertices for this rectangle are located at (06:006950). That address is coded in the display list:
```
06:006A08: 0400103F 06006950
```

The segment address for where to find the plants's display list (06006990) is hardcoded:
```
ROM        RAM          Opcode     Instruction
0x101C78   0x80298668   3C0F0600:  lui t7, 0x0600
0x101C7C   0x8029866C   25EF6990:  ori t7, t7, 0x6990
```

Segment 6 also has a list of coordinates of where to put the plants in the level. The segment address for this list (06:009518) is hardcoded:
```
ROM        RAM          Opcode     Instruction
0x1071D8   0x8029DBC8   3C040601:  lui a0, 0x0601
0x1071E0   0x8029DBD0   24849518:  addiu a0, a0, -0x6ae8
```


TODO: Where is the texture hardcoded, where is the timer? where does it choose the final texture,

### Item boxes
Segment 6 has a list of coordinates of where to put the item boxes in the level. The segment address for this list (06:009498) is hardcoded:
```
ROM        RAM          Opcode     Instruction
0x1071E4   0x8029DBD4   3C040601:  lui a0, 0x0601
0x1071EC   0x8029DBDC   24849498:  addiu a0, a0, -0x6b68
```

The 4th value in the coordinates varies between 0 and 2. The purpose of this value is unknown.

## Surface map 
The segment address for the surface map (06:009650) is hardcoded:
```
ROM       RAM          Opcode     Instruction
0xFF484   0x80295E74   3C040601:  lui a0, 0x0601
0xFF48C   0x80295E7C   24849650:  addiu a0, a0, -0x69b0
```
TODO: Document what seg 7 lists are included here and what they are tagged as

Before processing that table the game processes the display list for the full big mushroom (07:001140). This is hardcoded at
```
ROM       RAM          Opcode     Instruction
0xFF44C   0x80295E3C   3C040700:  lui a0, 0x0700
0xFF454   0x80295E44   34841140:  addiu a0, a0, 0x1140
```

## Pipe
TODO: High/low poly, how it picks which version, unused(?) capped version


TODO: Check if the li instructions are actually lui, ori


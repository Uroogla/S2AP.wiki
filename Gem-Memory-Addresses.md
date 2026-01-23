Below is the bitmask for a save file that has collected every gem.  Notes are made for some other permanent flags that are set in this data array (for example, multigem chests receive a bit when broken, such that they do not respawn).  Each row indicates the number of gems in it, to help with verification.

Be careful about endianness.  PSX uses little endian, meaning that the if the word at 0x67300 is 0x12345678, then the byte at 0x67300 is 0x78, not 0x12.

Some emulators will expect the use of memory addresses beginning with 0x8 rather than 0x0.  Duckstation generally works best writing to 0x0, but under normal circumstances, the values should be synced.

## Glimmer
Glimmer pre-Moneybags
```
0x0006acaa   0xffffffc0   26
0x0006acae   0xffffffff   32
0x0006acb2   0x000000ff    8
0x0006acb6   0x00000000
0x0006acba   0x013fe000   10 -> 76 of 133
```

Glimmer without climb
```
0x0006acaa   0xffffffc0   26
0x0006acae   0xffffffff   32
0x0006acb2   0xffffffff   32
0x0006acb6   0x1f881fff   20
0x0006acba   0x013ffc00   13   -> 123 of 133
```

Glimmer climb gems
```
0x0006acaa   0x00000000
0x0006acae   0x00000000
0x0006acb2   0x00000000
0x0006acb6   0x0077e000   9
0x0006acba   0x00400000   1
```

Glimmer empty spots - these do not contain gems
```
0x0006acaa   0x0000003f
0x0006acb6   0xe0000000
0x0006acba   0xfe8003ff
```

## Summer Forest
Summer Forest pre-swim
```
0x0006ac84   0xf8000000    5
0x0006ac88   0x8fc080ff   16
0x0006ac8c   0x00000c67    7
0x0006ac90   0x1e07f000   11
0x0006ac94   0xc0017dff   17
0x0006ac98   0x00000007    3 -> 59 of 138
```

Summer Forest post-swim total
```
0x0006ac84   0xfbefefe1   25
0x0006ac88   0x8fff80ff   22
0x0006ac8c   0x1fc0fe7f   21
0x0006ac90   0x1ffff000   17
0x0006ac94   0xffffffff   32
0x0006ac98   0x00000007    3 -> 120 of 138
```

Summer Forest post-swim only
```
0x0006ac84   0x03efefe1   
0x0006ac88   0x003f0000   
0x0006ac8c   0x1fc0f218   
0x0006ac90   0x01f80000   
0x0006ac94   0x3ffe8200
```

Summer Forest post-climb total
```
0x0006ac84   0xfbefefe1
0x0006ac88   0x8fff80ff
0x0006ac8c   0x3ffcfe7f   
0x0006ac90   0x1ffff3e0
```

Summer Forest post-climb only
```
0x0006ac84   0x00000000   
0x0006ac88   0x00000000
0x0006ac8c   0x203c0000   
0x0006ac90   0x000003e0
```

Summer Forest behind wall only
```
0x0006ac84   0x0010101e
0x0006ac88   0x00000000   
0x0006ac8c   0x00000000
0x0006ac90   0x00000410
```

Summer Forest life bottle by Glimmer 1
`0x0006ac8c   0x80000000`
Summer Forest life bottle by Glimmer 2
`0x0006ac90   0x00000001`
Summer Forest life bottle by sunny beach
`0x0006ac88   0x40000000`

## Idol Springs
Idol No Swim Gems  (149)
```
0x0006acc4   0xffe07fff   26
0x0006acc8   0x2fffffff   29       (strong chest 0x40000000)
0x0006accc   0x0d4ff7f8   20
0x0006acd0   0xbdfffc03   22
0x0006acd4   0xfffe001f   20
0x0006acd8   0x0000003f    6  -> 123
```

Idol Swim Gems
```
0x0006acc4   0x001f8000    6
0x0006acc8   0x90000000    2 
0x0006accc   0xf0300807   10
0x0006acd0   0x000003fc    8
```

Idol Life Bottle
`0x0006acd0   0x02000000`

## Colossus
Colossus Gem Mask
```
0x0006ace6   0xffff8000   17
0x0006acea   0x000fff7e   18   (0x00000080 is strong chest)
0x0006acee   0xffffbffe   30
0x0006acf2   0x8fffffff   29
0x0006acf6   0xffffffbf   31
0x0006acfa   0x1c0001ff   12   137
```

Colossus Life Bottle
`0x0006acfa   0x00400000`


## Hurricos
Hurricos Gem Mask   (114)
```
0x0006ad04   0xffffffff   32
0x0006ad08   0xffffc1ff   27
0x0006ad0c   0xdf8bffff   27 (0x00040000 is strong chest)
0x0006ad10   0x1bf7ffff   27
0x0006ad14   0x00000008    1   114
``` 

Hurricos Life Bottle
`0x0006ad0c   0x20000000`

## Aquaria Towers
Aquaria Pre-Sub Gems   137 total gems
```
0x0006ad24   0x8c007f83   13
0x0006ad28   0xffffffff   32
0x0006ad2c   0x00000003    2
0x0006ad30   0x00000000
0x0006ad34   0x00000040    1
0x0006ad38   0x007fffb0   18    66
```

Aquaria Post-Sub Gems   (2 strong chests)
```
0x0006ad24   0x73ff807c   19
0x0006ad28   0x00000000
0x0006ad2c   0x100ffffc   19
0x0006ad30   0xffffeff0   27 (0x00001000 is sub tunnel strong chest)
0x0006ad34   0x0000003f    6
0x0006ad38   0x00000000      (0x00000040 is 4 shark strong chest)    71
```

Aquaria Life Bottle
`0x0006ad2c   0x20000000`

## Sunny Beach
Sunny Beach non-climb
```
0x0006ad4c   0xffffc000  18
0x0006ad50   0x6fffffff  30 (0x10000000 is strong chest)
0x0006ad54   0x83fffffc  25
0x0006ad58   0xffe0fffb  26
0x0006ad5c   0x000003ff  10    109
``` 

Sunny Beach climb
```
0x0006ad4c   0x00000000
0x0006ad50   0x80000000   1 
0x0006ad54   0x7c000003   7
0x0006ad58   0x00080000   1    118
``` 

## Autumn Plains
Autumn Plains (106)
No reqs
```
0x0006ada4   0xc0000000    2
0x0006ada8   0xe33fe0ff   22
0x0006adac   0x0000001f    5
0x0006adb0   0x83cc0000    7
0x0006adb4   0xe000000f    7
0x0006adb8   0x00000003    2    45
```

6 orbs/whirlwind
```
0x0006ada4   0x00000000    0   (0x00000100 = breaking orb wall)
0x0006ada8   0x00c00000    2
0x0006adac   0x00000000    0
0x0006adb0   0x00030000    2
0x0006adb4   0x00000000    0
0x0006adb8   0x00000000    0    4
```

climb
```
0x0006ada4   0x00000000    0   
0x0006ada8   0x1c001f00    8
0x0006adac   0x00000060    2
0x0006adb0   0x00300000    2
0x0006adb4   0x00000000    0
0x0006adb8   0x00000000    0    12
```

8 orbs
```
0x0006ada4   0x00000000    0   (0x00000200 = breaking Gulp skip wall)
0x0006ada8   0x00000000    0
0x0006adac   0xffffff80   25
0x0006adb0   0x1c00ffe3   16
0x0006adb4   0x00020000    1
0x0006adb8   0x00000000    0    42
``` 

Shady Access
```
0x0006ada4   0x00000000    0   
0x0006ada8   0x00000000    0
0x0006adac   0x00000000    0
0x0006adb0   0x0000001c    3
0x0006adb4   0x00000000    0
0x0006adb8   0x00000000    0    3
``` 

Autumn life bottle:
`0x0006adb0   0x40000000`

## Skelos Badlands (95)
Gem Mask
```
0x0006adcc   0xfffffff8  29
0x0006add0   0xffff7fff  31   (0x00008000 - break ? bottle)
0x0006add4   0x007fffff  23
0x0006add8   0x00000000   0
0x0006addc   0x03ff0100  11   (0x00000200 - break strong chest)
0x0006ade0   0x00000002   1
```

Skelos life bottle
`0x0006ade0   0x00000008`

## Crystal Glacier (105)
Pre-Moneybags
```
0x0006adf0   0x3ffffc00  20
0x0006adf4   0x0000ffff  16
0x0006adf8   0x00ff8000   9
0x0006adfc   0x7fffff00  23    68
``` 

Post-Moneybags
```
0x0006adf0   0xc0000000   2
0x0006adf4   0xffff0000  16
0x0006adf8   0xff000007  11
0x0006adfc   0x000000ff   8    37
``` 

Life Bottle
`0x0006adfc   0x80000000`

## Breeze Harbor  (97, 2)
Gem Mask
```
0x0006ae14   0xfff83f80  20
0x0006ae18   0xffffffff  32
0x0006ae1c   0xfdefffff  30   (0x02100000 1+2 strong chest)
0x0006ae20   0x00033ff7  15   (0x00000008 3 strong chest)
```

Life Bottle by final fire
`0x0006ae20   0x00008000`
Life Bottle by final cannon
`0x0006ae20   0x00100000`

## Zephyr  (135, 1)
Pre-climb
```
0x0006ae2a   0xfffc7c00  19
0x0006ae2e   0xffffffff  32
0x0006ae32   0xf000007f  11
0c0006ae36   0xeffafff9  27   (0x00050000 1+2 strong chests)
0x0006ae3a   0x8f003fff  19   (0x00800000 first balloon)
0x0006ae3e   0x00010000   1    109
```

Post-climb
```
0x0006ae2a   0x00000000   0
0x0006ae2e   0x00000000   0
0x0006ae32   0x00000000   0
0c0006ae36   0x00000006   2   
0x0006ae3a   0x00000000   0   (0x40000000 ? bottle)
0x0006ae3e   0x0ffe3ffe  24   (0x00000001 3 strong chest)   26
```

Life bottle
`0x0006ae3a   0x00200000`

## Scorch (125, 1)
Gem Mask
```
0x0006ae6c   0xffffffe0  27
0x0006ae70   0xffffffff  32
0x0006ae74   0x0fffffff  28
0x0006ae78   0xfffbfde0  25
0x0006ae7c   0x00171e1f  13   (0x00000100 strong chest)
```

Life Bottle
`0x0006ae78   0x00000004`

## Shady Oasis (119, 1)
Pre-Headbash
```
0x0006ae88   0xe7ffff80  23   (strong chest 0x08000000)
0x0006ae8c   0xffffffff  32
0x0006ae90   0x01ffffff  25
0x0006ae94   0xf0000000   4
0x0006ae98   0xfbf005ff  21   (? bottle 0x00002000)
0x0006ae9c   0x00000e7f  10    115
```

Headbash
```
0x0006ae88   0x00000000
0x0006ae8c   0x00000000
0x0006ae90   0x00000000
0x0006ae94   0x00000000
0x0006ae98   0x00078000   4 (headbash chest 0x00004000)
0x0006ae9c   0x00000000
```

Life Bottle
`0x0006ae90   0x20000000`

## Magma Cone (119, 4)
Pre-Elevator
```
0x0006aeaa   0x03fffffc  24
0x0006aeae   0xffff7000  19   (fireworks bottle 0x00008000)
0x0006aeb2   0x07ffdfff  26   (fireworks bottle 0x00002000)
0x0006aeb6   0x0001fff0  13   82
```

Post-Elevator
```
0x0006aeaa   0xfc000000   6
0x0006aeae   0x00000fff  12
0x0006aeb2   0xf8000000   5
0x0006aeb6   0x38fe000f  14   37
```

Life Bottle Next to Moneybags
`0x0006aeb6   0x01000000`

Life Bottles Glide from Moneybags
```
0x0006aeba   0x00000001
0x0006aeba   0x00000002
0x0006aeba   0x00000004
```

## Fracture Hills (115, 1)
Gem Mask
```
0x0006aece   0xf7fff800  20   (strong chest 0x08000000)
0x0006aed2   0xffffffff  32
0x0006aed6   0x000003ff  10
0x0006aeda   0xfffffff8  29
0x0006aede   0x00ffffff  24    115
``` 

Life Bottle
`0x0006aede   0x01000000`

## Winter Tundra  (101)
Pre-headbash
```
0x0006af24   0xffc00000  10
0x0006af28   0xfff0001f  17
0x0006af2c   0x000007ff  11
0x0006af30   0x001c0006   5
0x0006af34   0x00800000   1    44
``` 

Pre-40 orb
```
0x0006af24   0x000f8000   5   (headbash orb 0x00100000)
0x0006af28   0x000fffe0  15
0x0006af2c   0xffe0f800  16
0x0006af30   0x0003fff9  16   (headbash chest 0x00200000)
0x0006af34   0x00000000     52
``` 

Post-40 orb
```
0x0006af24   0x00000000   
0x0006af28   0x00000000 
0x0006af2c   0x001f0000   5
0x0006af30   0x00000000  
0x0006af34   0x00000000
```        

## Mystic Marsh (139, 2)
Gem Mask
```
0x0006af4c   0xfffffe00  23
0x0006af50   0xffffffff  32
0x0006af54   0xffffffff  32
0x0006af58   0xf87fffff  28
0x0006af5c   0x003fffff  22
0x0006af60   0x00000060   2     139
```

Life bottle by Basil
`0x0006af60   0x00001000`

Life Bottle by cooking pot
`0x0006af60   0x00002000`


## Cloud Temples (111, 1)
Before Headbash
```
0x0006af6e   0xfffffffe  31
0x0006af72   0xff9ffffd  29  (strong chest 0x00400000)
0x0006af76   0xffffffff  32
0x0006af7a   0x003ff00f  14   106
0x0006af7e   0x00000000
```

After Headbash
```
0x0006af6e   0x00000000
0x0006af72   0x00000000 
0x0006af76   0x00000000
0x0006af7a   0x00000f80  5  (headbash chest 0x00000040)
0x0006af7e   0x00000000
```

Life Bottle
`0x0006af72   0x00000002`


## Robotica Farms (127)
Gem Mask
```
0x0006afac   0xffffff80  25
0x0006afb0   0xffffffff  32
0x0006afb4   0x000000ff   8
0x0006afb8   0xfffff000  20
0x0006afbc   0xff03f9fd  23   (strong chest 0x00000002, ? bottle 0x00000400)
0x0006afc0   0x0083ffff  19    127
``` 


## Metropolis (126)
Gem Mask
```
0x0006afca   0xffffffff  32
0x0006afce   0xffffefdf  30 (strong chest 0x00000020, balloon 0x00001000)
0x0006afd2   0xfbfffffe  30 (strong chest 0x00000001, balloon 0x04000000)
0x0006afd6   0xfffffefe  30 (headbash chest 0x00000100, balloon 0x00000001)
0x0006afda   0x000000f0   4 (headbash chest 0x00000001, balloon 0x00000002)
```
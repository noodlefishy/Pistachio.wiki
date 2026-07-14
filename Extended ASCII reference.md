This reference page covers the standard 7-bit ASCII character set (0-127) as a single contiguous table, followed by a
select reference table of useful box-drawing, block-shading, and mathematical symbols from the 8-bit Code Page 437
Extended ASCII set!!

---

## 1. Standard ASCII Reference (0-127)

|   Dec   |  Hex   |  Oct  |    Bin     | Symbol  | Description                        |
|:-------:|:------:|:-----:|:----------:|:-------:|:-----------------------------------|
|  **0**  | `0x00` | `000` | `00000000` |  `NUL`  | Null character (String terminator) |
|  **1**  | `0x01` | `001` | `00000001` |  `SOH`  | Start of Heading                   |
|  **2**  | `0x02` | `002` | `00000010` |  `STX`  | Start of Text                      |
|  **3**  | `0x03` | `003` | `00000011` |  `ETX`  | End of Text                        |
|  **4**  | `0x04` | `004` | `00000100` |  `EOT`  | End of Transmission                |
|  **5**  | `0x05` | `005` | `00000101` |  `ENQ`  | Enquiry                            |
|  **6**  | `0x06` | `006` | `00000110` |  `ACK`  | Acknowledgment                     |
|  **7**  | `0x07` | `007` | `00000111` |  `BEL`  | Bell (Terminal beep)               |
|  **8**  | `0x08` | `010` | `00001000` |  `BS`   | Backspace                          |
|  **9**  | `0x09` | `011` | `00001001` |  `HT`   | Horizontal Tab                     |
| **10**  | `0x0A` | `012` | `00001010` |  `LF`   | Line Feed / Newline (`\n`)         |
| **11**  | `0x0B` | `013` | `00001011` |  `VT`   | Vertical Tab                       |
| **12**  | `0x0C` | `014` | `00001100` |  `FF`   | Form Feed                          |
| **13**  | `0x0D` | `015` | `00001101` |  `CR`   | Carriage Return (`\r`)             |
| **14**  | `0x0E` | `016` | `00001110` |  `SO`   | Shift Out                          |
| **15**  | `0x0F` | `017` | `00001111` |  `SI`   | Shift In                           |
| **16**  | `0x10` | `020` | `00010000` |  `DLE`  | Data Link Escape                   |
| **17**  | `0x11` | `021` | `00010001` |  `DC1`  | Device Control 1 (XON)             |
| **18**  | `0x12` | `022` | `00010010` |  `DC2`  | Device Control 2                   |
| **19**  | `0x13` | `023` | `00010011` |  `DC3`  | Device Control 3 (XOFF)            |
| **20**  | `0x14` | `024` | `00010100` |  `DC4`  | Device Control 4                   |
| **21**  | `0x15` | `025` | `00010101` |  `NAK`  | Negative Acknowledgment            |
| **22**  | `0x16` | `026` | `00010110` |  `SYN`  | Synchronous Idle                   |
| **23**  | `0x17` | `027` | `00010111` |  `ETB`  | End of Transmission Block          |
| **24**  | `0x18` | `030` | `00011000` |  `CAN`  | Cancel                             |
| **25**  | `0x19` | `031` | `00011001` |  `EM`   | End of Medium                      |
| **26**  | `0x1A` | `032` | `00011010` |  `SUB`  | Substitute                         |
| **27**  | `0x1B` | `033` | `00011011` |  `ESC`  | Escape                             |
| **28**  | `0x1C` | `034` | `00011100` |  `FS`   | File Separator                     |
| **29**  | `0x1D` | `035` | `00011101` |  `GS`   | Group Separator                    |
| **30**  | `0x1E` | `036` | `00011110` |  `RS`   | Record Separator                   |
| **31**  | `0x1F` | `037` | `00011111` |  `US`   | Unit Separator                     |
| **32**  | `0x20` | `040` | `00100000` |   ` `   | Space                              |
| **33**  | `0x21` | `041` | `00100001` |   `!`   | Exclamation mark                   |
| **34**  | `0x22` | `042` | `00100010` |   `"`   | Double quotes                      |
| **35**  | `0x23` | `043` | `00100011` |   `#`   | Number sign                        |
| **36**  | `0x24` | `044` | `00100100` |   `$`   | Dollar sign                        |
| **37**  | `0x25` | `045` | `00100101` |   `%`   | Per cent sign                      |
| **38**  | `0x26` | `046` | `00100110` |   `&`   | Ampersand                          |
| **39**  | `0x27` | `047` | `00100111` |   `'`   | Single quote                       |
| **40**  | `0x28` | `050` | `00101000` |   `(`   | Open parenthesis                   |
| **41**  | `0x29` | `051` | `00101001` |   `)`   | Close parenthesis                  |
| **42**  | `0x2A` | `052` | `00101010` |   `*`   | Asterisk                           |
| **43**  | `0x2B` | `053` | `00101011` |   `+`   | Plus                               |
| **44**  | `0x2C` | `054` | `00101100` |   `,`   | Comma                              |
| **45**  | `0x2D` | `055` | `00101101` |   `-`   | Hyphen-minus                       |
| **46**  | `0x2E` | `056` | `00101110` |   `.`   | Period / full stop                 |
| **47**  | `0x2F` | `057` | `00101111` |   `/`   | Slash / divide                     |
| **48**  | `0x30` | `060` | `00110000` |   `0`   | Digit Zero                         |
| **49**  | `0x31` | `061` | `00110001` |   `1`   | Digit One                          |
| **50**  | `0x32` | `062` | `00110010` |   `2`   | Digit Two                          |
| **51**  | `0x33` | `063` | `00110011` |   `3`   | Digit Three                        |
| **52**  | `0x34` | `064` | `00110100` |   `4`   | Digit Four                         |
| **53**  | `0x35` | `065` | `00110101` |   `5`   | Digit Five                         |
| **54**  | `0x36` | `066` | `00110110` |   `6`   | Digit Six                          |
| **55**  | `0x37` | `067` | `00110111` |   `7`   | Digit Seven                        |
| **56**  | `0x38` | `070` | `00111000` |   `8`   | Digit Eight                        |
| **57**  | `0x39` | `071` | `00111001` |   `9`   | Digit Nine                         |
| **58**  | `0x3A` | `072` | `00111010` |   `:`   | Colon                              |
| **59**  | `0x3B` | `073` | `00111011` |   `;`   | Semicolon                          |
| **60**  | `0x3C` | `074` | `00111100` |   `<`   | Less-than sign                     |
| **61**  | `0x3D` | `075` | `00111101` |   `=`   | Equals sign                        |
| **62**  | `0x3E` | `076` | `00111110` |   `>`   | Greater-than sign                  |
| **63**  | `0x3F` | `077` | `00111111` |   `?`   | Question mark                      |
| **64**  | `0x40` | `100` | `01000000` |   `@`   | At sign                            |
| **65**  | `0x41` | `101` | `01000001` |   `A`   | Capital A                          |
| **66**  | `0x42` | `102` | `01000010` |   `B`   | Capital B                          |
| **67**  | `0x43` | `103` | `01000011` |   `C`   | Capital C                          |
| **68**  | `0x44` | `104` | `01000100` |   `D`   | Capital D                          |
| **69**  | `0x45` | `105` | `01000101` |   `E`   | Capital E                          |
| **70**  | `0x46` | `106` | `01000110` |   `F`   | Capital F                          |
| **71**  | `0x47` | `107` | `01000111` |   `G`   | Capital G                          |
| **72**  | `0x48` | `110` | `01001000` |   `H`   | Capital H                          |
| **73**  | `0x49` | `111` | `01001001` |   `I`   | Capital I                          |
| **74**  | `0x4A` | `112` | `01001010` |   `J`   | Capital J                          |
| **75**  | `0x4B` | `113` | `01001011` |   `K`   | Capital K                          |
| **76**  | `0x4C` | `114` | `01001100` |   `L`   | Capital L                          |
| **77**  | `0x4D` | `115` | `01001101` |   `M`   | Capital M                          |
| **78**  | `0x4E` | `116` | `01001110` |   `N`   | Capital N                          |
| **79**  | `0x4F` | `117` | `01001111` |   `O`   | Capital O                          |
| **80**  | `0x50` | `120` | `01010000` |   `P`   | Capital P                          |
| **81**  | `0x51` | `121` | `01010001` |   `Q`   | Capital Q                          |
| **82**  | `0x52` | `122` | `01010010` |   `R`   | Capital R                          |
| **83**  | `0x53` | `123` | `01010011` |   `S`   | Capital S                          |
| **84**  | `0x54` | `124` | `01010100` |   `T`   | Capital T                          |
| **85**  | `0x55` | `125` | `01010101` |   `U`   | Capital U                          |
| **86**  | `0x56` | `126` | `01010110` |   `V`   | Capital V                          |
| **87**  | `0x57` | `127` | `01010111` |   `W`   | Capital W                          |
| **88**  | `0x58` | `130` | `01011000` |   `X`   | Capital X                          |
| **89**  | `0x59` | `131` | `01011001` |   `Y`   | Capital Y                          |
| **90**  | `0x5A` | `132` | `01011010` |   `Z`   | Capital Z                          |
| **91**  | `0x5B` | `133` | `01011011` |   `[`   | Left square bracket                |
| **92**  | `0x5C` | `134` | `01011100` |   `\`   | Backslash                          |
| **93**  | `0x5D` | `135` | `01011101` |   `]`   | Right square bracket               |
| **94**  | `0x5E` | `136` | `01011110` |   `^`   | Caret / circumflex                 |
| **95**  | `0x5F` | `137` | `01011111` |   `_`   | Underscore / low line              |
| **96**  | `0x60` | `140` | `01100000` | `` ` `` | Grave accent / backtick            |
| **97**  | `0x61` | `141` | `01100001` |   `a`   | Small a                            |
| **98**  | `0x62` | `142` | `01100010` |   `b`   | Small b                            |
| **99**  | `0x63` | `143` | `01100011` |   `c`   | Small c                            |
| **100** | `0x64` | `144` | `01100100` |   `d`   | Small d                            |
| **101** | `0x65` | `145` | `01100101` |   `e`   | Small e                            |
| **102** | `0x66` | `146` | `01100110` |   `f`   | Small f                            |
| **103** | `0x67` | `147` | `01100111` |   `g`   | Small g                            |
| **104** | `0x68` | `150` | `01101000` |   `h`   | Small h                            |
| **105** | `0x69` | `151` | `01101001` |   `i`   | Small i                            |
| **106** | `0x6A` | `152` | `01101010` |   `j`   | Small j                            |
| **107** | `0x6B` | `153` | `01101011` |   `k`   | Small k                            |
| **108** | `0x6C` | `154` | `01101100` |   `l`   | Small l                            |
| **109** | `0x6D` | `155` | `01101101` |   `m`   | Small m                            |
| **110** | `0x6E` | `156` | `01101110` |   `n`   | Small n                            |
| **111** | `0x6F` | `157` | `01101111` |   `o`   | Small o                            |
| **112** | `0x70` | `160` | `01110000` |   `p`   | Small p                            |
| **113** | `0x71` | `161` | `01110001` |   `q`   | Small q                            |
| **114** | `0x72` | `162` | `01110010` |   `r`   | Small r                            |
| **115** | `0x73` | `163` | `01110011` |   `s`   | Small s                            |
| **116** | `0x74` | `164` | `01110100` |   `t`   | Small t                            |
| **117** | `0x75` | `165` | `01110101` |   `u`   | Small u                            |
| **118** | `0x76` | `166` | `01110110` |   `v`   | Small v                            |
| **119** | `0x77` | `167` | `01110111` |   `w`   | Small w                            |
| **120** | `0x78` | `170` | `01111000` |   `x`   | Small x                            |
| **121** | `0x79` | `171` | `01111001` |   `y`   | Small y                            |
| **122** | `0x7A` | `172` | `01111010` |   `z`   | Small z                            |
| **123** | `0x7B` | `173` | `01111011` |   `{`   | Left curly bracket                 |
| **124** | `0x7C` | `174` | `01111100` |  `\|`   | Vertical line                      |
| **125** | `0x7D` | `175` | `01111101` |   `}`   | Right curly bracket                |
| **126** | `0x7E` | `176` | `01111110` |   `~`   | Tilde                              |
| **127** | `0x7F` | `177` | `01111111` |  `DEL`  | Delete                             |

---

## 2. Useful Extended ASCII Symbols (Code Page 437)

If you configure your host terminal window to render utilising **Code Page 437**, you gain access to these classic
drawing and mathematical symbols. Accented letters and foreign characters are omitted for utility!!

### Box-Drawing & Block Shading

|   Dec   |  Hex   |  Oct  |    Bin     | Symbol | Description                    |
|:-------:|:------:|:-----:|:----------:|:------:|:-------------------------------|
| **176** | `0xB0` | `260` | `10110000` |  `░`   | Light Shade                    |
| **177** | `0xB1` | `261` | `10110001` |  `▒`   | Medium Shade                   |
| **178** | `0xB2` | `262` | `10110010` |  `▓`   | Dark Shade                     |
| **179** | `0xB3` | `263` | `10110011` |  `│`   | Box Drawings Light Vertical    |
| **186** | `0xBA` | `272` | `10111010` |  `║`   | Box Drawings Double Vertical   |
| **187** | `0xBB` | `273` | `10111011` |  `╗`   | Box Drawings Double Down Left  |
| **188** | `0xBC` | `274` | `10111100` |  `╝`   | Box Drawings Double Up Left    |
| **191** | `0xBF` | `277` | `10111111` |  `┐`   | Box Drawings Light Down Left   |
| **192** | `0xC0` | `300` | `11000000` |  `└`   | Box Drawings Light Up Right    |
| **196** | `0xC4` | `304` | `11000100` |  `─`   | Box Drawings Light Horizontal  |
| **200** | `0xC8` | `310` | `11001000` |  `╚`   | Box Drawings Double Up Right   |
| **201** | `0xC9` | `311` | `11001001` |  `╔`   | Box Drawings Double Down Right |
| **205** | `0xCD` | `315` | `11001101` |  `═`   | Box Drawings Double Horizontal |
| **217** | `0xD9` | `331` | `11011001` |  `┘`   | Box Drawings Light Up Left     |
| **218** | `0xDA` | `332` | `11011010` |  `┌`   | Box Drawings Light Down Right  |
| **219** | `0xDB` | `333` | `11011011` |  `█`   | Full Block                     |
| **220** | `0xDC` | `334` | `11011100` |  `▄`   | Lower Half Block               |
| **223** | `0xDF` | `337` | `11011111` |  `▀`   | Upper Half Block               |

### Scientific & Mathematical Symbols

|   Dec   |  Hex   |  Oct  |    Bin     | Symbol | Description                       |
|:-------:|:------:|:-----:|:----------:|:------:|:----------------------------------|
| **156** | `0x9C` | `234` | `10011100` |  `£`   | Pound sign                        |
| **224** | `0xE0` | `340` | `11100000` |  `α`   | Greek small letter Alpha          |
| **225** | `0xE1` | `341` | `11100001` |  `ß`   | Greek small letter Beta / Eszett  |
| **227** | `0xE3` | `343` | `11100011` |  `π`   | Greek small letter Pi             |
| **228** | `0xE4` | `344` | `11100100` |  `Σ`   | Greek capital letter Sigma        |
| **230** | `0xE6` | `346` | `11100110` |  `µ`   | Micro sign / small letter Mu      |
| **234** | `0xEA` | `352` | `11101010` |  `Ω`   | Greek capital letter Omega        |
| **236** | `0xEC` | `354` | `11101100` |  `∞`   | Infinity symbol                   |
| **241** | `0xF1` | `361` | `11110001` |  `±`   | Plus-minus sign                   |
| **242** | `0xF2` | `362` | `11110010` |  `≥`   | Greater-than or equal to sign     |
| **243** | `0xF3` | `363` | `11110011` |  `≤`   | Less-than or equal to sign        |
| **246** | `0xF6` | `366` | `11110110` |  `÷`   | Division sign                     |
| **247** | `0xF7` | `367` | `11110111` |  `≈`   | Almost equal / approximation sign |
| **248** | `0xF8` | `370` | `11111000` |  `°`   | Degree sign                       |
| **251** | `0xFB` | `373` | `11111011` |  `√`   | Square root sign                  |
| **254** | `0xFE` | `376` | `11111110` |  `■`   | Black square / bullet             |
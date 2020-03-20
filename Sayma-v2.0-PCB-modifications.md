| Serial number      | Modifications                                                | Notes      |
| ------------------ | ------------------------------------------------------------ | ---------- |
| 1907180PW0009A0101 | Removed C511 ( #126) <br />Switched R92 to 100k <br />Switched INIT_B pullup to 4k7 <br />SB shorted hotswap | Sent to SB <br /> One DAC doesn't work |
| 1907180PW0009A0102 | Removed C511 ( #126) <br />Switched R92 to 100k <br />Switched INIT_B pullup to 4k7 <br /> R91 → 100k | ~~P5V0_PGOOD is broken on CPU (always reads 0)~~ fixed |
| 1907180PW0009A0103 | R91 → 100k | hotswap from panel kit |
| 1907180PW0009A0104 | R91 → 100k |  |
| 1907180PW0009A0105 | R91 → 100k | hotswap from panel kit |
| 1907180PW0009A0106 | R91 → 100k | ~~No communication with MCH in 3rd slot of R5 crate~~ (Resolved) |
| 1907180PW0009A0107 | R91 → 100k | hotswap from panel kit |
| 1907180PW0009A0108 | R91 → 100k | Doesn't turn off the crate anymore |
| 1907180PW0009A0109 | R91 → 100k |  |
| 1907180PW0009A0110 | R91 → 100k | hotswap from panel kit |
| 1907180PW0009A0111 | R91 → 100k <br /> Removed IC15 <br /> Resoldered IC13 <br /> Resoldered IC24 | ~~Turns off 12V in 3rd slot in R5 crate~~ (fixed) <br /> ~~P5V0 PGOOD sometimes low during test~~ (fixed) |

103-111 cards have removed C511 ( #126), switched R92 to 100k and switched INIT_B pullup to 4k7 made by default in production.

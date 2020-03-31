"This page documents modifications made to Sayma_AMC following release corresponding to PCB manufacturing [v2.0rc8] (https://github.com/sinara-hw/Sayma_AMC/tree/v2.0rc8)." <--- Pawel please confirm this statement. Serial numbers are 1907180PW0009AXXXX where XXXX is as below. 

| S/N| 0101 | 0102 | 0103 | 0104 | 0105 | 0106 | 0107 | 0108 | 0109 | 0110 | 0111 |
|----------|------|------|------|------|------|------|------|------|------|------|------|
| M0       | yes  | yes  |      |      |      |      |      |      |      |      |      |
| M1       | yes  | yes  |      |      |      |      |      |      |      |      |      |
| M2       | yes  | yes  |      |      |      |      |      |      |      |      |      |
| M3       |      | yes  | yes  | yes  | yes  | yes  | yes  | yes  | yes  | yes  | yes  |
| M4       | yes  |      |      |      |      |      |      |      |      |      |      |
| M5       |      |      | yes  |      | yes  |      | yes  |      |      | yes  |      |
| M6       |      |      |      |      |      |      |      |      |      |      | yes  |
| M7       |      |      | yes  | yes  | yes  | yes  | yes  | yes  | yes  | yes  | yes  |
|          |      |      |      |      |      |      |      |      |      |      |      |
| C0       | yes  |      |      |      |      |      |      |      |      |      |      |
| C1       | yes  |      |      |      |      |      |      |      |      |      |      |
| C2       |      | yes  |      |      |      |      |      |      |      |      |      |
| C3       |      |      |      |      |      | yes  |      |      |      |      |      |
| C4       |      |      |      |      |      |      |      | yes  |      |      |      |
| C5       |      |      |      |      |      |      |      |      |      |      | yes  |
| C6       |      |      |      |      |      |      |      |      |      |      | yes  |


- __M0__: Removed C511 ( #126)
- __M1__: Switched R92 to 100k
- __M2__: Switched INIT_B pullup to 4k7
- __M3__: R91 → 100k 
- __M4__: SB shorted hotswap
- __M5__: hotswap from panel kit
- __M6__: Removed IC15, Resoldered IC13, Resoldered IC24
- __M7__: Removed C511 ( #126), switched R92 to 100k and switched INIT_B pullup to 4k7 

- __C0__: Sent to SB 
- __C1__: One DAC doesn't work
- __C2__: P5V0_PGOOD is broken on CPU (always reads 0)~~ fixed
- __C3__: ~~No communication with MCH in 3rd slot of R5 crate~~ (Resolved)
- __C4__: Doesn't turn off the crate anymore
- __C5__: ~~Turns off 12V in 3rd slot in R5 crate~~ (fixed)
- __C6__: ~~P5V0 PGOOD sometimes low during test~~ (fixed)

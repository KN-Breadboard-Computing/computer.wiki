## Short Introduction
The processor implements the **CISC** architecture: Complex Instruction Set Computing - each instruction 
is specialised and consist of few microinstructions.
Each instruction has own 8-bit opcode so the maximum number of instructions is 256.

## Fetch-Decode-Execute Cycle
**Fetch:** Address of next instruction is written from PC to MAR. Word at this address in memory is written do REG_IR.

**Decode:** Logic programmed in EEPROMs decode instruction opcode. 

**Execute:** Successive microcodes produce sequence of control signals to processor components.

Fetch always takes 2 cycles. Decode + Execute takes variable number of cycles.

## Instruction Table
Fetching instruction:

$$
REG\\_MAR \leftarrow PC \newline
REG\\_IR \leftarrow MEM[REG\\_MAR] \newline
PC \leftarrow PC+1 
$$

### Move Instructions
| Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- |
| MOVAB | 0b00000001 | 3 | $REG\\_A \leftarrow  REG\\_B$ | 
| MOVBA | 0b00000010 | 3 | $REG\\_B \leftarrow  REG\\_A$ | 
| MOVAIMM | 0b00000011 | 4 | $REG\\_A \leftarrow MEM[PC]$ |
| MOVBIMM | 0b00000100 | 4 | $REG\\_B \leftarrow MEM[P1]$ |
| MOVAABS | 0b00000101 | 8 | $REG\\_TMPH \leftarrow MEM[PC]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_TMPL \leftarrow MEM[PC]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_A \leftarrow MEM[REG\\_TMP]$ |
| MOVBABS | 0b00000110 | 8 | $REG\\_TMPH \leftarrow MEM[PC]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_TMPL \leftarrow MEM[PC]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_B \leftarrow MEM[REG\\_TMP]$ |
| MOVABSA | 0b00000110 | 8 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow REG\\_A$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$ |

### ALU Instructions
| Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- |


### Stack Instructions
| Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- |

### Jump Instructions
| Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- |

### Other Instructions
| Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- |
| NOP | 0b00000000 | 3 | do nothing for 1 cycle |
| HALT | 0b11111111 | 2 | don't go to next instruction |
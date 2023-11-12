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
### Move Instructions
| Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- |
| MOVAB | 0b00000001 | 3 | $REG\\_A \leftarrow  REG\\_B$ | 
| MOVBA | 0b00000010 | 3 | $REG\\_B \leftarrow  REG\\_A$ | 
| MOVAIMM | 0b00000011 | 4 | $REG\\_A \leftarrow MEM[PC+1]$ |
| MOVBIMM | 0b00000100 | 4 | $REG\\_B \leftarrow MEM[PC+1]$ |
| MOVAABS | 0b00000101 | 8 | $TMPH \leftarrow MEM[PC+1]$ <br> $TMPL \leftarrow MEM[PC+1]$ <br> $REG\\_A \leftarrow MEM[TMP]$ |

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
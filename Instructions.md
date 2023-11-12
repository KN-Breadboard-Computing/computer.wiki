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

| Mnemonic | Opcode | Total cycles number |
| --- | --- | --- |

### ALU Instructions

| Mnemonic | Opcode | Total cycles number |
| --- | --- | --- |


### Stack Instructions

| Mnemonic | Opcode | Total cycles number |
| --- | --- | --- |

### Jump Instructions

| Mnemonic | Opcode | Total cycles number |
| --- | --- | --- |

### Other Instructions

| Mnemonic | Opcode | Total cycles number |
| --- | --- | --- |
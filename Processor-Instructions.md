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

$REG\\_MAR \leftarrow PC$ <br>
$REG\\_IR \leftarrow MEM[REG\\_MAR]$ && $PC \leftarrow PC+1$ <br>

### Move Instructions
| Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- |
| MOVAB | 0b00000001 | 3 | $REG\\_A \leftarrow  REG\\_B$ | 
| MOVBA | 0b00000010 | 3 | $REG\\_B \leftarrow  REG\\_A$ | 
| MOVAF | 0b00000011 | 3 | $REG\\_A \leftarrow  REG\\_F$ |
| MOVBF | 0b00000100 | 3 | $REG\\_B \leftarrow  REG\\_F$ |
| MOVATH | 0b00000101 | 3 | $REG\\_A \leftarrow  REG\\_TMPH$ |
| MOVBTH | 0b00000110 | 3 | $REG\\_B \leftarrow  REG\\_TMPH$ |
| MOVATL | 0b00000111 | 3 | $REG\\_A \leftarrow  REG\\_TMPL$ |
| MOVBTL | 0b00001000 | 3 | $REG\\_B \leftarrow  REG\\_TMPL$ |
| MOVTHA | 0b00001001 | 3 | $REG\\_TMPH \leftarrow  REG\\_A$ |
| MOVTHB | 0b00001010 | 3 | $REG\\_TMPH \leftarrow  REG\\_B$ |
| MOVTLA | 0b00001011 | 3 | $REG\\_TMPL \leftarrow  REG\\_A$ |
| MOVTLB | 0b00001100 | 3 | $REG\\_TMPL \leftarrow  REG\\_B$ |
| MOVAIMM | 0b00001101 | 4 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_A \leftarrow MEM[REG\\_MAR]$ |
| MOVBIMM | 0b00001110 | 4 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_B \leftarrow MEM[REG\\_MAR]$ |
| MOVAABS | 0b00001111 | 8 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_A \leftarrow MEM[REG\\_MAR]$ |
| MOVBABS | 0b00010000 | 8 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_B \leftarrow MEM[REG\\_MAR]$ |
| MOVABSA | 0b00010001 | 8 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow REG\\_A$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$ |
| MOVABSB | 0b00010010 | 8 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow REG\\_B$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$ |
| MOVABSIMM | 0b00010011 | 10 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $PC \leftarrow PC+1$ <br>$REG\\_MBR \leftarrow MEM[REG\\_MAR]$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$

### ALU Instructions
| Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- |
| NEGAA | 0b00010100 | 3 | $REG\\_A \leftarrow -REG\\_A$ <br> save flags to $REG\\_F$ |
| NEGAB | 0b00010100 | 3 | $REG\\_B \leftarrow -REG\\_A$ <br> save flags to $REG\\_F$ |
| NEGAMEM | 0b00010100 | 9 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow -REG\\_A$ <br> save flags to $REG\\_F$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$
| NEGBA | 0b00010100 | 3 | $REG\\_A \leftarrow -REG\\_B$ <br> save flags to $REG\\_F$ |
| NEGBB | 0b00010100 | 3 | $REG\\_B \leftarrow -REG\\_B$ <br> save flags to $REG\\_F$ |
| NEGBMEM | 0b00010100 | 9 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow -REG\\_B$ <br> save flags to $REG\\_F$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$
| ADDA | 0b00010100 | 3 | $REG\\_A \leftarrow REG\\_A + REG\\_B$ <br> save flags to $REG\\_F$ |
| ADDB | 0b00010100 | 3 | $REG\\_B \leftarrow REG\\_A + REG\\_B$ <br> save flags to $REG\\_F$ |
| ADDMEM | 0b00010100 | 9 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow REG\\_A + REG\\_B$ <br> save flags to $REG\\_F$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$
| SUBABA | 0b00010100 | 3 | $REG\\_A \leftarrow REG\\_A - REG\\_B$ <br> save flags to $REG\\_F$ |
| SUBABB | 0b00010100 | 3 | $REG\\_B \leftarrow REG\\_A - REG\\_B$ <br> save flags to $REG\\_F$ |
| SUBABMEM | 0b00010100 | 9 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow REG\\_A - REG\\_B$ <br> save flags to $REG\\_F$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$
| SUBBAA | 0b00010100 | 3 | $REG\\_A \leftarrow REG\\_B - REG\\_A$ <br> save flags to $REG\\_F$ |
| SUBBAB | 0b00010100 | 3 | $REG\\_B \leftarrow REG\\_B - REG\\_A$ <br> save flags to $REG\\_F$ |
| SUBBAMEM | 0b00010100 | 9 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow REG\\_B - REG\\_A$ <br> save flags to $REG\\_F$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$
| INVAA | 0b00010100 | 3 | $REG\\_A \leftarrow \\ \\ not \\ \\ REG\\_A$ <br> save flags to $REG\\_F$ |
| INVAB | 0b00010100 | 3 | $REG\\_B \leftarrow \\ \\ not \\ \\ REG\\_A$ <br> save flags to $REG\\_F$ |
| INVAMEM | 0b00010100 | 9 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow \\ \\ not \\ \\ REG\\_A$ <br> save flags to $REG\\_F$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$
| INVBA | 0b00010100 | 3 | $REG\\_A \leftarrow \\ \\ not \\ \\ REG\\_B$ <br> save flags to $REG\\_F$ |
| INVBB | 0b00010100 | 3 | $REG\\_B \leftarrow \\ \\ not \\ \\ REG\\_B$ <br> save flags to $REG\\_F$ |
| INVBMEM | 0b00010100 | 9 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow \\ \\ not \\ \\ REG\\_B$ <br> save flags to $REG\\_F$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$
| ORA | 0b00010100 | 3 | $REG\\_A \leftarrow REG\\_A \\ \\ or \\ \\ REG\\_B$ <br> save flags to $REG\\_F$ |
| ORB | 0b00010100 | 3 | $REG\\_B \leftarrow REG\\_A \\ \\ or \\ \\ REG\\_B$ <br> save flags to $REG\\_F$ |
| ORMEM | 0b00010100 | 9 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow REG\\_A \\ \\ or \\ \\ REG\\_B$ <br> save flags to $REG\\_F$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$
| ANDA | 0b00010100 | 3 | $REG\\_A \leftarrow REG\\_A \\ \\ and \\ \\ REG\\_B$ <br> save flags to $REG\\_F$ |
| ANDB | 0b00010100 | 3 | $REG\\_B \leftarrow REG\\_A \\ \\ and \\ \\ REG\\_B$ <br> save flags to $REG\\_F$ |
| ANDMEM | 0b00010100 | 9 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow REG\\_A \\ \\ and \\ \\ REG\\_B$ <br> save flags to $REG\\_F$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$
| SHRAA | 0b00010100 | 3 | $REG\\_A \leftarrow REG\\_A \\ \\ >> \\ \\ 1$ <br> save flags to $REG\\_F$ |
| SHRAB | 0b00010100 | 3 | $REG\\_B \leftarrow REG\\_A \\ \\ >> \\ \\ 1$ <br> save flags to $REG\\_F$ |
| SHRAMEM | 0b00010100 | 9 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow REG\\_A \\ \\ >> \\ \\ 1$ <br> save flags to $REG\\_F$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$
| SHRBA | 0b00010100 | 3 | $REG\\_A \leftarrow REG\\_B \\ \\ >> \\ \\ 1$ <br> save flags to $REG\\_F$ |
| SHRBB | 0b00010100 | 3 | $REG\\_B \leftarrow REG\\_B \\ \\ >> \\ \\ 1$ <br> save flags to $REG\\_F$ |
| SHRBMEM | 0b00010100 | 9 | $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPH \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow PC$ <br> $REG\\_TMPL \leftarrow MEM[REG\\_MAR]$ <br> $PC \leftarrow PC+1$ <br> $REG\\_MAR \leftarrow REG\\_TMP$ <br> $REG\\_MBR \leftarrow REG\\_B \\ \\ >> \\ \\ 1$ <br> save flags to $REG\\_F$ <br> $MEM[REG\\_MAR] \leftarrow REG\\_MBR$

### Jump Instructions
| Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- |

### Stack Instructions
| Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- |

### Other Instructions
| Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- |
| NOP | 0b00000000 | 3 | do nothing for 1 cycle |
| SKIP | 0b11111110 | 2 | go to the next instruction |
| HALT | 0b11111111 | 2 | don't go to the next instruction |
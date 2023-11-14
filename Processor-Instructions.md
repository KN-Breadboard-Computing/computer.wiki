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

$REG\\_MAR \\leftarrow PC$ <br>
$REG\\_IR \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br>

### Move Instructions
| No. | Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- | --- |
| 1. | $MOVAB$ | 0b00000001 | 3 | $REG\\_A \\leftarrow  REG\\_B$ | 
| 2. | $MOVBA$ | 0b00000010 | 3 | $REG\\_B \\leftarrow  REG\\_A$ | 
| 3. | $MOVAF$ | 0b00000011 | 3 | $REG\\_A \\leftarrow  REG\\_F$ |
| 4. | $MOVBF$ | 0b00000100 | 3 | $REG\\_B \\leftarrow  REG\\_F$ |
| 5. | $MOVATH$ | 0b00000101 | 3 | $REG\\_A \\leftarrow  REG\\_TMPH$ |
| 6. | $MOVBTH$ | 0b00000110 | 3 | $REG\\_B \\leftarrow  REG\\_TMPH$ |
| 7. | $MOVATL$ | 0b00000111 | 3 | $REG\\_A \\leftarrow  REG\\_TMPL$ |
| 8. | $MOVBTL$ | 0b00001000 | 3 | $REG\\_B \\leftarrow  REG\\_TMPL$ |
| 9. | $MOVTHA$ | 0b00001001 | 3 | $REG\\_TMPH \\leftarrow  REG\\_A$ |
| 10. | $MOVTHB$ | 0b00001010 | 3 | $REG\\_TMPH \\leftarrow  REG\\_B$ |
| 11. | $MOVTLA$ | 0b00001011 | 3 | $REG\\_TMPL \\leftarrow  REG\\_A$ |
| 12. | $MOVTLB$ | 0b00001100 | 3 | $REG\\_TMPL \\leftarrow  REG\\_B$ |
| 13. | $MOVAIMM$ | 0b00001101 | 4 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_A \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ |
| 14. | $MOVBIMM$ | 0b00001110 | 4 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_B \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ |
| 15. | $MOVAABS$ | 0b00001111 | 8 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad  PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad  PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_A \\leftarrow MEM[REG\\_MAR]$ |
| 16. | $MOVBABS$ | 0b00010000 | 8 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad  PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_B \\leftarrow MEM[REG\\_MAR]$ |
| 17. | $MOVABSA$ | 0b00010001 | 8 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad  PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad  PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP \\quad \\& \\quad  REG\\_MBR \\leftarrow REG\\_A$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$ |
| 18. | $MOVABSB$ | 0b00010010 | 8 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad  PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad  PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP \\quad \\& \\quad  REG\\_MBR \\leftarrow REG\\_B$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$ |
| 19. | $MOVABSIMM$ | 0b00010011 | 10 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad  PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad  PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_MBR \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$

### ALU Instructions
| No. | Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- | --- |
| 20. | $NEGAA$ | 0b00010100 | 3 | $REG\\_A \\leftarrow -REG\\_A \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 21. | $NEGAB$ | 0b00010101 | 3 | $REG\\_B \\leftarrow -REG\\_A \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 22. | $NEGAMEM$ | 0b00010110 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow -REG\\_A \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 23. | $NEGBA$ | 0b00010111 | 3 | $REG\\_A \\leftarrow -REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 24. | $NEGBB$ | 0b00011000 | 3 | $REG\\_B \\leftarrow -REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 25. | $NEGBMEM$ | 0b00011001 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow -REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 26. | $ADDA$ | 0b00011010 | 3 | $REG\\_A \\leftarrow REG\\_A + REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 27. | $ADDB$ | 0b00011011 | 3 | $REG\\_B \\leftarrow REG\\_A + REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 28. | $ADDMEM$ | 0b00011100 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_A + REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 29. | $SUBABA$ | 0b00011101 | 3 | $REG\\_A \\leftarrow REG\\_A - REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 30. | $SUBABB$ | 0b00011110 | 3 | $REG\\_B \\leftarrow REG\\_A - REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 31. | $SUBABMEM$ | 0b00011111 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_A - REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 32. | $SUBBAA$ | 0b00100000 | 3 | $REG\\_A \\leftarrow REG\\_B - REG\\_A \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 33. | $SUBBAB$ | 0b00100001 | 3 | $REG\\_B \\leftarrow REG\\_B - REG\\_A \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 34. | $SUBBAMEM$ | 0b00100010 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_B - REG\\_A \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 35. | $MULA2A$ | 0b00100011 | 3 | $REG\\_A \\leftarrow REG\\_A \\ \\cdot \\ 2 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 36. | $MULA2B$ | 0b00100100 | 3 | $REG\\_B \\leftarrow REG\\_A \\ \\cdot \\ 2 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 37. | $MULA2MEM$ | 0b00100101 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_A \\ \\cdot \\ 2 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 38. | $MULB2A$ | 0b00100110 | 3 | $REG\\_A \\leftarrow REG\\_B \\ \\cdot \\ 2 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 39. | $MULB2B$ | 0b00100111 | 3 | $REG\\_B \\leftarrow REG\\_B \\ \\cdot \\ 2 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 40. | $MULB2MEM$ | 0b00101000 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_B \\ \\cdot \\ \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 41. | $DIVA2A$ | 0b00101001 | 3 | $REG\\_A \\leftarrow REG\\_A \\ / \\ 2 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 42. | $DIVA2B$ | 0b00101010 | 3 | $REG\\_B \\leftarrow REG\\_A \\ / \\ 2 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 43. | $DIVA2MEM$ | 0b00101011 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_A \\ / \\ 2 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 44. | $DIVB2A$ | 0b00101100 | 3 | $REG\\_A \\leftarrow REG\\_B \\ / \\ 2 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 45. | $DIVB2B$ | 0b00101101 | 3 | $REG\\_B \\leftarrow REG\\_B \\ / \\ 2 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 46. | $DIVB2MEM$ | 0b00101110 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_B \\ / \\ 2 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 47. | $INVAA$ | 0b00101111 | 3 | $REG\\_A \\leftarrow not \\ REG\\_A \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 48. | $INVAB$ | 0b00110000 | 3 | $REG\\_B \\leftarrow not \\ REG\\_A \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 49. | $INVAMEM$ | 0b00110001 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow not \\ REG\\_A \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 50. | $INVBA$ | 0b00110010 | 3 | $REG\\_A \\leftarrow not \\ REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 51. | $INVBB$ | 0b00110011 | 3 | $REG\\_B \\leftarrow not \\ REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 52. | $INVBMEM$ | 0b00110100 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow not \\ REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 53. | $ORA$ | 0b00110101 | 3 | $REG\\_A \\leftarrow REG\\_A \\ or \\ REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 54. | $ORB$ | 0b00110110 | 3 | $REG\\_B \\leftarrow REG\\_A \\ or \\ REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 55. | $ORMEM$ | 0b00110111 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_A \\ or \\ REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 56. | $ANDA$ | 0b00111000 | 3 | $REG\\_A \\leftarrow REG\\_A \\ and \\ REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 57. | $ANDB$ | 0b00111001 | 3 | $REG\\_B \\leftarrow REG\\_A \\ and \\ REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 58. | $ANDMEM$ | 0b00111010 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_A \\ and \\ REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 59. | $XORA$ | 0b00111011 | 3 | $REG\\_A \\leftarrow REG\\_A \\ xor \\ REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 60. | $XORB$ | 0b00111100 | 3 | $REG\\_B \\leftarrow REG\\_A \\ xor \\ REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 61. | $XORMEM$ | 0b00111101 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_A \\ xor \\ REG\\_B \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 62. | $SHRAA$ | 0b00111110 | 3 | $REG\\_A \\leftarrow REG\\_A \\ >> \\ 1 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 63. | $SHRAB$ | 0b00111111 | 3 | $REG\\_B \\leftarrow REG\\_A \\ >> \\ 1 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 64. | $SHRAMEM$ | 0b01000000 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_A \\ >> \\ 1 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 65. | $SHRBA$ | 0b01000001 | 3 | $REG\\_A \\leftarrow REG\\_B \\ >> \\ 1 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 66. | $SHRBB$ | 0b01000010 | 3 | $REG\\_B \\leftarrow REG\\_B \\ >> \\ 1 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 67. | $SHRBMEM$ | 0b01000011 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_B \\ >> \\ 1 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 68. | $SHLAA$ | 0b01000100 | 3 | $REG\\_A \\leftarrow REG\\_A \\ << \\ 1 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 69. | $SHLAB$ | 0b01000101 | 3 | $REG\\_B \\leftarrow REG\\_A \\ << \\ 1 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 70. | $SHLAMEM$ | 0b01000110 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_A \\ << \\ 1 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$
| 71. | $SHLBA$ | 0b01000111 | 3 | $REG\\_A \\leftarrow REG\\_B \\ << \\ 1 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 72. | $SHLBB$ | 0b01001000 | 3 | $REG\\_B \\leftarrow REG\\_B \\ << \\ 1 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ |
| 73. | $SHLBMEM$ | 0b01001001 | 9 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow REG\\_TMP$ <br> $REG\\_MBR \\leftarrow REG\\_B \\ << \\ 1 \\quad \\& \\quad \\texttt{save flags to }  REG\\_F$ <br> $MEM[REG\\_MAR] \\leftarrow REG\\_MBR$ |
| 74. | $CMPAB$ | 0b01001010 | 3 | $\\texttt{calculate} \\quad REG\\_A - REG\\_B \\quad \\& \\quad \\texttt{save flags to } REG\\_F$ |
| 75. | $CMPBA$ | 0b01001011 | 3 | $\\texttt{calculate} \\quad REG\\_B - REG\\_A \\quad \\& \\quad \\texttt{save flags to } REG\\_F$ |
| 76. | $CMPTHTL$ | 0b01001100 | 5 | $REG\\_A \\leftarrow REG\\_TMPH$ <br> $REG\\_B \\leftarrow REG\\_TMPL$ <br> $\\texttt{calculate} \\quad REG\\_A - REG\\_B \\quad \\& \\quad \\texttt{save flags to } REG\\_F$ | 
| 77. | $CMPTTLTH$ | 0b01001101 | 5 | $REG\\_A \\leftarrow REG\\_TMPL$ <br> $REG\\_B \\leftarrow REG\\_TMPH$ <br> $\\texttt{calculate} \\quad REG\\_A - REG\\_B \\quad \\& \\quad \\texttt{save flags to } REG\\_F$ | 
| 78. | $CMPATH$ | 0b01001110 | 4 | $REG\\_B \\leftarrow REG\\_TMPH$ <br> $\\texttt{calculate} \\quad REG\\_A - REG\\_B \\quad \\& \\quad \\texttt{save flags to } REG\\_F$ |
| 79. | $CMPTHA$ | 0b01001111 | 4 | $REG\\_B \\leftarrow REG\\_TMPH$ <br> $\\texttt{calculate} \\quad REG\\_B - REG\\_A \\quad \\& \\quad \\texttt{save flags to } REG\\_F$ |
| 80. | $CMPATL$ | 0b01010000 | 4 | $REG\\_B \\leftarrow REG\\_TMPL$ <br> $\\texttt{calculate} \\quad REG\\_A - REG\\_B \\quad \\& \\quad \\texttt{save flags to } REG\\_F$ |
| 81. | $CMPTLA$ | 0b01010001 | 4 | $REG\\_B \\leftarrow REG\\_TMPL$ <br> $\\texttt{calculate} \\quad REG\\_B - REG\\_A \\quad \\& \\quad \\texttt{save flags to } REG\\_F$ |
| 82. | $CMPBTH$ | 0b01010010 | 4 | $REG\\_A \\leftarrow REG\\_TMPH$ <br> $\\texttt{calculate} \\quad REG\\_B - REG\\_A \\quad \\& \\quad \\texttt{save flags to } REG\\_F$ |
| 83. | $CMPTHB$ | 0b01010011 | 4 | $REG\\_A \\leftarrow REG\\_TMPH$ <br> $\\texttt{calculate} \\quad REG\\_A - REG\\_B \\quad \\& \\quad \\texttt{save flags to } REG\\_F$ |
| 84. | $CMPBTL$ | 0b01010100 | 4 | $REG\\_A \\leftarrow REG\\_TMPL$ <br> $\\texttt{calculate} \\quad REG\\_B - REG\\_A \\quad \\& \\quad \\texttt{save flags to } REG\\_F$ |
| 85. | $CMPTLB$ | 0b01010101 | 4 | $REG\\_A \\leftarrow REG\\_TMPL$ <br> $\\texttt{calculate} \\quad REG\\_A - REG\\_B \\quad \\& \\quad \\texttt{save flags to } REG\\_F$ |

### Jump Instructions
| No. | Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- | --- |
| 86. | $JMPIMM$ | 0b01010110 | 7 | $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPH \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad  PC \\leftarrow PC+1$ <br> $REG\\_MAR \\leftarrow PC$ <br> $REG\\_TMPL \\leftarrow MEM[REG\\_MAR] \\quad \\& \\quad  PC \\leftarrow PC+1$ <br> $PC \\leftarrow REG\\_TMP$ |
| 87. | $JMPS$ | 0b01010111 | 7 or 4 | $JMPIMM \texttt{ if } REG\\_F[0] == 1 \texttt{ else } PC \\leftarrow PC+2$
| 88. | $JMPNS$ | 0b01011000 | 7 or 4 | $JMPIMM \texttt{ if } REG\\_F[0] == 0 \texttt{ else } PC \\leftarrow PC+2$
| 89. | $JMPP$ | 0b01011001 | 7 or 4 | $JMPIMM \texttt{ if } REG\\_F[1] == 1 \texttt{ else } PC \\leftarrow PC+2$
| 90. | $JMPNP$ | 0b01011010 | 7 or 4 | $JMPIMM \texttt{ if } REG\\_F[1] == 0 \texttt{ else } PC \\leftarrow PC+2$
| 91. | $JMPZ$ | 0b01011011 | 7 or 4 | $JMPIMM \texttt{ if } REG\\_F[2] == 1 \texttt{ else } PC \\leftarrow PC+2$
| 92. | $JMPNZ$ | 0b01011100 | 7 or 4 | $JMPIMM \texttt{ if } REG\\_F[2] == 0 \texttt{ else } PC \\leftarrow PC+2$
| 93. | $JMPC$ | 0b01011101 | 7 or 4 | $JMPIMM \texttt{ if } REG\\_F[3] == 1 \texttt{ else } PC \\leftarrow PC+2$
| 94. | $JMPNC$ | 0b01011110 | 7 or 4 | $JMPIMM \texttt{ if } REG\\_F[3] == 0 \texttt{ else } PC \\leftarrow PC+2$
| 95. | $JMPO$ | 0b01011111 | 7 or 4 | $JMPIMM \texttt{ if } REG\\_F[4] == 1 \texttt{ else } PC \\leftarrow PC+2$
| 96. | $JMPNO$ | 0b01100000 | 7 or 4 | $JMPIMM \texttt{ if } REG\\_F[4] == 0 \texttt{ else } PC \\leftarrow PC+2$
| 97. | $JMPFUN$ | 0b01100001 | 13 | | 
| 98. | $JMPRET$ | 0b01100010 | 9 | |

### Stack Instructions
| Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- |

### Other Instructions
| Mnemonic | Opcode | Total cycles number | Description |
| --- | --- | --- | --- |
| NOP | 0b00000000 | 3 | $\texttt{do nothing for 1 cycle}$ |
| SKIP | 0b11111110 | 2 | $\texttt{go to the next instruction}$ |
| HALT | 0b11111111 | 2 | $\texttt{don't go to the next instruction}$ |
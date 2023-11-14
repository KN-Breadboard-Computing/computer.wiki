## Short Introduction

The developed architecture is based on the von Neumann model. Its most important components are:
* memory containing both the program code and its data
* arithmetic-logic unit performing arithmetic and logical operations
* a control unit that fetches and executes successive instructions
* a peripheral devices responsible for processor-user interaction

## Units
* **Arithemtic Logic Unit** - _ALU_: unit that performs arithmetic calculations in two's complement system(arithmetic negation, addition, subtraction, multiplication by 2 and division by 2), logical calculations(not, or, and, xor, right shift and left shift) and generates constants(zero, one, minus one)

* **Memory Unit** - _MU_: unit that writes words to memory and reads words from memory using _REG_MBR_ and _REG_MAR_; memory word is 8-bit; memory has $2^{17}$ addresses - MSB of address can be set programatically, further bits are taken from _REG_MAR_; the 8 highest bits of _MAR_ can be easy programatically clear to read word using less operations

* **Control Unit** - _CU_: unit that is reponsible for entering program to memory, fetching and executing successive instructions(sending signals to units), interpreting _ALU_ flags and processing interrupts; it uses microcode counter - _MC_ - to perform microinstructions(each instruction consist of few microinstructions); logic is programmed on EEPROMs

* **Program Counter Unit** - _PC_: unit that counts and holds address of next instruction in memory to perform; value of _PC_ can be also clear or set from _ADDRESS_BUS_

* **Stack Counter Unit** - _STC_: unit that counts and holds address of current stack top; value of _STC_ can be also clear or set from _ADDRESS_BUS_

* **Clock Unit** - _CLK_: unit that generates a signal with a preset frequency; signal can be generate also using button

## Registers
* **Register A** - _REG_A_: 8-bit register, the first the registers used by the ALU in the process of performing calculations

* **Register B** - _REG_B_: 8-bit register, the second the registers used by the ALU in the process of performing calculations

* **Temporary Register** - _REG_TMP_: 16-bit register, it is used to process of splitting 16-bit address to two 8-bit words to write address to memory or read address from memory(memory words are 8-bit), it can be used also to store 8-bit data, then _REG_TMP_ divides into _REG_TMPH_ and _REG_TMPL_

* **Memory Access Register** - _REG_MAR_: 16 -bit register, it is used to store address of memory to write word to/read word from memory

* **Memory Buffer Register** - _REG_MBR_: 8-bit register, it is used to store word to write word to/read word from memory

* **Flags Register** - _REG_F_: 8-bit register, it is used to store flags of _ALU_

* **Instruction Register** - _REG_IR_: 8-bit register, it is used to hold current opcode

## Buses
* **Data Bus** - 8-bit bus, it is used to transfering word between registers: _REG_A_, _REG_B_, _REG_F_, _REG_TMPH_, _REG_TMPL_, _REG_MBR_, _REG_IR_

* **Address Bus** - 16-bit bus, it is used to transfering addresses between _REG_TMP_, _REG_MAR_, _PC_, _STC_

## ALU Flags
* **Sign Flag** - _REG_F[0]_: if bit is set then result was negative otherwise result was non-negative

* **Parity Flag** - _REG_F[1]_: if bit is set then result was odd otherwise result was even

* **Zero Flag** - _REG_F[2]_: if bit is set then result was not zero otherwise result was zero

* **Carry Flag** - _REG_F[3]_: if bit is set then result for unsigned numbers operations is out of range otherwise result is correct

* **Overflow Flag** - _REG_F[4]_: if bit is set then result for signed numbers operations is out of range otherwise result is correct

Bits _REG_F[5]_, _REG_F[6]_, _REG_F[7]_ are not used

## Decoder
Decoder is part of _CU_. It decodes opcode while taking _REG_F_, interrupts and operating mode(entering or executing program) into consideration.

Decoding is 3-step process:
1. The input is $S_4S_3S_2S_1S_0I_7I_6I_5I_4I_3I_2I_1I_0$, where $S_k$ is bit representing k-th interrrupt and $I_7I_6I_5I_4I_3I_2I_1I_0$ is read from memory opcode. If each $S_k$ is equal to zero then the result is $I_7I_6I_5I_4I_3I_2I_1I_0$ otherwise the result is 8-bit opcode representing jump to defined address in memory to handle specific interrupt. Let's denote output by $I^{\'}_7I^{\'}_6I^{\'}_5I^{\'}_4I^{\'}_3I^{\'}_2I^{\'}_1I^{\'}_0$.

2. The input is $F_4F_3F_2F_1F_0I_7I_6I_5I_4I_3I_2I_1I_0$, where $F_k$ is _REG_F[k]_ and $I^{\'}_7I^{\'}_6I^{\'}_5I^{\'}_4I^{\'}_3I^{\'}_2I^{\'}_1I^{\'}_0$ is preprocessed opcode. If preprocessed opcode depends on flags - e.g. conditional jumps - and proper flag is set correctly then the result is preprocessed opcode, if proper flag is set incorrectly then result is skip opcode. If preprocessed opcode doesn't depend on flags then the result is preprocessed opcode. Let's denote output by $I^{\'\'}_7I^{\'\'}_6I^{\'\'}_5I^{\'\'}_4I^{\'\'}_3I^{\'\'}_2I^{\'\'}_1I^{\'\'}_0$.

3.  The input is $MI^{\'\'}_7I^{\'\'}_6I^{\'\'}_5I^{\'\'}_4I^{\'\'}_3I^{\'\'}_2I^{\'\'}_1I^{\'\'}_0C_3C_2C_1C_0$, where $M$ is operating mode, $I^{\'\'}_7I^{\'\'}_6I^{\'\'}_5I^{\'\'}_4I^{\'\'}_3I^{\'\'}_2I^{\'\'}_1I^{\'\'}_0$ is proper opcode and $C_3C_2C_1C_0$ is microcode counter. The output for each microcode is set of signals which manage all the components
## Short Introduction

The developed architecture is based on the von Neumann model. Its most important components are:
* memory containing both the program code and its data
* arithmetic-logic unit performing arithmetic and logical operations
* a control unit that fetches and executes successive instructions
* a peripheral devices responsible for processor-user interaction

## Units
* Arithemtic Logic Unit(**ALU**): 
* Memory Unit(**MU**):
* Control Unit(**CU**):

## Registers
Our architecture have a collection of registers:
* **Register A** - _REG_A_: 8-bit register, the first the registers used by the ALU in the process of performing calculations

* **Register B** - _REG_B_: 8-bit register, the second the registers used by the ALU in the process of performing calculations

* **Temporary Register** - _REG_TMP_: 16-bit register, it is used to process of splitting 16-bit address to two 8-bit words to write address to memory or read address from memory(memory words are 8-bit), it can be used also to store data

* **Memory Access Register** - _REG_MAR_: 16 -bit register, it is used to store address of memory to write word to/read word from memory

* **Memory Buffer Register** - _REG_MBR_: 8-bit register, it is used to store word to write word to/read word from memory

* **Flags Register** - _REG_F_: 8-bit register, it is used to store flags of _ALU_

* **Instruction Register** - _IR_: 8-bit register, it is used to hold current opcode

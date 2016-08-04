# CPU

The CPU of the Super Nintendo is the microprocessor [Ricoh 5A22](https://en.wikipedia.org/wiki/Ricoh_5A22), based on the 16-bit [65C816](https://en.wikipedia.org/wiki/WDC_65816/65802) microprocessor.

## 65C816 microprocessor

### Native and Emulation modes

TODO: Explain native and emulation modes

### Registers

* P - [Status](#status-register) (8-bit)
* A - [Accumulator](#accumulator-register) (8-bit/16-bit)
* X - [Index X](#index-x-register) (8-bit/16-bit)
* Y - [Index Y](#index-y-register) (8-bit/16-bit)
* SP - [Stack Pointer](#stack-pointer-register) (8-bit)
* DP - [Direct Page](#direct-page-register) (8-bit)
* PC - [Program Counter](#program-counter-register) (16-bit)
* PB - [Program Bank](#program-bank-register) (8-bit)

#### Status register

The processor status register holds precious information about the execution of instructions, listed in the respective order:

* C - Carry
* Z - Zero
* I - IRQ Disable
* D - Decimal
* X - Indexes size
* M - Accumulator size
* V - Overflow
* N - Negative

#### Accumulator register

The accumulator is used for math operations, it can either hold an operand or an arithmetic result

``` asm
CLC ; Clears the carry bit, as most arithmetic operations can be altered by the carry bit
ADC #20 ; Adds $20 to the accumulator
```

In native mode, the accumulator is a 16-bit register "packed" into two bytes: ```A``` (8 lowest bits) and ```B``` (8 highest bits) and is often referred as ```Accumulator C```

In emulation mode, the accumulator is a 8-bit register and is often referred as ```Accumulator A```

At bootup, the accumulator register is set to ``` $0 ```

#### Index X register
#### Index Y register
#### Stack Pointer register
#### Direct Page register
#### Program Counter register
#### Program Bank register
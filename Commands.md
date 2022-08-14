## `psh <bank>,<reg>,<num>` - Push
Pushes number to register.
### Arguments:
- `<bank>`
    - The bank to write `<num>` to.
- `<reg>`
    - The register to write `<num>` to.
- `<num>`
    - The number to write. Can be decimal (`12`), hexadecimal (`0x0C`) or binary (`0b1100`).

## `cnt <bank>,<reg>,<type>` - Content
Displays contents of register.
### Arguments:
- `<bank>`
    - The bank to read from.
- `<reg>`
    - The register to read from.
- `<type>`
    - The type of content to display. Can be `nm` (number), `ch` (character), `hx` (hex number) or `bn` (binary number).

## `cnl <bank>,<reg>,<type>` - Content with newline
Displays contents of register and adds a newline.
### Arguments:
- `<bank>`
    - The bank to read from.
- `<reg>`
    - The register to read from.
- `<type>`
    - The type of content to display. Can be `nm` (number), `ch` (character), `hx` (hex number) or `bn` (binary number).


## `add <num1>,<num2>,<bank>,<reg>` - Add
Pushes `<num1>` + `<num2>` to register.
### Arguments:
- `<num1>`
- `<num2>`
- `<bank>`
    - The bank to push to.
- `<reg>`
    - The register to push to.

## `sub <num1>,<num2>,<bank>,<reg>` - Subtract
Pushes `<num1>` - `<num2>` to register.
### Arguments:
- `<num1>`
- `<num2>`
- `<bank>`
    - The bank to push to.
- `<reg>`
    - The register to push to.

## `mul <num1>,<num2>,<bank>,<reg>` - Multiply
Pushes `<num1>` × `<num2>` to register.
### Arguments:
- `<num1>`
- `<num2>`
- `<bank>`
    - The bank to push to.
- `<reg>`
    - The register to push to.

## `div <num1>,<num2>,<bank>,<reg>` - Divide
Rounds `<num1>` ÷ `<num2>` and pushes it to register.
### Arguments:
- `<num1>`
- `<num2>`
- `<bank>`
    - The bank to push to.
- `<reg>`
    - The register to push to.

## `mdl <num1>,<num2>,<bank>,<reg>` - Modulus
Pushes `<num1>` % `<num2>` to register.
### Arguments:
- `<num1>`
- `<num2>`
- `<bank>`
    - The bank to push to.
- `<reg>`
    - The register to push to.

## `jmp <line>,<side1>,<side2>,<cond_sign>` - Jump
Jumps to `<line>` if the condition `<side1> <cond_sign> <side2>` is true.
### Arguments:
- `<line>`
    - The line to jump to.
- `<side1>`
- `<side2>`
- `<cond_sign>`
    - Can be `==`, `!=`, `<`, `>`, `<=` or `>=`.

## `adr <bank1>,<register1>,<bank2>,<register2>,<bank3>,<register3>` - Add registers
Pushes `<bank2>` `<register2>` + `<bank3>` `<register3>` to `<bank1>` `<register1>`.
### Arguments:
- `<bank1>`
- `<register1>`
- `<bank2>`
- `<register2>`
- `<bank3>`
- `<register3>`

## `sbr <bank1>,<register1>,<bank2>,<register2>,<bank3>,<register3>` - Subtract registers
Pushes `<bank2>` `<register2>` - `<bank3>` `<register3>` to `<bank1>` `<register1>`.
### Arguments:
- `<bank1>`
- `<register1>`
- `<bank2>`
- `<register2>`
- `<bank3>`
- `<register3>`

## `mlr <bank1>,<register1>,<bank2>,<register2>,<bank3>,<register3>` - Multiply registers
Pushes `<bank2>` `<register2>` × `<bank3>` `<register3>` to `<bank1>` `<register1>`.
### Arguments:
- `<bank1>`
- `<register1>`
- `<bank2>`
- `<register2>`
- `<bank3>`
- `<register3>`

## `dvr <bank1>,<register1>,<bank2>,<register2>,<bank3>,<register3>` - Divide registers
Rounds `<bank2>` `<register2>` ÷ `<bank3>` `<register3>` and pushes it to `<bank1>` `<register1>`.
### Arguments:
- `<bank1>`
- `<register1>`
- `<bank2>`
- `<register2>`
- `<bank3>`
- `<register3>`

## `mdr <bank1>,<register1>,<bank2>,<register2>,<bank3>,<register3>` - Modulus registers
Pushes `<bank2>` `<register2>` % `<bank3>` `<register3>` to `<bank1>` `<register1>`.
### Arguments:
- `<bank1>`
- `<register1>`
- `<bank2>`
- `<register2>`
- `<bank3>`
- `<register3>`

## `jmr <line>,<bank1>,<register1>,<bank2>,<register2>,<cond_sign>` - Jump with register conditioning
Jumps to `<line>` if the condition `<bank1><register1> <cond_sign> <bank2><register2>` is true.
### Arguments:
- `<bank1>`
- `<register1>`
- `<bank2>`
- `<register2>`
- `<cond_sign>`
    - Can be `==`, `!=`, `<`, `>`, `<=` or `>=`.

## `rng <min>,<max>,<bank>,<register>` - Random number generator
Generates a random number between `<min>` and `<max>` and pushes it to `<bank>` `<register>`.
### Arguments:
- `<min>`
- `<max>`
- `<bank>`
- `<register>`

## `flr <filename>` - File read
Prints out the contents of `<filename>` without newline.
### Arguments:
- `<filename>`

## `frl <filename>` - File read with newline
Prints out the contents of `<filename>` with newline.
### Arguments:
- `<filename>`

## `flw <filename>,<bank>,<register>` - File write
Writes `<bank>` `<register>` to `<filename>`. Overwrites if file exists.
### Arguments:
- `<filename>`
- `<bank>`
- `<register>`
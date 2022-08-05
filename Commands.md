## `psh <bank>,<reg>,<num>`
Pushes number to register.
### Arguments:
- `<bank>`
    - The bank to write `<num>` to.
- `<reg>`
    - The register to write `<num>` to.
- `<num>`
    - The number to write. Can be decimal (`12`), hexadecimal (`0x0C`) or binary (`0b1100`).

## `cnt <bank>,<reg>,<type>`
Displays contents of register.
### Arguments:
- `<bank>`
    - The bank to read from.
- `<reg>`
    - The register to read from.
- `<type>`
    - The type of content to display. Can be `nm` (number), `ch` (character), `hx` (hex number) or `bn` (binary number).

## `add <num1>,<num2>,<bank>,<reg>`
Pushes `<num1>` + `<num2>` to register.
### Arguments:
- `<num1>`
- `<num2>`
- `<bank>`
    - The bank to push to.
- `<reg>`
    - The register to push to.

## `sub <num1>,<num2>,<bank>,<reg>`
Pushes `<num1>` - `<num2>` to register.
### Arguments:
- `<num1>`
- `<num2>`
- `<bank>`
    - The bank to push to.
- `<reg>`
    - The register to push to.

## `mul <num1>,<num2>,<bank>,<reg>`
Pushes `<num1>` × `<num2>` to register.
### Arguments:
- `<num1>`
- `<num2>`
- `<bank>`
    - The bank to push to.
- `<reg>`
    - The register to push to.

## `div <num1>,<num2>,<bank>,<reg>`
Rounds `<num1>` ÷ `<num2>` and pushes it to register.
### Arguments:
- `<num1>`
- `<num2>`
- `<bank>`
    - The bank to push to.
- `<reg>`
    - The register to push to.

## `mdl <num1>,<num2>,<bank>,<reg>`
Pushes `<num1>` % `<num2>` to register.
### Arguments:
- `<num1>`
- `<num2>`
- `<bank>`
    - The bank to push to.
- `<reg>`
    - The register to push to.
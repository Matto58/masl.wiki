## Hello World
### Code
```
# Hello World in MASL v1.0.0
psh 0,0,0x48
psh 0,1,0x65
psh 0,2,0x6c
psh 0,3,0x6f

psh 1,0,0x57
psh 1,1,0x72
psh 1,2,0x64

psh 2,0,0x2c
psh 2,1,0x21

cnt 0,0,ch
cnt 0,1,ch
cnt 0,2,ch
cnt 0,2,ch
cnt 0,3,ch

cnt 2,0,ch
cnt 3,3,ch

cnt 1,0,ch
cnt 0,3,ch
cnt 1,1,ch
cnt 0,2,ch
cnt 1,2,ch

cnt 2,1,ch
```
### Output
```
Hello, World!
```

## For loop (1-9)
### Code
```
# For loop in MASL v1.0.0
psh 0,0,0
psh 0,1,1
psh 0,2,9
adr 0,0,0,0,0,1
cnt 0,0,nm
jmr 4,0,0,0,2,<
```
### Output
```
123456789
```

## Fibonacci sequence
### Code
```
# Fibonacci sequence v2 in MASL v1.0.0
# Iterates through the Fibonacci sequence and prints the first n numbers
# where n is located in bank 0, register 1.

psh 0,0,0
psh 0,1,100
psh 1,0,0
psh 1,1,1
psh 1,2,0
psh 3,3,0
psh 3,2,1
psh 3,0,9

adr 1,2,1,0,1,1
adr 1,0,3,3,1,1
adr 1,1,3,3,1,2
adr 0,0,0,0,3,2
cnt 0,0,nm
cnt 3,0,ch
cnl 1,2,nm
jmr 12,0,0,0,1,<
```
### Output
```
1       1
2       2
3       3
4       5
5       8
```
...
```
96      83621143489848430000
97      135301852344706760000
98      218922995834555200000
99      354224848179262000000
100     573147844013817200000
```
The quantum circuit is describe with a text file as a sequence of gates from input to output.

E.g.

```
swap(0, 1)
swap(1, 2)
```

## Single Qubit Gate

### H - Hadamard

The `H` gate keeps changes the status of a qubit transforming

|  In | Out |
|-----|-----|
| /0> | /+> |
| /1> | /-> |

E.g.: A Hadamard gate applied to qubit `2`

```
h(2)
```

### I - Identity

The `I` gate keeps unchanged the status of the selected bit.

E.g.: An identity gate applied to qubit `2`

```
i(2)
```

### S - Rotate Z axis

Equivalent to a $\frac{\pi}{2}$ radian rotation about the Z axis.

E.g.: A `S` gate applied to qubit `2`

```
s(2)
```

### T - Rotate Z axis

Equivalent to a $\frac{\pi}{4}$ radian rotation about the Z axis.

E.g.: A `T` gate applied to qubit `2`

```
t(2)
```

### X - Not

The `X` gate flips the status of a qubit transforming

|  In | Out |
|-----|-----|
| /0> | /1> |
| /1> | /0> |

E.g.: A `X` gate applied to qubit `2`

```
x(2)
```

### Y - Rotate Y axis

Equivalent to a $\pi$ radian rotation about the Y axis.

E.g.: A `Y` gate applied to qubit `2`

```
y(2)
```

### Z - Rotate Z axis

Equivalent to a $\pi$ radian rotation about the Z axis.

E.g.: A `Z` gate applied to qubit `2`

```
z(2)
```

## Two Qubits Gate

### CNOT- Control Not

Flips the state of data qubit if the control qubit is |1>

E.g.: A `CNOT` gate applied to qubit `0` controlled by qubit `2`

```
cnot(0, 2)
```

### SWAP - Swap

Swap the state of two qubits

E.g.: A `SWAP` gate applied to qubits `2` and `1`

```
swap(1, 2)
```

## Three Qubits Gate

### CCNOT- Control Control Not (Toffoli)

Flips the state of data qubit if both the control qubits are |1>

E.g.: A `CCNOT` gate applied to qubit `0` controlled by qubits `1` and `2`

```
ccnot(0, 1, 2)
```

## Comment

The comment are defined as in standard C language:
- Double slash `//` declare a comment text to the end of line
- The sequence `/*` is the start of a comment that completes with the sequence `*/`

```
i(0) // Single line comment
i(1) /* block comment */ i(2)

/*
  Multi line comment
 */
```


## Example

The half adder circuit

```
In 0 ---c---c-----------c--- Out 0
        |   |           |
In 1 ---c---X---c---c---X--- Out 1
        |       |   |
In 2 -----------c---X------- Out 2 Sum (In 0 + In 1)
        |       |
In 3 ---X-------X----------- Out 1 Carry
```

is described by

```
/*
 * Half adder
 */
ccnot(3,0,1)
cnot(1,0)
ccnot(3,1,2)
cnot(2,1)
cnot(1,0)
```

## Syntax

```bnf
<gates>       ::= <gate> <opt-gates>
<opt-gates>   ::= <gate> <opt-gates> | ""

<gate>        ::= <unary-gate> | <swap-gate> | <cnot-gate> | <ccnot-gate>

<unary-gate>  ::= <unary-id> "(" <data_bit> ")"

<swap-gate>   ::= "swap" "(" <data-bit> "," <data-bit> ")"

<cnot-gate>   ::= "cnot" "(" <data-bit> "," <control-bit> ")"

<ccnot-gate>  ::= "ccnot" "(" <data-bit> "," <control-bit> "," <control-bit> ")"

<unary-id>    ::= "i" | "h" | "x" | "y" | "z" | "s" | "t"

<data_bit>    ::= <number>

<control_bit> ::= <number>

<number>      ::= <digit> <opt-number>
<opt-number>  ::= <digit> <opt-number> | ""

<digit>       ::= "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
```


---
_Release 0.2.0_
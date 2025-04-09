The quantum circuit is describe with an yaml file as a sequence of gates from input to output.

E.g.

```yaml
---
$schema: https://mmarini.org/qucomp/qucomp-schema-0.1
gates:
  - gate: swap
    qubits: [ 0, 1 ]
  - gate: swap
    qubits: [ 1, 2 ]
```

## Single Qubit Gate

### H - Hadamard

The `H` gate keeps changes the status of a qubit transforming

| -In | Out |
|-----|-----|
| /0> | /+> |
| /1> | /-> |

E.g.: A Hadamard gate applied to qubit `2`

```yaml
---
  - gate: h
    qubit: 2
```

### I - Identity

The `I` gate keeps unchanged the status of the selected bit.

E.g.: An identity gate applied to qubit `2`

```yaml
---
  - gate: i
    qubit: 2
```

### S - Rotate Z axis

Equivalent to a $\frac{\pi}{2}$ radian rotation about the Z axis.

E.g.: A `S` gate applied to qubit `2`

```yaml
---
  - gate: s
    qubit: 2
```

### T - Rotate Z axis

Equivalent to a $\frac{\pi}{4}$ radian rotation about the Z axis.

E.g.: A `T` gate applied to qubit `2`

```yaml
---
  - gate: t
    qubit: 2
```

### X - Not

The `X` gate flips the status of a qubit transforming

| -In | Out |
|-----|-----|
| /0> | /1> |
| /1> | /0> |

E.g.: A `X` gate applied to qubit `2`

```yaml
---
  - gate: x
    qubit: 2
```

### Y - Rotate Y axis

Equivalent to a $\pi$ radian rotation about the Y axis.

E.g.: A `Y` gate applied to qubit `2`

```yaml
---
  - gate: y
    qubit: 2
```

### Z - Rotate Z axis

Equivalent to a $\pi$ radian rotation about the Z axis.

E.g.: A `Z` gate applied to qubit `2`

```yaml
---
  - gate: z
    qubit: 2
```

## Two Qubits Gate

### CNOT- Control Not

Flips the state of data qubit if the control qubit is |1>

E.g.: A `CNOT` gate applied to qubit `0` controlled by qubit `2`

```yaml
---
  - gate: cnot
    control: 2
    data: 0
```

### SWAP - Swap

Swap the state of two qubits

E.g.: A `SWAP` gate applied to qubits `2` and `1`

```yaml
---
  - gate: swap
    qubits: [1 2]
```

## Three Qubits Gate

### CCNOT- Control Control Not (Toffoli)

Flips the state of data qubit if both the control qubits are |1>

E.g.: A `CCNOT` gate applied to qubit `0` controlled by qubits `1` and `2`

```yaml
---
  - gate: ccnot
    controls: [1, 2]
    data: 0
```

---
_Release 0.1.0_
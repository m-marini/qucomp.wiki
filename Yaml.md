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

## Gate

The available gates are

### I Identity

The `I` gate keeps unchanged the status of the selected bit.

E.g.
A identity gate applied to qubit `2`

```yaml
---
  - gate: i
    qubit: 2
```

---
_Release 0.1.0_
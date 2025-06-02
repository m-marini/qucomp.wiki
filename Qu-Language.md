The qu language is used to simulate quantum computing.

The language allows to define qubits, quantum gates and handle the linear algebra of quantum computing.

## Qubit States

Let's start from the expression of a single qubit, qu language uses the notation bra ket so the state of a qubit is defined by a ket

```qu
let a = |0>;
let b = |1>;
```
the command assigns the value `|0>` to the variable `a` and the value `|1>` to the variable `b`.

The qu language define also the standard kets of a single qubit.
```qu
/*
 * This is a comment
 */
|0>;   // (1.0) |0>
|1>;   //  (1.0) |1>
|+>;   // (0.70710677) |0> + (0.70710677) |1>
|->;   // (0.70710677) |0> + (-0.70710677) |1>
|i>;   // (0.70710677) |0> + (0.70710677 i) |1>
|-i>;  // (0.70710677) |0> + (-0.70710677 i) |1>
```
from the example we can see the use of C-style comments in the code using `// ...` or '`/* ... */`'

## Multi-qubits states

The state of a multi-qubits system is defined as the vector product of states of the individual qubits.

In the qu language the vector product of two qubits is performed by the operator `x`  which produces a ket with all possible states.
```qu
|0> x |0>; // (1.) |0>
|0> x |1>; // (1.) |1>
|1> x |0>; // (1.) |2>
|1> x |1>; // (1.) |3>
```

The language also recognizes simplified expressions of multi-qubit states using binary base notation.
```qu
|2>; // |1> x |0>
|3>; // |1> x |1>
|4>; // |1> x |0> x |0>
|5>; // |1> x |0> x |1>
|6>; // |1> x |1> x |0>
|7>; // |1> x |1> x |1>
// ... etc.
```

## Operators

Let's continue with the use of operators.

The language uses basic algebraic binary operators such as `+`, `-` for addition or subtraction, `*`, `/` for multiplication and division and the operator `x` that we have already seen for the vector product.

Three natural constants are also defined, such as the imaginary unit `i`, the constant `pi` (3.1415927) and Euler's number `e` (2.7182817).

These operators allow us to construct any state of a system of qubits.

```qu
0.5 * |0> + 0.5 * |1> + 0.5 * i * |2> + 0.5 * |3>;

```

Then there are two unary operators prefixed `+` and `-` and a postfix `^` dagger.

The dagger operator calculates the conjugate transpose matrix thus allowing to transform a ket expression into a bra and vice versa.

```qu
|0>^; // (1.0) <0|
|1>^; // (1.0) <1|
|i>^; // (0.70710677) <0| + (-0.70710677 i) <1|
```

Of course the language allows to define bra operators in a similar way to ket so there are equivalent bra expressions
```qu
<0|;   // (1.0) <0|
<1|;   //  (1.0) <1|
<+|;   // (0.70710677) <0| + (0.70710677) <1|
<-|;   // (0.70710677) <0| + (-0.70710677) <1|
<i|;   // (0.70710677) <0| + (-0.70710677 i) <1|
<-i|;  // (0.70710677) <0| + (0.70710677 i) <1|
```

## Syntax

The following is the BNF syntax of qu language

```
<code-unit> ::= <statement> | <code-unit>

<statement> ::= <clear-stm>
                | <assign-stm>
                | <exp-stm>

<clear-stm> ::= "clear" "(" ")" ";"

<assign-stm> ::= "let" <assign-var-identifier> "=" <exp> ";"

<exp-stm> ::= <exp> ";"

<exp> ::= <add-exp>

<add-exp> ::= <multiply-exp>
              | <add-exp> "+" <multiply-exp>
              | <add-exp> "-" <multiply-exp>

<multiply-exp> ::= <cross-exp>
                  | <multiply-exp> "*" <cross-exp>
                  | <multiply-exp> "/" <cross-exp>


<cross-exp> ::= <unary-exp>
                | <cross-exp> "x" <unary-exp>

<unary-exp> ::= <dagger-exp>
                | "+" <unary-exp>
                | "-" <unary-exp>

<dagger-exp> ::= <primary-exp>
                 | <dagger-exp> "^"

<primary-exp> ::= "i"
                  | "pi"
                  | "e"
                  | <int-literal>
                  | <real-literal>
                  | <bra-exp>
                  | <ket-exp>
                  | <function-exp>
                  | <identifier>
                  | "(" <exp> ")"

<bra-exp> ::= "<" "+" "|"
              |  "<" "-" "|"
              |  "<" "i" "|"
              |  "<" "-i" "|"
              |  "<" <exp> "|"

<bra-exp> ::= "<" "+" "|"
              |  "<" "-" "|"
              |  "<" "i" "|"
              |  "<" "-i" "|"
              |  "<" <exp> "|"

<ket-exp> ::= "|" "+" ">"
              |  "|" "-" ">"
              |  "|" "i" ">"
              |  "|" "-i" ">"
              |  "|" <exp> ">"

<function-exp> ::= <function-id> "(" <args-exp>? ")"

<function-id> ::= "sqrt"
                  | "I"
                  | "H"
                  | "S"
                  | "T"
                  | "X"
                  | "Y"
                  | "Z"
                  | "SWAP"
                  | "CNOT"
                  | "CCNOT"
                  | "ary"
                  | "sim"
                  | "eps"

<args-exp> ::= <exp>
             | <args-exp> "," <exp>

```

---
_Release 0.3.0_
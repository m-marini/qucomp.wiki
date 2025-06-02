The qu language is used to simulate quantum computing.

The language allows to define qubits, quantum gates and handle the linear algebra of quantum computing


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
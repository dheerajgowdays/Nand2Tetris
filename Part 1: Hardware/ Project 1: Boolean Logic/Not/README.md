# NOT Gate

## Description

The NOT gate implements a logical complement:

- Input `0` produces output `1`
- Input `1` produces output `0`

The gate is built using one NAND gate, with both of its inputs connected to the NOT gate's input.

## Flow Diagram

```mermaid
flowchart LR
    A[Input: in] --> N{NAND}
    A --> N
    N --> O[Output: out]

## HDL Implementation

```hdl
CHIP NOT {
    IN in;
    OUT out;

    PARTS:
    Nand(a=in, b=in, out=out);
}
```

## Truth Table

| `in` | `out` |
|------|-------|
| 0    | 1     |
| 1    | 0     |

## Testing

The test script applies both possible input values and compares the outputs with `Not.cmp`.
```
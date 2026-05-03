# Base Converter

Convert numbers between binary, octal, decimal, hexadecimal, and arbitrary bases (up to 36).

## Goal

Build a CLI tool that converts numbers between any base (2-36) using pure Python math — no built-in `bin()`/`hex()`/`oct()` for the core logic.

## Usage

```bash
python base.py 255 --from 10 --to 16
python base.py 1010 --from 2 --to 10
python base.py FF --from 16 --to 2
python base.py 777 --from 8 --to 10
python base.py 42 --from 10 --to 2
```

## Expected Output

```
Input:  255 (base 10)
Output: FF (base 16)
```

```
Input:  1010 (base 2)
Output: 10 (base 10)
```

## Skills Practiced

- Math operations (modulo `%`, floor division `//`)
- Loops (repeated division algorithm)
- Strings (digit-to-character mapping for bases > 10)
- Dictionaries (character value lookup)
- Functions (separation of concerns: parse, convert, format)
- Exception handling (invalid digits for given base, base out of range)
- `argparse` (CLI arguments)

## Algorithm

### Any base to decimal (base 10):
```
"1A3" in base 16:
  1 * 16^2 + 10 * 16^1 + 3 * 16^0
= 256 + 160 + 3
= 419
```

### Decimal to any base:
```
255 to base 16:
  255 / 16 = 15 remainder 15 (F)
  15 / 16  = 0  remainder 15 (F)
  Read remainders bottom-up: FF
```

## Implementation Steps

1. Create digit mapping: `0-9` + `A-Z` for bases up to 36
2. Write `to_decimal(number_str, from_base)` — converts any base to base 10
3. Write `from_decimal(decimal_num, to_base)` — converts base 10 to any base
4. Write `convert(number_str, from_base, to_base)` — combines both
5. Add input validation (digits valid for given base, base in 2-36 range)
6. Wire up `argparse` for CLI
7. Handle edge cases: 0, negative numbers, lowercase input

## Stretch Goals

- Support fractional numbers (e.g., `3.14` in base 10 to base 2)
- Interactive mode: keep converting until user quits
- Show step-by-step conversion breakdown with `--verbose`
- Add `--batch` mode to convert a list from a file

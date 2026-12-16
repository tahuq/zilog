# zilog examples

Worked examples for zilog: each one shows a small input with a crc verify scan problem and the exact report it produces.

## Example 1

```
$ zilog sample1.txt
zilog: entry 1: warn (crc verify scan)
```

Exit status: 1.

## Example 2

```
$ zilog sample2.txt
zilog: entry 2: warn (crc verify scan)
```

Exit status: 1.

## Example 3

```
$ zilog sample3.txt
zilog: entry 3: ok (crc verify scan)
```

Exit status: 0.


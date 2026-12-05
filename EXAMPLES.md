# kafas examples

Worked examples for kafas: each one shows a small input with a chain summary problem and the exact report it produces.

## Example 1

```
$ kafas sample1.txt
kafas: certificate 1: fix (chain summary)
```

Exit status: 1.

## Example 2

```
$ kafas sample2.txt
kafas: certificate 2: warn (chain summary)
```

Exit status: 1.

## Example 3

```
$ kafas sample3.txt
kafas: certificate 3: ok (chain summary)
```

Exit status: 0.


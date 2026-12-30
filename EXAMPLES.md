# qulid examples

Worked examples for qulid: each one shows a small input with a pid trace problem and the exact report it produces.

## Example 1

```
$ qulid sample1.txt
qulid: line 1: ok (pid trace)
```

Exit status: 0.

## Example 2

```
$ qulid sample2.txt
qulid: line 2: warn (pid trace)
```

Exit status: 1.

## Example 3

```
$ qulid sample3.txt
qulid: line 3: fix (pid trace)
```

Exit status: 1.


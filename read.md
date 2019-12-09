## 例1

stdin
```
5
1
2
3
2
1
```

```python
import sys
read = sys.stdin.buffer.read

N, *A = map(int, read().split())
print(N, A)
```

stdout
```
5 [1, 2, 3, 2, 1]
```

## 例2
stdin
```
8
1 2
2 3
2 4
2 5
4 7
5 6
6 8
```

```python
import sys
read = sys.stdin.buffer.read
readline = sys.stdin.buffer.readline
readlines = sys.stdin.buffer.readlines

N = int(readline())
m = map(int,read().split())
AB = list(zip(m,m))

print(N, AB)
```

stdout
```
8 [(1, 2), (2, 3), (2, 4), (2, 5), (4, 7), (5, 6), (6, 8)]
```

## 例3
stdin
```
10
3 1 4 1 5 9 2 6 5 3
```

```python
import sys
read = sys.stdin.buffer.read
readline = sys.stdin.buffer.readline
readlines = sys.stdin.buffer.readlines
 
import numpy as np

A = np.array(read().split(),np.int64)
print(A)
```

stdout
```
[10  3  1  4  1  5  9  2  6  5  3]
```
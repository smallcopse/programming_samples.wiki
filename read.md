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
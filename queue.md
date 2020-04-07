

```python
import queue
q = queue.Queue()
 
for i in range(1, 10):
  q.put(i)
 
print(list(q.queue))
 
for i in range(1, 10):
  x = q.get()
```

### 使用例
* https://atcoder.jp/contests/abc161/submissions/11647919
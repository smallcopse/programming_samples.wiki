最大値を取り出したい場合は、-1をかけてからpushする

```python
import heapq
A = [6, 4, 9, 1]
heapq.heapify(A)
a = heapq.heappop(A) # 最小値が返される
heapq.heappush(A, 5)
```

最小値以外の要素を削除したいとき用
```python
import heapq

class ErasableHeapq:
    def __init__(self):
        self.p = list()
        self.q = list()
        self.len = 0

    def insert(self, x):
        heapq.heappush(self.p, x)
        self.len += 1
        return

    def erase(self, x):
        heapq.heappush(self.q, x)
        self.len -= 1
        return

    def minimum(self):
        while self.q and self.p[0] == self.q[0]:
            heapq.heappop(self.p)
            heapq.heappop(self.q)
        return self.p[0]

    def __len__(self):
        return self.len

    def empty(self):
        return self.len == 0
```
最大値を取り出したい場合は、-1をかけてからpushする

```python
import heapq
A = [6, 4, 9, 1]
heapq.heapify(A)
a = heapq.heappop(A) # 最小値が返される
heapq.heappush(A, 5)
```
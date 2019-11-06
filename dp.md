https://atcoder.jp/contests/dp/tasks/dp_a

```python
import sys
read = sys.stdin.buffer.read

N, *h = map(int, read().split())
#print(N, h)

def chmin(l, i, v):
  if l[i] > v:
    l[i] = v
    return True
  return False

def chmax(l, i, v):
  if l[i] < v:
    l[i] = v
    return True
  return False

# コスト無限大で初期化
INF = float("inf")
dp = [ INF ] * N
dp[0] = 0

for i in range(1, N):
  # i番目の梯子までの最小移動コストは、
  # 「i-1番目までの移動コスト」+「i-1番目からi番目への移動コスト」
  # もしくは、
  # 「i-2番目までの移動コスト」+「i-2番目からi番目への移動コスト」
  # のうち、どちらか小さいほうが、最小移動コストになる
  chmin(dp, i, dp[i-1] + abs(h[i] - h[i-1]))
  if i > 1:
    # i = 1のとき、i-2の梯子が無いので注意
    chmin(dp, i, dp[i-2] + abs(h[i] - h[i-2]))
  # print(dp)

print(dp[N-1])
```
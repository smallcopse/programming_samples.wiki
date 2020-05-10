## ダブリング
[ABC167-D](https://atcoder.jp/contests/abc167/tasks/abc167_d)

D[i][n]: ある状態nの2^i個次の状態

```python
import math

def main():
    N, K = map(int, input().split())
    # 面倒なので、番号を1引いた状態で扱い、最後に1を足す
    A = [ int(x) - 1 for x in input().split()]
    
    # ダブリング用テーブル
    D = [ [A[n] for n in range(N)] ]
    # max(K) = 10^18 なので、max(log2K) = 60
    log2K = int(math.log2(K)) + 1
    for i in range(log2K):
        d = [D[i][n] for n in D[i]]
        D.append(d)
    # print(D)
    town = 0
    for i in range(log2K):
        if K & (1 << i) != 0:
            town = D[i][town]

    print(town + 1)

if __name__ == '__main__':
    main()
```

* [ABC183-E](https://atcoder.jp/contests/abc183/tasks/abc183_e)

上下左右のりしろ付きで読み込み

```python
def main():
    MOD = 10**9 + 7
    H, W = map(int, input().split())
    S = ['#' + input() + '#' for _ in range(H)]
    S = ['#'*(W+2)] + S + ['#'*(W+2)]

    DP = [[0] * (W+1) for _ in range(H+1)]
    X = [[0] * (W+1) for _ in range(H+1)]
    Y = [[0] * (W+1) for _ in range(H+1)]
    Z = [[0] * (W+1) for _ in range(H+1)]

    for i in range(1, H+1):
        for j in range(1, W+1):
            if i == 1 and j == 1:
                DP[i][j] = 1
                continue
            if S[i][j] == '#':
                DP[i][j] = 0
                X[i][j] = Y[i][j] = Z[i][j] = 0
                continue
            X[i][j] = X[ i ][j-1] + DP[ i ][j-1]
            Y[i][j] = Y[i-1][ j ] + DP[i-1][ j ]
            Z[i][j] = Z[i-1][j-1] + DP[i-1][j-1]
            DP[i][j] = (X[i][j] + Y[i][j] + Z[i][j]) % MOD
    # print(*DP, sep='\n')
    print(DP[H][W])
 
if __name__ == '__main__':
    main()
```

## grid BFS

[ABC184-E](https://atcoder.jp/contests/abc184/tasks/abc184_e)

```python
from collections import defaultdict
from collections import deque
import itertools

# from numba import njit
# @njit
def main():
    H, W = map(int, input().split())
    MAP = [ '#' + input() + '#' for _ in range(H)]
    MAP = ['#' * (W+2)] + MAP + ['#' * (W+2)]

    shortcuts = defaultdict(list)
    S = None
    G = None
    # スタートからの距離を格納する。-1: 未到達 -2: 壁
    distance = [[-1] * (W + 2) for _ in range(H+2)]

    for i in range(H+2):
        for j, s in enumerate(MAP[i]):
            if s == 'S':
                S = (i, j)
            elif s == 'G':
                G = (i, j)
            elif s == '#':
                distance[i][j] = -2
            elif s == '.':
                pass
            else:
                shortcuts[s].append((i, j))

    shortcuts = dict(shortcuts)
    
    dq = deque([S])
    # 開始点は距離を0にする
    distance[S[0]][S[1]] = 0
    
    # スタートを始点として幅優先探索
    while dq:
        (i, j) = dq.pop()
        dij = distance[i][j]
        Mij = MAP[i][j]
        
        # 上下左右
        for ii, jj in [(i, j-1), (i, j+1), (i-1, j), (i+1, j)]:
            # 未到達かつ壁ではない場合
            if distance[ii][jj] == -1:
                distance[ii][jj] = dij + 1
                # ゴールなら探索を終了
                if MAP[ii][jj] == 'G':
                    dq = deque()
                    break
                dq.appendleft((ii, jj))
        
        if not dq:
            break
        
        # このマスがショートカットのマスの場合
        if Mij.isalpha() and Mij in shortcuts:
            # 同じアルファベットのマスを次の探索場所として追加
            for (ii, jj) in shortcuts[Mij]:
                # 自分やすでに探索済みのマスは追加しない
                if ii == i and jj == j:
                    continue
                if distance[ii][jj] != -1:
                    continue
                
                distance[ii][jj] = dij + 1
                dq.appendleft((ii, jj))
            # 同じアルファベットのマスを次の探索場所として追加したら、
            # ショートカット情報を削除（ループ防止）
            del shortcuts[Mij]

    print(distance[G[0]][G[1]])

if __name__ == '__main__':
    main()
```
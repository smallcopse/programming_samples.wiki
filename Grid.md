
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
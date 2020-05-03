## 累積和
```python
import itertools
ary = [1, 3, 5, 7, 9]
cumsum = itertools.accumulate(ary)
print(list(cumsum))
# -> [1, 4, 9, 16, 25]
```

## 順列
```python
print(list(itertools.permutations([1, 2, 3])))
# -> [(1, 2, 3), (1, 3, 2), (2, 1, 3), (2, 3, 1), (3, 1, 2), (3, 2, 1)]
```

## 重複あり順列

```python
combi = combinations_with_replacement('ABCD', 2)
print(list(combi))
# -> [AA AB AC AD BB BC BD CC CD DD]

itertools.combinations_with_replacement(range(1, M+1), N)
# ABC165-C
```

## 組み合わせ
```python
print(list(itertools.combinations([1, 2, 3], 2)))
# -> [(1, 2), (1, 3), (2, 3)]
```

## 直積
```python
print(list(itertools.product([0,1], repeat=3)))
# -> [(0, 0, 0), (0, 0, 1), (0, 1, 0), (0, 1, 1), (1, 0, 0), (1, 0, 1), (1, 1, 0), (1, 1, 1)]
```

## 参考
* https://qiita.com/anmint/items/37ca0ded5e1d360b51f3
* https://docs.python.org/ja/3/library/itertools.html

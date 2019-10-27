# 定数
```python
import math

math.pi
math.e
```
# 平方根
```python
import math

math.sqrt(7)
# 2.6457513110645907
```

# 角度変換
```python
import math

print(math.degrees(math.pi))
# 180.0

print(math.radians(180))
# 3.141592653589793
```

# 三角関数

arc系はラジアンで返ってくる
```python
import math

math.sin(x)
math.cos(x)
math.tan(x)

math.asin(x)
math.acos(x)
math.atan(x)
```

math.atan2(y, x)は引数が二つで、arctan(y / x)をラジアンで返す。  
この角度は、極座標平面において原点から座標(x, y) へのベクトルが x軸の正の方向となす角度であり、  
戻り値は-piからpi（-180度から180度）の間になる。

```python
import math

print(math.degrees(math.atan2(1, 1)))
# 45.0

print(math.degrees(math.atan2(1, -1)))
# 135.0

print(math.degrees(math.atan2(-1, -1)))
# -135.0

print(math.degrees(math.atan2(-1, 1)))
# -45.0
```

# 指数関数・対数関数
```python
import math

print(math.log(25, 5))
# 2.0

print(math.log(math.e))
# 1.0

print(math.log10(100000))
# 5.0

print(math.log2(1024))
# 10.0
```
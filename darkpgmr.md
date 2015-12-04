* http://darkpgmr.tistory.com/

# [선형대수학 #1] 주요용어 및 기본공식
http://darkpgmr.tistory.com/103

* identity matrix
```
julia> eye(3)
3x3 Array{Float64,2}:
 1.0  0.0  0.0
 0.0  1.0  0.0
 0.0  0.0  1.0
```

```
julia> A = [1 -1; -2 1]
2x2 Array{Int64,2}:
  1  -1
 -2   1
```

* transpose of a matrix
```
julia> transpose(A)
2x2 Array{Int64,2}:
  1  -2
 -1   1

julia> A'
2x2 Array{Int64,2}:
  1  -2
 -1   1
```

* determinant
```
julia> det(A)
-1.0
```

* trace
```
julia> trace(A)
2
```

# [선형대수학 #2] 역행렬과 행렬식(determinant)
http://darkpgmr.tistory.com/104

```
julia> A = [1 2; -1 3]
2x2 Array{Int64,2}:
  1  2
 -1  3

julia> det(A)
5.0

julia> A = [1 -1; -2 1]
2x2 Array{Int64,2}:
  1  -1
 -2   1

julia> det(A)
-1.0
```

```
julia> A = [-2 -1; 2 1]
2x2 Array{Int64,2}:
 -2  -1
  2   1

julia> det(A)
0.0

julia> A = [2 -1; -2 1]
2x2 Array{Int64,2}:
  2  -1
 -2   1

julia> det(A)
0.0
```

```
julia> A = [2 2 1; -1 1 0; 3 0 -1]
3x3 Array{Int64,2}:
  2  2   1
 -1  1   0
  3  0  -1

julia> det(A)
-7.0
```

```
julia> A = [2 2 1; -1 1 0; 0 0 0]
3x3 Array{Int64,2}:
  2  2  1
 -1  1  0
  0  0  0

julia> det(A)
0.0
```
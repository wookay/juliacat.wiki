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

* diagonal matrix
```
julia> diag(A)
2-element Array{Int64,1}:
 1
 1
```

* eigenvalue, eigenvector
```
julia> D,V = eig(A)
([2.414213562373095,-0.4142135623730949],
2x2 Array{Float64,2}:
  0.57735   0.57735
 -0.816497  0.816497)
julia> D,V = eigvals(A), eigvecs(A)
([2.414213562373095,-0.4142135623730949],
2x2 Array{Float64,2}:
  0.57735   0.57735
 -0.816497  0.816497)
```

* singular value decomposition
```
julia> U,S,V = svd(A)
(
2x2 Array{Float64,2}:
 -0.525731  0.850651
  0.850651  0.525731,

[2.6180339887498945,0.381966011250105],
2x2 Array{Float64,2}:
 -0.850651  -0.525731
  0.525731  -0.850651)
```

# [선형대수학 #2] 역행렬과 행렬식(determinant)
http://darkpgmr.tistory.com/104

* 행렬 A의 행렬식 값 det(A) = 0이면 행렬 A는 역행렬을 갖지 않고 det(A)≠0이면 A의 역행렬이 존재
* det(A)는 선형변환의 스케일(scale) 성분을 나타내는 값
* det(A)>0이면 도형의 방향(orientation)이 보존되고 det(A)<0이면 도형의 방향이 보존되지 않는다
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

*  det(A) = 0이면 직선(선분)으로 변환됨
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
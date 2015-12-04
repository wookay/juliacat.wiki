category/기계학습
http://darkpgmr.tistory.com/category/%EA%B8%B0%EA%B3%84%ED%95%99%EC%8A%B5

# 최소자승법 이해와 다양한 활용예 (Least Square Method)
http://darkpgmr.tistory.com/56

* Least Square Method
 - 모델, 파라미터
 - 모델과 데이터와의 residual2의 합 또는 평균을 최소화하도록 파라미터를 결정하는 방법
 - outlier(정상적인 데이터 분포에서 동떨어진 데이터)라고 불리는 이상한 놈이 하나라도 끼어 있으면 적용하기 힘든 방법

* Residual
 - 어떤 데이터가 추정된 모델로부터 얼마나 떨어진 값인가
 - 오차

* 대수적(algebraic) 방법
 - f(x)가 파라미터들에 대한 1차 선형함수로 표현될 수 있어야 한다

* 분석적(analytic) 방법
 - 파라미터에 대한 선형화가 잘 안되는 경우에는 분석적 방법을 사용하거나 분석적 방법과 대수적 방법을 병행

* non-linear least square

# 뉴턴법/뉴턴-랩슨법의 이해와 활용(Newton's method)
http://darkpgmr.tistory.com/58

* 뉴턴법(Newton's method)
 - 뉴턴-랩슨법(Newton-Raphson method)
 - 방정식 f(x) = 0의 해를 근사적으로 찾을 때 유용하게 사용되는 방법
 - f'(a)가 x = a에서의 접선의 기울기라는 미분의 기하학적 해석을 이용
 - 현재 x값에서 접선을 그리고 접선이 x축과 만나는 지점으로 x를 이동시켜 가면서 점진적으로 해를 찾는 방법
 - 종료 조건은 x 값의 변화가 거의 없을 때까지
 - f(x)가 연속이고 미분가능해야 한다는 조건도 필요
 - 초기값을 어떻게 선택하느냐

# 베이즈 정리, ML과 MAP, 그리고 영상처리
http://darkpgmr.tistory.com/62

* 머리카락 z 찾기
  - Maximum Likelihood : p(z|남), p(z|여)를 비교 likelihood가 가장 큰 클래스(성별)를 선택
  - Maximum A Posteriori : p(남|z), p(여|z)를 비교 둘 중 큰 값을 갖는 클래스(성별)를 선택

# 베이지언 확률(Bayesian Probability)
http://darkpgmr.tistory.com/119

* 눈앞의 사람이 누구인지를 확률적으로 알아내는 방법
 - likelihood : P(눈앞의사람|철수) 철수가 눈앞의사람의 형상을 나타낼 확률
 - posterior : P(철수|눈앞의사람) 눈앞의사람의 형상을 나타내는 사람이 철수일 확률

<< [[darkpgmr]]
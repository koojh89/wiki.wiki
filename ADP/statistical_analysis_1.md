# 2장 1절 통계분석의 이해

### 1. 통계

###### 표본 추출 방법
* 단순램덤추출(simple random sampling) : 임의로 n개 원소 추출
* 계통추출(systematic sampling) : K개씩 n개의 구간으로 나누고, 첫 구간에서 하나를 임의로 선택한 후 K개씩 띄어서 표본을 추출
* 집락추출(cluster random sampling) : 모집단이 몇 개의 집락(cluster)로 결합된 형태. 일부 집락을 랜덤하게 선택하고 선택된 집락에서 표본을 임의 선택
* 층화추출(stratified random sampling) : 각 계층을 고루 대표할 수 있도록 표본 추출. 이질적인 모집단의 원소들을 서로 유사한 것끼리 몇 개의 층(stratum)으로 나눈 후, 각 층에서 표본을 랜덤하게 추출

###### 척도
* 명목(nominal scale)
* 순서(ordinal scale)
* 구간(interval scale)
* 비율(ratio scale)

명목, 순서 척도로 측정된 자료를 질적 자료(qualitative data) 또는 이산형 자료(discrete data)
구간척도와 비율척도로 측정된 자료를 양적 자료(quantitative data) 또는 연속형 자료(continuours data)

### 2. 통계분석
statistical analysis 혹은 statistical inference
특정한 집단이나 불확실한 현상을 대상으로 자료를 수집해 대상 집단에 대한 정보를 구하고, 적절한 통계 분석 방법을 이용해 의사결정을 하는 과정
수집된 자료를 이용해 대상 집단에 대한 의사결정을 하는 것

### 3. 확률 및 확률분포

### 4. 추정과 가설검정

###### 가설검정
귀무가설(null hypothesis, h0)
대립가설(alternative hypothesis, H1)

###### 가설검정의 오류
* 제1종 오류(type 1 error) : 귀무가설이 옳은데 귀무가설을 기각
* 제2종 오류(type 2 error) : 귀무가설이 옳지 않은데 귀무가설을 채택

### 5. 비모수 검정
자료가 추출된 모집단의 분포에 대한 아무 제약을 가하지 않고 검정을 실시하는 검정방법. 관측된 자료가 특정분포를 따른다고 가정할 수 없는 경우에 이용된다.


#  2장 2절 기초 통계분석

### 1. 기술통계

### 2. 인과관계 이해

###### 공분산(covariance)
두 확률변수 X, Y, 방향의 조합(선형성)

### 3. 상관 분석(Correlation Analysis)

######  피어슨 상관계수(Pearson Correlation)
등간척도 이상으로 측정되는 두 변수
`cor(x, y)`
###### 스피어만 상관계수(Spearman Correlation)
서열척도인 두 변수. 변수값들의 순위 고려.
`rcorr(x,y,type='pearson')`

### 4. 회귀 분석(Regression Analysis)
###### 필요 가정
* 선형성 : 독립변인의 변화에 따라 종속변인도 일정크기로 변화한다.
 독립성 : 잔차와 독립변인의 값이 관련돼 있지 않다.
* 등분산성 : 독립변인의 모든 값에 대해 오차들의 분산이 일정하다.
* 비상관성 : 관측치들의 잔차들끼리 상관이 없어야 한다.
* 정상성 : 잔차항이 정규분포를 이룬다

`lm(y~x, data)`

###### Stepwise Variable Selection
* 전진선택법(forward selection)
* 후진제거법(backward elimination)
* 단계별방법(stepwise method)

`step(lm(y~..., data), scope=list(lower=~1, uppper=~...), direction="forward|backward|both")`

# 2장 3절 시계열 분석
### 1. 정상성
정상성을 만족한다 -> 비정상 시계열을 핸들링해 다루기 쉬운 시계열 자료로 변환한 것

###### 약한 의미의 정상성
- 평균이 일정하다. 모든 시점에 대해 일정한 평균을 갖는다.
- 분산이 시점에 의존하지 않는다.
- 공분산은 시차에만 의존한다. 어느 시점 t,s에 의존하지 않는다.

비정상자료를 정상성 조건을 만족시켜 정상 시계열로 만든 후 시계열 분석을 한다.

변환(transformation)과 차분(difference) 방법이 있다.
일반적으로 평균이 일정하지 않은 비정상 시계열은 차분을 통해 정상시계열로 바꿀 수 있고, 분산이 일정하지 않은 비정상 시계열은 변환을 통해 정상 시계열로 바꿀 수 있다.

차분이란 현 시점의 자료에서 전 시점의 자료를 빼는 것이다. 바로 전 시점의 자료를 빼는 것을 일반차분(regular difference)라 하고, 여러 시점 전의 자료를 빼는 것을 계절차분(seasonal difference)라고 한다.

### 2. 시계열 모형
###### 자기회귀 모형(Autoregressive Model, AR 모형)
p 시점 전의 자료가 현재 자료에 영향을 주는 모형
1시점 전 영향 : AR(1)
2시점 전 영향 : AR(2)

자기회귀모형 판단 조건

- 자기상관함수(ACF)가 빠르게 감소
- 부분자기함수(PCAF)는 어느 시점에서 절단점

ACF는 빠르게 감소하지만 PACF는 2시점에서 절단점을 갖는 그래프가 있다면, 1시점 전의 자료까지가 현재에 영향을 미치는 AR(1) 모형

###### 이동평균모형(Moving Average Model, MA 모형)
유한한 개수의 백색잡음의 결합. 언제나 정상성 만족.

MA(1) 모형 : 시계열이 같은 시점의 백색잡음과 바로 전 시점의 백색잡음의 결합

- ACF에서 절단점
- PACF가 빠르게 감소

ACF는 3시점 이후 절단점. PACF가 빠르게 감소. MA(2) 모형

###### 자기회귀누적이동평균모형(Autoregressive integrated moving average model, ARIMA(p, d, q))
AR + MA
pdq의 값에 따라 다른 이름으로 불림.
p는 ar, q는 ma
ARIMA에서 ARMA로 정상화할 때 몇 번 차분했는지를 말함.
d번 차분한 시계열이 ARMA(p,d) 모형이면 ARIMA(p,d,q) 모형이다.

d=0이면 ARMA(p, q). 이 모형은 정상성 만족
p=0이면 IMA(d, q). d번 차분 시 MA(q) 모형
q=0이면 ARI(p, d). d번 차분 시 AR(p) 모형

###### 분해 시계열
시계열에 영향을 주는 일반적인 요인을 시계열에서 분리해 분석하는 방법
* 추세요인
계절요인
순환요인
불규칙요인

###### R 함수
```r
ts(data)
# 분해시계열
SMA(data, n=3) # 3년 평균을 내 분해
decompose(data) # 계절 분해
#ARIMA 모델 
#차분
data.ts <- ts(data)
diff(data.ts, difference=1)

#적합한 ARIMA 모델 결정

```

### 4. 다차원척도법(Multidimensional Scaling, MDS)
여러 대상 간의 관계에 관한 수치적 자료를 이용해 유사성에 대한 측정치를 상대적 거리로 시각화하는 방법
`cmdscale(data)`

### 5. 주성분 분석(Principal Component Analysis, PCA)
상관관계가 있는 변수들을 결합해 상관관계가 없는 변수로 분산을 극대화하는 변수. 선형결합을 해 변수를 축약하는데 사용.
데이터 내부 구조를 파악할 수 있는 방법. 예측모델을 만들 때 주로 사용.
희생되는 정보가 가장 적응 방향을 결정. 보통 3개 이내 변수로 축약, 정보손실은 20% 감내

```r
princomp(data)
```




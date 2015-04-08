# Credibility, Models, and Parameters

two foundational ideas
- bayesian inference is reallocation of credibility across possibilities
- possibilities, over which we allocate credibility, are parameter values in meaningful mathematical models

## bayesian inference is reallocation of credibility across possibilities
믿음을 계속해서 수정해나가는 것. 새로운 증거를 수집해 믿음을 수정해나간다. 베이지안의 핵심이다.
예를 들어 셜록홈즈가 추론을 하면서 4가지의 경우의 수 중 하나하나 가능성을 제거해가며 믿음을 갱신하는 것 생각해보길. 처음엔 말도안되는 것처럼 보여도 결국엔 그것 하나만 남지.
물론, 현실에선 위와 같이 제거하는건 힘들지. 모든 증가는 불확실성(randomness)로 가득 차 있으니. 그러니까 데이터(증거)를 모아서 점진적으로 어떤 가능한 결과에 대한 믿음(확률)을 수정해 나가는 것!
> 사람이 사고하는 방식이랑 매우 비슷하다

데이터가 관측되면, 믿음은 수정된다. 결국 베이지안 분석은 논리적으로 일관성있고 간결한 방식으로, 믿음에 대한 확률을 재할당해나가는 수학적 방법이다.

## Prior and Posterior Beliefs
 동전이 있다고 하자. 공정하다면? 앞이 나올 확률은 0.5다. 그런데 이게 조선시대에 만들어진 동전이라고 해봐. 한쪽이 나올 확률이 더 높을 수 있다. 이를테면 앞0.2, 뒤 0.8같이.
 처음엔 0.5로 잡고 시작했는데(prior) 나중에 알고보니 조선시대 동전이라 자신의 믿음을 수정하다보면 새로운 확률이 나오지(posterir). 단순히 시점을 기준으로 나누면 안됨. 이게 오해하기 쉬운 부분임.
 prior is simply the distribution of beliefs we hold by **excluding** a particular set of data, Despite this misleading temporal connotation, the terms "prior" and "posterior" are firmly entrenched in the literature, so we'll use them too.

 두 믿음은 시간상 선후 관계가 없어. prior는 특정 데이터들을 제외한 상태의 믿음을 말하지. 반대로, posteriror는 특정 데이터들을 포함한 상태에서 믿음에 대한 분포임.

## Three goals for inference from data
 데이터를 갖고 하려는 일엔 세 가지가 있어. 봅시다.

- Estimation of Parameter Values
    - parameter(모수)를 추정하기
    - 동전을 던져 앞면이 나올 확률이 0.2, 0.5, 0.8이라고 해보자. 근데 10번 던지니 2번 앞면이 나왔어. 그럼 0.2일 확률에 대한 **믿음**을 더 강하게 가질 수 있겠지? 이렇게 관찰 이후에 수정된 믿음을 **posterior belief**라고 하지. 0.2라는 parameter value에 대한 믿음을 강화하는거야. 다른 모수에 대한 믿음의 정도는 약화되면서 말이야. 다양한 모수에 대해서 이러한 과정을 거듭하는걸 **estimation of parameter values**, 모수 추정이라고 하지.
- Prediction of Data Values
    - 데이터 값 예측하기
    - 여기서 예측이란 단순히 포함된(included) 데이터로 누락된(missing) 데이터를 추론하는 과정이야. 동전 던져보고 앞으로 던질 동전의 앞뒷면이 뭘지(missing) 추론하는거지. 베이지안은 믿음이 여러개라서, 예측할ㄸ도 여러 믿음을 고려해야함. 각각 믿음에 의한 예측값구해보고 믿음의 정도에 따라 가중치 적용해서 예측 값을 섞어야됨. 이런 과정으로 세상에 대해 가진 우리의 기존 믿음(belief)를 수정해나가는거지. 앞에서도 말했지만 시간적 순서는 전혀 고려하지 않는거야. 착각하기 쉬움.
- Model Comparision
    - 모델 비교하기
    - 자 앞서 앞면 나올 확률 0.2/0.5/0.8이라는 믿음이 있었지. 그럼 이렇게 세상을 바라보는 모델 중 어떤 모델이 더 좋은 모델일까? 데이터 관찰 이후에 이를 통해 서로 다른 모델을 비교하면서 어떤 모델이 정확히 얼마나 더 믿을만한지 비교해야해. 아, 그리고 일반적으로 복잡한 모형이 현상을 잘 설명하는 것처럼 보이지만 꼭 그렇진 않아. 잡음 신호를 탐지하는 경우가 많지. 반드시 복잡한게 좋은건 아니야. 베이지안 방법론은 이 점을 고려함.

## Possibilities are parameter values in descriptive models

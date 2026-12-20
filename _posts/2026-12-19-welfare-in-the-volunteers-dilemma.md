---
title: "사람이 많아질수록 자원봉사 성공 확률은 떨어지는데, 모두의 후생은 올라간다고?"
categories:
  - PaperSummary
tags:
  - Volunteer's Dilemma
  - 자원봉사자의 딜레마
  - Free Riding
  - 무임승차
  - Public Goods
  - 공공재
  - Journal of Public Economics
---

## 성공 확률이 아니라 '후생'으로 보면 자원봉사자의 딜레마는 역설이 아니다

**Welfare in the volunteer's dilemma**

by Marco Battaglini and Thomas R. Palfrey *(Journal of Public Economics, 2025)*

> We study the volunteer's dilemma with heterogeneous costs and private information. We characterize efficiency properties of equilibrium. While the probability of success – the focus of previous theoretical analysis – may be strictly decreasing in group size, per-capita welfare is always increasing for every possible cost, strictly for sufficiently high costs. As group size increases, the expected utility of every member, regardless of their cost, converges to the expected utility of a member with the lowest possible cost, which is the same expected utility when there is no free rider problem, i.e., with only a single player in the game who has the lowest possible cost. Convergence, however, is slower than the convergence to zero of $1/n$, so the total inefficiency diverges at infinity, even if the lowest cost is zero.

Battaglini와 Palfrey는 내가 좋아하는 연구자 조합이다. (내가 박사 3년차에 Battaglini가 이직해서 학교로 왔고, 그 후 포닥 2년은 Palfrey느님의 지도를 받았다.) 이번 글에서 소개할 논문은 두 사람이 Short communication 형태로 낸 6페이지짜리 짧은 연구인데, 유명한 '자원봉사자의 딜레마(Volunteer's Dilemma, 이하 VD)'의 잘 알려진 역설의 다른쪽 면을 잘 보여준다. 

VD는 집단 구성원 중 **적어도 한 명**만 비용을 치르고 나서면(자원봉사) 구성원 모두가 공공재 편익($v$)을 얻지만, 그 비용을 굳이 내가 치르고 싶지는 않으니 다들 남이 나서길 바라며 무임승차하려는 유인이 작동하는 게임이다. 기존 연구들은 주로 이 게임의 성과 지표로 **성공 확률($P_n$, $n$명 중 최소 한 명이 자원봉사할 확률)**에 집중했다. 그리고 두 가지 역설을 강조했다. 첫째, 집단 크기($n$)가 커질수록 성공 확률이 오히려 떨어질 수 있고, 둘째, 인원이 무한히 커져도 최소 비용 $\underline{c}$이 0보다 크면 성공 확률은 1에 도달하지 못한다는 점이다.

이 논문에서는 '성공 확률' 대신 '후생(welfare)'을 중심으로 분석한다. 언뜻 생각하기에 {성공 확률 높음} <=> {공공재 편익을 모두가 누릴 확률 높음} <=> {후생 증가} 인 것 같으니 성공확률과 후생은 같은 방향으로 움직일 것 같은데, 구성원 전원이 자원봉사에 나서는 상황을 생각해보면 그렇지 않을 수 있다는 걸 알 수 있다. 모두가 자원봉사에 나서면 성공 확률은 100%가 되겠지만, 1명을 제외한 n-1명은 불필요한 중복 비용을 쓰는 셈이라, 집단 전체의 순편익은 오히려 마이너스가 될 수도 있기 때문이다. 그래서 이 논문은 기대 편익에서 기대 비용을 뺀 **후생(Welfare)**을 기준으로 VD를 다시 들여다본다.

### 1. 성공 확률은 떨어지는데, 1인당 후생은 올라간다

논문의 첫 번째 결과는 인원이 늘어나며 성공 확률($P_n$)이 떨어지는 상황이 오는 비용 분포를 고려하더라도, **모든 구성원의 기대효용($V_n(c)$)과 1인당 평균 후생($EV_n$)은 집단 크기($n$)가 커질수록 항상 증가한다**는 것이다.

직관을 확인하기 위해 아주 간단한 예를 들어보자. 공공재 편익이 $v=1$이고, 개개인의 자원봉사 비용이 `Uniform[0.5, 0.6]`에서 독립적으로 뽑힌다고 가정하자. (논문에서는 파레토 분포를 가정했고, 그게 수식이 깔끔하기 때문에 필요하면 원문을 참고하면 좋을 듯함.) (베이즈)균형에서 구성원들은 자신의 비용이 특정 임계값($c_n$) 이하일 때만 자원봉사에 나선다. 즉, 비용 분포에서 뽑힌 자신의 비용을 확인하고, 그 비용이 임계값보다 낮다면 자원봉사, 높으면 자원봉사 안하는 전략을 모든 구성원이 취한다고 하면, 균형은 임계값을 묘사하는 것으로 충분해진다.

- **$n=2$일 때:** 임계값은 $c_2 \approx 0.5455$다. 각 개인이 나설 확률은 약 0.4545이고, 집단의 **성공 확률($P_2$)은 0.7025** (= 1 - 0.5455^2)다. 이때 1인당 기대 비용은 약 0.2376 (0.4545의 확률로 0.5와 0.5455의 평균쯤의 비용을 냄)이므로, **1인당 기대 후생($EV_2$)은 약 0.4649**가 된다.
- **$n=3$일 때:** 인원이 한 명 늘어나면 무임승차 유인이 커져 임계값이 $c_3 \approx 0.5274$로 내려간다. 개인이 나설 확률이 0.274로 떨어지면서, 집단의 **성공 확률($P_3$)도 0.617로 8.6%p 하락**한다. 그런데 1인당 기대 비용이 0.1406으로 줄어들면서, **1인당 기대 후생($EV_3$)은 0.4764로 상승**한다.

성공 확률이 떨어졌는데도 모든 사람의 후생이 좋아지는 이유는 크게 두 가지다.

첫째, **중복 비용의 절감**이다. 동시 게임에서는 3명 중 2명이 동시에 나서더라도 공공재는 어차피 1단위만 공급되지만, 비용은 두 명 모두 지불하게 된다. 인원이 늘어 참여 임계값($c_n$)이 낮아지면 아무도 안 나설 위험이 커질 수 있어도, 여러 명이 동시에 나서서 비용을 낭비하는 비효율이 그보다 훨씬 크게 줄어든다.

둘째, **'나를 제외한 나머지'가 성공할 확률**이 n이 커질 때 항상 늘어난다는 거다. 나를 제외한 나머지가 해줄 확률을 여차저차 정리하면 1- c_n/v 가 되는데, c_n이 떨어지면 반드시 올라간다. 따라서 원래 무임승차하려던(=높은 비용을 뽑은) 사람들은 이득을 보고, n-1명이었을 때는 자원봉사 하지만, 비용이 c_{n-1}임계값에 가까웠던 사람들은 자원봉사에서 무임승차로 전환하며 손해볼 일은 없고, 여전히 자원봉사를 하는 사람들은 효용($v-c$)에 변함이 없다.

### 2. 사람이 무한히 많아지면 딜레마가 사라지지만, '총 손실'은 무한대로 발산한다

그렇다면 인원이 무한히 커지면($n \to \infty$) 어떻게 될까? 1인당 기대 후생($EV_n$)은 $v - \underline{c}$로 수렴한다. 앞선 `Uniform[0.5, 0.6]` 예시로 치면 $0.5$로 수렴하는 셈이다. 이는 무임승차 문제가 아예 없는 상황, 즉 가장 비용이 낮은 사람($\underline{c}$) 혼자서 공공재를 생산할 때 얻는 효용과 정확히 같다. 1인당 기준으로 보면 큰 집단에서는 자원봉사자의 딜레마가 사실상 사라지는 것처럼 보인다.

하지만 논문에서는 1인당 비효율성이 0으로 줄어드는 속도가 $1/n$보다 느리기 때문에, 여기에 전체 인원 $n$을 곱한 집단 전체의 총후생 손실은 최소 비용이 0($\underline{c}=0$)일 때조차 무한대로 발산한다는 걸 보였다. $n \to \infty$인 극한에서는 참여자의 기대비용 자체가 0에 한없이 가까워지므로 **총후생 손실의 100%가 오직 과소 공급(성공 확률이 1에 못 미치는 문제) 때문에 발생**한다. 

### 내 생각

경제학 이론 연구의 미덕 중 하나는 다들 당연하게 받아들이던 역설에 "근데 우리가 제대로 된 지표를 보고 있는 거 맞아?"라고 질문 하나를 던져 판을 바꾸는 데 있다. 기존 VD 문헌이 성공 확률($P_n$)에 집중해서 '인원이 많아지면 오히려 나빠질 수 있다'는 역설을 탐구할 때, 비용을 포함한 후생 관점을 도입하고 아주 단순한 현시선호 논리로 단조 증가를 증명해 낸 점이 좋았다.
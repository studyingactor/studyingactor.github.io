---
title: "지위 추구 성향이 집단 분리를 막고, 이게 사회적 배제를 불러오기도 한다"
categories:
  - PaperSummary
tags:
  - Status Concern
  - Positional Concern
  - 지위 추구
  - Sorting
  - Social Exclusion
  - 사회적 배제
  - Peer Effects
  - Journal of Economic Theory
---

## 큰 연못의 작은 물고기가 되기 싫은 마음이 집단 분리를 막는다

**The formation of social groups under status concern**

by Manuel Staab *(Journal of Economic Theory, 2024)*

> I study the interaction of two forces in the formation of social groups: the preference for high quality peers and the desire for status among one's peers. I examine their equilibrium effects under different market structures and find that status concern reduces the potential for and benefit of sorting both for a social planner and a monopolist but the interaction between preference for quality and status can make the exclusion of some agents a second-best outcome. Even in settings with complementarities, price discrimination and screening can be necessary to facilitate sorting and increase welfare. Nevertheless, positional concerns can be beneficial for welfare if they provide sufficient incentive to engage more with one's group and thus increase positive spillovers. In those cases, welfare is higher if individuals have at least some degree of status concern, even if the welfare measure ignores such relative comparisons.

(한국 사람들에게는 "닭의 머리, 용의 꼬리"같은 표현이 더 와닿을 텐데, Bob Frank의 유명한 책에서 큰 연못의 작은 물고기, 작은 연못의 큰 물고기로 표현한 걸 가져와 제목으로 썼다.) 사람들은 학교, 직장, 주거지, 클럽 같은 사회 집단을 고를 때 수준 높은 동료들과 어울리고 싶은 마음(집단의 질, Quality)과, 그 집단 안에서 상대적으로 높은 순위를 차지하고 싶은 마음(집단 내 지위, Status)이 상충한다. 내 지도교수였던 Robert Frank가 『Choosing the Right Pond』(1985)에서 제기한 이후, 지위 추구 혹은 상대적 위치에 대한 염려(Positional concern)가 경제적 선택에 미치는 영향은 꾸준히 연구되어 왔다. 이 논문은 Frank의 문제의식을 공급자(사회계획자, 독점기업, 경쟁 시장)의 시장설계 문제로 확장해, 지위 추구가 집단의 분리(Sorting)와 사회적 배제(Social exclusion)를 어떻게 바꾸는지 분석했다.

논문의 핵심 결과 두 가지는: (1) 지위 추구는 집단 분리를 가로막는다. (2) 질과 지위의 상호작용이 사회적 배제를 낳는다.
이 두 가지의 결과의 직관을 확인하기 위해, 단순한 모형을 살펴보자. (논문에서는 무수히 많은 사람들이 연속적으로 있고, 참여 수준의 정도를 정하는 것도 의사결정이 포함되지만, 이 예시 모형에서는 이를 모두 배제했으니 더 자세한 건 논문을 봐야 함.)

### 단순 모형 설정

능력(w)이 1인 Low type(L유형) 10명과 2인 High type(H유형) 40명, 총 50명이 있다. 개인이 가입비 $p_k$를 내고 집단 $k$에 들어갈 때 얻는 효용은 다음과 같다.

$$U(w, k) = (1 - \alpha) \cdot w q_k + \alpha \cdot w r_k(w) - p_k,$$

여기서
- $q_k$는 집단의 질로, 집단 하위 10\%의 유형으로 결정된다. (H유형만 모이면 $q=2$, L유형이 많이 섞이거나 L유형만 있으면 $q=1$)
- $r_k(w) \in [0, 1]$은 집단 내 상대적 순위(백분위)다. 같은 유형끼리만 모이면 모두 중간 순위($r=0.5$)를 얻고, 1명이 자기보다 높은 유형의 집단에 끼어들면 꼴찌($r=0$), 낮은 유형의 집단으로 내려가면 1등($r=1$)이 된다. (1명의 이탈이 집단의 질을 바꾸지는 않는다고 가정.)
- $\alpha \in [0, 1]$은 지위 추구(positional concern)의 강도이다. $\alpha$가 클수록 상대적 순위($r_k(w)$)에 더 큰 가중치로 효용을 얻는다. 

아무 집단에도 가입하지 않을 때의 효용은 $\underline{u} = 0$이다.

### 결과 1. 지위 추구는 집단 분리(Sorting)를 가로막는다

L유형은 집단 $L$($q_L=1$, 가격 $p_L$)에, H유형은 집단 $H$($q_H=2$, 가격 $p_H$)에 따로 모으는 분리 균형이 가능한지 확인해 보자.

- **H유형이 집단 $L$로 내려가지 않을 조건:** 집단 $H$에 남을 때의 효용 $4 - 3\alpha - p_H$가 집단 $L$에서 1등($r=1$)을 할 때의 효용 $2 - p_L$ 이상이어야 한다. 즉, $p_H - p_L \le 2 - 3\alpha$다.
- **L유형이 집단 $H$로 올라오지 않을 조건:** 집단 $L$에 남을 때의 효용 $1 - 0.5\alpha - p_L$이 집단 $H$에서 꼴찌($r=0$)를 할 때의 효용 $2 - 2\alpha - p_H$ 이상이어야 한다. 즉, $p_H - p_L \ge 1 - 1.5\alpha$다.

두 조건을 동시에 만족하는 가격 차이($p_H - p_L$)가 존재하려면 $1 - 1.5\alpha \le 2 - 3\alpha$, 즉 **$\alpha \le 2/3$**여야 한다.

지위 추구가 없다면($\alpha=0$) 가입이 차이만 적절히 두면 두 그룹의 분리가 가능하다; 가령 $p_H=1.5$, $p_L=1$정도면 위 두 조건이 다 만족된다. 하지만 지위 추구가 강한, 가령 $\alpha = 0.8$이 되면 조건을 만족하는 가입비 가격이 존재하지 않는다. H유형이 1등 지위를 노리고 집단 $L$로 내려가는 것을 막으려면 $p_H$를 $p_L$보다 낮춰야 하는데, 그러면 L유형이 집단 $H$로 올라오려 하기 때문이다. 논문은 이 직관을 일반화해, 지위 추구가 존재하면 균형에서 형성 가능한 집단의 수에 상한이 생기며, $\alpha$가 일정 수준을 넘으면 하나의 통합 집단만 제공될 수 있음을 보인다.

### 결과 2. 질과 지위의 상호작용이 '사회적 배제'를 낳는다

이제 지위 추구가 강한 $\alpha = 0.8$ 상황만 집중해서 보자. 두 집단으로 나누는 분리 균형은 불가능하다. 가입비 수입을 포함한 순효용의 합을 극대화하는 사회계획자에게는 집단을 통합하거나, L유형을 배제하거나 하는 두 가지의 선택지만 남는다.

1. **통합 집단 (H, L 모두 가입, $q = 1$):** 하위 20%인 L유형의 평균 순위는 $0.1$, 상위 80%인 H유형의 평균 순위는 $0.6$이다. 총후생은 $10 \times 1 \cdot (0.2 \cdot 1 + 0.8 \cdot 0.1) + 40 \times 2 \cdot (0.2 \cdot 1 + 0.8 \cdot 0.6) = 2.8 + 54.4 = \mathbf{57.2}$다.
2. **사회적 배제 (H만 가입, $q = 2$, L유형은 배제):** 가격을 $p_H = 1$로 설정하면 H유형은 가입($1.6 - 1 > 0$)하고, L유형은 가입을 포기($0.4 - 1 < 0$)한다. 총후생은 $10 \times 0 + 40 \times 2 \cdot (0.2 \cdot 2 + 0.8 \cdot 0.5) = \mathbf{64.0}$이다.

L유형만을 위한 별도 집단까지 만들 수 있다면 총후생은 first-best인 $70.0$까지 올라가지만, 결과 1 때문에 분리가 불가능하고, 다 같이 섞자니 H유형이 겪는 집단의 질 하락($q: 2 \to 1$) 손실이 크다. 결국 사회계획자는 차선(second-best)책으로 가격을 높여 L유형을 시장에서 배제하는 선택을 하는 것이다.

사회적 배제는 quality concern과 positional concern이 *동시에* 작동할 때만 발생한다. quality만 신경 쓰면($\alpha=0$) 분리가 가능해 배제가 없고, 지위만 신경 쓰면($\alpha=1$) quality 하락을 신경쓸 필요가 없으므로 통합이 항상 유리하다는 점을 상기해 보자.

거기에 더해서 논문은 사회계획자가 독점기업보다 더 많은 사람을 배제할 수도 있음을 보였다. 독점기업은 경계 유형의 지불의사만 고려하지만, 사회계획자는 L유형 편입에 따른 quality 하락을 모든 구성원에 걸쳐 합산하기 때문이다.

(논문 후반부는 두 가지 확장 논의를 덧붙였는데, 거기까진 잘 안읽었음.)

### 내 생각

도시경제학 실증 문헌에서 자주 지적되는 티부 모형(Tiebout sorting)의 퍼즐 중 하나는, 현실의 지역사회들이 (지역 내부는 동질적이고, 지역 간에는 차이가 많이 나는, spatial sorting이 일어날 거라는) 이론 예측보다 내부적으로 이질적이고 지역 간에는 비슷하다는 점이다. 이 논문은 그 원인이 지위 추구에 따른 분리 제약일 수 있다고 주장한다.

Bob Frank의 Positional concern 논의를 집단 형성과 시장 구조의 제약 조건으로 연결한 점이 좋았다. 한편으로는, 용 꼬리가 되느냐 닭 머리가 되느냐를 한참 고민했을 때 조금만 더 깊이있게 고민했다면 비슷한 생각에 닿을 수도 있었을 것 같다는 스스로에 대한 아쉬운과 자책도 들었다.
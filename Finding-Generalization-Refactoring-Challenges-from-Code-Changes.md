Welcome to the DesignEvolution wiki!

## Goal
코드 변경을 분석하여 리팩터링이 필요한 상속 관계를 찾음

## Motivation
#### Generalization Refactoring
Generalization 리팩토링은 클래스를 나누어 재사용될 수 있는 일반성을 가진 코드의 부모 클래스를 정의한다. 이를 통해, 프로그램의 재사용성, 확장성, 유연성을 위한 구조를 만든다. 하지만, 이러한 리팩토링이 적용되는 시점에는 이 후 개발 상에서 당시의 의도대로 효과를 보이는 지 알 수 없다.

과거 도입한 리팩터링의 설계 결정 유효성은 지속적으로 점검할 필요가 있고, 특히 Generalization 리팩터링은 더욱 그러하다. 일반화 변환에 의한 인터페이스 구조는 개발자 간 공통 지식으로 살아있지 않으면, 프로그램을 수정하거나 이해하기 어렵게 만들기 때문이다. 

본 논문에서는, 인터페이스 구조가 도입 당시에 기대했던, 변경 및 확장의 독립성 즉, 변경에 닫혀있고 확장에 열려 있는 구조인지를 코드 변경 관점에서 살펴본다. 기대에 부응하지 못하는 구조, 즉, 인터페이스 클래스와 구현 클래스가 매번 같이 변경되거나 클래스 확장 시 인터페이스 클래스가 변경되는 구조를 찾는 방법을 제시한다. 추가로, 이러한 구조를 개선하는 방법에 대해서도 논의한다.

소프트웨어 구조가 변경에 대해 Resilent하기 위해서는, 현 설계 구조 자체의 문제를 파악/해결 하는 것이 중요하며, 더우기, 이전 변경 이력에 기반한 설계 구조의 유효성을 검사하고 개선하는 것이 중요하다. 전자는 현재 싯점의 설계 스냅샷에 대한 Bad Smells, Design Metrics 연구이며, 후자는 소프트웨어 변경 이력에 기반한 설계 결정 유효성에 대한 연구이다.

#### Change Log 분석
Commits는 시간 순서에 따라 배치되며, Commit은 공통으로 변경되는 파일을 가진다. 각 파일의 변경은 Addition, Modification, Deletion, Rename으로 분류할 수 있고, 각 파일의 변경량은 추가/삭제된 라인 수로 계산된다.
//분류는 가능하지만, 그것을 정확히 detection 하는 것은 생각보다 쉽지 않습니다. 특히 Rename의 경우는 자동화해서 확신하기가 어려운 문제인 듯 합니다. 구체적으로 이 정보로 어떻게 접근할지(approach)를 고민해야할 것 같습니다.


#### OCP, Open/Closed Principle
http://en.wikipedia.org/wiki/Open/closed_principle

"software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification"

- OCP is essentially equivalent to the Protected Variation pattern: Identify points of predicted variation and create a stable interface around them. Alistair Cockburn did not know of OCP when he first wrote about PV (see “Prioritizing Forces in Software Design,” Patterns Languages of Program Design, vol. 2, Addison-Wesley, 1996).
- OCP is what David Parnas really meant by information hiding (see “On the Criteria to Be Used in Decomposing Systems into Modules” Comm. ACM, vol. 12, no. 2, Dec. 1972)

#### 설계 결정을 통해 OCP 혹은 Protected Variations, Information Hiding에서의 원칙이 만족되려면,
Parnas는 설계를 할 때 변경되지 않을 부분을 인터페이스로 하고, 현재 구현이 어렵거나 향 후 변경이 많은 부분을 감추어야 한다고 주장했음
- Interface 클래스는 Stable해야 함
- Implementation 클래스의 변경은 독립적이어야 함
- 새로운 Implementation 클래스의 추가는 독립적이어야 함

Novice developers tend toward brittle designs, and intermediates tend toward overly fancy and flexible generalized ones (in ways that never get used). Experts choose with insight-perhaps choosing a simple and brittle design whose cost of change is balanced against its likelihood. The journey is analogous to the well-known stanza from the Diamond Sutra:

> Before practicing Zen, mountains were mountains and rivers were rivers.
> While practicing Zen, mountains are no longer mountains and rivers are no longer rivers.
> After realization, mountains are mountains and rivers are rivers again.

#### 어떻게 확인할 것인가?
###### 설계 정보의 추출 (r1 revision에서)
- git clone r1 & Parsing sources

###### 이 후 변경 로그를 검사 (r1 이 후 현재 r2 revision까지의 파일 변경정보를 추출)
- git log r2 & git log r1을 각각 실행하고 그 차이를 구함

###### r1의 설계 정보로부터 인터페이스 클래스와 구현 클래스를 분류하고, 각각 변경량을 조사
- 각 클래스의 파일 매핑 테이블을 만들고, 인터페이스/구현 클래스의 변경량을 조사 (Nested class 처리)
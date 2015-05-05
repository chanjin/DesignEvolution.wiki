Welcome to the DesignEvolution wiki!

### Goal
코드 변경을 분석하여 리팩터링이 필요한 상속 관계를 찾음

### Motivation
#### OCP, Open/Closed Principle
http://en.wikipedia.org/wiki/Open/closed_principle

"software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification"

- OCP is essentially equivalent to the Protected Variation pattern: Identify points of predicted variation and create a stable interface around them. Alistair Cockburn did not know of OCP when he first wrote about PV (see “Prioritizing Forces in Software Design,” Patterns Languages of Program Design, vol. 2, Addison-Wesley, 1996).
- OCP is what David Parnas really meant by information hiding (see “On the Criteria to Be Used in Decomposing Systems into Modules” Comm. ACM, vol. 12, no. 2, Dec. 1972)

#### Interface 클래스는 Stable해야 함

#### Implementation 클래스의 변경은 독립적이어야 함

#### 새로운 Implementation 클래스의 추가는 독립적이어야 함


Novice developers tend toward brittle designs, and intermediates tend toward overly fancy and flexible generalized ones (in ways that never get used). Experts choose with insight-perhaps choosing a simple and brittle design whose cost of change is balanced against its likelihood. The journey is analogous to the well-known stanza from the Diamond Sutra:

Before practicing Zen, mountains were mountains and rivers were rivers.

While practicing Zen, mountains are no longer mountains and rivers are no longer rivers.

After realization, mountains are mountains and rivers are rivers again.
2021-03-13 JK

# 들어가면서

Database design 에서 Auto increment ID 와 UUID 가운데, 어느 것을 Primary key 로 사용하는 것이 좋은가라는 질문이 있다. FAQ 라고 할만한, 자주 접하게 되고 고민하게 되고, 여러 사람이 겪는 문제인데, 다루기 어려운 문제이다. 소프트웨어 디자인 문제가 보통 그러한데, 명쾌하게 무엇이 더 우월한지 구분하기 어렵고, 사실 Pros, Cons 의 각 항목도 실제 경험하고 깊이 있게 고민하지 못하면, 평가하기 어렵고 남이 무슨 말을 하고 싶은 것인지 이해하기 어렵다.

그래도, 알아두어야 할 문제이니, 몇글자 적어 본다.

# Natural Key vs Surrogate Key

이 두 가지 Key 가 각각 무엇인지에 대해서부터 이해하고 가면 좋겠다. 구글에서 검색하고 레퍼런스 찾아보면, 반복해서 사람들이 질문하고 있고, 답을 정리하고 있는데, 이 부분은 보통 사람들이 답하는 내용이 마음에 들지 않는다. 오해하고 헷갈리기 쉬운, 또는 잘못된 설명이라고 본다.

http://www.agiledata.org/essays/keys.html
> * Natural key. A key that is formed of attributes that already exist in the real world. For example, U.S. citizens are issued a Social Security Number (SSN) that is unique to them (this isn't guaranteed to be true, but it's pretty darn close in practice). SSN could be used as a natural key, assuming privacy laws allow it, for a Person entity (assuming the scope of your organization is limited to the U.S.).
> * Surrogate key. A key with no business meaning.

위와 같은 설명이 많다.

나는 다르게 답한다. **누가 만들어서 나한테 알려준 것이라면 natural key, 내가 새로 만들었으면 surrogate key.** 핵심적 구분은 나와 너 또는 내부와 외부의 구분이다.

비즈니스 의미가 있냐 없냐, 이런 것이 중요하지 않다. 이런 불필요한 개념을 도입해서 설명하기 때문에, 좀 더 본질적인 문제를 놓치게 된다. 비즈니스 의미가 있다는 것은 남들이 이미 쓰고 있다는 것의 다른 표현일 뿐이다.

시스템의 내부와 외부를 구분하는 것은 간단하지 않다. 보통 대부분 소프트웨어 시스템은 잘못된 부분을 갖고 있고, 경계가 불명확하거나 혼동이 있기도 하다. 몇가지 기준이 있긴 하지만,

- 소프트웨어 생명 주기를 같이 하는 덩어리
- 하나의 개발팀의 범위와 그 개발팀이 담당하는 시스템의 범위
- Git repository 의 단위

등을 생각할 수 있는데, 적당한 것은 Software Development Life Cycle 을 같이 하느냐 여부라고 본다. Development, Test, QA, Deployment, Rollback 의 주기를 같이 따라가느냐이다. 소프트웨어 엔지니어링팀의 조직, 개발팀의 범위도 중요하다. 

개발언어, 프레임워크 구분 같은 건 중요하지 않다. 예를 들어 Java Spring 애플리케이션과 React application 이 한번에 패키징되어 배포된다면 또는 패키징은 별도이더라도, 빌드/QA/배포/롤백 주기가 동기화되어 있다면, 하나의 시스템인 것으로 간주하면 된다.

이렇게 natural key, surrogate key 의 개념을 달리 설명하는 이유는, 결국 모든 key 생성은 처음 시작에서 surrogate key 생성 문제로 환원된다는 것을 설명하기 위해서이다. 어느 시스템은 Key를 새로 만들기 마련이고, 그것을 다른 시스템에 전파하게 된다. 넘겨 받은 쪽에서는 그것을 natural key 로 간주하면 되고, 처음 만드는 쪽에서는 surrogate key 를 어떻게 잘 만들 것인지를 고민하는 것과 동일한 문제가 된다.

key 내부에 code system 을 embed 하였냐 여부는 natural vs surrogate key 구분과 무관한 다른 주제이다. 예를 들어 한국의 주민등록번호는 앞부분 6글자가 생년월일이고, 뒷부분 첫글자가 성별/내국인/외국인 구분 등 의미를 갖는다. 그러나, 이런 code system 을 갖고 있는지 여부는, natural vs surrogate key 구분과 무관하다. surrogate key 를 생성할 때, 편의를 위해 code system 을 적용하는 것이 장점이 있으면, 도입하면 된다. 나중에 이러한 예시를 설명하겠다.



----

Auto incremental number 와 UUID 는 Key 를 생성하는 방법 중 하나이다.


https://stackoverflow.com/questions/4642695/how-to-choose-between-uuids-autoincrement-sequence-keys-and-sequence-tables-for


https://mareks-082.medium.com/auto-increment-keys-vs-uuid-a74d81f7476a

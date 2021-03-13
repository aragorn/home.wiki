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

# Auto increment id vs UUID

구글 검색하면, 많은 글이 나온다. 첫페이지의 글 가운데 몇개 링크한다.

## 그래서 UUID 가 더 낫다.

https://tomharrisonjr.com/uuid-or-guid-as-primary-keys-be-careful-7b2aa3dcb439

## Auto increment id 가 더 낫다.

https://stackoverflow.com/questions/4642695/how-to-choose-between-uuids-autoincrement-sequence-keys-and-sequence-tables-for

https://mareks-082.medium.com/auto-increment-keys-vs-uuid-a74d81f7476a

## JK 너는?

결론부터 이야기하면, 나는 auto increment id 이다.

# UUID의 장점과 단점이 무엇인가?

일단 UUID가 무엇인지부터 알아야 하겠다. 아주 간단히 말해, 128 bit 막수이다. https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random) 

잘 알려진 https://en.wikipedia.org/wiki/Birthday_problem 을 풀어보면, 128 bit UUID 가 동일한 값이 나올 확률은 없고, 보통 경우에는 충돌하지 않는다고 보면 된다. 일부러 random seed 를 동일하게 맞추지 않는다면. 막수라는 것은 중요한 특징이고, 장점이 되기도 하지만, 단점이 되기도 한다.

추측할 수 없다는 것, 그래서 외부에서 존재하는 id 아무거나 하나라도 찍어 맞을 수가 없다는 것을 손에 꼽는 사람들이 있다. 이런 특성이 있다는 건 당연한 것인데, 그것이 security 관점에서 장점이 된다는 것은, "별로..?"라고 본다. Security 를 여기에 의존하면 안 된다. User ID 추측하는 것은 어차피 다른 식으로 수집해서 찍어 맞출 수도 있다.

나의 관점에서 UUID의 장점은, 분산 시스템이 적합하다는 것이다. 중앙 집중된 Online Key Generator 가 아니라는 것이다. UUID는 Globally unique key 를 만들어내기 때문에,

- 여러 마이크로서비스 또는 따로 떨어져서 작동하는 instance 가 각각 key 를 생성할 수 있다. Single Point of Failure 가 사라진다. 성능/대역폭의 병목을 없애기 좋다.
- 각각 만들어지고 저장된 데이터를 하나로 병합하더라도, key 충돌이 없다. 미국 서부의 시스템이 생성한 key, 미국 동부 시스템이 생성한 key, 서울에서 생성한 key, 일본에서 생성한 key, 각각을 모두 병합해서 BigQuery 에 데이터를 모으더라도, 충돌이 없다.

단점은 너무 길다는 것이다. 소규모 시스템에서는 이 단점이 다른 장점을 모두 가린다고 본다. 이것이 거의 유일한 분명한 이유이다.

- 사람이 인지하고, 부르고, 복붙하고, 다루기 어렵다. 로그에 찍으면 읽을 수 없다. Hexdigit 6글자도 읽기 어려워하는데, 32글자 못 읽고 못 외운다. 화면에 출력할 땐 보통 - 포함하여 36글자이다.
- 로봇의 터치스크린에 출력하면 어쩌려고? 화면 폭 내에 출력이 가능한가? 보여준다고 해서, 전화통화하면서 읽어줄 수 있나?

예) 카카오톡의 카카오 계정 ID 가 있는데, 64bit integer 를 사용하고, hexadigit 도 아닌 decimal 10진수로 화면에 출력해 준다. 고객지원 받으려고 하면, 이 카카오 계정 ID 를 읽어줘야 할 수 있다. 또는 내부 개발자가 디버깅할 때, 이 8 byte integer 를 API의 주요 파라미터로 쓰기 때문에, 이걸 읽고 전달해야 한다. 매우 곤란하다.

JavaScript 에서 별 생각없이 이 ID 를 number 로 다루면, precision 문제 때문에, 뒷부분 자리수 대여섯개가 조용히 날아간다. 버그 있는 줄 모르고, 한참 진행하다 뒤늦게 실수 발견하고 삽질을 하게 된다.

또다른 단점으로 성능에 불리하다. 너무 길다는 것, random value 라는 것. 두 가지 모두 치명적이다. 소규모에서는 성능에 별 이슈가 없지만, large system 에서 UUID 를 key index 로 사용하는 건, 페널티가 너무 크다. 그래서 효율을 위해 다시 incremental number 의 surrogate key 를 내부에 만들어 사용하게 된다.

JK 너라면, 언제 UUID 를 쓸 것이니?

- multi-region 에서 독립적으로 작동하는 마이크로 서비스를 start-up 입장에서, 대충 빨리 만들어야 할 때.
- key system design 이슈에 대해 논의하고 학습할 시간이 없을 때.

# Auto increment id의 장점과 단점이 무엇인가?

UUID를 살펴보고 나니, auto increment id 의 장단점을 꼽기 쉬워졌다.

첫번째 장점. 짧다. 짧은 key 가운데 구현이 제일 쉬운 방법이다. 더 짧은 key 를 만들기 어렵다. 꽉 채워 사용한 auto increment id 보다 더 짧은 key 를 만드는 것은 불가능하다.

두번째 장점. Sequential 하기 때문에, range 로 set 을 표현하는데 유리하다. 보통 다루게 되는 resource의 subset 이 어느 id 부터 어느 id 사이, 이런 range 로 표현 가능해진다.

예) 공장에서 불량이 생기면, 대부분 sequential number range 를 지정해서 recall 하면 된다.

세번째 장점. time locality 가 있어서, 보통 시간순 정렬 목록을 만들 때, 저절로 cache hit ratio 가 올라간다.

몇가지 단점이 있다. 

첫번째. Key generator 가 online 으로 작동해야 한다. 네트워크 장애가 나면 모두 멈춘다는 의미이다. Single Point of Failure 가 된다. 이것은 치명적 단점 중 하나이다. 소규모 온라인 시스템에선 보통 상관이 없지만. 그런데, multi-region 이거나, offline system 과 뭔가를 하려고 하면 치명적이게 된다.

두번째. 또는 RDBMS 의 incremental id 를 쓰면, 데이터를 넣어보아야 key 를 알 수 있게 된다. 

DB table 에 데이터를 넣어보아야 key 를 알 수 있다는 것은, 애플리케이션에서 auto increment id 를 직접 생성하는 것으로 해결할 수도 있다. 고성능의 Key generator 가 필요한 경우, mysql 등 DBMS가 제공하는 auto increment id 가 아닌, application 에서 직접 생성한 key 를 사용하면서, bulk/batch processing 하는 기술을 적용할 수 있다. 또는 redis 같은 cache storage 에서 id 를 생성하는 방법도 좋다.

세번째. 대용량 분산 시스템을 만드는데 병목이 되어 버린다. 수십대 노드 수준에서, 고속으로 작동하고 싶은데, Key generator 를 auto incremental number 로 적용한 경우, 병목이 되어 버린다. 수백대 이상 노드로 늘이지도 못한다. 보통 이런 경우는, 평상시에 대량의 데이터가 유입되고 있기에, 약간의 성능 degradation 이 발생해도, Key generator 시스템의 부하가 크고, 전체 시스템이 먹통이 되곤 한다. Spinlock 기반의 고성능 key generator 를 구현하느냐 마느냐, redis key 생성기가 충분히 빠르냐 아니냐, 성능 테스트는 어떻게 할 것이며, 어느 정도의 High availability 를 보장할 것이냐, 그 팀에서 장애를 내면 누가 어떻게 책임질 것이냐 등 이슈가 불거진다.

# UUID 와 Increment id 가 각각의 장단점이 있는데, 대안이 있는지? 해결책이 있는지?

자, 이제 진짜 본 주제로 들어가자. 어려운 시스템 디자인 문제이다.

## 첫번째 해결책. Natural key 를 쓰는 것이다. 

Surrogate key 는 여러가지 장점이 있지만, 단점도 많다. 시스템 디자인을 할 때, 일단 별 생각없이 incremental id 를 내부에 만들어내는 것은 기본으로 하고 본다. 그래야 보통 시스템이 효율적으로 작동하게 디자인, 구현할 수 있다. 그런데 이 id 를 외부와 데이터 교환할 때 사용하는 것에는 매우 신중해야 하고, 보통 잘 모르겠으면, 안 해야 한다. UUID 이든, Increment ID 이든, Surrogate key 를 외부에 유통시키는 것에 매우 신중해야 한다.

Surrogate key 로서, UUID 를 쓰지 말아야 하는 이유 중 하나와 연결된다. 외부에 유통시키지 않을텐데, Global unique id 라는 장점이 무어에 필요하다는 것인가? 내부에서만 쓰겠다면, Compact 한 Sequential number 가 훨씬 좋다.

Natural Key 를 그냥 쓰는 것이 매우 좋은 대안이다.

만일 아직 Natural Key 가 없다면, 이것은 남에게 그 일을 떠넘기는 것을 전제로 한다. 하하하.

## 두번째 방법. Natural key 의 hash value 를 사용한다.

Natural Key 가 너무 길거나, 가변길이여서 다루기 힘든 경우가 있다. 대표적으로 url 의 경우, natural key 가 길고 가변길이이다. 이것에 대해, SHA1, MD5, murmur 등 hash function 을 적용하고, 그 hash value 를 natural key 인 것인양, 또는 candidate key 인 것인양 사용하면 된다. human readable representation 으로는 url safe base64 를 사용한다.

길이는 Birthday problem 을 풀어보면 답이 나온다. 저장공간을 아껴쓰고 싶다면, hash value 의 일부를 8 bytes ~ 12 bytes 정도로 끊어서 사용할 수 있다. 8 bytes 사용하는 경우, 대략 2의 32승 정도, 4G, 40억 정도의 데이터를 다루는데 문제가 없다. 12 bytes 사용한다면, 40억 x 6만 = 240억 정도의 데이터를 다룰 수 있다. 이 정도 선에서 충돌이 없을 것으로 추정할 수 있다. 8 bytes 의 hash value 는 base64 로 표현하면 12글자, 12 bytes 의 hash value 는 base64 로 표현하면 16글자가 된다.

첫글자에 구분자를 적절히 정의해 줄 수 있다. File 유형 구분하는 magic number 4~8 bytes 처럼, ID의 앞부분 몇비트에 따라, user_id, message_id, device_id 등 주요 resource 유형을 구분하는 체계를 embed 할 수 있다. 리소스 유형 구분자를 도입하는 것은, hash value 의 key 이든 auto increment key 이든, 생성 방식과 무관하게 유용하게 편리하다.

실제로 카카오, 네이버 등이 이런 디자인 체계를 갖고 있다. 고민해 보면, 결국 이 체계를 선택하게 된다. 세부 디테일에서 몇 바이트 쓸 것이냐, hash function 무엇을 쓸 것이냐, url 에서 http/https 떼어낸 것을 쓸 것이냐 붙이고 쓸 것이냐 등 이슈가 있긴 하지만.

## 

----

Auto incremental number 와 UUID 는 Key 를 생성하는 방법 중 하나이다.

https://stackoverflow.com/questions/4642695/how-to-choose-between-uuids-autoincrement-sequence-keys-and-sequence-tables-for

https://tomharrisonjr.com/uuid-or-guid-as-primary-keys-be-careful-7b2aa3dcb439

https://mareks-082.medium.com/auto-increment-keys-vs-uuid-a74d81f7476a

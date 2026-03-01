# 프로젝트 설명

# 디렉토리 구조

# 코드 아키텍쳐

이 문서는 프로젝트의 전체적인 코드 구조와 설계 원칙을 설명합니다.


## 왜 이 구조를 선택했는가

처음에 프로젝트를 기획할때, 아직 사용해보지 못한 기술들을 적용하는 것이 1순위였기 때문에 

MSA와 도메인 주도 개발에 헥사고날 아키텍쳐를 더하여 공부하고자 하는 목적으로 선택했습니다.

## 헥사고날 아키텍처란

### 기본 정의

헥사고날 아키텍처(Hexagonal Architecture)는 Alistair Cockburn이 제안한 아키텍처 패턴으로, **Ports and Adapters Architecture**라고도 불립니다. 핵심 아이디어는 애플리케이션의 비즈니스 로직(도메인)을 외부 시스템과 완전히 분리하는 것입니다.

육각형(헥사곤) 모양은 특별한 의미가 있는 게 아니라, 도메인을 중심에 두고 여러 방향에서 외부 시스템이 연결될 수 있다는 것을 시각적으로 표현한 것입니다.

<img width="466" height="300" alt="image" src="https://github.com/user-attachments/assets/3e4b0a35-4d0b-4bc6-bd82-522153373935" />

### 왜 쓰는가

전통적인 레이어드 아키텍처(Controller → Service → Repository)는 구조가 단순하지만 한 가지 문제가 있습니다. Service가 Repository를 직접 참조하면 **도메인 로직이 인프라(JPA, Kafka 등)를 알게 됩니다.** 이렇게 되면 DB를 바꾸거나 메시지 브로커를 교체할 때 도메인 코드도 함께 수정해야 하고, 도메인만 순수하게 단위 테스트하기도 어려워집니다.

헥사고날 아키텍처는 이 문제를 **Port 인터페이스**로 해결합니다. 도메인은 구체적인 구현체가 아니라 인터페이스(Port)만 알고, 실제 구현(Adapter)은 바깥 레이어에서 주입됩니다. 덕분에 도메인은 인프라가 무엇인지 전혀 모르는 상태를 유지할 수 있습니다.

### Port와 Adapter

**Port**는 도메인이 외부와 소통하는 인터페이스입니다. 두 종류가 있습니다.

Input Port(Driving Port)는 외부에서 도메인을 호출할 때 사용하는 인터페이스입니다. UseCase 인터페이스가 대표적입니다. Controller가 이 Port를 통해 도메인을 호출합니다.

Output Port(Driven Port)는 도메인이 외부를 호출할 때 사용하는 인터페이스입니다. Repository 인터페이스가 대표적입니다. 도메인이 이 Port를 통해 DB 접근을 요청하면, 실제 구현은 바깥 레이어가 담당합니다.

**Adapter**는 Port를 구현하는 실제 코드입니다. JPA로 DB를 조회하는 `ReadUserJpaAdapter`, Kafka로 메시지를 발행하는 Producer 등이 Adapter에 해당합니다.

### 의존성 역전이 일어나는 지점

<img width="551" height="183" alt="image" src="https://github.com/user-attachments/assets/3bd34740-c08d-484d-bfaa-15a2012d1a2a" />

Service는 Repository 구현체가 아니라 Port 인터페이스를 바라봅니다. 구현체는 Spring이 런타임에 주입해주기 때문에, 도메인은 JPA가 뭔지, MariaDB인지 H2인지 전혀 알 필요가 없습니다.

---

## 레이어 구조 개요

총 5개의 레이어로 구성됩니다. 의존 방향은 항상 아래에서 위로만 흐릅니다.

- application : 실행 진입점, Port/Adapter 정의, Service 로직
- infra : 외부 시스템 연동 구현체 (Kafka Producer, 스케줄러)
- persistence :  DB 접근 구현체 (JPA Entity, Spring Data Repository)
- domain : 순수 도메인 객체  (POJO, 프레임워크 의존 없음)
- common : 전 레이어 공통 기반

각 도메인(item, order, payment, delivery, user, outbox)은 이 레이어를 수직으로 관통합니다.

ex) item → persist-item → app-item

---

## 모듈 의존관계 다이어그램

<img width="956" height="406" alt="image" src="https://github.com/user-attachments/assets/a9b40be8-1d11-4584-bcc3-0b8b15a1f542" />

> 화살표 방향 `A → B` 는 B가 A를 의존한다는 의미입니다.
> 

### **item-web이 별도 모듈로 분리된 이유**

- `item` 모듈은 상품 그 자체를 구성하는 순수한 도메인 객체만 담습니다.
- 반면 `item-web`은 상품과 연관은 있지만 상품 자체는 아닌 객체들을 담습니다.
- `item` 모듈이 상품 구성의 순수한 경계를 지키도록, 상품 외적인 연관 객체들을 `item-web`으로 격리했습니다.
- `item-web`은 `item`과 `common` 양쪽을 참조하는 **item의 확장 도메인 모듈**로, `persist-item`과 `app-item` 모두 이 모듈을 참조합니다.

### **infra-outbox가 별도로 분리된 이유**

app-layer의 모듈들이 Outbox 이벤트를 발행해야 하는 경우가 있기 때문에 전부 필요한데 이를 공통화할 모듈이 필요했고. 같은 app-layer에 두기에는 비즈니스 관심사가 아니므로 한단계 아래의 layer인 infra-layer로 분리

추가로 하나의 infra 모듈이 아닌  domain과 persist layer도 참조하도록 분리한 이유는 헥사고날 아키텍쳐를 지키기 위해서 분리했습니다.

### common 모듈의 JPA 의존성에 대해

common 모듈에는 `BaseEntity`, `BaseUuidEntity`, `BaseAutoincrementIdEntity` 같은 공통 엔티티 기반 클래스들이 정의되어 있어서 JPA 의존성이 존재합니다. domain 모듈도 common을 참조하기 때문에, 엄밀하게는 domain이 JPA를 classpath에서 인식하게 됩니다.

이를 완전히 막으려면 common을 `common-core`와 `common-jpa`로 분리해 domain은 `common-core`만 참조하게 할 수 있습니다. 하지만 모듈 수 증가로 인한 복잡도 대비 실익이 크지 않다고 판단해 **의도적으로 감안한 트레이드오프**입니다. 대신 domain 객체는 common의 JPA를 실제로 사용하지 않는 것을 원칙으로 유지합니다.

---
<html>
<body>
<!--StartFragment--><h2>모듈별 책임 정의</h2>
<h3>Domain 레이어</h3>

모듈 | 책임
-- | --
common | 전 레이어 공통 기반 (BaseEntity, 공통 예외, 유틸리티, 공통 인터페이스)
item | 상품 순수 도메인 객체
item-web | 상품 도메인과 결합되어 웹에 보여질 객체들
order | 주문 순수 도메인 객체
payment | 결제 순수 도메인 객체
delivery | 배송 순수 도메인 객체
user | 사용자 순수 도메인 객체
outbox | Outbox 이벤트 순수 도메인 객체

<h3>Persist 레이어</h3>

모듈 | 책임
-- | --
persist-item | JPA Entity, Spring Data Repository
persist-order | JPA Entity, Spring Data Repository
persist-payment | JPA Entity, Spring Data Repository
persist-delivery | JPA Entity, Spring Data Repository
persist-user | JPA Entity, Spring Data Repository
persist-outbox | JPA Entity, Spring Data Repository

<h3>Infra 레이어</h3>

모듈 | 책임
-- | --
infra-outbox | Kafka 메시지 발행 구현체, outbox polling scheduler
logging | 분산 추적(Micrometer/Brave), Logstash 연동 공통 설정


<h3>Application 레이어</h3>

모듈 | 책임
-- | --
app-item | Port/Adapter 정의, 상품 Service, 트랜잭션 경계, Redis 분산락
app-order | Port/Adapter 정의, 주문 Service, 트랜잭션 경계
app-payment | Port/Adapter 정의, 결제 Service, 트랜잭션 경계
app-delivery | Port/Adapter 정의, 배송 Service, 트랜잭션 경계
app-user | Port/Adapter 정의, 사용자 Service, Spring Security



<hr>
<h2>의존성 규칙</h2>
<p>레이어 간 의존 방향은 항상 <strong>상위 레이어 → 하위 레이어</strong> 방향으로만 허용됩니다.</p>
<p><strong>허용되는 의존</strong></p>
<ul>
<li>application은 infra, persistence, domain을 참조할 수 있습니다.</li>
<li>infra는 persistence, domain을 참조할 수 있습니다.</li>
<li>persistence는 domain만 참조할 수 있습니다.</li>
<li>모든 레이어는 common을 참조할 수 있습니다.</li>
</ul>
<p><strong>금지되는 의존</strong></p>
<ul>
<li>domain은 persistence, infra, application을 알면 안 됩니다.</li>
<li>persistence는 infra, application을 알면 안 됩니다.</li>
<li>application 모듈끼리 서로 참조하면 안 됩니다.</li>
<li>infra 모듈이 application을 참조하면 안 됩니다.</li>
</ul>
<p><strong>이 규칙이 중요한 이유</strong></p>
<p>domain이 JPA나 Kafka를 모르기 때문에, 인프라를 교체하거나 테스트 환경을 구성할 때 도메인 코드를 건드릴 필요가 없습니다. app끼리 참조를 금지하는 이유는, 한 app이 다른 app의 내부 구현에 의존하면 변경의 여파가 예측 불가능하게 퍼지기 때문입니다.</p>
<!-- notionvc: 0a01e90d-1fdc-4e71-aaa4-1e9a91a55b41 --><!--EndFragment-->
</body>
</html>

## 인프라 아키텍쳐

## ERD

## 도입기

## 이슈 해결기
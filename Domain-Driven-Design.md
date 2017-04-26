# 1. 도메인 모델 시작

## 도메인
* 소프트웨어로 해결하고자하는 문제 영역 ->  도메인(domain)
* 한 도메인은 다시 하위 도메인으로 나눔.
* 한 하위 도메인은 다른 하위 도메인과 연동하여 완전한 기능을 제공함.
* 특정 도메인을 위한 소프트웨어라고 해서 도메인이 제공해야 할 모든 기능을 구현하는 것은 아님.
* 도메인마다 고정된 하위 도메인이 존재하는 것은 아님.

## 도메인 모델
* 특정 도메인을 개념적으로 표현한 것. 
* 도메인 모델을 사용하면 여러 관계자들이 동일한 모습으로 도메인을 이해하고 도메인 지식을 공유하는 데 도움이 됨.
* 도메인 자체를 이해하기 위한 개념 모델.
* 개념 모델을 이용해서 바로 코드를 작성할 수 있는 것은 아니기에 구현 기술에 맞는 구현 모델이 따로 필요함.
* 개념 모델과 구현 모델은 서로 다른 것이지만 구현 모델이 개념 모델을 최대한 따르도록 할 수는 있음.
* 개념 모델 
    + 순수하게 문제를 분석한 결과물.
    + 데이터베이스, 트랜잭션 처리, 성능, 구현 기술과 같은 것들을 고려하지 있지 않기 때문에 실제 코드를 작성할 때 개념 모델을 그대로 사용할 수 없음.
    + 프로젝트 초기에 완벽한 도메인 모델을 만들더라도 결국 도메인에 대한 새로운 지식이 쌓이면서 모델을 보완하거나 수정하는 일이 발생함.
    + 처음부터 완벽한 개념 모델을 만들기보다는 전반적인 개요를 알 수 있는 수준으로 개념 모델을 작성해야 함.
    + 프로젝트 초기에는 개요 수준의 개념 모델로 도메인에 대한 전체 윤곽을 이해하는 데 집중하고, 구현하는 과정에서 개념 모델을 구현 모델로 점진적으로 발전시켜 나가야 함.

## 도메인 모델 패턴
* 아키텍쳐 구성
    - 사용자인터페이스(UI) 또는 표현(Presentation) : 사용자의 요청을 처리하고 사용자에게 정보를 보여줌. 여기서 사용자는 소프트웨어를 사용하는 사람뿐만 아니라 외부 시스템도 사용자가 될 수 있음.
    - 응용(Application) : 사용자가 요청한 기능을 실행한다. 업무 로직을 직접 구현하지 않으며 도메인 계층을 조합해서 기능을 실행함.
    - 도메인 : 시스템이 제공할 도메인 규칙을 규현한다.
    - 인프라스트럭처(Infrastructure) : 데이터베이스나 메시징 시스템과 같은 외부 시스템과의 연동을 처리한다.
* 핵심 규칙을 구현한 코드는 도메인 모델에만 위치하기 때문에 규칙이 바뀌거가 규칙을 확장해야 할 때 다른 코드에 영향을 덜 주고 변경 내역을 모델에 반영할 수 있음.

## 도메인 모델 도출
* 도메인을 모델링할 때 기본이 되는 작업은 모델을 구성하는 핵심 구성요소, 규칙, 기능을 찾는 것.

## 엔티티와 밸류

### 엔티티(entity)
* 식별자를 가짐. 식별자는 엔티티 객체마다 고유해서 각 엔티티는 서로 다른 식별자를 가짐.

### 엔티티의 식별자 생성
* 엔티티의 식별자 생성 시점은 도메인의 특징과 사용하는 기술에 따라 달라짐
* 식별자의 생성 방식
    + 특정 규칙에 따라 생성
    + UUID(Universally Unique IDentifier) 사용
    + 값을 직접 입력
    + 일련번호 사용(시퀸스나 DB의 자동 증가 칼럼 사용)

### 밸류(value) 타입
* 개념적으로 완전한 하나를 표현할 때 사용
* 의미를 명확하게 표현하기 위해 밸류 타입을 사용하는 경우도 있음
* 밸류 타입을 위한 기능을 추가할 수 있음.
* 밸류 객체의 데이터를 변경할 때는 기존 데이터를 변경하기보다는 변경한 데이터를 갖는 새로운 밸류 객체를 생성하는 방식을 선호함.
* 데이터 변경 기능을 제공하지 않는 타입을 불변(immutable)이라고 표현함. 보다 안전한 코드를 작성할 수 있음.
* 엔티티의 타입의 두 객체가 같은지 비교할 때 주로 식별자를 사용한다면 두 밸류 객체가 같은지 비교할 때는 모든 속성이 같은지 비교함.

### 엔티티 식별자와 밸류 타입
* 엔티티 식별자
    + 실제 데이터는 String과 같은 문자열로 구성된 경우가 많음.
    + 단순한 문자열이 아니라 도메인에서 특별한 의미를 지니는 경우가 많음.
    + 식별자를 위한 밸류 타입을 사용해서 의미가 잘 드러나도록 할 수 있음.

### 도메인 모델에 set 메서드 넣지 않기
* set 메서드는 도메인의 핵심 개념이나 의도를 코드에서 사라지게 함.
* 도메인 객체를 생성할 때 완전한 상태가 아닐 수도 있음.
* 도메인 객체가 불완전한 상태로 사용되는 것을 막으려면 생성 시점에 필요한 것을 전달해 주어야 함. 즉, 생성자를 통해 필요한 데이터를 모두 받아야 함.

## 도메인 용어
* 도메인에서 사용하는 용어를 코드에 반영하지 않으면 그 코드는 개발자에게 코드의 의미를 해석해야 하는 부담을 줌.
* 코드의 가독성을 높여서 코드를 분석하고 이해하는 시간을 절약함.



# 2. 아키텍쳐 개요

## 네 개의 영역
* 웹 애플리케이션에서 아키텍쳐를 설계 시 영역 
    + 표현 
        - 스프링 MVC 프레임워크가 표현 영역을 위한 기술에 해당함
        - 사용자는 웹 브라우저를 사용하는 사람일 수도 있고, REST API를 호출하는 외부 시스템일 수도 있음.
        - HTTP 요청을 응용 영역이 필요로 하는 형식으로 변환해서 응용 영역에 전달, 응용 영역의응답을 HTTP 응답으로 변환하여 전송함.
    + 응용
        - 시스템이 사용자게에 제공해야 할 기능을 구현(ex. '주문 등록', '주문 취소', '상품 상세 조회' 등)
        - 기능을 구현하기 위해 도메인 영역의 도메인 모델을 사용함.
        - 로직을 직접 수행하기보다는 도메인 모델에 로직 수행을 위임함.
    + 도메인
        - 도메인 모델을 구현
        - 도메인 모델은 핵심 로직을 구현함.
    + 인프라스트럭처
        - 구현 기술에 대한 것을 다룸
        - RDBMS 연동을 처리하고, 메시징 큐에 메시지를 전송하거나 수신하는 기능을 구현하고, 데이터베이스 연동을 처리함.
        - SMTP를 이용한 메일 발송 기능을 구현하거나 HTTP 클라이언트를 이용해서 REST API를 호출하는 것도 처리함.
        - 논리적인 개념을 표현하기보다는 실제 구현을 다룸
* 도메인 영역, 응용 영역, 표현 영역은 구현 기술을 사용한 코드를 직접 만들지 않음. 인프라스트럭처 영역에서 제공하는 기능을 사용해서 필요한 기능을 개발함.

## 계층 구조 아키텍처
* 네 영역을 구성할 때 많이 사용하는 아키텍처
* 표현 영역과 응용 영역은 도메인 영역을 사용하고, 도메인 영역은 인프라스트럭처 영역을 사용함 -> 계층 구조를 적용하기에 적당해 보임
* 도메인의 복잡도에 따라 응용과 도메인을 분리하기도 하고 한 계층으로 합치기도 함.
* 계층 구조는 특성상 상위 계층에서 하위 계층으로 의존만 존재하고 하위 계층은 상위 계층에 의존하지 않음.
* 구현의 편리함을 위해 계층 구조를 유연하게 적용함.
* 표현, 응용, 도메인 계층이 상세한 구현 기술을 다루는 인프라스트럭처 계층에 종속됨
    + '테스트 어려움'과 '기능 확장의 어려움'이라는 두 가지 문제가 발생함

## DIP(Dependency Inversion Principle, 의존 역전 원칙)
* 고수준 모듈
    + 의미 있는 단일 기능을 제공하는 모듈
    + 기능을 구현할려면 여러 하위 기능이 필요함
* 저수준 모듈
    + 하위 기능을 실제로 구현한 것
* 고수준 모듈이 저수준 모듈을 사용하면 문제가 발생함
* DIP는 문제를 해결하기 위해 저수준 모듈이 고수준 모듈에 의존하도록 바꿈 -> 추상화 인터페이스

### DIP 주의사항
* 단순히 인터페이스와 구현 클래스를 분리하는 정도로 잘못 받아들일 수 있음
* 하위 기능을 추상화한 인터페이스는 고수준 모듈 관점에서 도출함

### DIP와 아키텍처
* 인프라스트럭처 영역은 구현 기술을 다루는 저수준 모듈
* 응용 영역과 도메인 영역은 고수준 모듈
* 인프라스트럭처 영역이 응용 영역과 도메인 영역에 의존(상속)하는 구조가 됨

## 도메인 영역의 주요 구성 요소
* 엔티티(Entity)
    + 고유의 식별자를 갖는 객체로 자신의 라이프사이클을 가짐
    + 주문(Order), 회원(Member), 상품(Product)과 같이 도메인의 고유한 개념을 표현함
    + 도메인 모델의 데이터를 포함하며 해당 데이터와 관련된 기능을 함께 제공함
* 벨류(Value)
    + 고유의 식별자를 갖지 않는 객체로 주로 개념적으로 하나인 도메인 객체의 속성을 표현할 때 사용됨
    + 배송지 주소를 표현하기 위한 주소(Address)나 구매 금액을 위한 금액(Money)과 같은 타입
    + 엔티티의 속성으로 사용될 뿐만 아니라 다른 밸류 타입의 속성으로도 사용될 수 있음
* 애그리거드(Aggregate)
    + 관련된 엔티티와 밸류 객체를 개념적으로 하나로 묶은 것
    + 주문과 관련된 Order Entity, OrderLine Value, Orderer Value 객체를 '주문' 애그리거트로 묶을 수 있음
* 리포지터리(Repository)
    + 도메인 모델의 영속성을 처리함
    + DBMS 테이블에서 엔티티 객체를 로딩하거나 저장하는 기능을 제공함
* 도메인 서비스(Domain Service)
    + 특정 엔티티에 속하지 않는 도메인 로직을 제공함
    + '할인 금액 계산'은 상품, 쿠폰, 회원 등급, 구매 금액 등 다양한 조건을 이용해서 구현하게 되는데, 이렇게 도메인 로직이 여러 엔티티와 밸류를 필요로 할 경우 도메인 서비스에서 로직을 구현함

### 엔티티와 밸류
* 도메인 모델의 엔티티와 DB 관계형 모델의 엔티티는 같은 것이 아님
* 도메인 모델의 엔티티는 데이터와 함께 도메인 기능을 함께 제공함
    + 주문을 표현하는 엔티티는 주문과 관련된 데이터뿐만 아니라 배송지 주소 변경을 위한 기능을 함께 제공함
* 도메인 모델의 엔티티는 두 개 이상의 데이터가 개념적으로 하나인 경우 밸류 타입을 이용해서 표현할 수 있음
* 밸류는 불변으로 구현하는 것을 권장함 - 엔티티의 밸류 타입을 변경할 때 객체 자체를 오나전히 교체한단는 것을 의미

### 애그리거트 --> 3장
* 도메인 모델에서 전체 구조를 이해하는 데 도움이 됨
* 관련 객체를 하나로 묶은 군집
* 개별 객체가 아닌 관련 객체를 묶어서 객체 군집 단위로 모델을 바라롤 수 있게 됨
* 개별 객체 간의 관계가 아닌 애그리거트 간의 관계로 도메인 모델을 이해하고 구현할 수 있게 됨
* 큰 틀에서 도메인 모델을 관리할 수 있게 됨
* 군집에 속한 객체들을 관리하는 루트 엔티티를 가짐
    + 애그리거트에 속해 있는 엔티티와 밸류 객체를 이용해서 애그리거트가 구현해야 할 기능을 제공함
    + 애그리거트를 사용하는 코드는 애그리거트 루트가 제공하는 기능을 실행하고 애그리거트 루트를 통해서 간접적으로 애그리거트 내의 다른 엔티티나 밸류 객체에 접근하게 됨
    + 애그리거트의 내부 구현을 숨겨서 애그리거트 단위로 구현을 캡슐화할 수 있게 도와줌
* 애그리거트를 어떻게 구성했느냐에 따라 구현이 복잡해지기도 하고 트랜잭션 범위가 달라지기도 함
* 선택한 구현 기술에 따라 애그리거드 구현에 제약이 생기기도 함 

### 리포지터리  --> 4장, 5장
* 도메인 객체를 지속적으로 사용하기 위해 RDBMS, NoSQL,로컬 파일과 같은 물리적인 저장소에 도메인 객체를 보관하기 위한 도메인 모델
* 엔티티나 밸류는 요구사항에서 도출되는 도메인 모델이지만, 리포지터리는 구현을 위한 도메인 모델
* 애그리거트 단위로 도메인 객체를 저장하고 조회하는 기능을 정의함
* 응용 서비스와 리포지터리는 밀접한 연관이 있음
    + 응용 서비스는 필요한 도메인 객체를 구하거나 저장할 때 리포지터리를 사용함
    + 응용 서비스는 트랜잭션을 관리하는데, 트랜잭션 처리는 리포지터리 구현 기술에 영향을 받음

## 요청 처리 흐름



## 인프라스트럭처 개요
* 표현 영역, 응용 영역, 도메인 영역을 지원
* 도메인 객체의 영속성 처리, 트랜잭션, SMTP 클라이언트, REST 클라이언트 등 다른 영역에서 필요로 하는 프레임워크, 구현 기술, 보조 기능을 지원함
* 무조건 인트라스트럭처에 대한 의존을 없애는 것이 좋은 것음 아님
    + 구현의 편리함은 DIP가 주는 다른 장점(변경의 유연햠, 테스트가 쉬움)만큼 중요함
    + 응용 영역과 도메인 영역이 인프라스트럭처에 대한 의존을 완전히 갖지 않도록 시도하는 것을 자칫 구현을 더 복잡하고 어렵게 만들 수 있음


## 모듈 구성
* 아키텍처의 각 영역은 별도 패키지에 위치함
* 도메인이 크면 하위 도메인으로 나누고 각 하위 도메인마다 별도 패키지를 구성함
* 도메인 모듈은 도메인에 속한 애그리거트를 기준으로 다시 패키지를 구성함
* 각 애그리거트와 모델과 리포지터는 같은 패키지에 위치시킴
* 도메인이 복잡하면 도메인 모델과 도메인 서비스를 별도의 패키지에 위치시킬수도 있음




# 3. 애그리거트

* 도메인 객체 모델이 복잡해지면 개별 구성요소 위주로 모델을 이해하게 되고 전반적인 구조나 큰 수준에서 도메인 간의 관계를 파악하기 어려움 -> 코드를 변경하고 확장하는 것이 어려워짐
* 애그리거트
    + 상위 수준에서 모델을 조망할 수 있는 방법
    + 알관성을 관리하는 기준이 됨
    + 한 애그리거트에 속한 객체는 유사하거나 동일한 라이프사이클을 가짐
    + 경계를 가짐
        - 한 애그리거트에 속한 객체는 다른 애그리거트에 속하지 않음
        - 애그리거트는 독립된 객체 군이며, 각 애그리거트는 자기 자신을 관리할 뿐 다른 애그리거트를 관리하지 않는다
        - 도메인 규칙과 요구사항이 기본이 됨
    + 다수의 애그리거트가 한 개의 엔티티 객체만 갖는 경우가 많으며 두 개 이상의 엔티티로 구성되는 애그리거트는 드물게 존재함

## 애그리거트 루트
* 애그리거트 루트 엔티티
    + 애그리거트에 속한 모든 객체가 일관된 상태를 유지하기 위해 애그리거트 전체를 관리하는 주체
    + 애그리거트의 대표 엔티티로 애그리거트에 속한 객체는 애그리거트 루트 엔티티에 직접 또는 간접적오르 속한다.
    + 핵심 역할은 애그리거트의 일관성이 깨지지 않도록 하는 것 
        - 애그리거트가 제공해야 할 도메인 기능을 구현
        - 애그리거트 루트가 아닌 다른 객체가 애그리거트에 속한 객체를 직접 변경하면 안됨

## 도메인 규칙과 일관성
* 단순히 필드를 변경하는 set 메서드를 공개(public) 범위로 만들지 않는다
    + 공개 set 메서드는 중요 도메인의 의미나 의도를 표현하지 못하고 도메인 로직이 도메인 객체가 아닌 응용 영역이나 표현 영역으로 분산되게 만드는 원인이 됨
    + 도메인 로직이 한 곳에 응집되어 있지 않게 되므로 코드를 유지보수할 때에도 분석하고 수정하는 데 더 많은 시간을 들이게 됨
    + 공개 set 메서드를 사용하지 않게 되면 의미가 드러나는 메서드를 사용해서 구현할 가능성이 높아짐(ex, cancel 또는 changePassword 등)
* 밸류 타입은 불변으로 구성한다.
    + 애그리거트 루트에서 밸류 객체를 구해도 값을 변경할 수 없기 때문에 애그리거트 외부에서 밸류 객체의 상태를 변경할 수 없게 됨
    + 애그리거트의 일관성이 깨질 가능성이 줄어듬
    + 밸류 타입의 내부 상태를 변경하려면 애그리거트 루트를 통해서만 가능함

## 애그리거트 루트의 기능 구현
* 애그리거트 내부의 다른 객체를 조합해서 기능을 완성함
* 기능 실행을 위임하기도 함

## 트랜잭션 범위
* 트랜잭션 범위는 작을수록 좋음
* 한 트랜잭션에서는 한 개의 애그리거트만 수정해야 함
* 부득이하게 한 트랜잭션으로 두 개 이상의 애그리거트를 수정해야 한다면 응용 서비스에서 두 애그리거트를 수정하도록 구현해야 함
    + 도메인 이벤트를 사용하면 한 트랜잭션에서 한 개의 애그리거트를 수정하면 동기나 비동기로 다른 애그리거트의 상태를 변경하는 코드를 작성할 있음 --> 10장
* 예외 경우
    + 팀 표준
    + 기술 제약
    + UI 구현의 편리

## 리포지터리와 애그리거트
* 애그리거트는 개념상 완전한 한 개의 도메인 모델을 표현하므로 객체의 영속성을 처리하는 리포지터리는 애그리거트 단위로 존재함

## ID를 이용한 애그리거트 참조
* 애그리거트도 다른 애그리거트를 참조함 -> 애그리거트의 루트를 참조함
* 필드를 이용한 애그리거트 참조로 인해 발생 가능한 문제점
    + 편함 탐색 오용 : 다른 애그리거트의 상태를 쉽게 변경할 수 있음 -> 애그리거트 간의 의존 결합도를 높여서 결과적으로 애그리거트의 변경을 어렵게 만듬
    + 성능에 대한 고민
    + 확장 어려움
* ID를 이용한 참조, DB의 외래키 사용과 비슷
    + 모든 객체가 참조로 연결되지 않고 한 애그리거트에 속한 객체들만 참조로 연결됨
    + 애그리거트의 경계를 명확히 하고 애그리거트 간의 물리적인 연결을 제거하기 때문에 모델의 복잡도를 낮춰줌
    + 애그리거트 간의 의존을 제거하므로 응집도를 높여줌

### ID를 이용한 참조와 조회 성능
* 여러 애그리거트를 읽어야 할 때 조회 속도가 문제됨
* 전용 조회 쿼리를 사용함 -> JPQL, MyBatis 사용
* 캐시를 적용하거나 조회 전용 저장소를 따로 구성함



# 4. 리포지터리와 모델구현(JPA 중심)

## JPA를 이용한 리포지터리 구현

### 모듈 위치
* 리포지터리 인터페이스는 애그리거트와 같이 도메인 영역에 속함.
* 리포지터리를 구현한 클래스는 인프라스트럭처 영역에 속함

### 리포지터리 기본기능 구현
* 리포지터리 기본기능
    + 아이디로 애그리거트 조회하기
    + 애그리거트 저장하기
* 인터페이스는 애그리거트 루트를 기준으로 작성함
* 수정 메서드는 추가할 필요가 없음 -> JPA를 사용하면 트랜잭션 범위에서 변경한 데이터를 자동으로 DB에 반영함
* 삭제 기능은 요구사항이 있더라도 여러 이유로 데이터를 실제로 삭제하는 경우는 많지 않음

## 매핑 구현

### 엔티티와 밸류 기본 매핑 구현
* 애그리거트와 JPA 매핑을 위한 기본 규칙
    + 애그리거트 루트는 엔티티이므로 @Entity로 매핑 설정함
    + 한 테이블에 엔티티와 벨류 데이터가 같이 있다면,
        - 밸류는 @Embeddable로 매핑 설정함
        - 밸류 타입 프로퍼티는 @Embedded로 매핑 설정함
* @AttributeOverrides 애노테이션을 이용해서 매핑할 칼럼 이름을 변경 가능
* 기본 생성자를 제공을 해야 함 - JPA 프로바이더가 객체를 생성할 때에만 사용함
* 필드 접근 방식 사용 - @Access 애노테이션
    + 프로퍼티 타입(AccessType.PROPERTY) - 메서드 방식을 사용하려면 get/set 메서드를 구현함
    + 필드 타입(AccessType.FIELD)
* AttributeConverter를 이용한 밸류 매핑 처리 - @Converter 애노테이션
    + 밸류 타입과 칼럼 데이터 간의 변환 처리를 위한 기능을 정의하고 있음
    + convertToDatabaseColumn() 메서드는 밸류 타입을 DB 칼럼 값으로 변환하는 기능을 구현
    + convertToEntityAttribute() 메서드는 DB 칼럼 값을 밸류로 변환하는 기능을 구현
    + autoApply 속성
        - true : 모델에 출현하는 모든 타입의 프로퍼티에 대해 자동으로 Converter를 적용함
        - false : 프로퍼티 값을 변환할 때 사용할 컨버터를 직접 지정 가능(Default)
* 밸류 컬렉션 : 별도 테이블 매핑
    + @ElementCollection과 @CollectionTable을 함께 사용함
        - @CollectionTable은 밸류를 저장할 테이블을 지정할 때 사용
            = name 속성 : 테이블 이름을 지정
            = joinColumns 속성 : 외부키로 사용하는 칼럼을 지정
    + @OrderColumn 애노테이션을 이용해서 지정한 칼럼에 리스트 인덱스 값을 저장함
* 밸류 컬렉션 : 한 개 컬럼 매핑
    + 도메인 모델에는 이메일 주소 목록을 Set으로 보관하고 DB에는 한 개 컬럼에 콤마로 구분해서 저장하는 경우
    + AttributeConverter를 사용하면 밸류 컬렉션을 한 개 칼럼에 쉽게 매핑 가능
    + 단, 밸류 컬렉션을 표현하는 새로운 밸류 타입을 추가해야 함
* 밸류를 이용한 아이디 매핑
    + 밸류 타입을 식별자로 매핑 시에는 @EmbeddedId 애노테이션을 사용
    + JPA에서 식별자 타입을 Serializable 타입이어야 하므로 식별자로 사용될 밸류 타입은 Serializable 인터페이스를 상속받아야 함
    + 장점
        - 식별자에 기능을 추가할 수 있음
    + 내부적으로 엔티티를 비교할 목적으로 equals() 메서드와 hashcode() 값을 사용하므로 식별자로 사용할 밸류 타입을 이 두 메서드를 알맞게 구현해야 함
* 별도 테이블에 저장하는 밸류 매핑
    + 애그리거트에서 루트 엔티티를 뺀 나머지 구성요소는 대부분 밸류
       - 루트 엔티티 외에 또 다른 엔티티가 있다면 진짜 엔티티인지 의심해봐야 함
       - 밸류가 아니라 엔티티가 확실하다면 다른 애그리거트는 아닌지 확인해야 함
       - 자신만의 독자적인 라이프사이클을 갖는다면 다른 애그리거트일 가능성이 높음
    + 애그리거트에 속한 객체가 밸류인지 엔티티인지 구분하는 방법
       - 고유 식별자를 갖는 지 여부를 확인 가능
       - 별도 테이블로 저장되고 테이블에 PK가 있다고 해서 테이블과 매핑되는 애그리거트 구성요소가 고유 식별자를 갖는 것은 아님
    + @SecondaryTable 애노테이션을 이용하면 두 테이블을 조인해서 데이터를 조회함
       - name 속성 : 밸류를 저장할 테이블을 지정
       - pkJoinColumns 속성 : 밸류 테이블에서 엔티티 테이블로 조인할 때 사용할 칼럼을 지정
* 밸류 컬렉션을 @Entity로 매핑하기
    + 개념적으로 밸류인데 구현 기술의 한계나 팀 표준 때문에 @Entity를 사용해야 할 때
    + JPA는 @Embeddable 타입의 클래스 상속 매핑을 지원하지 않기 때문에 @Entity를 이용한 상속 매핑으로 처리해야 함
        - 밸류 타입을 @Entity로 매핑하므로 식별자 매핑을 위한 필드로 추가해야 함
        - 구현 클래스를 구분하기 이한 타입 식별(discriminator) 칼럼을 추가해야 함
    + 상위 클래스에 @Inheritance를 적용하고 strategy 값을 SINGLE_TABLE을 사용, @DiscriminatorColumn을 이용해서 타입을 구분하는 용도로 사용할 칼럼을 지정
    + 하위 클래스에 @DiscrimnatorValue를 사용해서 타입 구분값을 지정
    + @Entity에 대한 @OneToMany 매핑에서 컬렉션의 clear()메서드를 호출하면 삭제 과정이 효율적이지 않을 수 있음
        - @Entity를 위한 컬렉션 객체의 clear() 메서드를 호출하면 select 쿼리로 대상 엔티티를 로딩하고, 각 개별 엔티티에 대해 delete 쿼리를 실행함
        - 변경 빈도가 낮으면 괜찮지만 빈도가 높아지면 전체 서비스 성능에 문제가 될 수 있음
        - @Embeddable 타입ㅂ에 대한 컬렉션의 clear() 메서드를 호출하면 컬렉션에 속한 객체를 로딩하지 않고 한 번의 delete 쿼리로 삭제 처리를 수행함
    + 코드 유지보수와 성능으 두 가지 측면을 고려해서 구현 방식을 선택해야 함
* ID 참조화 조인 테이블을 이용한 단방향 M:N 매핑
    + 애그리거트 간 집합 연관은 성능상의 이유로 피해야 함
    + 요구사항을 구현하는 데 집합 연관을 사용하는 것이 유리하다면 ID 참조를 이용한 단방향 집합 연관을 적용해 볼 수 있음
        - 집합의 값에 밸류 대신 연관을 맺는 식별자가 옴
        - @ElementCollection을 이용해서 삭제 시에 매핑에 사용한 조인 테이블의 데이터도 함께 삭제됨


## 애그리거트 로딩 전략
* 애그리거트에 속한 객체가 모두 모여야 완전한 하나가 됨
    + 애그리거트 루트에서 연관 매핑의 조회 방식을 즉시 로딩(FetchType.EAGER)으로 설정
        - 애그리거트 루트를 구할 시 연관된 구성요소를 DB에서 함께 읽어옴
        - 컬렉션에 대한 로딩 시에는 문제가 될 수 있음
    + 루트 엔티티를 로딩하는 시점에 애그리거트에 속한 객체를 모두 로딩해야 하는 것은 아님
    + 필요성
        - 상태를 변경하는 기능을 실행할 때 애그리거트 상태가 완전해야 함
            = 조회 시점에서 즉시 로딩을 이용해서 애그리거트를 완전한 상태로 로딩할 필요는 없음
            = JPA는 트랜잭션 범위 내에서 지연 로딩을 허용함
            = 실제로 상태를 변경하는 시점에 필요한 구성 요소만 로딩해도 됨
        - 표현 영역에서 애그리거트의 상태 정보를 보여줄 때 필요함
            = 별도의 조회 전용 기능을 구현하는 방식을 사용하는 것이 유리할 때가 많음
* 지연 로딩은 동작 방식이 항상 동일하기 떄문에 즉시 로딩처럼 경우의 수를 따질 필요가 없음
* 지연 로딩은 즉시 로딩보다 쿼리 실행 횟수가 많아질 가능성이 더 높음
* 애그리거트에 맞게 즉시 로딩과 지연 로딩을 선택해야 함


## 애그리거트 영속성 전파
* 저장 메서드는 애그리거트 루트만 저장하면 안 되고 애그리거트에 속한 모든 객체를 저장해야 함
* 삭제 메서드는 애그리거트 루트뿐만 아니라 애그리거트에 속한 모든 객체를 삭제해야 함
* @Embeddable 매핑 타입의 경우 함께 저장되고 삭제됨
* @Entity 타입에 대한 매핑을 cascade 속성을 사용해서 저장과 삭제 시에 함께 처리되도록 설정해야 함


## 식별자 생성 기능
* 생성 방식
    + 사용자가 직접 생성
    + 도메인 로직으로 생성
    + DB를 이용한 일련번호 사용



# 5. 리포지터리의 조회 기능(JPA 중심)

## 검색을 위한 스펙
* 애그리거트를 찾을 때 식별자를 이용하는 것이 기본
* 식별자 외에 여러 다양한 조건으로 애그리거트를 찾아야 할 때
    - 검색 조건이 고정되어 있고 단순하면 특정 조건을 조회하는 기능을 작성
    - 검색 조건의 조합이 다양할 경우 스펙(Specification)을 이용해서 문제을 해결
        + 스펙(Specification) 인터페이스
    ```java
    public interface Specification<T> {

        /**
	 * 검사 대상 객체가 조건을 충족하면 true를 리턴
         *                       그렇지 않으면 false를 리턴
	 * @param agg : 검사 대상이 되는 애그리거트 객체
	 * @return  
	 */
        public boolean isSatisfiedBy(T agg);
    }
    ```
        + 리포지터리는 스펙을 전달받아 애그리거트를 걸래내는 용도로 사용
        
* 스펙 조합
    - 스펙의 장점은 조합
        + 두 스펙을 AND 연산자나 OR 연산자로 조합해서 새로운 스펙을 만들 수 있음
        + 조합한 스펙을 다시 조합해서 더 복잡한 스펙을 만들 수 있음

## JPA를 위한 스펙 구현
* JPA는 다양한 검새 조건을 조합하기 위해 CriteriaBuilder와 Predicate를 사용함
* JPA를 위한 스펙은 CriteriaBuilder와 Predicate를 이용해서 검색 조건을 구현
    - JPA 리포지터를 위한 Specification 인터페이스
 ```java
public interface Specification<T> {
    Predicate toPredicate(Root<T> root, CriteriaBuilder cd);
}
```
    - Order 애그리거트의 orderer로 검색하기 위한 스펙 구현
```java
public class OrdererSpec implements Specification<Order> {
    private String ordererId;

    public OrdererSpec(String ordererId) {
        this.ordererId = ordererId;
    }

    @Override
    public Predicate toPredicate(Root<Order> root, CriteriaBuilder cb) {
        return cb.equal(root.get(Order_.orderer)
                            .get(Orderer_.memberId).get(MemberId_.id),
                        ordererId);
    }
}
```
    - Specification 구현 클래스를 개별적으로 만들지 않고 별도 클래스에 스펙 생성 기능을 모아도 됨
```java
public class OrderSpecs {
    public static Specification<Order> orderer(String ordererId) {
        return (root, cb) -> cb.equal(
            root.get(Order_.orderer).get(Orderer_.memberId).get(MemberId_.id),
            ordererId);
    }

    public static Specification<Order> between(Date from, Date to) {
        return (root, cb) -> cb.between(root.get(Order_.orderDate), from, to);
    }
}
```

## AND/OR 스펙 조합을 위한 구현
* AND를 위한 JPA 스펙
'''java
public class AndSpecification<T> impletments Specification<T> {
    private List<Specification<T>> specs;

    public AndSpecification<Specification<T> ... specs) {
        this.specs = Arrays.asList(specs);
    }

    @Override
    public Predicate toPredicate(Root<T> root, CriteriaBuilder cb) {
        Predicate[] predicates = specs.stream()
            .map(spec -> spec.toPredicate(root, cb))
            .toArray(size -> new Predicate[size]);
        return cb.and(predicates);
    }
}
'''
* OR를 위한 JPA 스펙
'''java
public class OrSpecification<T> impletments Specification<T> {
    private List<Specification<T>> specs;

    public OrSpecification<Specification<T> ... specs) {
        this.specs = Arrays.asList(specs);
    }

    @Override
    public Predicate toPredicate(Root<T> root, CriteriaBuilder cb) {
        Predicate[] predicates = specs.stream()
            .map(spec -> spec.toPredicate(root, cb))
            .toArray(Predicate[]::new);
        return cb.or(predicates);
    }
}
'''

### 스펙을 사용하는 JPA 리포지터리 구현
* 리포지터리 인터페이스는 스펙을 사용하는 메서드를 제공
```java
public interface OrderRepository {
    public List<Order> findAll(Specification<Order> spec);
    ... 
}
```
* 스펙을 이용해서 검색을 수행하는 JPA 리포지터리 구현
```java
@Repository
public class JpaOrderRepository implements OrderRepository {
    @PersistenceContext
    private EntityManager entityManager;

    @Override
    public List<Order> findAll(Specification<Order> spec) {
        CriteriaBuilder cb = entityManager.getCriteriaBuilder();
        CriteriaQuery<Order> criteriaQuery = cb.createQuery(Order.class);

        //검색 조건 대상이 되는 루트를 생성
        Root<Order> root = creiteriaQuery.from(Order.class);

        //파라미터로 전달받은 스펙을 이용해서 Predicate를 생성
        Predicate predicate = spec.toPredicate(root, cb);

        //쿼리의 조건으로 생성한 Predicate를 전달
        criteriaQuery.where(predicate);

        //정렬 순서를 지정
        criteriaQuery.orderBy(
            cb.desc(root.get(Order_.number).get(OrderNo_.number)));
        TypedQuery<Order> query = entityManger.createQuery(criteriaQuery);
        return query.getResultList();
    }
}
```

## 정렬 구현
* 정렬 순서가 고정된 경우에는 CriteriaQuery#orderBy()나 JPQL의 order by 절을 이용해서 정렬 순서를 지정
* 정렬 순서를 응용 서비스에서 결정하는 경우에는 정렬 순서를 리포지터리에 전달할 수 있어야 함
    - 문자열 사용, 이를 위해서는 문자열을 JPA Order로 변환을 위한 보조 클래스를 구현해야 함
        + 문자열로 전달받은 정렬 값을 Order로 변환하는 코드 구현 예시
```java
@Repository
public class JpaOrderRepository implements OrderRepository {
    @PersistenceContext
    private EntityManager entityManager;

    @Override
    public List<Order> findAll(Specification<Order> spec, String ... orders) {
        CriteriaBuilder cb = entityManager.getCriteriaBuilder();
        CriteriaQuery<Order> criteriaQuery = cb.createQuery(Order.class);
        Root<Order> root = creiteriaQuery.from(Order.class);
        Predicate predicate = spec.toPredicate(root, cb);
        criteriaQuery.where(predicate);

        if(orders.length > 0) {
            criteriaQuery.orderBy(JpaQueryUtils.toJpaOrders(root, cb, orders));
        }
        TypedQuery<Order> query = entityManger.createQuery(criteriaQuery);
        return query.getResultList();
    }
}
```
        + 문자열을 Order로 변경해 주는 JpaQueryUtils 보조 클래스
```java
public class JpaQueryUtils {

   public static <T> List<Order> toJpaOrders(Root<T> root, CriteriaBuilder cb, String ... orders) {
       if(orders == null || orders.length == 0) return Collections.emptyList();

       return Arrays.stream(orders)
                    .map(orderStr -> toJpaOrder(root, cb, orderStr))
                    .collect(toList());
   }

   private static <T> Order toJpaOrder(Root<T> root, CriteriaBuilder cb, String orderStr) {
       String[] orderClause = orderStr.split(" ");
       boolean ascending = true;
       if(orderClause.length == 2 && orderClause[1].equalsIgnoreCase("desc")) {
           ascending = false;
       }

       String[] paths = orderClause[0].split("\\.");
       Path<Object> path = root.get(paths[0]);
       for(int i=1; i<paths.length; i++) {
           path = path.get(paths[i]);
       }
       return ascending ? cb.asc(path) : cb.desc(path);
   }
}
```
        + JPQL의 order by 절을 생성하기 위한 JpaQueryUtils 클래스의 메서드
```java
public class JpaQueryUtils {
    public static String toJPQLOrderBy(String alias, String ... orders) {
        if(orders == null || orders.length == 0) return "";
        String orderParts = Array.stream(orders)
                                 .map(order -> alias + "." + order)
                                 .collect(joining(", "));
        return "order by " + orderParts;
    }
}
```

## 페이징과 개수 구하기 구현
* JPA 쿼리는 페이징을 위해 setFirstResult()와 setMaxResults() 메서드를 제공함
```java
@Override
public List<Order> findByOrdererId(String ordererId, int startRow, int fetchSize) {
    TypedQuery<Order> query = entitiyManager.createQuery(
        "select o from Order o " + 
            "where o.orderer.memberId.id = :ordererId " + 
            "order by o.number.number desc"),
        Order.class);
    query.setParameter("ordererId", ordererId);
    query.setFirstResult(startRow);    //읽어올 첫 번째 행 번호를 지정(0부터 시작)
    query.setMaxResults(fetchSize);    //읽어올 행 개수를 지정
    return query.getResultList();
);
}
```
* JPQL을 이용한 전체 애그리거트 개수 구하기
```java
@Override
public Long countsAll() {
    TypedQuery<Long> query = entityManager.createQuery(
        "select count(o) from Order o", Long.class);
    return query.getSingleResult();
}
```
* Specification을 이용해서 특정 조건을 충족하는 애그리거트의 개수 구하기
```java
@Override
public Long counts(Specification<Order> spec) { 
    CriteriaBuilder cb = entityManger.getCriteriaBuilder();
    CriteriaQuery<Long> criteriaQuery = cb.createQuery(Long.class);
    Root<Order> root = criteriaQuery.from(Order.class);
    criteriaQuery.select(cb.count(root)).where(spec.toPredictae(root, cb));
    TypedQuery<Long> query = entityManager,createQuery(criteriaQuery);
    return query.getSingleResult();
}
```

## 조회 전용 기능 구현
* 리포지터리는 애그리거트의 저장소를 표현하는 것으로서 다음 용도로 리포지터리를 사용하는 것은 적합하지 않음
    - 여러 애그리거트를 조합해서 한 화면에 보여주는 데이터 제공
    - 각종 통계 데이터 제공
* JPA와 하이버네이트를 사용해서 조회 전용 기능 구현
    - 동적 인스턴스 생성
    - 하이버네이트의 @SubSelect 확장 기능
    - 네이티브 쿼리

### 동적 인스턴스 생성
* JPA는 쿼리 결과에서 임의의 객체를 동적으로 생성할 수 있는 기능을 제공
```java
@Repository
public class JpaOrderViewDao implements OrderViewDao {
    @PersistenceContext
    private EntityManager em;

    @Override
    public List<OrderView> selectByOrderer(String ordererId) {
        String selectQuery = 
            "select new com.myshop.order.application.dto.OrderView(o, m, p) " + 
            "from Order o join o.orderLines ol, Member m, Product p " +
            "where o.orderer.memberId.id = :ordererId  " + 
            "and o.orderer.member_id = m.id " + 
            "and index(ol) = 0 " + 
            "and ol.productId = p.id " + 
            "order by o.number.number desc";

        TypedQuery<OrderView> query = 
            em.createQuery(selectQuery, OrderView.class);
        query.setParameter("ordererId", ordererId);
        return query.getResultList();
    }
}
```
* 조회 전용 모델의 생성자에 인자로 전달
```java
public class OrderView {
    private String number;
    private long totalAmounts;
    ...
    private String productName;

    public class OrderView(Order order, Member member, Product product) {
        this.number = order.getNumber().getNumber();
        this.totalAmounts = order.getTotalAmounts().getValue(); 
        ...
        this.productName = product.getName();
    }
    .... // get 메서드
}
```
    - 표현 영역을 통해 사용자에게 데이터를 보여주기 위함
    - 모델의 개별 프로퍼티를 생성자에 전달 가능

### 하이버네이트 @Subselect 사용
* 쿼리 결과를 @Entity로 매핑할 수 있는 유용한 기능을 제공
```java
@Entity
@Immutable
@Subselect("select o.order_number as number, " + 
    "o.orderer_id, o.orderer_name, o.total_amounts, " +
    "o.receiver_name, o.state, o.order_date, " + 
    "p.product_id, p.name as product_name " + 
    "from purchase_order o inner join order_line ol " + 
    "    on o.order_number = ol.order_number " + 
    "    cross join product p " + 
    "where ol.line_idx = 0 and ol.product_id = p.product_id"
)
@Synchronize({"purchase_order", "order_line", "product"})
public class OrderSummary {
    @Id
    private String number;
    private String ordererId;
    private String ordererName;
    private int totalAmounts;
    private String receiverName;
    private String state;
    @Temporal(TempralType.TIMESTAMP)
    @Column(name = "orderDate")
    private Date orderDate;
    private String productId;
    private String productName;

    protected OrderSummary() {
    }
    ... // get 메서드
}
```
    - @Subselect는 조회(select) 쿼리를 값으로 가짐. 이 쿼리의 결과를 매핑할 테이블처럼 사용
        + 수정 불가. 실수로 수정하면 하이버네이트는 변경 내역을 반영하는 update 쿼리를 실행함
    - @Immutable을 사용하면 하이버네이트는 해당 엔티티의 매핑 필드/프로퍼티가 변경되어도 DB에 반영하지 않고 무시함
    - @Synchronize는 해당 엔티티와 관련된 테이블 목록을 명시
        + 엔티티를 로딩하기 전에 지정한 테이블과 관련된 변경이 발생하면 플러시를 먼저함




# 6. 응용 서비스와 표현 영역

## 표현 영역과 응용 영역
* 사용자와 도메인을 연결해 주는 매개체 역할
* 표현 영역
    + 사용자의 요청을 해석
    + URL, 요청 파라미터, 쿠키, 헤더 등을 이용해서 사용자가 어떤 기능을 실행하고 싶어 하는지 판별
    + 기능을 제공하는 응용 서비스를 실행
    + 응용 서비스가 요구하는 형식으로 사용자 요청을 변환함
    + 응용 서비스 실행 결과를 사용자에 알맞은 형식으로 응답함
* 응용 영역
    + 실제 사용자가 원하는 기능을 제공
    + 기능을 실행하는 데 필요한 입력값을 메서드 파라미터로 전달받고 실행 결과를 리턴함


## 응용 서비스의 역할
* 사용자(클라이언트)가 요청한 기능을 실행
* 리포지터리로부터 도메인 객체를 구하고, 도메인 객체를 사용함
* 주로 도메인 객체 간의 흐름을 제어하기 때문에 단순한 형태를 가짐
'''java
public Result doSomeFunc(SomeReq req) {
    // 1. 리포지터리에서 애그리거트를 구함
    SomeAgg agg = someAggRepository.findById(req.getId());
    checkNull(agg);

    // 2. 애그리거트의 도메인 기능을 실행
    agg.doFunc(req.getValue());

    // 3. 결과를 리턴함
    return createSuccessResult(agg);
}
'''

'''java
public Result doSomeCreation(CreateSomeReq req) {
    // 1. 데이터 중복 등 데이터가 유효한지 검사한다.
    checkValid(req);

    // 2. 애그리거트를 생성한다.
    SomeAgg newAgg = createSome(req);

    // 3. 리포지터리에 애그리거트를 저장한다.
    someAggRepository.save(newAgg);

    // 4. 결과를 리턴한다.
    return createSuccessResult(newAgg);
}
'''
* 응용 서비스가 이것보다 복잡하다면 응용 서비스에서 도메인 로직의 일부를 구현하고 있을 가능성이 높음
* 도메인의 상태 변경을 트랜잭션으로 처리해야 함

### 도메인 로직 넣지 않기
* 도메인 로직을 도메인 영역과 응용 서비스에 분산해서 구현하면 코드 품질에 문제가 발생함
    + 코드 응집성이 떨어짐 - 도메인 로직을 파악하기 위해 여러 영역을 분석해야 함
    + 여러 응용 서비스에서 동일한 도메인 로직을 구현할 가능성이 높아짐


## 응용 서비스의 구현

### 응용 서비스의 크기
* 응용 서비스 구현 방식
    + 한 응용 서비스 클래스에 도메인의 모든 기능 구현하기
        - 각 기능에서 동일 로직에 대한 코드 중복을 제거할 수 있다는 장점이 있음
        - 한 서비스 클래스의 크기(코드 줄 수)가 커지는 단점이 있음
            = 연관성이 적은 코드가 한 클래스에 함께 위치할 가능성이 높아짐
            = 관련 없는 코드가 뒤섞여서 코드를 이해하는 데 방해가 될 수 있음
    + 구분되는 기능별로 응용 서비스 클래스를 따로 구현하기
        - 한 응용 서비스 클래스에서 한 개 또는 2~3개의 기능을 구현함
        - 코드 품질을 일정 수준으로 유지하는 데 도움이 됨
        - 각 기능마다 동일한 로직을 구현할 경우 여러 클래스에 중복해서 동일한 코드를 구현할 가능성이 있음
            = 별도 클래스에 로직을 구현해서 코드가 중복되는 것을 방지할 수 있음

### 응용 서비스의 인터페이스와 클래스
* 인스페이트가 필요한 상황
    + 구현 클래스가 여러 개인 경우
        - 구현 클래스가 다수 존재하거나 런타임에 구현 객체를 교체해야 할 경우
* 인터페이스가 명확하게 필요하기 전까지는 응용 서비스에 대한 인터페이스를 작성하는 것이 좋은 설계라고는 볼 수 없음

### 메서드 파라미터와 값 리턴
* 메서드 파라미터
    + 필요한 각 값을 개별 파라미터로 전달
    + 값 전달을 위한 별도 데이터 클래스를 만들어 전달
    + 표현 영역과 관련된 타입을 사용하면 안 됨
        - HtppServletRequest나 HttpSession을 응용 서비스에 파라미터로 전달하면 안 됨
        - 응용 서비스만 단독으로 테스트하기가 어려워 짐
        - 표현 영역의 구현이 변경되면 응용 서비스의 구현도 함께 변경해야 하는 문제가 발생함
        - 응용 서비스가 표현 영역의 역할까지 대신하는 상황이 발생할 수 있음
* 값 리턴
    + 필요한 데이터만 리턴하는 것이 기능 실행 로직의 응집도를 높이는 확실한 방법

### 도메인 이벤트 처리
* 도메인 영역에서 발생시킨 이벤트를 처리 - 도메인에서 발생한 상태 변경
* Events.raise()라는 메서드를 이용해서 이벤트를 발생시킴 - 10장
* 코드가 다소 복잡해지는 대신 도메인 간의 의존성이나 외부 시스템에 대한 의존을 낮춰주는 장점을 얻을 수 있음


## 표현 영역
* 표현 영역의 책임
    + 사용자가 시스템을 사용할 수 있는 (화면) 흐름을 제공하고 제어함
    + 사용자의 요청을 알맞은 응용 서비스에 전달하고 결과를 사용자에게 제공함
    + 사용자의 세션을 관리함


## 값 검증
* 표현 영역과 응용 서비스 두 곳에서 모두 수행할 수 있음
* 표현 영역 : 필수 값, 값의 형식, 범위 등을 검증
* 응용 서비스 : 데이터의 존재 유무와 같은 논리적 오류를 검증함


## 권한 검사
* 표현 영역, 응용 서비스, 도메인에서 권한 검사를 수행 할 수 있음


## 조회 전용 기능과 응용 서비스
* 서비스가 단순히 조회 전용 기능을 호출하는 경우
    + 굳이 서비스를 만들 필요 없이 표현 영역에서 바로 조회 전용 기능을 사용해도 됨



# 7. 도메인 서비스

## 여러 애그리거트가 필요한 기능
* 한 애그리거트에 넣기에 애매한 도메인 기능을 특정 애그리거트에서 억지로 구현하면 안됨
    + 애그리거트는 자신의 책임 범위를 넘어서는 기능을 구현하기 때문에 코드가 길어지고 외부에 대한 의존이 높아지게 됨
* 도메인 서비스를 별도로 구현

## 도메인 서비스
* 한 애그리거트에 넣기 애매한 도메인 개념을 구현
    + 응용 영역의 서비스가 응용 로직을 다룬다면 도메인 서비스는 도메인 로직을 다룸
    + 상태 없이 로직만 구현
    + 필요한 상태는 애그리거트나 다른 방법으로 전달받음
* 도메인의 의미가 드러나는 용어를 타입과 메서드 이름으로 가짐
* 사용하는 주체는 애그리거트가 될 수도 있고 응용 서비스가 될 수도 있음
* 애그리거트 객체에 도메인 서비스를 전달하는 것은 응용 서비스 책임
* 트랜잭션 처리와 같은 로직은 응용 로직
    + 해당 로직이 애그리거트의 상태를 변경하거나 애그리거트의 상태 값을 계산하는지 검사해보면 구분 가능

## 도메인 서비스의 패키지 위치
* 다른 도메인 구성 요소와 동일한 패키지에 위치
    + domain.model
    + domain.service
    + domain.repository

## 도메인 서비스의 인터페이스와 클래스
* 도메인 서비스의 로직이 고정되어 있지 않은 경우
    + 도메인 서비스 자체를 인터페이스로 구현하고 이를 구현한 클래스를 둘 수 있음
* 도메인 로직을 외부 시스템이나 별도 엔진을 이용해서 구현해야 할 경우
    + 도메인 서비스의 구현이 특정 구현 기술에 의존적이거나 외부 시스템의 API를 실행하는 경우
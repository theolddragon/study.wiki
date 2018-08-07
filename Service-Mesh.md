# Service Mesh란

* MicroService Architecture를 적용한 시스템의 내부 통신이 Mesh 네트워크의 형태를 띄는 것에 빗대어 Service Mesh로 명명됨
    + Mesh Network란? (출처 - http://slownews.kr/14565) 
        - 기존 무선 통신 기지국처럼 안테나 역할을 할 무선 통신 라우터들이 메쉬 노드가 되어 모든 구간을 무선으로 연결해가는 방식

* Service Mesh는 서비스간 통신을 추상화하고 안전하고, 빠르고, 신뢰할 수 있게 만드는 전용 InfraStructure Layer

* URL 경로, 호스트 헤더, API 버전 또는 기타 응용 프로그램 수준 규칙을 기반으로 하는 계층 7 네트워크 Layer<br/>
  Service Mesh의 구현체인 경량화 Proxy를 통해 다양한 Routing Rules, circuit breaker 등 공통기능을 설정할 수 있음<br/>
  서비스 간 통신에 연관된 기능 뿐만 아니라, 서비스의 배포 전략에도 도움을 줌



# 왜 Service Mesh를 적용하는가?

* MircoService Architecture는 Monolitic Architecture의 단점 극복과 Cloud 환경에서의 시스템을 운영할 때의 이점을 극대화하기 위해 많이 사용함
   
* MicroService Architecture의 문제점 - 시스템의 런타임 복잡성


## MircoService Architecture를 도입시 복잡성이 증가하는 명백한 이유

* 서비스 & Instance의 증가
    + 시스템의 규모에 따라 다르지만 활발히 운영되는 MSA 시스템에는 수십개의 MircoService가 분리되어 있고,<br/>
      운영 환경에 수백 ~ 수천개의 서비스 Instance가 동작하고 있음
    + PaaS, CaaS 등의 환경에서 각 서비스의 Instance는 스케일링되며 동적으로 뜨고 짐<br/>
      이 수백 ~ 수천개의 Instance을 모니터링하고 로깅을 처리하고 Instance를 관리해야 함

* 서비스 간 통신

* Monotlitic Architecture에서 프로세스나 쓰레드 간 메모리 공유 등 서비스 Instance 내부에서 처리하던 기능들이 서비스간 통신을 통해 처리됨

* 동적으로 수많은 Instance가 뜨고/지고, 서비스 간 통신이 유발하는 이런 복잡한 상황에서 내부 네트워크를 안정적으로 다루기 위해 <b>새로운 기능(또는 요구사항, 관리 Point)들이 필요</b>



# Service Mesh 기능

* MicroService Architectur가 적용된 시스템의 새로운 요구사항, Service Mesh의 기능
    + Service Discovery
    + Load Balancing
    + Dynamic Request Routing
    + Circuit Breaking
    + Retry and Timemout
    + TLS
    + Distributed Tracing
    + metrics 수집
    + 기타 등등



# Service Mesh 구현

* 보통 서비스의 앞단에 <b>경량화 프록시를 사이드카 패턴으로 배치</b>하여 서비스 간 통신을 제어하는 방법으로 구현
    + 서비스 간 통신은 사이드카로 배치된 경량화 Proxy를 통해서 동작
    + 경량화 Proxy에 Routing rules, retry, timeout 등을 설정하고 로직을 작성하여 공통 기능을 기본 어플리케이션에서 분리시킴

* 사이드카 패턴이란?
   + 클라우드 디자인 패턴의 일종
   + 기본 Application 외 필요한 추가 기능을 별도의 Application으로 구현하고 이를 동일한 프로세스 또는 컨테이너 내부에 배치
   + 동일한 프로세스 또는 컨테이너에 배치된 사이트카 Application은 저장 공간, 네트워크 등의 리소스를 공유하며<br/>
     모니터링, 로깅, 프록시 등의 동작을 함
   + 장점
       - 사이드카 Application은 기본 Application과 별도의 Application
           = 기본 Application은 로직을 수정하지 않고도 추가 기능을 수행할 수 있음
           = 기본 Application을 polyglot 프로그래밍을 적용해 요구 사항에 최적화된 환경에서 개발을 진행할 수 있음
       - 사이트카 Application은 기본 Application과 리소스를 공유할 수 있음<br/>
         모니터링이 필요한 Metrics 수집, 프록시 동작 등을 수행할 수 있음

* 현재 활발히 발전하고 있는 Service Mesh 구현체
    + istio 
        - Google, IBM, Lyft가 함께 기여하고 있는 오픈소스 Service Mesh 구현체<br/>
          kubernetes를 기본으로 지원<br/>
          Control Plane - Data Plane 구조로 동작<br/>
          Envoy를 기본 Proxy로 사용하지만 nginx나 linkerd 등으로 대체할 수 있다고 함. ([Istio](http://tech.cloudz-labs.io/posts/istio/) 소개글)
    + linkerd
        - Buoyant에서 기여하고 있는 오픈소스 Service Mesh 구현체<br/>
          Twitter의 Finagle을 운영하던 인물들이 주축<br/>
          Local, DC/OS, kubernetes, docker, AWS ECS 등 다양한 환경에 Service Mesh를 적용 가능<br/>
          Host(or Node) 당 linkerd 하나를 배포해서 동작하는 것을 기본으로 소개<br/>
          이는 ‘전형적인 사이드카 패턴으로 배포하는 것’이 리소스를 많이 사용한다는 문제점에서 시작해 나름의 해법을 찾은 것<br/>
          Buoyant에서 운영중인 blog를 참조하시면 다양한 사례를 기반으로 하는 컨텐츠를 확인할 수 있음
    + conduit  
        - linkerd를 운영하고 있는 Buoyant에서 기여하고 있는 오픈소스 Service Mesh 구현체<br/>
          Control Plane - Data Plane 구조로 동작<br/>
          kubernetes에 최적화한다는 점에서 linkerd와 차이가 있음<br/>
          신규 프로젝트로 미성숙 단계로 보이지만 linkerd를 잘 운영하고 있다는 점에서 관심있게 보고 있음



# SOA - ESB와 비교

* Service Oriented Architecture(SOA)는 비즈니스 로직에 집중하고 도메인 중심으로 서비스를 분화하는 등등, MicroService Architecture와 유사한 점이 많음

* SOA는 분산처리 환경에서 발생하는 문제를 해결하기 위해 Enterprise Service Bus(ESB)를 도입함

* <b>분산 처리 환경에서의 문제를 기본 Application의 외부에서 해결하려고 한 점</b>이 ESB와 Service Mesh의 유사한 점

* ESB는 중앙집중형으로 공통 기능의 비대화에 따른 문제를 제대로 해소하지 못함<br/>
  Service Mesh는 각 MicroService 앞단에 경량화 Proxy를 배치하는 방법으로 공통 기능 처리를 분산화함



# Service Mesh의 장단점

* 장점
    + 기능을 어플리케이션 외부에 구현하며 재사용 가능
    + MicroService Architecture를 도입하면서 발생한 런타임 복잡성 이슈를 해결함
    + 어플리케이션 개발시 언어와 미들웨어 등에 종속성을 제거함

* 단점
    + 시스템의 런타임 인스턴스 수가 크게 증가함(최소 2배수)
    + 서비스 간 통신에 네트워크 레이어가 추가됨
    + 신기술. 구현체가 Release 될 때까지 시간이 필요함




출처 - http://tech.cloudz-labs.io/posts/service-mesh/
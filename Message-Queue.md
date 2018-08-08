
* 메시지 지향 미들웨어(Message Oriented Middlewware: MOM) 
    + 비 동기 메시지를 사용하는 다른 응용 프로그램 사이에서 데이터의 송수신을 의미함
    + MOM을 구현한 시스템을 Message Queue: MQ라고 함
    + MQ는 별도의 공정 작업을 연기할 수 있는 유연성을 제공하여 SOA(Service Oriented Architecture)의 개발에 도움을 줌

* 프로그래밍에서의 MQ
    + 프로세스 또는 프로그램 인스턴스가 데이터를 서로 교환할 때 사용하는 방법<br/>
      데이터를 교환할 때 시스템이 관리하는 MQ를 이용하는 것이 특징
    + 서로 다른 프로세스나 프로그램 사이에 메시지를 교환할 때 AMQP(Advanced Message Queueing Protocol)을 이용

* AMQP(Advanced Message Queueing Protocol)
    + 메시지 지향 미들웨어를 위한 Open standard application layer protocol
    + AMQP를 이용하면 다른 벤더 사이에 메시지를 전송하는 것이 가능함
    + JMS(Java Message Service)가 API를 제공하는 것과 달리 AMQP는 wire-protocol을 제공함<br/>
      wire-protocol은 octet stream을 이용해서 다른 네트워크 사이에 데이터를 전송할 수 있는 포멧

* MQ의 장점
    + 비동기(Asynchronous) : Queue에 넣기 때문에 나중에 처리할 수 있음
    + 비동조(Decoupling) : 애플리케이션과 분리할 수 있음
    + 탄력성(Resilience) : 일부가 실패 시 전체에 영향을 받지 않음
    + 과잉(Redundancy) : 실패할 경우 재실행 가능
    + 보증(Guarantees) : 작업이 처리된 걸 확인할 수 있음
    + 확장성(Scalable) : 다수의 프로세스들이 큐에 메시지를 보낼 수 있음

* Message Queuing은 대용량 데이터를 처리하기 위한 배치 작업이나, 채팅 서비스, 비동기 데이터를 처리할 때 사용 

* MQ 사용처
    + 다른 곳의 API로부터 데이터 송수신 가능
    + 다양한 애플리케이션에서 비동기 통신을 할 수 있음
    + 이메일 발송 및 문서 업로드 기능
    + 많은 양의 프로세스들을 처리할 수 있음

* JMS vs AMQP
    + AMQP는 ISO 응용 계층의 MOM 표준
    + JMS는 MOM를 자바에서 지원하는 표준 API(JMS != AMQP)
    + JMS는 다른 자바 애플리케이션들끼리 통신이 가능하지만 다른 MOM의 통신을 불가능함(AMQP, SMTP 등)
    + ActiveMQ의 JMS 라이브러리를 사용한 자바 애플리케이션들끼리 통신이 가능<br>
      다른 자바 애플리케이션(ActiveMQ를 사용 안함)의 JMS와는 통신할 수 없음
    + AMQP는 프로토콜만 맞다면 다른 AMQP를 사용한 애플리케이션끼리 통신이 가능함
    + JMS 라이브러리엔 AMQP를 지원하지 않음



# RabbitMQ

* AMQT 프로토콜을 구현해놓은 프로그램

* 신뢰성 - 안정성과 성능을 충족할 수 있도록 다양한 기능 제공

* 유연한 라우팅 - Message Queue가 도착하기 전에 라우팅되며 플러그인을 통해 더 복잡한 라우팅 가능

* 클러스터링 - 로컬 네트워크에 있는 여러 RabbitMQ 서버를 논리적으로 클러스터링할 수 있고 논리적인 브로커도 가능함

* 관리 UI가 있어 편하게 관리 가능

* 거의 모든 언어와 운영체제 지원

* 오픈 소스이며 상업적 지원



# ActiveMQ

* 풀 자바 메시지 서비스(JMS) 클라이언트와 함께 자바로 만든 오픈 소스 메시지 브로커

## 주요 특성들

* 다양한 언어 환경의 클라이언트들과 프로토콜을 지원하여, Java, C, C++, C#, Ruby, Perl, Python, 그리고 PHP 클라이언트들을 지원함

* OpenWire를 통해 고성능의 Java, C, C++, C# 클라이언트 지원

* Stomp를 통해 C, Ruby, Perl, Python, PHP 클라이언트가 다른 인기있는 메시지 브로커들과 마찬가지로 ActiveMQ에 접근 가능

* Message Groups, Virtual Destinations, Wildcards와 Composite Destinations 지원

* JMS 1.1과 J2EE 1.4를 완벽하게 지원하며, transient, persistent, transactional, 그리고 XA 메시징을 지원

* Spring 지원으로 ActiveMQ는 Spring 애플리케이션에 매우 쉽게 임베딩될 수 있으며<br/>
  Spring의 XML 설정 메커니즘에 의해 쉽게 설정됨.

* Geronimo, JBoss 4, GlassFish, 그리고 WebLogic과 같은 인기있는 J2EE 서버들과 함께 테스트 됨.
    + Inbound와 Outbound 메시징을 위한 JCA 1.5 Resource Adapter를 포함하여 ActiveMQ가 J2EE 1.4 호환 서버에 자동 배치됨.

* In-VM, TCP, SSL, NIO, UDP, Multicast, JGroups, 그리고 JXTA Transport들과 같은 플러그인 가능한 전송 프로토콜들을 지원

* 고성능의 저널을 사용할 때에 JDBC를 사용하여 매우 빠른 Persistence 지원

* 고성능의 클러스터링, 클라이언트-서버, 피어 기반 통신을 지원하기 위한 설계

* REST API를 통해 웹 기반 메시징 API 지원

* 웹 브라우저가 메시징 도구가 될 수 있도록, Ajax를 통해 순수한 DHTML을 사용한 웹 스트리밍 지원

* Axis를 지원하여, ActiveMQ가 Apache Axis 런타임에 쉽게 통합됨.

* In-memory JMS Provider로 사용될 수 있음. 이는 JMS를 사용한 단위 테스트에 적합한 솔루션 제공

* STOMP, AMQP, MQTT, Openwire, SSL, and WebSockets



# ZeroMQ

* 메시징 라이브러리
    + 많은 수고를 들이지 않고도 복잡한 커뮤니케이션 시스템을 설계할 수 있도록 해줌

* 임베디드 네트워킹 라이브러리이지만, 동시성 프레임워크와 같은 역할을 함
    + in-process, inter-process, TCP, and multicat처럼 다양한 방식으로 메시지를 전송하는 소켓을 제공함

* Performance가 좋음
    + AMQP처럼 과도하게 복잡한 프로토콜이 없음
    + 신뢰성이 있는 멀티캐스트나 Y-suite IPC 전송같은 효율적인 전송을 활용
    + 지능적인 메시지 묶음을 활용. 이것은 프로토콜 오버헤드뿐만 아니라 시스템 호출을 줄여서 TCP/IP를 효율적으로 활용하게 함

* API가 간단함
    + 소켓 버퍼에 계속 '값을 채워'주어야 하는 생 소켓 방식에 비교하면 메시지를 보내는 것이 정말도 단순함
    + 비동기 send 호출을 부르기만 하면, 메시지를 별도의 스레드의 큐에 넣고 필요한 모든 일을 해줌
    + 비동기 특성으로 인해 애플리케이션은 메시지가 처리되기를 기다리며 시간 낭비하지 않아도 됨
    + 비동기 특성은 이벤트 중심의 프레임웍에도 최적
    + 단순한 와이어 프로토콜은 다양한 전송 프로토콜이 사용된느 요즘에 적합함
    + 메시지를 그냥 Blob으로 보기에 메시지를 어떻게 인코드하든 상관없음

* 확장성
    + 저수준처럼 보이지만 사실은 다양한 기능들을 제공함



# Kafka

* 대용량의 실시간 로그 처리에 특화되어 설계된 메시징 시스템으로써 기존 범용 메시징 시스템대비 TPS가 매우 우수함<br/>
  단, 특화된 시스템이기 때문에 범용 메시징 시스템에서 제공하는 다양한 기능들은 제공되지 않음

* 분산 시스템을 기본으로 설계되었기 때문에, 기존 메시징 시스템에 비해 분산 및 복제 구성을 손쉽게 할 수 있음

* AMQP 프로토콜이나 JMS API를 사용하지 않고 단순한 메시지 헤더를 지닌 TCP기반의 프로토콜을 사용하여<br/>
  프로토콜에 의한 오버헤드를 감소시킴

* Producer가 broker에게 다수의 메시지를 전송할 때 각 메시지를 개별적으로 전송해야하는 기존 메시징 시스템과는 달리,<br/>
  다수의 메시지를 batch형태로 broker에게 한 번에 전달할 수 있어 TCP/IP 라운드트립 횟수를 줄일 수 있음

* 메시지를 기본적으로 메모리에 저장하는 기존 메시징 시스템과는 달리 메시지를 파일 시스템에 저장함
    + 파일 시스템에 메시지를 저장하기 때문에 별도의 설정을 하지 않아도 데이터의 영속성(durability)이 보장됨
    + 기존 메시징 시스템에서는 처리되지 않고 남아있는 메시지의 수가 많을 수록 시스템의 성능이 크게 감소하였으나,<br/>
      Kafka에서는 메시지를 파일 시스템에 저장하기 때문에 메시지를 많이 쌓아두어도 성능이 크게 감소하지 않는다.<br/>
      또한 많은 메시지를 쌓아둘 수 있기 때문에,<br/>
      실시간 처리뿐만 아니라 주기적인 batch작업에 사용할 데이터를 쌓아두는 용도로도 사용할 수 있음
    + Consumer에 의해 처리된 메시지(acknowledged message)를 곧바로 삭제하는 기존 메시징 시스템과는 달리<br/>
      처리된 메시지를 삭제하지 않고 파일 시스템에 그대로 두었다가 설정된 수명이 지나면 삭제함.<br/>
      처리된 메시지를 일정 기간동안 삭제하지 않기 때문에 메시지 처리 도중 문제가 발생하였거나<br/>
      처리 로직이 변경되었을 경우 consumer가 메시지를 처음부터 다시 처리(rewind)하도록 할 수 있음

* 기존의 메시징 시스템에서는 broker가 consumer에게 메시지를 push해 주는 방식인데 반해,<br/>
  Kafka는 consumer가 broker로부터 직접 메시지를 가지고 가는 pull 방식으로 동작한다.<br/>
  따라서 consumer는 자신의 처리능력만큼의 메시지만 broker로부터 가져오기 때문에 최적의 성능을 낼 수 있다.
    + 기존의 push 방식의 메시징 시스템에서는 broker가 직접 각 consumer가 어떤 메시지를 처리해야 하는지 계산하고<br/>
      어떤 메시지를 처리 중인지 트랙킹하였는데, Kafka에서는 consumer가 직접 필요한 메시지를 broker로부터 pull하므로<br/>
      broker의 consumer와 메시지 관리에 대한 부담이 경감되었다
    + 메시지를 pull 방식으로 가져오므로, 메시지를 쌓아두었다가 주기적으로 처리하는 batch consumer의 구현이 가능

* Queue의 기능은 기존의 JMS나 AMQP 기반의 RabbitMQ(데이타 기반 라우팅,페데레이션 기능등)등에 비해서는 많이 부족하지만<br/>
  대용량 메세지를 지원할 수 있는 것이 가장 큰 특징이다. 특히 분산 환경에서 용량 뿐 아니라, 복사본을 다른 노드에 저장함으로써<br/>
  노드 장애에 대한 장애 대응 성을 가지고 있기 때문에 용량에는 확실하게 강점
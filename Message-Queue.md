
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


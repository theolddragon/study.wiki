* Try-Confirm/Cancel

* [DZone](https://dzone.com/)의 [Transactions for the REST of Us](https://dzone.com/articles/transactions-for-the-rest-of-us) 

* 분산된 REST 시스템들 간의 트랜잭션을 HTTP와 REST 원칙으로 접근하여 해결하는 방법

* 관계형 데이터베이스에서 트랜잭션을 제어하는 방법과 유사함

* REST API 호출은 한 번에 끝내는 것이 아니라 2번(Try, Confirm)에 걸쳐 하게 됨
    + 트랜잭션의 all-or-nothing을 TCC는 REST API를 호출을 시도(Try)하고 전부 확정(Confirm)하거나 전부 취소(Cancel) 함
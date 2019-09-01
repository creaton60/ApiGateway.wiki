### 개요
* Spring Cloud Gateway의 Option 과 활용법에 대해 깊이 공부한다
* Spring Cloud Gateway Reference 를 활용한다
* URL : https://cloud.spring.io/spring-cloud-gateway/reference/html

### 용어정리 
* Route :
  * 게이트웨이의 기본 빌딩된 블록을 라우팅
  * ID, URI, Predicate Factory, Filter Factory 로 정의 할 수 있음
  * Predicate 가 true 이면 라우팅에 매칭됨

* Predicate : Java 8 의 Predicate 를 지칭함
  * 참고 API URL : https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html
  * Input Type 은 Spring 의 ServerWebExchange
  * 헤더 또는 매개변수의 모든 Type 을 ServerWebExchange 로 일치 가능

* Filter : 
  * 특정 Factory 로 구성된 SpringGatewayFilter 인스턴스
  * 응답 및 요청의 다운 스트림을 전송하기 전 또는 후에 수정이 가능


### 동작원리
* Spring Cloud Gateway Diagram <br/>
![Spring Cloud Gateway Diagram](https://s3.ap-northeast-2.amazonaws.com/image.creaton60.com/Spring-Cloud-Gateway.png)

### [[Route Predicate Factories]]

### [[GatewayFilter Factories]]

### [[Global Filters]]
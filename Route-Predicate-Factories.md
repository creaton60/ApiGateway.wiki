* Spring Cloud Gateway 는 Spring WebFlux Handler Mapping을 통해서 라우팅을 인프라의 일부로 일치시킴
  * Spring WebFlux HandlerMapping : https://docs.spring.io/spring/docs/current/spring-framework-reference/web-reactive.html#webflux-special-bean-types
  * 우리가 흔히 알고 있는 RequestMapping 등이 이에 해당한다.

* After Route Predicate Factory
  * 날짜 시간을 parameter 로 사용함
  * 이 predicate 는 현재 날짜 시간 이후에 발생하는 요청과 일치합니다.
  * yaml
    * application.yaml
      ```
       spring:
          cloud:
            gateway:
            routes:
               - id: after_route
                uri: https://example.org
            predicates:
               - After=2017-01-20T17:42:47.789-07:00[America/Denver]
      ```

* Before Route Predicate Factory
  * 날짜 시간을 parameter 로 사용함.
  * 현재 시간 이전에 발생하는 요청과 일치함.
  * yaml
    * application.yaml
      ```
      spring:
        cloud:
          gateway:
          routes:
             - id: before_route
               uri: https://example.org
               predicates:
             - Before=2017-01-20T17:42:47.789-07:00[America/Denver]
      ```

* Between Route Predicate Factory
  * 2개의 날짜 시간 parameter 를 사용함.
  * datetime1 이후 및 datetime2 이전에 발생한 Request 와 일치함.
  * yaml
    * application.yaml
      ```
       spring:
          cloud:
            gateway:
               routes:
                   - id: between_route
                     uri: https://example.org
                     predicates:
                     - Between=2017-01-20T17:42:47.789-07:00[America/Denver], 2017-01-21T17:42:47.789-07:00[America/Denver]
      ```

* Cookie Route Predicate Factory
  * 쿠키 이름과 정규식의 두가지 파라미터를 사용함.
  * 주어진 이름을 가진 쿠키와 일치하고 Value 는 정규식과 일치함.
  * yaml
    * application.yaml
      ```
       spring:
         cloud:
           gateway:
               routes:
                 - id: cookie_route
                   uri: https://example.org
                   predicates:
                   - Cookie=chocolate, ch.p
      ```

* Header Route Predicate Factory
  * 헤더 이름과 정규 표현식의 2가지 파라미터를 사용함.
  * 주어진 이름을 가진 헤더와 일치하고 Value 는 정규식과 일치해야 합니다.
  * yaml
    * application.yaml
      ```
       spring:
          cloud:
            gateway:
                routes:
                    - id: header_route
                     uri: https://example.org
                     predicates:
                      - Header=X-Request-Id, \d+
       ```

* Host Route Predicate Factory
  * 호스트 이름 패턴 목록을 하나의 파라미터로 사용함.
  * Token 으로 . 사용 (Ant 스타일 패턴)
  * Host 는 패턴과 일치하는 해더와 일치함.
  * yaml
    * application.yaml
      ```
       spring:
           cloud:
             gateway:
                routes:
                   - id: host_route
                     uri: https://example.org
                     predicates:
                     - Host=**.somehost.org,**.anotherhost.org
      ```

* Method Route Predicate Factory
  * 하나의 매개변수를 사용 , 일치하는 Http 메소드를 사용함.
  * yaml
    * application.yaml
      ```
        spring:
           cloud:
            gateway:
               routes:
                 - id: method_route
                   uri: https://example.org
                   predicates:
                     - Method=GET
      ```

* Path Route Predicate Factory
  * 스프링 PathMatcher패턴 목록과 Optional flag를 사용 matchOptionalTrailingSeparator 함.
    * 참조 : 
      ```
        https://github.com/spring-projects/spring-framework/blob/master/spring-web/src/main/java/org/springframework/web/util/pattern/PathPatternParser.java
      ```
  * 이러한 변수에 보다 쉽게 접근하기 위해 Util 을 사용할 수 있음.
    ```
     Map<String, String> uriVariables = ServerWebExchangeUtils.getPathPredicateVariables(exchange);

     String segment = uriVariables.get("segment"); 
    ```

* Query Route Predicate Factory
  * 두 개의 매개 변수 (필수 param및 선택적)를 사용 -> regexp 
  * yaml
    * application.yaml
      ```
       spring:
          cloud:
            gateway:
              routes:
                - id: query_route
                  uri: https://example.org
                  predicates:
                   - Query=baz
      ```

* RemoteAddr Route Predicate Factory
  * CIDR 표기법 (IPv4 또는 IPv6) 문자열 등의 목록 (최소 크기 1) 소요 
    * (192.168.0.1/16( 192.168.0.1IP 주소이고, 16서브넷 마스크이다))
  * yaml
    * application.yaml
      ```
       spring:
         cloud:
          gateway:
            routes:
               - id: remoteaddr_route
                 uri: https://example.org
                 predicates:
                 - RemoteAddr=192.168.1.1/24
      ```

* Weight Route Predicate Factory
  * 두개의 parameter group 과 가중치를 가짐
  * 가중치는 parameter group 당 계산 됨
  * yaml
    * application.yaml
      ```
       spring:
          cloud:
            gateway:
               routes:
                  - id: weight_high
                    uri: https://weighthigh.org
                    predicates:
                    - Weight=group1, 8
                  - id: weight_low
                    uri: https://weightlow.org
                    predicates:
                    - Weight=group1, 2
      ```
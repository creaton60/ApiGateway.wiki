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
  
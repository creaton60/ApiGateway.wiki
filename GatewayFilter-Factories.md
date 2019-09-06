* AddRequestHeader GatewayFilter Factory
  * name 과 value 를 parameter 로 사용
  * yaml
    * application.yaml
      ```
       spring:
         cloud:
          gateway:
             routes:
               - id: add_request_header_route
                 uri: https://example.org
                 filters:
                 - AddRequestHeader=X-Request-Foo, Bar
      ```
  * X-Request-Foo:Bar일치하는 모든 요청에 ​​대해 다운 스트림 요청의 헤더에 헤더가 추가
  * 경로 또는 호스트를 일치시키는 데 사용되는 URI 변수를 알고 있음.
  * URI 변수는 value 로 활용, expended 타이밍은 runtime
    * application.yaml
      ```
       spring:
         cloud:
          gateway:
            routes:
                - id: add_request_header_route
                  uri: https://example.org
                  predicates:
                  - Path=/foo/{segment}
                  filters:
                  - AddRequestHeader=X-Request-Foo, Bar-{segment}
      ```

* AddResponseHeader GatewayFilter Factory
  * name 을 parameter 로 활용
  * yaml
    * application.yaml
      ````
      spring:
        cloud:
         gateway:
           routes:
           - id: add_response_header_route
             uri: https://example.org
             filters:
             - AddResponseHeader=X-Response-Foo, Bar
      ````
    * X-Response-Foo:Bar 와 일치하는 모든 요청에 대해 down stream request 의 쿼리 문자열 추가
    * 경로 또는 호스트를 일치시키는 데 URI Value 활용, URI 변수는 Value 로 사용될 수 있고 Runtime 시 Expended
    * application.yaml
      ````
       spring:
         cloud:
          gateway:
            routes:
               - id: add_response_header_route
                 uri: https://example.org
                 predicates:
                 - Host: {segment}.myhost.org
                 filters:
                 - AddResponseHeader=foo, bar-{segment}
      ``` 

* DedupeResponseHeader GatewayFilter Factory
  * name을 사용하고 strategy는 optional 로 사용함.
  * name 은 공백으로 구분된 header를 포함시킬 수 있음
  * yaml
    * application.yaml
      ````
       spring:
         cloud:
          gateway:
            routes:
               - id: dedupe_response_header_route
                 uri: https://example.org
                 filters:
                  - DedupeResponseHeader=Access-Control-Allow-Credentials Access-Control-Allow-Origin
       ````
   * strategy --> RETAIN_FIRST(default) , RETAIN_LAST, RETAIN_UNIQUE

* Hystrix GatewayFilter Factory
  * Hystrix 기반의 필터 팩토리
  * CircuitBreaker 도입 가능
  * spring-cloud-starter-netflix-hystrix 의존성 추가
  * yaml
    * application.yaml
      ````
       spring:
         cloud:
           gateway:
              routes:
               - id: hystrix_route
                 uri: https://example.org
                 filters:
                 - Hystrix=myCommandName
      ```
  * Hystrix filter 는 선택적으로 fallbackUri 를 Parameter 로 사용할 수 있음
    * application.yaml
      ````
       spring:
         cloud:
           gateway:
              routes:
               - id: hystrix_route
                 uri: lb://backing-service:8088
                 predicates:
                  - Path=/consumingserviceendpoint
                 filters:
                 - name: Hystrix
                 args:
                 name: fallbackcmd
                 fallbackUri: forward:/incaseoffailureusethis
                 - RewritePath=/consumingserviceendpoint, /backingserviceendpoint
      ```

* FallbackHeaders GatewayFilter Factory
  * fallback 에 대한 세부 정보를 추가할 수 있음.
  * yaml
    * application.yaml
````
spring:
  cloud:
    gateway:
      routes:
      - id: ingredients
        uri: lb://ingredients
        predicates:
        - Path=//ingredients/**
        filters:
        - name: Hystrix
          args:
            name: fetchIngredients
            fallbackUri: forward:/fallback
      - id: ingredients-fallback
        uri: http://localhost:9994
        predicates:
        - Path=/fallback
        filters:
        - name: FallbackHeaders
          args:
            executionExceptionTypeHeaderName: Test-Header
````
* MapRequestHeader GatewayFilter Factory

* PrefixPath GatewayFilter Factory

* PreserveHostHeader GatewayFilter Factory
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


* 
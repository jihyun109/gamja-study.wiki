# HTTP(HyperText Transfer Protocol)


웹 상에서 클라이언트와 서버가 데이터를 주고받기 위해 사용하는 통신 프로토콜.

## HTTP 특징

- 비연결성 (Connectionless)
    
    HTTP는 요청과 응답이 완료되면 서버와 클라이언트 간의 연결을 끊는다.
    
    따라서 각 요청은 독립적으로 처리되어 클라이언트가 요청을 보낼 때마다 새로운 연결이 생성된다.
    

- 무상태성(Stateless)
    
    HTTP는 각 요청 사이에 상태를 유지하지 않는다.
    
    즉, 서버는 이전 요청의 정보를 기억하지 않음. 보안 방법 : 쿠키, 세션 등
    

- 텍스트 기반 프로토콜
    
    HTTP 요청과 응답은 사람이 읽을 수 있는 텍스트 형식으로 이루어짐.
    

## HTTP 요청(Request)

클라이언트가 서버로 정보를 요청할 때 사용하는 메시지.

### 구성

- 요청 메서드
    
    서버에서 수행할 작업의 종류를 정의
    
    GET, POST, PUT, DELETE 등
    

- URL
    
    요청 대상 리소스를 나타내는 주소
    

- HTTP 버전
    
    사용중인 HTTP 프로토콜 버전(HTTP/1.1, HTTP/2)
    

- 헤더 (Header)
    
    요청에 대한 부가 정보를 포함하고, 클라이언트와 서버 간의 추가적인 설정을 나타냄.
    

- 본문 (Body)
    
    POST나 PUT 요청에서 전송할 데이터를 포함.
    

## HTTP 응답 (Response)

클라이언트의 요청에 대한 서버의 응답

### 구성

- 상태 코드 (Status Code)
    
    요청이 성공적으로 처리되었는지, 어떤 요류가 발생했는지를 나타냄.
    
- 응답 헤더 (Header)
    
    서버가 제공하는 응답에 대한 추가 정보.
    

- 본문 (Body)
    
    클라이언트가 요청한 데이터(HTML, JSON, XML 등)을 포함.
    

## HTTPS (HyperText Transfer Protocol Secure)

HTTP에 보안 계층(SSL/TLS)을 추가해 데이터가 암호화된 상태로 전송된다.

이를 통해 클라이언트와 서버 간의 통신이 안전하게 보호된다.

# RESTful API

## REST(Representation State Transfer)

분산 시스템, 특히 웹을 위한 소프트웨어 아키텍쳐 스타일 중 하나.

클라이언트-서버 구조에서 리소스(데이터)에 대한 액세스와 조작을 HTTP 프로토콜을 통해 수행.

### REST 주요 원칙

이 원칙을 따르는 웹 서비스를 RESTful하다고 표현함.

- 클라이언트-서버 구조
    
    클라이언트와 서버가 독립적으로 동작하는 구조여야 함.
    
    서로 독립적으로 발전할 수 있어 확작성에 유리.
    
- 자원(Resource)
    
    REST에서는 모든 데이터가 자원으로 취급됨.
    
    자원은 특정 URI(Uniform Resource Identifier)로 식별됨.
    
- HTTP 메서드
    
    HTTP 메서드를 사용해 리소스를 처리.
    
- 무상태성(Stateless)
    
    각 요청은 서버의 상태에 의존하지 않고 처리됨.
    
    각 요청은 독립적이며, 요청에 대한 모든 정보를 요청에 포함해야 함.
    
- 캐시 가능 (Cachable)
    
    응답은 캐시될 수 있어야 함.
    
    (캐시 : 자주 사용되는 데이터를 임시로 저장하여 데이터에 빠르게 접근할 수 있게하는 저장공간 or 기술. 주로 고속 메모리(RAM이나 CPU 캐시)에 저장됨.)
    
    클라이언트는 서버의 응답을 캐시하여 동일한 요청의 반복을 줄이고 서버 부하를 낮출 수 있음.
    
- 인터페이스 일관성 (Uniform Interface)
    
    모든 자원에 대한 접근 방식이 일관되어야 함.
    
    자원을 일관된 인터페이스를 통해 접근하고 조작할 수 있어야 함.
    
    - 인터페이스를 일관성 있게 설계하는 방법
        
        일반적으로 URI는 리소스를 복수형 명사로 표현. (ex. /users)
        
        자원을 URL로 나타내고, 동작은 HTTP 메서드로 나타내야 함.
        
        JSON과 같은 표준 형식으로 응답을 일관되게 제공해야 함.
        
        오류 응답도 일관된 구조로 설계.
        
- 계층 구조
    
    클라이언트는 중간 계층(프록시, 게이트웨이 등)를 거쳐 서버에 요청할 수 있다.
    
    이를 통해 보안, 로드 밸런싱 같은 기능을 추가로 제공할 수 있음.
    
    로드 밸런싱 : 여러 서버에 걸쳐 트래픽을 분산시켜 어플리케이션의 성능, 가용성, 확장성을 높이는 기술. 서버에 전달되는 요청이 많을 때 로드 밸런서가 요청을 균등하게 여러 서버로 분배해 한 서버에 과부하가 걸리지 않도록 관리.
    

## RESTful API

REST 아키텍처 스타일을 따르는 API

### RESTful API의 작동

1. 클라이언트가 서버에 요청 전송. 클라이언트가 API 문서에 따라 서버가 이해하는 방식으로 요청 형식 지정.
2. 서버가 클라이언트를 인증하고 해당 요청을 수행할 수  있는 권한이 클라이언트에 있는지 확인.
3. 서버가 요청을 수신하고 내부적으로 처리.
4. 서버가 클라이언트에 응답 반환.

### RESTful API 클라이언트 요청의 구성 요소

- 고유 리소스 식별자
    
    서버는 고유한 리소스 식별자로 각 리소스를 식별하는데 REST 서비스의 경우 일반적으로 URL을 사용해 리소스 식별을 수행.
    
- 메서드
    
    ex. HTTP 메서드
    
- HTTP 헤더
    
    요청 및 응답의 형식, 요청 상태 등에 대한 메타데이터

### RESTful API 서버 응답의 구성 요소

- 상태 표시줄 (상태 코드)
    - 2XX : 성공
    - 4XX : 클라이언트 오류. 요청이 올바르지 않음.
    - 5XX : 서버 오류. 서버가 응답할 수 없음.
- 메시지 본문
    
    요청 헤더에 포함된 표현 형식을 기반으로 리소스 표현.
    
- 헤더
    
    응답에 대한 메타데이터.
    
# ORM (Object-Relational Mapping)

객체와 관계형 db의 데이터 간의 매핑을 처리하는 기술.

객체와 DB의 관계를 매핑해 데이터베이스와의 상호작용을 객체지향적으로 처리할 수 있도록 도와줌.

## 장점

개발자가 SQL 쿼리를 직접 작성하지 않고 데이터베이스를 다룰 수 있음.

객체지향적 접근만 고려하면 되기 때문에 생산성 증가.

매핑하는 정보가 클래스로 명시되어 있어 유지보수, 리팩토링에 유리

리팩토링 : 결과의 변경 없이 코드의 구조를 재조정하는 것

# JPA (Java Persistence API)

자바에서 ORM을 구현하기 위한 표준 API.

자바 객체를 데이터베이스에 매핑하는 방법을 정의하는 인터페이스.

리포지토리 인터페이스에서 메서드 네이밍 규칙에 따라 네이밍을 해 메서드를 정의하면 내부적으로 자동으로 쿼리를 생성해 DB를 다룰 수 있음.

대표적인 구현체 오픈소스 - Hibernate

## 주요 기능

객체와 데이터베이스 테이블 간의 매핑

내부적으로 데이터베이스 쿼리 생성.


영속성 컨텍스트 관리.

네이티브 SQL 기능을 사용해 관계 매핑이 어렵거나 성능에 대한 이슈가 우려되는 경우 SQL을 직접 작성해 사용할 수도 있음.

# Layered Architecture (계층형 아키텍쳐)

소프트웨어 개발에서 가장 일반적으로 널리 사용되는 아키텍쳐.

각 계층은 어플리케이션 내에서 특정 역할과 관심사(화면 표시, 비즈니스 로직 수행, DB 작업 등) 별로 구분됨.

각 계층은 캡슐화되어있고, 단일 책임을 가짐.

일반적으로 항상 사용자와 상호작용하는 layer(user interaction layer), 처리 layer(processing), 데이터 처리 layer(data processing layer)로 구성되어 있음

장점 : 높은 유지보수성, 각 구성요소를 개별적으로 테스트할 수 있어 테스트기 쉬움.

## 중요 개념

### closed 계층(폐쇄/닫힌 계층)


요청이 한 계층에서 다른 계층으로 이동할 때 반드시 바로 아래 계층을 거쳐야 한다.

- presentation 계층이 Persistence 계층에 직접 접근했을 때 문제점
    - 강한 결합도
        
        Persistence 계층에서 SQL 쿼리나 데이터베이스 구조가 변경될 때 Presentation 계층도 그에 맞게 수정되어야 함.
        
    - 비즈니스 로직이 중복될 수 있음
        
        Presentation layer이 Persistence layer 에 직접 접근하면 Presentation 계층에서도 비즈니스 로직을 수행해야 하는 상황이 발생할 수 있음. 따라서 동일한 로직이 Presentation layer 와 Business Layer 에 중복됨.
        
    - 테스트 및 유지보수 어려움

## 4-Tier Layered Architecture

일반적으로 4계층으로 나눔.

### Presentation Layer

소프트웨어 시스템과의 사용자 상호작용 담당하는 layer.

대표적인 구성요소 : View, Controller

### Application/Business Layer

비즈니스 로직(기능적 요구) 수행을 담당하는 layer.

Persistence Layer에서 데이터를 가져와 비즈니스 로직을 수행하고 그 결과를 Presentation Layer로 전달.

대표적인 구성요소 : Service, Domain Model

Service와 Domain Model을 서로 다른 계층으로 분리하거나 Domain Model을 Layered Architecture와 별개의 것으로 분리하는 경우도있음.

### Persistence Layer

어플리케이션의 영속성을 구현(DB에 저장)하기 위해 데이터 출처와 데이터를 가져오고 다루는 것을 담당하는 layer.

영속성 : 데이터를 생성한 프로그램이 종료되어도 사라지지 않는 데이터의 특성

대표적인 구성요소 : Repository, DAO

### Database Layer

데이터베이스가 위치한 layer

# DAO / DTO / Entity

## DAO (Data Access Object)

DB에 접근하는 역할을 하는 객체

프로젝트의 서비스 모델에 해당하는 부분과 데이터베이스를 연결하는 역할

데이터의 CRUD 기능을 전담하는 오브젝트

- 사용하는 이유
    
    효율적인 커넥션 관리와 보안성
    
    비즈니스 로직을 분리해 도메인 로직으로부터 DB와 관련한 메커니즘을 숨기기 위해 사용
    

## DTO (Data Transfer Object)

데이터를 전달하기 위한 객체

로직을 가지지 않는 순수한 데이터 객체 (getter, setter 메소드만 포함)

여러 layer 간 데이터를 주고 받을 때 사용.

## Entity

실제 DB 테이블과 매핑되는 클래스.

Entity를 기준으로 테이블이 형성됨. → 따라서 Entity를 데이터를 전달하는 클래스로 사용하지 않음.

비즈니스 로직과 getter, setter 메서드를 포함 할 수 있음.

## DTO 와 Entity를 구분해서 사용하는 이유

- 보안 강화
    
    Entity 는 종종 데이터베이스와 직접 매핑되기 때문에 모든 필드를 외부로 노출하면 민감한 정보가 그대로 전달될 수 있음.
    
- 데이터 전송 최적화
    
    DTO를 사용해 필요한 정보만 전달할 수 있음
    
    DTO를 사용하면 API의 요구사항에 맞춰 데이터를 가공할 수 있음
    
    엔티티는 종종 관계형 db를 포함하고 있어 복잡한 구조를 가질 수 있지만 DTO는 필요한 데이터만 포함하기 때문에 더 가벼워 데이터 전송같은 성능에 이점이 있음
    
- 유지보수성
    
    시스템이 커질수록 엔티티의 구조가 변경될 수 있는데 이러한 변경이 있을 때 DTO를 사용하면 API 인터페이스나 다른 데이터 형식이 안정적으로 유지되기 때문에 엔티티 변경에 따라 API 설계를 크게 바꾸지 않아도 됨.
    

# Annotation
자바에서 메타데이터를 코드에 추가하는 방식.

메타 데이터 : 데이터에 대한 정보

코드에 특별한 의미를 부여하거나, 컴파일러, 프레임 워크, 런타임 환경이 코드를 해석하는 방법을 제공하는 도구로 사용됨.

주로 메서드, 클래스, 필드, 변수 등에 붙여 부가적인 정보를 제공하거나 특정 행동을 지시.

### @Controller와 @RestController

- @Controller
    
    주로 웹 애플리케이션에서 뷰(View)를 반환할 때 사용. 즉, JSP, Thymeleaf 같은 템플릿 엔진을 사용해 HTML페이지를 반환하는 경우 주로 사용.
    
    메서드의 반환값은 기본적으로 뷰 이름으로 해석됨. 해당 뷰 이름에 해당되는 HTML 파일을 찾아 렌더링 됨.
    
    데이터(ex. JSON)을 반환하고 싶으면 @ResponseBody 를 추가해야 함.
    
- @RestController
    
    `@Controller`와 `@ResponseBody`를 결합한 역할을 하는 어노테이션
    
    RESTful 웹 서비스를 만들 때 사용됨.
    
    메서드의 반환값은 JSON, XML 등의 데이터 형식으로 반환됨.
    
    응답 결과를 직접 HTTP 응답 본문에 작성해 반환.
    

### @ExceptionHandler

컨트롤러 클래스 내에서 발생할 수 있는 특정 예외를 처리하는 메서드에 사용됨.

`@ControllerAdvice`와 함께 사용하면 애플리케이션 전역에서 발생하는 예외 처리를 할 수 있음.

- 사용 방법
    - 특정 예외 처리
        
        예외 처리 메서드를 생성해 메서드 위에 `@ExceptionHandler`를 붙이고 해당 메서드가 처리할 예외 타입을 지정.
        
        ```java
        // NullPointerException 예외 처리 메서드 예시
        @Controller
        public class MyController {
        
            @ExceptionHandler(NullPointerException.class)
            public ResponseEntity<String> handleNullPointerException(NullPointerException ex) {
                // 예외 발생 시 처리 로직
                return new ResponseEntity<>("Null 값이 발견되었습니다.", HttpStatus.BAD_REQUEST);
            }
        }
        ```
        
    - 글로벌 예외 처리
        
        ```java
        // 모든 컨트롤러에서 발생하는 예외 처리
        @ControllerAdvice
        public class GlobalExceptionHandler {
        
            @ExceptionHandler(Exception.class)
            public ResponseEntity<String> handleAllExceptions(Exception ex) {
                return new ResponseEntity<>("서버에서 오류가 발생했습니다.", HttpStatus.INTERNAL_SERVER_ERROR);
            }
            
            // 특정 예외에 대해 다른 응답을 보내고 싶으면 따로 예외처리를 할 수 있음.
            // 더 구체적인 예외 핸들러가 먼저 호출됨.
            @ExceptionHandler(NullPointerException.class)
            public ResponseEntity<String> handleNullPointerException(NullPointerException ex) {
                return new ResponseEntity<>("Null 값이 발견되었습니다.", HttpStatus.BAD_REQUEST);
            }
        }
        ```
        

### Lombok 어노테이션

아래의 Lombok 라이브러리에서 제공되는 어노테이션을 사용해 간결하게 코드를 작성할 수 있음.

- `@AllArgsConstructor`
    
    모든 필드를 인자로 받는 생성자 자동 생성
    
- `@NoArgsConstructor`
    
    인자가 없는 기본 생성자 자동 생성
    
- `@Getter` , `@Setter`
    
    모든 필드에 대한 getter, setter 메서드를 자동으로 생성.
    

# Spring 예외 처리

**@RestControllerAdvice**(**@ControllerAdvice**)를 사용해 예외처리하는 것이 권장됨.


참고

https://www.oreilly.com/library/view/software-architecture-patterns/9781491971437/ch01.html

https://www.baeldung.com/cs/layered-architecture

https://aws.amazon.com/ko/what-is/restful-api/
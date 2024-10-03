노션이 더 보기 편할 수도 있을 것 같아 노션 링크도 올렸습니다.
[notion 페이지 링크](https://abiding-creek-8c2.notion.site/2-114ee07e34ae8002a997c9f2e885ff7c)

# SOLID

클린코드로 유명한 로버트 마틴이 좋은 객체 지향 설계의 5가지 원칙을 정리한 것

## SRP (Single Responsibility Principle, 단일 책임 원칙)

> 한 클래스는 하나의 책임만 가져야 한다.
> 
<details>
<summary>설명</summary>
    
    하나의 책임은 문맥과 상황에 따라 다르지만, **변경이 있을 때 파급 효과가 적으면 단일 책임 원칙을 잘 따른 것임.**
    
    책임을 너무 적지도 많지도 않게 나누어야 함.
</details>    

## OCP (Open/Closed Principle, 개방-폐쇄 원칙)

> 소프트웨어 요소는 **확장에는 열려**있으나 **변경에는 닫혀**있어야 한다.
> 
<details>
<summary>설명</summary>
    
    기존의 코드를 변경하지 않고 기능을 수정하거나 추가할 수 있도록 설계해야 함.
    
    추상화(인터페이스)와 상속(다형성)을 통해 구현할 수 있음.
</details>

## LSP (Liskov Substitution Principle, 리스코프 치환 원칙)

> 상위 타입 객체를 **하위 타입 객체로 치환해도 정상적으로 동작**해야 한다.
> 
<details>
<summary>설명</summary>
    
    **상속관계가 아닌 클래스들을 상속관계로 설정하면, 이 원칙이 위배**됨 (**재사용 목적**으로 사용하는 경우)
    
    ex) 자동차 인터페이스의 엑셀은 앞으로 가라는 기능인데 뒤로 가게 구현하면 LSP 위반.

</details>    

## ISP (Interface Segregation Principle, 인터페이스 분리 원칙)

> 클라이언트는 자신이 사용하지 않는 메서드에 의존하지 않아야 한다.
> 
<details>
 <summary>설명</summary>
    
    하나의 거대한 인터페이스를 구현하는 것보다, 구체적인 역할에 맞는 작은 인터페이스들을 여러 개로 나누는 것이 좋음.
    
    ex) 자동차 인터페이스 → 운전 인터페이스, 정비 인터페이스로 분리.
    
    사용자 클라이언트 → 운전자 클라이언트, 정비사 클라이언트로 분리 가능.
    
    ⇒ 정비 인터페이스 자체가 바뀌어도 운전자 클라이언트에 영향을 주지 않는다.
    
    ⇒ 인터페이스가 명확해지고, 대체 가능성이 높아짐.
</details>

## DIP (Dependency Inversion Principle, 의존관계 역전 원칙)

> 고수준 모듈은 저수준 모듈에 의존해서는 안 된다.
> 
<details>
<summary>설명</summary>
    
    프로그래머는 추상화된 인터페이스에 의존해야지, 구현체에 의존하면 안됨.
    
    구현에 의존하지 않고, 역할에 의존하게 해야함.
    
    클라이언트가 인터페이스에 의존해야 유연하게 구현체를 변경할 수 있음.
    
    의존성 주입은 DIP를 따르는 방법 중 하나임.
    
    ex) `MeberRepository m = new MemoryMemberRepository();` 
    
    `MemberServie` 가 구현클래스를 직접 선택. → `MemberServie` 가 `MeberRepository` 와 `MemoryMemberRepository` 를 의존 → DIP 위반.
    
    ⇒ 해결 방법 : 의존성 주입
    
</details>

---

# Bean

> 스프링 IoC(Inversion of Control) 컨테이너에 의해 생성되고 관리되는 자바 객체.
> 

## IoC 컨테이너 ( = DI 컨테이너)

> 애플리케이션에서 필요한 모든 객체(빈, Bean)를 생성하고 관리.
빈의 스코프 관리, 의존성 자동으로 주입.
AOP 기능 처리.
> 

## Bean 등록 방법

(어노테이션, 자바 설정 파일을 통한 방법이 많이 사용됨.)

- 어노테이션을 통한 빈 등록
    
    클래스에 특정 어노테이션을 추가하면 스프링이 자동으로 빈을 생성하고 관리.
    
    - 스프링이 자동으로 관리하는 빈(Bean)으로 등록하는 클래스에 붙이는 어노테이션
        - `@Component`: 모든 스프링 빈에 사용할 수 있는 기본 어노테이션.
        - `@Service`: 서비스 레이어에서 사용.
        - `@Repository`: 데이터베이스와의 상호작용을 처리하는 DAO 클래스에 사용.
        - `@Controller`: MVC 구조의 컨트롤러 클래스에서 사용.

- 자바 설정 파일을 통한 빈 등록
    
    ‘어노테이션을 통한 빈 등록’ 방식과 결합되어 많이 사용됨.
    
    ```java
    @Configuration
    public class AppConfig {
        
        @Bean
        public PaymentService paymentService() {
            return new PaymentService();
        }
    }
    ```
    
    ⇒ Configuratioin 클래스에서 `@Bean` 을 사용해 등록.
    

- XML을 통한 빈 등록
    
    ```xml
    <bean id="paymentService" class="com.example.PaymentService"/>
    ```
    

## Bean의 생명 주기

1. **생성**: 스프링 컨테이너가 빈 생성.
2. **의존성 주입**: 생성된 빈에 필요한 의존성을 주입.
3. **초기화**: 빈의 초기화 작업 수행(`@PostConstruct`를 통해 실행).
4. **사용**: 빈이 애플리케이션에서 사용됨.
5. **소멸**: 빈의 사용이 끝나면 스프링 컨테이너에 의해 소멸됨(`@PreDestroy`를 통해 정리).

## Bean의 스코프(Scope)

> 스프링이 빈의 생명 주기를 어떻게 관리할지 결정하는 요소.
기본적으로 Singletone)으로 관리됨.
> 

- 주요 스코프
    - **singleton**: 스프링 컨테이너 내에서 단일 인스턴스로 관리됨.
    - **prototype**: 요청 시마다 새로운 인스턴스가 생성됨.
    - **request**: 웹 애플리케이션에서 HTTP 요청마다 하나의 빈이 생성됨.
    - **session**: HTTP 세션마다 하나의 빈이 생성됨.
    - **application**: 서블릿 컨텍스트 당 하나의 빈이 생성됨.

<details>
<summary>
예시</summary>

```java
@Component
@Scope("prototype")
public class PrototypeBean {
		// ...
}
```
</details>

## Bean의 의존성 주입

스프링 컨테이너에 의한 의존성 주입을 통해 스프링 컨테이너에 등록된 객체 중 필요한 객체를 주입받음.

- 의존성
    
    한 객체가 원하는 기능을 수행하기 위해 다른 객체의 기능을 필요로 하는 것을 객체에 의존한다 라고 함.
    
    의존성↑ ⇒ 결합도↑(코드 수정 어려움, 재사용성↓)
    <details>
    <summary>
    의존성 예시</summary>
        
        ```java
        class OrderService {
            private PaymentService paymentService;
        
            public OrderService() {
                this.paymentService = new PaymentService();
            }
        
            public void placeOrder(Order order) {
                paymentService.processPayment(order);
            }
        }
        ```
        
        `OrderService`는 `PaymentService`를 직접 생성하고 사용하기 때문에, `OrderService`는 `PaymentService`에 의존적.
        
        `PaymentService`의 변경이 생기면 `OrderService`도 수정이 필요할 수 있음.
        
    </details>    
- 의존성 주입
    
    객체 간에 직접 의존하지 않고 외부에서 필요한 의존성을 주입받아서 사용하는 디자인 패턴.
    

- 의존성 주입 장점
    - **자동화된 객체 관리**: 객체의 생명주기를 자동으로 관리해줌.
    - **결합도 감소**: 객체가 직접 다른 객체를 생성하지 않고, 외부에서 주입받기 때문에 결합도가 낮아짐.
    - **테스트 용이성**: 모의 객체(Mock)를 주입해 단위 테스트를 쉽게 수행할 수 있음.
    
    ⇒ 유지보수성, 확장성 ↑
    

### 의존성 주입 방법

- 어노테이션 기반 주입
    - `@Autowired`  : 스프링이 객체를 자동으로 주입하도록 하는 어노테이션
        
        <details>
        <summary>예시</summary>
        
        ```java
        @Service
        public class OrderService {
        
            @Autowired
            private PaymentService paymentService;
        
            public void placeOrder(Order order) {
                paymentService.processPayment(order);
            }
        }
        ```
        
        → 스프링이 `PaymentService` 객체를 자동으로 주입.
        <details>
- 생성자 주입
    
    스프링이 생성자를 통해 자동으로 의존성 주입.
    <details>
    <summary>예시</summary>
        
        ```java
        @Service
        public class OrderService {
        
            private final PaymentService paymentService;
        
            // 생성자 주입
            public OrderService(PaymentService paymentService) {
                this.paymentService = paymentService;
            }
        
            public void placeOrder(Order order) {
                paymentService.processPayment(order);
            }
        }
        ```
    </details>        

- 세터 주입
    
    세터 메서드에 `@Autowired` 를 붙여 의존성 주입.
    <details>
    <summary>예시</summary>
        
        ```java
        @Service
        public class OrderService {
        
            private PaymentService paymentService;
        
            @Autowired
            public void setPaymentService(PaymentService paymentService) {
                this.paymentService = paymentService;
            }
        
            public void placeOrder(Order order) {
                paymentService.processPayment(order);
            }
        }
        ```
    <details>

- **Spring에서의 일반적인 사용 방법 :** `@RequiredArgsConstructor` 을 사용한 생성자 주입 방법.
    
    `@RequiredArgsConstructor` 를 사용해 `final` 이 붙은 필드에 대한 생성자를 자동 생성해 스프링이 생성자를 통해 의존성 주입.
    <details>
    <summary>예시</summary>
        
        ```java
        import lombok.RequiredArgsConstructor;
        import org.springframework.stereotype.Service;
        
        @Service
        @RequiredArgsConstructor
        public class PostServiceImpl implements PostService {
            private final PostRepository postRepository;
        
            @Override
            public void someMethod() {
                postRepository.findAll();
            }
        }
        ```
    </details>        

---

# 영속성과 트렌잭션

## 영속성

> 데이터가 일시적인 메모리(RAM)이 아닌, 영구적으로 저장되는 특성.
> 

## ORM

> Object-Relational Mapping
객체와 관계형 db의 데이터 간의 매핑을 처리하는 기술.
> 
> 
> 객체와 DB의 관계를 매핑해 데이터베이스와의 상호작용을 객체지향적으로 처리할 수 있도록 도와줌.
> 

- 장점
    - 개발자가 SQL 쿼리를 직접 작성하지 않고 데이터베이스를 다룰 수 있음.
    - 객체지향적 접근만 고려하면 되기 때문에 생산성 증가.
    - 매핑하는 정보가 클래스로 명시되어 있어 유지보수, 리팩토링에 유리
        
        리팩토링 : 결과의 변경 없이 코드의 구조를 재조정하는 것
        

## JPA

> Java Persistence API
ORM 프레임워크.
> 

- 주요 기능
    - 객체와 데이터베이스 테이블 간의 매핑
    - 내부적으로 데이터베이스 쿼리 생성.
<details>
        - <summary>설명</summary>
            
            Repository 인터페이스에서 메서드 네이밍 규칙에 따라 메서드를 정의하면 자바 객체와 데이터베이스 테이블 간의 매핑을 자동으로 처리. SQL문을 작성하지 않아도 내부적으로 자동으로 쿼리를 생성해 객체를 데이터베이스에 쉽게 영속화할 수 있게 도와줌.
</details>            
    - 트랜젝션 관리

### 트랜잭션 관리

- **Transaction** (트랜잭션)
    
    데이터베이스에서 수행되는 일련의 작업(Operations)를 묶어 하나의 논리적인 작업 단위로 처리하는 것.
    
    데이터의 무결성과 안정성을 보장하기 위해 필수.
    
    **ACID 속성**을 따름.
    
    - **ACID 속성**
        - **Atomicity (원자성)**
            
            트랜잭션 내의 모든 작업이 완전히 수행되거나, 전혀 수행되지 않아야 함. 중간에 문제가 발생하면 모든 변경 사항이 롤백(rollback)되어 원래 상태로 되돌아감.
            
        - **Consistency (일관성)**
            
            트랜잭션이 완료되면 데이터베이스는 일관된 상태를 유지해야 함. 트랜잭션이 시작되기 전과 후의 데이터베이스 상태가 모두 유효해야 .
            
        - **Isolation (격리성)**
            
            동시에 실행되는 트랜잭션이 서로에게 영향을 미치지 않도록 보장. 각 트랜잭션은 다른 트랜잭션과 독립적으로 실행되어야 하며, 결과적으로 다른 트랜잭션이 변경한 데이터를 보지 못해야 함.
            
        - **Durability (지속성)**
            
            트랜잭션이 성공적으로 완료되면, 그 결과는 영구적으로 데이터베이스에 기록되어야 함. 시스템 장애가 발생하더라도, 완료된 트랜잭션의 결과는 잃지 않아야 함.
            

- **`@Transactional`**
    
    > 클래스나 메서드에 적용해 트랜잭션의 경계를 정의.
    > 
    
    - `RuntimeException`이나 `Error`인 경우에만 롤백됨.
    - 예외가 `checked`인 경우 : 롤백되지 않음. 필요한 경우 `@Transactional(rollbackFor = Exception.class)`와 같이 설정할 수 있음.
        - Checked exception
            
            컴파일 타임에 체크되는 예외.
            
            ex) `IOException` , `SQLException` , `ClassNotFoundException`  등
            
    
    - 속성
        - **propagation**: 트랜잭션 전파 방식을 정의. 기본값은 `REQUIRED`입니다.
            <details>
            <summary>주요 전파 방식</summary>
                
                ### 1. REQUIRED
                
                - **설명**: 기존의 트랜잭션이 있을 경우 그 트랜잭션을 사용하고, 없으면 새로운 트랜잭션을 생성합니다.
                - **기본값**: `@Transactional`의 기본 전파 방식입니다.
                - **용도**: 가장 일반적인 사용 방식입니다.
                
                ### 2. REQUIRES_NEW
                
                - **설명**: 항상 새로운 트랜잭션을 생성합니다. 기존 트랜잭션이 있다면 일시 중지됩니다.
                - **용도**: 독립적인 작업이 필요할 때 사용합니다. 예를 들어, 로그 기록이나 데이터 기록 시에 사용될 수 있습니다.
                
                ### 3. SUPPORTS
                
                - **설명**: 기존 트랜잭션이 있을 경우에는 그 트랜잭션을 사용하고, 없으면 트랜잭션 없이 실행됩니다.
                - **용도**: 트랜잭션을 사용하지 않아도 되는 메서드에서 사용합니다.
                
                ### 4. MANDATORY
                
                - **설명**: 반드시 기존의 트랜잭션이 있어야 합니다. 만약 트랜잭션이 없다면 `IllegalTransactionStateException` 예외가 발생합니다.
                - **용도**: 트랜잭션이 필수인 상황에서 사용됩니다.
                
                ### 5. NEVER
                
                - **설명**: 항상 트랜잭션 없이 실행됩니다. 만약 트랜잭션이 있다면 `IllegalTransactionStateException` 예외가 발생합니다.
                - **용도**: 트랜잭션을 사용하지 않아야 하는 메서드에서 사용합니다.
                
                ### 6. NOT_SUPPORTED
                
                - **설명**: 트랜잭션이 있는 경우에는 이를 일시 중지하고, 트랜잭션 없이 실행됩니다.
                - **용도**: 트랜잭션을 사용하지 않는 작업에서 사용됩니다.
                
                ### 7. NESTED
                
                - **설명**: 이미 존재하는 트랜잭션 내에서 중첩된 트랜잭션을 생성합니다. 중첩된 트랜잭션은 별도의 커밋과 롤백을 가집니다.
                - **용도**: 일부 작업이 실패할 경우 전체 트랜잭션을 롤백하지 않고, 중첩된 트랜잭션만 롤백하고 싶을 때 사용합니다.
            </details>
        - **isolation**: 트랜잭션의 격리 수준을 설정. 기본값은 `DEFAULT`입니다.
            <details>
            <summary>주요 격리 수중</summary>
                - **READ_UNCOMMITTED** (읽기 미완료)
                    - **설명**: 다른 트랜잭션에서 아직 커밋되지 않은 변경사항을 읽을 수 있습니다. 가장 낮은 격리 수준입니다.
                    - **문제점**: "더러운 읽기(Dirty Read)"가 발생할 수 있습니다. 즉, 트랜잭션이 커밋되지 않은 데이터를 읽을 수 있습니다.
                - **READ_COMMITTED** (읽기 완료)
                    - **설명**: 다른 트랜잭션에서 커밋된 데이터만 읽을 수 있습니다.
                    - **문제점**: "비 повтор되는 읽기(Non-Repeatable Read)"가 발생할 수 있습니다. 즉, 같은 트랜잭션 내에서 동일한 쿼리를 실행했을 때 다른 결과가 나올 수 있습니다.
                - **REPEATABLE_READ** (반복 가능한 읽기)
                    - **설명**: 같은 트랜잭션 내에서 동일한 쿼리를 여러 번 실행할 경우 같은 결과를 보장합니다. 한 트랜잭션에서 데이터를 읽은 후, 다른 트랜잭션이 그 데이터를 수정하더라도 영향을 받지 않습니다.
                    - **문제점**: "팬텀 읽기(Phantom Read)"가 발생할 수 있습니다. 즉, 트랜잭션이 실행되는 동안 새로운 레코드가 추가되면 다음 읽기에서 새로운 데이터를 포함할 수 있습니다.
                - **SERIALIZABLE** (직렬화 가능)
                    - **설명**: 가장 높은 격리 수준으로, 모든 트랜잭션이 순차적으로 실행되는 것처럼 보이도록 보장합니다. 따라서 동시에 실행되는 트랜잭션이 없어야 합니다.
                    - **문제점**: 성능 저하가 클 수 있습니다. 모든 트랜잭션이 직렬적으로 처리되므로 대기 시간이 길어질 수 있습니다.
            </details>
        - **timeout**: 트랜잭션의 타임아웃을 설정.
        - **readOnly**: 트랜잭션을 읽기 전용으로 설정.
        - **rollbackFor**: 롤백할 예외를 지정.

- 트랜잭션 적용 방법
    1. `Configuration`  클래스에 `@EnableTransactionManagement`  추가
        
        스프링 부트를 사용하는 경우 `@SpringBootApplication` 이 이미 `@EnableTransactionManagement` 를 포함하고 있어 별도로 설정할 필요 없음.
        
    2. `@Transactional` 을 사용해 원하는 메서드나 클래스에 트랜잭션 적용.
        
        일반적으로 서비스 레이어에 적용.
        

---

# DB

## ERD

Entity Relationship Diagram

개체(테이블) 간의 관계를 이해하기 쉽게 그림으로 표현한 것

## Key

- primary key(기본 키)
    - 데이터를 식별하는 역할.
    - 중복, null 불가.
    - 변경 불가.

- unique key (고유 키)
    - 중복 불가. null 허용.

- foreign key (외래 키)
    - 테이블 간의 서로 연결 관계를 정의하는 키.
    - 참조 테이블의 primary key나 unique key를 참조.
    - null 허용.

- 복합 키
    - 하나 이상의 키 값을 조합해 만든 키.
    - 여러개의 column으로 하나의 Primary key를 만듦
        <details>
        <summary>예시</summary>
            
            ```sql
            CREATE table TMP_SAMPLE(
            	phone_num varchar(255) not null,
            	opening_date timestamp,
            	insert_date timestamp DEFAULT CURRENT_TIMESTAMP,
            	now_date timestamp DEFAULT CURRENT_TIMESTAMP,
            	primary key(phone_num, insert_date, opening_date)
            ) charset = utf8;
            ```
           </details> 
    - ex) PF : 기본 키이자 외래 키
    
    데이터를 조회하고 조작하는 방식에 따라 복합키를 구성해 사용하기도 함.
    
    ex) 통계성, 기록성 데이터의 경우 ID가 존재하더라도 그 ID를 이용해 데이터를 조작하거나 조회하지 않음.
    

## 관계

- 관계 차수(카디널리티, cardinality)
    
    하나의 개체에 몇 개의 개체가 대응되는지를 표현한 것.
    
    ![image](https://github.com/user-attachments/assets/2885f5d1-f562-4e03-b55d-a229952d9737)
    

- 관계 선택 사양(optionality)
    
    관계가 필수인지 아닌지 표현하는 것.
    
    - ——— (실선) : 부모테이블의 기본키를 자식 테이블에서 기본키로 사용하느 경우
    - - - - - (점선) : 부모테이블의 기본키를 자식 테이블이 가지고는 있으나 기본키로 사용하지 않는 경우

- ERD 도식
    
    ![image](https://github.com/user-attachments/assets/81796bc4-4384-4448-b99b-ead58ec6ca66)
    

## 멍해 페이지 ERD

https://www.erdcloud.com/d/FQYMuXcjaqidHvQKD
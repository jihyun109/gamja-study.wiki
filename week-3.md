

# **쿠키 (Cookie)와 세션 (Session)**

## **쿠키 (Cookie)**

- **정의**: 클라이언트 측에 저장되어 서버로 자동 전송되는 작은 데이터 조각.
- **무상태성 보완**: HTTP의 무상태성(stateless)을 보완, 클라이언트의 인증 정보를 지속적으로 전송해 인증 상태 유지.
- **사용 목적**:
    - **상태 유지**: 로그인 상태 등 세션 관리.
    - **개인화**: 사용자 설정(언어, 테마) 유지.
    - **추적**: 사용자 행동 분석.
- **구성 요소**:
    - 이름, 값, 도메인, 경로(쿠키가 유효한 경로), 만료 시간, 보안 속성 (Secure, HttpOnly).
        - 보안 속성 : 쿠키가 HTTPS 연결을 통해서만 전송되도록 설정하거나, JavaScript에서 접근할 수 없도록 설정할 수 있음.
- **동작**:
    1. 서버가 쿠키 생성 후 클라이언트에게 전달.
        
        서버가 쿠키 생성할 때 쿠키에 세션 ID or 인증 토큰(ex.JWT)을 담음
        
    2. 클라이언트는 쿠키 저장 후 서버 요청 시마다 쿠키 자동 전송.
- **보안 주의사항**:
    - **CSRF** 방지 필요.
        - CSRF (크로스 사이트 요청 위조) :  공격자가 사용자의 쿠키를 이용해 원하지 않는 요청을 보내는 공격 방식.
    - **XSS** 방지: `HttpOnly` 속성 설정.
        - XSS (크로스 사이트 스크립팅) : 악의적인 스크립트가 쿠키에 접근하여 정보를 탈취할 수 있는 공격. `HttpOnly` 속성을 사용해 쿠키에 대한 JavaScript 접근을 차단할 수 있음.

## **세션 (Session)**

- **정의**: 사용자의 상태를 서버에서 유지하고 관리하는 방식.
- **동작**:
    1. **세션 생성**: 서버가 로그인 시 세션 생성.
    2. **세션 ID 발급**: 클라이언트에게 세션 ID 쿠키로 전달.
        
        세션 ID : 사용자를 구분하기 위한 고유한 ID.
        
    3. **세션 저장**: 서버 측에 세션 ID와 세션 정보 저장.
    4. **요청 시 세션 ID 전달**: 클라이언트는 요청 시 세션 ID를 서버에 전달. 서버는 세션 ID를 확인해 해당 사용자의 세션 정보 조회.
    5. **세션 만료**: 일정 시간 후 또는 로그아웃 시 세션 만료.
- **세션 저장소**
    - 서버 메모리 : 기본적인 저장소. 소규모 애플리케이션에 적합. 대규모 트래픽에서 서버 메모리 부담이 될 수 있음.
    - 파일 시스템 : 서버 재시작 시에도 세션을 유지할 수 있음.
    - 데이터베이스 : 세션 정보 영구적 보관 가능. 분산 서버 환경에서 공유할 수 있음.
    - Redis : 빠르게 접근하고 공유할 수 있음.

---

# **Spring Security**

## **세션 기반 인증**

- **기본 동작**: 로그인 시 세션 생성, 클라이언트는 JSESSIONID 쿠키로 서버와 통신.
- **설정**:**예시**:
    - **세션 생성 정책**
        - `ALWAYS`: 항상 새로운 세션 생성.
        - `IF_REQUIRED`: 인증이 필요한 경우에만 세션 생성. (기본 설)
        - `NEVER`: Spring Security가 세션을 생성하지 않지만, 이미 존재하는 세션을 사용할 수는 있음.
        - `STATELESS`: 세션을 생성하거나 사용하지 않음. 주로 JWT와 같은 무상태 방식에서 사용됨.
    - **동시 세션 제한**: 한 사용자의 다중 세션 로그인 제한.
    - **세션 타임아웃**: 일정 시간 후 세션 자동 만료.
    - **세션 공격 방지**: `migrateSession()`, `newSession()`, `none()`.
        - **`migrateSession()`**: 사용자가 인증되면 새로운 세션을 생성하고 기존 세션에서 정보를 복사. (기본 설정)
        - **`newSession()`**: 인증 후 기존 세션을 폐기하고 새 세션을 만듦.
        - **`none()`**: 세션을 그대로 유지.
    
    ```java
    public class SecurityConfig extends WebSecurityConfigurerAdapter {
    		@Override
    		protected void configure(HttpSecurity http) throws Exception {
    				http
    				    .sessionManagement()   // 세션 관리와 관련된 설정
    						    .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED) // 필요 시 세션 생성
    						    .maximumSessions(1)  // 한 사용자는 하나의 세션만 가질 수 있음
    						    .expiredUrl("/session-expired")  // 세션 만료 시 이동할 URL
    						    .sessionCookieConfig()
    						    .name("MYSESSIONID") // 기본 JSESSIONID 대신 커스텀 쿠키 이름
    						    .httpOnly(true) // 자바스크립트를 통해 쿠키에 접근 불가 (XSS 공격 방지)
    							  .secure(true); // HTTPS에서만 쿠키 전송 (중요한 보안 설정)
    		}
    }
    ```
    

## **토큰 기반 인증 (JWT)**

- JWT (JSON Web Token)
    
    JWT는 클라이언트와 서버 간에 정보를 안전하게 전달하기 위한 토큰. 클레임(Claims)라는 JSON 객체를 포함하며, 이 클레임에는 사용자 인증 정보, 권한 정보, 만료 시간 등의 정보가 담김.
    

- JWT 구성 요소
    1. **Header**: 토큰의 유형(JWT)과 사용된 서명 알고리즘(HS256 등)을 정의.
        
        ```json
        {
         "alg" : "HS256",
         "typ" : "JWT"
        }
        ```
        
    2. **Payload**: 실제 데이터(클레임)를 포함하며, 사용자 정보나 권한 정보가 여기에 저장됨. Base64로 인코딩되어 전송되지만 암호화되지 않으므로 민감한 정보는 포함하지 않음.
        
        ```json
        {
        	"sub": "1234567890",
        	"name": "John Doe",
        	"admin": true
        }
        ```
        
    3. **Signature**: 토큰의 무결성을 보장하기 위해 헤더와 페이로드를 합친 후 비밀 키로 해싱해 생성.
        
        ```java
        HMACSHA256(base64UrlEncode(header) + "." + base64UrlEncode(payload), secret)
        ```
        

- **동작**
    1. 로그인 시 서버에서 JWT 발급.
    2. 클라이언트가 JWT를 로컬 저장소 또는 쿠키에 저장.
    3. 요청 시 `Authorization` 헤더에 JWT를 포함해 서버로 전송.
    4. 서버는 JWT의 서명을 검증하고, 유효하면 요청 처리.
    
- **특징**
    - **무상태(Stateless)**: 서버는 세션을 유지할 필요 없이 토큰을 통해 사용자 정보를 파악.
    - **확장성**: 상태를 유지하지 않기 때문에, 수평 확장이 쉬움.
    - **보안성**: 서명된 JWT는 위변조 방지가 가능하지만, 별도의 암호화를 하지 않으면 정보가 노출될 수 있음.
    
- 예시
    
    ```java
    // CSRF(Cross-Site Request Forgery) 공격을 방지하기 위한 보안 설정을 비활성화
    //JWT를 사용하는 경우 CSRF 토큰이 필요 없기 때문에 비활성화하는 것이 일반적
    http.csrf().disable()   
        .sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS)  // 서버 측 세션을 사용하지 않도록 설정  
        .and()
        .authorizeRequests() //특정 URL에 대해 접근 권한을 설정
            .antMatchers("/login", "/register").permitAll()  // /login, /register 경로는 인증 없이 접근할 수 있도록 허용
            .anyRequest().authenticated() // 나머지 모든 요청은 인증이 필요
        .and()
        // JWT 토큰 필터를 UsernamePasswordAuthenticationFilter 앞에 추가하여, JWT 인증 필터가 먼저 동작하도록함.
        // JwtTokenFilter: 요청에서 JWT 토큰을 추출하고 이를 통해 인증을 수행하는 필터
        .addFilterBefore(new JwtTokenFilter(jwtTokenProvider), UsernamePasswordAuthenticationFilter.class);
    ```
    

## **OAuth 2.0**
- **목적**: 주로 권한 부여를 처리하며, 리소스 소유자가 클라이언트 애플리케이션이 특정 리소스에 접근하도록 권한을 부여하는 프로토콜.
- **사용 예**: Facebook, Google 계정을 통해 타 사이트에서 데이터를 가져오거나 공유할 때 권한을 부여. 인증이 아닌 권한 위임에 중점.
- **주요 개념**:
    - **리소스 소유자**: 사용자.
    - **클라이언트**: 데이터 접근을 요청하는 애플리케이션.
    - **권한 서버**: 토큰을 발급하는 서버.
    - **리소스 서버**: 데이터를 저장하는 서버.
    - **Access Token**: 제한된 권한을 가진 접근 토큰.
- **동작**:
    1. 사용자 권한 요청 → 사용자 인증 및 승인 → Access Token 발급.
    2. 클라이언트는 Access Token으로 리소스 요청 → 리소스 제공.

## OpenID Connect (OIDC)

OAuth 2.0을 기반으로 한 인증 프로토콜로, 사용자가 누구인지를 확인하는 데 중점.
- 사용 예: 구글 로그인으로 타 사이트에서 인증, 구글이 사용자 인증을 처리하고 ID 토큰을 전달.

- 주요 개념
    1. **ID Token**: 사용자 정보를 포함하는 JWT 형태의 토큰. 사용자가 누구인지 나타내며, 이를 통해 인증을 수행.
    2. **Access Token**: 리소스 서버에 접근하기 위한 권한을 부여하는 토큰. 주로 OAuth 2.0의 권한 부여 과정에서 사용.
    3. **UserInfo Endpoint**: Access Token을 이용해 사용자의 추가 정보를 얻을 수 있는 API 엔드포인트.
    
- 동작 방식
    1. **사용자 권한 요청**
        
        클라이언트 애플리케이션은 권한 서버로 리다이렉트하여 사용자의 권한을 요청.
        
    2. **사용자 인증 및 승인**
        
        사용자는 권한 서버에서 로그인(인증)을 하고, 클라이언트가 사용자 정보를 확인할 수 있도록 권한을 부여.
        
    3. **ID Token 발급**
        
        권한 서버는 인증이 완료되면 클라이언트 애플리케이션에 **ID Token**을 발급. 이 토큰을 사용해 클라이언트는 사용자의 신원을 확인.
        
    4. **Access Token 발급**
        
        권한 부여에 필요한 **Access Token** 발급. 이를 통해 API에 접근할 수 있습니다.
        
    5. **추가 정보 요청 (선택 사항)**: 클라이언트는 **UserInfo Endpoint**를 호출하여 추가 사용자 정보를 얻을 수 있음.

- OIDC의 특징
    - OAuth 2.0의 권한 부여와 함께 인증 기능을 추가로 제공.
    - 사용자에 대한 인증 정보를 포함한 ID Token을 발급받을 수 있음.
    - **다중 프로바이더 지원**: Google, Facebook, GitHub 같은 인증 제공자를 사용해 간편한 소셜 로그인 구현 가능.

- 장점
    - OAuth 2.0과 결합해 인증과 권한 부여를 동시에 처리.
    - 다양한 클라이언트 애플리케이션(Web, Mobile)에서 활용 가능.
    - ID Token을 통해 간편하게 사용자 인증 상태를 확인.
- 단점
    - OAuth 2.0 기반이므로, 구현이 복잡할 수 있음.
    - Access Token과 ID Token의 유효 기간 관리를 고려해야 함.
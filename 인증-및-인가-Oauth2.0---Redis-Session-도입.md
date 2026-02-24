# 🔎 사용한 기술 설명

night market의 인증 기능은 Spring-Security + OAuth2.0 + Redis Session을 활용하여 구현했습니다.

`보통은 Security + Oauth2-client + Jwt를 사용해서 구현을 하는데, 왜 해당 방식으로 구현했나요?`

- 저희는 Spring-Seucurity를 처음 접했기 때문에, 해당 부분을 학습하며 학습한 결과를 프로젝트에 녹여내고 싶었습니다.  

- 처음 구현을 했을때는 해당 부분을 쉽게 구현을 할 수 있는 Oauth2-client를 사용하여 구현을 했었습니다.  
하지만, Security의 핵심적인 흐름을 모르는 상태에서 그냥 작동만 하는 코드를 구현한 것으로는 "학습한 결과를 프로젝트에 녹여냈다"라고 하기 어려웠기 때문에,  
해당 라이브러리를 사용하지 않고, Security의 기본적인 부분만 사용하여 OAuth2.0을 구현해보자! 라는 생각으로 해당 부분을 다시 설계했습니다.  
- 그로인해 최대한 Security의 기본적인 인증 흐름을 거스르지 않고자 각각의 부분을 상속,구현을 통해 클래스를 구현하고,  
직접 API도 호출해가며 차례차례 구현을 한 결과 "OAuth2" 인증 흐름에 대해 기존 보다 더 깊이 알게 되었습니다.  
(해당 부분에 대해 직접적인 구현은 아래에서 다시 설명하겠습니다.)


`OAuth2.0은 보통 토큰 방식과 함께 구현되는데 세션을 사용하신 이유가 있을까요?`  
- 토큰 방식은 stateless한 특징덕에 서버부하가 적고, 확장성이 좋다는 장점이 있는 반면, 세션에 비해 상대적으로 탈취당할 위험성이 높습니다.  
만약 탈취가 되면, 서버에는 토큰을 제어할 수 있는 수단이 없기 때문에 토큰의 유효시간을 매우 짧게 가져가는 방식으로 위험부담을 줄입니다.  
- 그렇지만 유효시간이 짧아서 사용자가 서비스를 이용하는데 제약이 생길 수 있기 때문에 Refresh Token을 통해 Access Token을 재발급을 해주는 방식으로 발전해왔습니다.   
하지만 이 방식은 서버에서 RefreshToken을 저장하고 있어야한다는 점에서 세션과 크게 다른점을 느끼지 못했습니다.  
- 추가로 클라이언트가 RefreshToken을 가지고 있을 경우 탈취의 위협은 여전히 존재하며,  
서버만 RefreshToken을 가지고 있을 경우에는 DB조회를 통해 Network Resource를 이용할 수 밖에 없기 때문에 이 또한 세션의 단점인 "서버부하가 존재한다"와 다른 점을 느끼지 못했습니다. 그렇기 때문에 세션 방식을 사용했습니다.

# 실제 구현 설명

사용 환경
- SpringBoot 3.5.4
- SpringSecurity 6.5.2

인증 부분은 크게 세가지 흐름으로 나눌 수 있습니다.
1. Oauth2.0을 통한 인증
2. 인증된 사용자에게 세션을 발급
3. 해당 세션을 통해 인증/인가 하는 부분

추가로 작성시점으로 구글로그인만 구현이 되었기 때문에 이를 예시로 설명하겠습니다.

# 1️⃣ OAuth2.0 인증

## Spring Security의 인증 흐름
기본적으로 Spring Security는 아래와 같은 흐름을 통해 사용자 인증을 하게 됩니다.
1. HTTP Requst 인증요청
2. AuthenticationFilter가 인증 되지 않은 Authentication객체 생성
3. AuthenticationManager 호출
4. AuthenticationManager가 넘겨받은 Authentication을 인증할 수 있는 Provider를 찾아서 인증을 요청(위임)한다.
5. AuthenticationProvider에서 Authentication에 대해 실질적인 인증이 이루어진다.
6. Provider에서 처리를 하거나 UserDetailService와 같은 클래스에 DB요청을 통해 일치하는 지 확인하고, 인증에 성공하면 인증된 Authentication 객체를 return 한다.
7. AutheticationFilter는 받은 Authentication객체를 SecurityContext로 감싸고 SecurityContextHolder에 저장한다. 

위에서 언급된 클래스들을 활용하여 필요한 클래스를 구현하면 SpringSecurity의 인증 흐름을 기반으로 원하는 인증 로직을 구현 할 수 있게 됩니다.  
그리하여 `OAuthCallBackFilter`, `AuthenticationGenerator`, `GoogleOAuthAuthenticationProvider`, `OAuthAuthenticationSuccessHandler`등의 클래스들을 구현하여 OAuth 인증흐름을 완성했습니다.

<details>
<summary>OAuth2.0의 흐름</summary> 


1. 해당 서비스에서 소셜로그인 창으로 리디렉션 
   
2. 사용자는 로그인  

3. 로그인을 완료하면 설정해둔 URL로 Callback이 온다.  

4. 해당 callback의 access code를 추출한다.  

5. access code를 통해 리소스 서버에 접근 할 수 있는 Access Token을 발급받음  

6. access token으로 리소스 서버에서 구글 사용자 정보를 가져옴  

7. 구글 사용자 정보를 DB조회하여 있으면 인증(로그인) 없으면 가입  

8. 해당 사용자 정보를 가지며 인증된 Authentication 반환  

</details>



## 직접 만든 구현체 설명

`OAuthController`
- SpringSecurity의 흐름하고는 상관 없지만, OAuth의 흐름을 제어하는 데 필요하여 구현했습니다.
- 주요 역할은 해당 OAuthProvider의 로그인 페이지로 리다이렉션 시키는 것 입니다.
```java
@RestController
@RequestMapping("/api/v1/oauth")
@RequiredArgsConstructor
public class OAuthController {

	private final OAuthProviderProperties properties;

	@GetMapping("/authorization/{oauth}")
	public void redirectToSocialLogin(HttpServletResponse response, HttpSession session,
		@PathVariable("oauth") String oauth) throws IOException {
		String state = generateState();

		String authorizationUrl = properties.getProviders().get(oauth).getSocialLoginUri() +
			"?client_id=" + properties.getProviders().get(oauth).getClientId() +
			"&redirect_uri=" + properties.getProviders().get(oauth).getRedirectUri() +
			"&response_type=code" +
			"&scope=email profile" +
			"&state=" + state;

		session.setAttribute("session_state", state);
		session.setMaxInactiveInterval(300);

		response.sendRedirect(authorizationUrl);
	}

	private String generateState() {
		return UUID.randomUUID().toString();
	}
}
```
- Properties에 provider를 key로 각 값들의 value가 저장되어 있기 때문에
- api/v1/oauth/authorization/{provider} PathVariable을 통해 동적으로 각각의 OAuthProvider의 로그인 창으로 redirection이 가능합니다.  


***


`OAuthCallBackFilter`
- AuthenticationFilter의 역할을 하게 됩니다.
- 특정 url을 처리하기 때문에 `AbstractAuthenticationProcessingFilter`를 통해 구현했습니다.
- 실제 구현부는 아래와 같습니다.

```java
public class OAuthCallbackFilter extends AbstractAuthenticationProcessingFilter {

	private final Map<String, AuthenticationGenerator> generatorMap;

	public OAuthCallbackFilter(List<AuthenticationGenerator> generatorList) {
		super(new AntPathRequestMatcher("/login/oauth2/code/**", "GET"));
		this.generatorMap = generatorList.stream()
			.collect(Collectors.toMap(
				AuthenticationGenerator::getProviderName,
				generator -> generator
			));
	}

	@Override
	public Authentication attemptAuthentication(HttpServletRequest request, HttpServletResponse response) throws
		AuthenticationException {

		String provider = extractProviderFromUri(request.getRequestURI());

		AuthenticationGenerator authenticationGenerator = generatorMap.get(provider.toUpperCase());

		if (authenticationGenerator == null) {
			throw new OAuthException("Unsupported OAuth provider: " + provider);
		}

		Authentication authentication = authenticationGenerator.generate(request);

		return this.getAuthenticationManager().authenticate(authentication);
	}

	private String extractProviderFromUri(String uri) {
		String[] split = uri.split("/");
		return split[split.length - 1];
	}

}
```
- 각각의 OAuthProvider에 맞는 Authentication을 생성하는 AuthenticationGenerator클래스들을 Map으로 가집니다.
- callback url에서 OAuthProvider를 추출하여 알맞은 AuthenticationGenerator에게 Authentication 생성을 위임합니다.
- 받게된 Authentication으로 AuthenticationManager를 호출합니다. 



***



`GoogleAuthenticationGenerator`
- `AuthenticationGenerator`의 구현체입니다.
- 새로운 OAuthProvider의 인증 기능을 추가할 시에 `AuthenticationGenerator` 인터페이스를 구현하여 사용할 수 있도록, 확장성이 용이하게 설계했습니다.
```java
@Component
public class GoogleAuthenticationGenerator implements AuthenticationGenerator {

	@Override
	public Authentication generate(HttpServletRequest request) {

		String authorizationCode = request.getParameter("code");
		String state = request.getParameter("state");

		HttpSession session = request.getSession();
		String sessionState = (String)session.getAttribute("session_state");

		if (sessionState == null || !sessionState.equals(state)) {
			throw new OAuthException("Invalid state parameter");
		}

		session.removeAttribute("session_state");

		return new GoogleOAuthAuthenticationToken(authorizationCode);
	}

	@Override
	public String getProviderName() {
		return AuthProvider.GOOGLE.name();
	}

}
```
- 구글 로그인창으로 리다이렉션시 random state 값을 query parameter로 넘기고 이를 세션에 저장했었습니다.
- 해당 state를 검증하여 알맞은 Authentication 객체(GoogleOAuthAuthenticationToken)를 만드는 역할을 수행합니다.

***


`GoogleOAuthAuthenticationProvider`
- AuthenticationProvider의 구현체입니다.
- GoogleOAuthAuthenticationToken통해 넘겨받은 Access Code를 통해, 구글 리소스 서버에 접근이 가능한 Access Token을 발급하는 API를 호출합니다.
- 발급받은 Access Token을 통해 리소스서버로부터 사용자 정보를 받아오는 API를 호출합니다.
- 해당 유저가 DB에 존재하는지(인증) 검증합니다. 없다면 가입시킵니다.
- 마지막으로 user정보를 가진 인증된 Authentication을 return합니다.
```java
@Component
@RequiredArgsConstructor
public class GoogleOAuthAuthenticationProvider implements AuthenticationProvider {

	private final OAuthProviderProperties properties;
	private final ReadUserPort readUserPort;
	private final SaveUserPort saveUserPort;
	private final GoogleAuthApi googleAuthApi;
	private final GoogleUserApi googleUserApi;
	private static final String PROVIDER_NAME = "google";
	private static final String GRANT_TYPE = "authorization_code";
	private static final String AUTHORIZATION_HEADER = "Bearer ";

	@Override
	public Authentication authenticate(Authentication authentication) throws AuthenticationException {

		GoogleOAuthAuthenticationToken token = (GoogleOAuthAuthenticationToken)authentication;

		String accessCode = token.getAccessCode();

		GoogleAccessTokenDto.Response accessToken = getAccessToken(accessCode);

		GoogleUserDto googleUser = getGoogleUser(accessToken.getAccessToken());

		User user = readUserPort.readByEmail(googleUser.getEmail())
			.orElseGet(() -> saveUserPort.save(UserMapper.toDomainFromGoogleUser(googleUser)));

		return new UsernamePasswordAuthenticationToken(
			user,
			null,
			Collections.singleton(new SimpleGrantedAuthority(user.getRole().name()))
		);
	}

	private GoogleAccessTokenDto.Response getAccessToken(String accessCode) {
		return googleAuthApi.getAccessToken(
			GoogleAccessTokenDto.Request.builder()
				.code(accessCode)
				.client_id(properties.getProviders().get(PROVIDER_NAME).getClientId())
				.clientSecret(properties.getProviders().get(PROVIDER_NAME).getClientSecret())
				.redirect_uri(properties.getProviders().get(PROVIDER_NAME).getRedirectUri())
				.grant_type(GRANT_TYPE)
				.build()
		);
	}

	private GoogleUserDto getGoogleUser(String accessToken) {
		return googleUserApi.getUserInfo(AUTHORIZATION_HEADER + accessToken);
	}

	@Override
	public boolean supports(Class<?> authentication) {
		return GoogleOAuthAuthenticationToken.class.isAssignableFrom(authentication);
	}

}
```
- AuthenticationProvider의 `support()`를 통해 AuthenticationManager(ProviderManager)가 어떠한 AuthenticationProvider가  
해당 Authentication클래스를 인증할 수 있는 지를 알 수 있습니다. 
- API호출은 OpenFeign을 사용하여 구현했습니다.


***


`OAuthAuthenticationSuccessHandler`
- 마지막으로 로그인 성공시 로그인 성공페이지로 리다이렉션을 시킵니다.
```java
@Slf4j
public class OAuthAuthenticationSuccessHandler implements AuthenticationSuccessHandler {

	@Override
	public void onAuthenticationSuccess(
		HttpServletRequest request,
		HttpServletResponse response,
		Authentication authentication
	) throws IOException {
		User user = (User)authentication.getPrincipal();

		HttpSession session = request.getSession(true);
		session.setMaxInactiveInterval(3600);

		log.info("Session created for user: {} with sessionId: {}", user.getName().getValue(), session.getId());

		response.sendRedirect("http://localhost:3000/?login=success");
	}

}
```

## OAuth 전체 인증 Flow


<br>1. 프론트 페이지에서 원하는 소셜로그인 버튼클릭  
<br>2. 해당 버튼을 누르면 `GET /api/v1/oauth/authorization/google` 호출  
<br>3. 호출 받은 OAuthController가 구글 로그인 창으로 리디렉션  
<br>4. 사용자는 구글 로그인   
<br>5. 로그인 성공시 /login/oauth2/code/google으로 callback  
<br>6. 해당 callback url을 처리하는 OAuthCallbackFilter 작동  
<br>7. OAuthCallbackFilter의  attemptAuthentication() 호출  
<br>8. AuthenticationGenerator에게 맞는 타입의 authentication을 생성  
<br>9. AuthenticationManger.authenticate(authentication) 호출   
<br>10. AuthenticationManger의 구현체인 ProviderManager가 해당 authentication을 지원하는 Provider클래스의 authenticate() 실행   
<br>11. 넘겨 받은 GoogleOAuthAuthenticationToken의 access code 추출   
<br>12. access code를 통해 구글 리소스 서버에 접근 가능한 access token을 발급하는 구글 API 호출   
<br>13. 발급받은 access token을 통해 구글 사용자 정보를 가져오는 구글 API 호출   
<br>14. 해당 사용자 정보가 있으면 로그인, 없으면 새로 생성(가입)   
<br>15. 해당 사용자 정보로 UsernamePasswordAuthenticationToken 발급해서 return   
<br>16. return을 받은 callbackfilter의 attemptAuthentication()이 실행 된후   
<br>17. AbstractAuthenticationProcessingFilter의 successfulAuthentication을 호출   
<br>18. 해당 메서드에서 Authentication을 SecurityContext에 저장, 세션에 SecurityContext를 저장.   
<br>19. OAuthAuthenticationSuccessHandler에서 로그인 성공 url로 리디렉션  

```mermaid
sequenceDiagram
    participant Client as Client
    participant Controller as OAuthController
    participant Filter as OAuthCallbackFilter
    participant AbstractFilter as AbstractAuthenticationProcessingFilter
    participant Handler as OAuthAuthenticationSuccessHandler
    participant Generator as AuthenticationGenerator
    participant Manager as AuthenticationManager
    participant Provider as OAuthAuthenticationProvider
    participant GoogleAPI as Google API
    participant Repository as Repository
    
    Client->>Controller: 1. 소셜로그인 버튼 클릭
    Note over Controller: GET /api/v1/oauth/authorization/google
    
    Controller->>Client: 2. 구글 로그인 창으로 리디렉션
    Note over Client: 사용자 구글 로그인 진행
    
    Client->>Filter: 3. 콜백 호출
    Note over Filter: /login/oauth2/code/google<br/>OAuthCallbackFilter의 <br/> attemptAuthentication() 작동
    
    Filter->>Generator: 4. authenticationGenerator.generate()
    Note over Generator: 인증 토큰 생성<br/>GoogleOAuthAuthenticationToken 생성

    Generator->>Filter: 5. GoogleOAuthAuthenticationToken 반환
    
    Filter->>Manager: 6. authenticate(authentication)
    Note over Manager: 적절한 Provider 선택하여<br/>인증처리 위임
    
    Manager->>Provider: 7. authenticate()
    Note over Provider: 인증 토큰 처리<br/>access code 추출
    
    Provider->>GoogleAPI: 8. access token 요청
    Note over GoogleAPI: access code로<br/>access token 발급
    
    GoogleAPI->>Provider: 9. access token 응답
    
    Provider->>GoogleAPI: 10. 사용자 정보 요청
    Note over GoogleAPI: access token으로<br/>사용자 정보 조회
    
    GoogleAPI->>Provider: 11. 사용자 정보 응답
    
    Provider->>Repository: 12. findByEmail()
    Note over Repository: 사용자 조회 처리<br/>인증(로그인) or 가입

    Repository->>Provider: 13. User 반환

    
    Provider->>Filter: 14. Authentication 반환
    Note over Provider: User를 담은<br/>UsernamePasswordAuthenticationToken 생성
    
    Filter->>AbstractFilter: 15. successfulAuthentication()
    Note over AbstractFilter: SecurityContext에<br/>인증 객체 저장<br/>세션에 SecurityContext 저장

    AbstractFilter->>Handler: 16. successHandler.onAuthenticationSuccess()
    Note over Handler: 성공 URL로 리디렉션

    Handler->>Client: 18. 성공 URL로 리디렉션
```

# 2️⃣ 세션 발급
https://github.com/nightmarket-project/backend/wiki/SecurityContext%EA%B0%80-%EC%9E%90%EB%8F%99%EC%A0%80%EC%9E%A5%EC%9D%B4-%EC%95%88%EB%90%98%EB%8D%98-%EC%9D%B4%EC%8A%88-%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85

해당 글을 같이 읽어 주시면 더 좋습니다!

앞에서 구현한 인증 로직은 MSA구조(모든 도메인)에 전역적으로 사용이 가능한 세션을 발급하는 것이 목적입니다. 즉, 세션 발급기의 역할을 합니다.

그런데 기본적으로 발급한 `HttpSession`은 로컬 메모리에 저장되기 때문에 MSA 환경에서는 세션 동기화 문제가 발생할 수 밖에 없습니다.

그래서 해당 문제를 해결을 위해 세션 클러스터링 라이브러리 중 하나인 Spring Session:Redis를 활용하기로 결정했습니다.

**Spring Session**은 `HttpSession`을 외부 공통 저장소(예: Redis)로 옮겨 세션을 공유하도록 해주는 라이브러리입니다.

해당 라이브러리는 추가적인 클러스터링 작업 없이 세션이 여러 인스턴스 간에 일관되게 사용 가능하다는 장점 때문에 사용했습니다.

# Spring Session

> Spring Session은 HttpSession 인터페이스는 그대로 유지하면서 요청을 Wrapper로 감싸 세션 접근을 가로채고, 실제 세션 데이터를 Redis 같은 외부 저장소에 읽고 쓰도록 만들어 여러 인스턴스에서 세션을 공유하게 하는 라이브러리다.
> 

## 설정

의존성: `org.springframework.session:spring-session-data-redis`
yml 파일 설정 혹은 `@EnableSpringHttpSession`사용을 하면 Spring이 AutoConfiguration을 통해 `springSessionRepositoryFilter` 빈을 등록합니다.

### 세션 레디스 설정 
```
spring:
  data:
    redis:
      host: localhost
      port: 6379
  session:
    store-type: redis # 세션 저장소를 지정합니다.
    redis:
      namespace: spring:session # 세션을 저장하는 데 사용되는 키의 네임스페이스를 지정합니다.
```

## SessionRepositoryFilter

```java
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
    request.setAttribute(SESSION_REPOSITORY_ATTR, this.sessionRepository);
    SessionRepositoryFilter<S>.SessionRepositoryRequestWrapper wrappedRequest = new SessionRepositoryRequestWrapper(request, response);
    SessionRepositoryFilter<S>.SessionRepositoryResponseWrapper wrappedResponse = new SessionRepositoryResponseWrapper(wrappedRequest, response);

    try {
        filterChain.doFilter(wrappedRequest, wrappedResponse);
    } finally {
        wrappedRequest.commitSession();
    }

}
```

- `HttpServletRequest` 를 **`SessionRepositoryRequestWrapper`**(및 ResponseWrapper)로 래핑하여 다음 필터로 넘깁니다.
- 필터 체인이 모두 실행된 뒤(또는 예외 발생 시에도) 최종적으로 `commitSession()`을 호출해 SessionRepository(=Redis 등)에 세션을 저장합니다.
- 인증의 경우 다른 SecurityFilterChain등에서 처리하고 해당 Filter는 세션 조회/저장 만 책임집니다.


## Wrapper로 감싸는 이유

- `HttpServletRequest.getSession()` 같은 세션 관련 API 호출을 오버라이드 하여
- Wrapper 내부에서 `getSession()` 호출 시, 기존 WAS의 HttpSession 대신 외부 저장소(SessionRepository) 에서 세션 CRUD 작업을 수행합니다.
- 즉, 기존 `HttpSession` 인터페이스는 그대로 사용하고, 실제로는 외부저장소(Redis) 기반 세션을 사용하게 됩니다.
- 내부에 존재하는 `SessionRepository`(예: `RedisIndexedSessionRepository`)가 실제로 세션 CRUD 작업을 수행합니다.


## 처리 흐름

1. 요청을 받으면, `SessionRepositoryFilter`가 요청을 `SessionRepositoryRequestWrapper`로 래핑하고 체인에 전달합니다.
2. 필터 체인 실행 (예: Spring Security 필터 체인)
    - Spring Security 필터는 인증을 처리하고 인증 결과를 `SecurityContextHolder` (ThreadLocal)에 저장합니다.
    - 인증 과정에서 `request.getSession()`을 호출하면 Wrapper에 의해 외부저장소(Redis)에서 세션을 반환(또는 새로 생성)합니다.
3. 필터 체인 종료 → `SessionRepositoryFilter`의 `finally` 블록에서 `wrappedRequest.commitSession()` 호출하여 세션을 외부 저장소에 저장(또는 갱신)합니다.
4. 응답

## 최종 세션 발급 과정

1. 인증 Filter를 통해 Authentication을 SecurityContextHolder에 저장
    - Authentication auth = authenticate(...)
    - SecurityContextHolder.getContext().setAuthentication(auth);
2. SecurityContextHolderFilter
    - session = request.getSession(false)
    - session.setAttribute("SPRING_SECURITY_CONTEXT", securityContext)
    - session 저장(Wrapper로 인한 RedisSession)
3. SessionRepositoryFilter
    - session.getAttribute("SPRING_SECURITY_CONTEXT")
    - RedisSerializer로 직렬화: SecurityContextImpl 객체 → JSON 문자열
    - Redis에 저장
4. HTTP 응답 (Set-Cookie: JSESSIONID=...)

## 🍪 쿠키 보안 설정

세션을 발급하면, 브라우저(사용자)에게 Set-Cookie를 통해 Session ID 값을 전달하고 이를 통해 인증/인가를 하기 때문에 쿠키 관련설정도 중요합니다.
 
```yaml
server:
  servlet:
    session:
      cookie:
        path: 
        name: JSESSIONID 
        http-only: true 
        secure: true 
        same-site: lax
      timeout: 3600
```

- http-only: 브라우저에서 쿠키에 JavaScript 접근을 제한하여 XSS 공격을 방지하기 위한 목적
- secure : 쿠키가 HTTPS(암호화) 연결을 통해서만 전송되도록 설정
- same-site : 
    - Strict: 반드시 같은 도메인에서만 사용 가능 (하위 도메인 포함)
    - Lax: 같은 도메인에서만 사용 가능하지만, 유저가 링크를 클릭해서 접속하거나 하는 경우(외부링크)에는 다른 도메인에서도 사용 가능 (기본 값)
    - None: 다른 도메인에서도 사용 가능. 단, Secure 옵션과 함께 사용해야 한다.


여기서 도메인의 경우 우리는 분리가 되어있으므로 해당 설정대신
```java
@Bean
public CookieSerializer cookieSerializer() {
	DefaultCookieSerializer serializer = new DefaultCookieSerializer();
	serializer.setCookieName("JSESSIONID");
	serializer.setCookiePath("/");
	serializer.setDomainNamePattern("^.+?\\.(\\w+\\.[a-z]+)$");
	return serializer;
}
```
`CookieSerializer`설정하여 정규표현식으로 동적으로 처리합니다.
- api.example.com   → example.com      → .example.com
- www.example.com   → example.com      → .example.com

물론 다른 설정도 CookieSerializer를 통해서 구현해도 상관없습니다.

# 3️⃣ 세션 인증 및 인가

세션 인증/인가의 경우 세션 저장 흐름을 역순으로 생각하면 이해하기 쉽습니다.

## 세션 인증/인가 흐름

1. HTTP 요청 (Cookie: JSESSIONID=xxx)

2. SessionRepositoryFilter
    - 쿠키에서 JSESSIONID 추출 → Base64 디코딩 → session-id
    - Redis 조회 (spring:session:UUID)
    - RedisSerializer로 역직렬화: JSON → 객체
    - HttpSession 객체 생성 (세션 복원)

3. SecurityContextHolderFilter
    - SecurityContextRepository.loadContext() 호출
    - session.getAttribute("SPRING_SECURITY_CONTEXT")
    - SecurityContextImpl 객체 반환 
    - SecurityContextHolder.setContext(loadedContext)
    - ThreadLocal에 저장

4. 인증
    - SecurityContextHolder의 Authentication을 통해 인증 완료


그런데 이 과정을 요청마다 매번 반복을 해야하고, 이를 각 API 마다 구현을 하면 중복, 책임분리 등의 문제가 발생하기 때문에
Interceptor를 통해 요청마다 해당 과정을 수행하도록 구현하기로 했습니다.

- 실제 Redis에 저장된 SecurityContext
```JSON
"authentication":{
	"authorities":[{"authority":"ROLE_BUYER"}],
	"principal":{"userId":"ab920969-b742-4bce-82f0-5a984e472f7a","username":"kildong hong"}
}
```

- SecurityContext역직렬화 클래스
```java
public record SecurityContext(
	Authentication authentication
) {

	public record Authentication(
		List<Authority> authorities,
		Principal principal
	) {

		public record Authority(
			String authority
		) {
		}

		public record Principal(
			String userId,
			String username
		) {
		}

	}

}
```

- 인터셉터
```java
@Component
public class AuthorizationInterceptor implements HandlerInterceptor {

	private static final String SESSION_KEY = "SPRING_SECURITY_CONTEXT";
	private static final ObjectMapper objectMapper = new ObjectMapper();

	@Override
	public boolean preHandle(HttpServletRequest request,
		HttpServletResponse response,
		Object handler) throws Exception {
                 
                // CORS로 인해 OPTION 요청 시 핸들링하지 않음
		if (HttpMethod.OPTIONS.matches(request.getMethod())) {
			response.setStatus(HttpStatus.OK.value());
			return false;
		}
                
                // SessionRepositoryFilter가 세션복원을 한것을 얻음
		HttpSession session = request.getSession(false);
		if (session == null) {
			response.setStatus(HttpStatus.UNAUTHORIZED.value());
			return false;
		}
                
                //SPRING_SECURITY_CONTEXT가 없으면 안됨
		Object sessionAttr = session.getAttribute(SESSION_KEY);
		if (sessionAttr == null) {
			response.setStatus(HttpStatus.UNAUTHORIZED.value());
			return false;
		}
                
                // SecurityContext정보를 parsing하여 인증 및 인가 수행
		try {
			String jsonString = objectMapper.writeValueAsString(sessionAttr);
			SecurityContext securityContext = objectMapper.readValue(jsonString, SecurityContext.class);

			SecurityContext.Authentication auth = securityContext.authentication();

			if (auth == null || auth.principal() == null) {
				response.setStatus(HttpStatus.UNAUTHORIZED.value());
				return false;
			}

			String userId = auth.principal().userId();
			String role = (auth.authorities() != null && !auth.authorities().isEmpty())
				? auth.authorities().getFirst().authority()
				: null;

			if (userId == null) {
				response.setStatus(HttpStatus.UNAUTHORIZED.value());
				return false;
			}

			if (!"ROLE_BUYER".equals(role)) {
				response.setStatus(HttpStatus.FORBIDDEN.value());
				return false;
			}

			request.setAttribute("USER_SESSION", new UserSession(userId, role));
			return true;

		} catch (Exception e) {
			response.setStatus(HttpStatus.UNAUTHORIZED.value());
			response.setContentType("application/json");
			response.getWriter().write("{\"error\":\"Invalid session data\"}");
			return false;
		}
	}

}
```


## 🧠 문제 1

- 세션발급을 받았지만 해당 접근이 안되는 문제가 발생했다.


### ⚠️ 에러

- 로그인을 통해 세션을 발급받았고, 해당 세션Id가 담긴 쿠키를 통해 특정 리소스에 접근을 할때 403 Forbidden이 반환


### 🔎 원인 분석

- Authenticatin 객체가 SecurityContext에 저장이 안되어 인증/인가가 안된 듯 하다.


### 🛠 첫번째 해결

- 인증 flow의 앞단인, 소셜로그인 완료후 해당 callback uri를 받는 OAuthCallbackFilter를 살펴보기 위해선 AbstractAuthenticationProcessingFilter를 알아봐야 한다.
- OAuthCallbackFilter를 구현할때 해당 Filter를 상속하여 구현을 했기 때문이다.
- 아래는 AbstractAuthenticationProcessingFilter핵심인 doFilter()의 코드다.

```java
Authentication authenticationResult = this.attemptAuthentication(request, response);
if (authenticationResult == null) {
    return;
}

this.sessionStrategy.onAuthentication(authenticationResult, request, response);
if (this.continueChainBeforeSuccessfulAuthentication) {
    chain.doFilter(request, response);
}

this.successfulAuthentication(request, response, chain, authenticationResult);
```

- attemptAuthentication → 성공시 successfulAuthentication을 호출한다.

```java
 protected void successfulAuthentication(HttpServletRequest request, HttpServletResponse response, FilterChain chain, Authentication authResult) throws IOException, ServletException {
    SecurityContext context = this.securityContextHolderStrategy.createEmptyContext();
    context.setAuthentication(authResult);
    this.securityContextHolderStrategy.setContext(context);
    this.securityContextRepository.saveContext(context, request, response);
    if (this.logger.isDebugEnabled()) {
        this.logger.debug(LogMessage.format("Set SecurityContextHolder to %s", authResult));
    }

    this.rememberMeServices.loginSuccess(request, response, authResult);
    if (this.eventPublisher != null) {
        this.eventPublisher.publishEvent(new InteractiveAuthenticationSuccessEvent(authResult, this.getClass()));
    }

    this.successHandler.onAuthenticationSuccess(request, response, authResult);
}

```

- 해당 메서드에서 인증 완료된 Authentication 객체를 Security Context에 저장을 하게 된다. 
- securityContextRepository의 구현체인 HttpSessionSecurityContextRepository의 saveContext를 보면

```java
public void saveContext(SecurityContext context, HttpServletRequest request, HttpServletResponse response) {
    SaveContextOnUpdateOrErrorResponseWrapper responseWrapper = (SaveContextOnUpdateOrErrorResponseWrapper)WebUtils.getNativeResponse(response, SaveContextOnUpdateOrErrorResponseWrapper.class);
    if (responseWrapper == null) {
        this.saveContextInHttpSession(context, request);
    } else {
        responseWrapper.saveContext(context);
    }
}

private void saveContextInHttpSession(SecurityContext context, HttpServletRequest request) {
    if (!this.isTransient(context) && !this.isTransient(context.getAuthentication())) {
        SecurityContext emptyContext = this.generateNewContext();
        if (emptyContext.equals(context)) {
            HttpSession session = request.getSession(false);
            this.removeContextFromSession(context, session);
        } else {
            boolean createSession = this.allowSessionCreation;
            HttpSession session = request.getSession(createSession);
            this.setContextInSession(context, session);
        }

    }
}

private void setContextInSession(SecurityContext context, HttpSession session) {
    if (session != null) {
    //this.springSecurityContextKey = "SPRING_SECURITY_CONTEXT";
        session.setAttribute(this.springSecurityContextKey, context);
        if (this.logger.isDebugEnabled()) {
            this.logger.debug(LogMessage.format("Stored %s to HttpSession [%s]", context, session));
        }
    }

}
```

- `session.setAttribute(”SPRING_SECURITY_CONTEXT”, context);` 부분을 통해 해당 세션에 Security Context를 저장함(세션이 발급된다.)을 알 수 있다.
- 그 후 SuccessHandler를 호출하여 직접만든 SuccessHandler에서 로그인 성공 리디렉션이 일어나도록 설계를 했지만, 제대로 작동 되지 않았다.
-아마, 내가 직접 짠 부분이 아닌 successfulAuthentication부분이 제대로 작동을 안하는 듯하다.

```java
@GetMapping("/auth-check")
public ResponseEntity<?> check() {
	Authentication auth = SecurityContextHolder.getContext().getAuthentication();
	return ResponseEntity.ok(auth.getAuthorities());
}
```

- 그래서 확인차 이러한 테스트용 controller를 만들어서 확인해보니, `"authority": "ROLE_ANONYMOUS"`라는 결과가 나왔다.
- 그래서 Authentication이 저장이 안됬다고 판단을 했고 명시적으로 저장을 하는 코드를 적어주었다.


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
		
		SecurityContext context = SecurityContextHolder.createEmptyContext();
		context.setAuthentication(authentication);
		SecurityContextHolder.setContext(context);
		
		HttpSession session = httpRequest.getSession(true);
		session.setAttribute(HttpSessionSecurityContextRepository.SPRING_SECURITY_CONTEXT_KEY, context);
		session.setMaxInactiveInterval(3600);

		log.info("Session created for user: {} with sessionId: {}", user.getName().getValue(), session.getId());

		response.sendRedirect("http://localhost:3000/?login=success");
	}

}
```

- 해당 방법을 통해 해결을 했다.

<br>
<br>


***


## 🧠 문제 2

- 해당 방식은 의도했던 인증 flow를 벗어나서 고치고 싶었다.
 

### 🔎 원인 분석 2

- 이번에는 직접 successfulAuthentication을 override 한 후에 log를 찍어봤다.
 

### 🛠 두번째 해결

- 아래와 같이 로그를 찍어보았다.

```java
@Override
protected void successfulAuthentication(
    HttpServletRequest request,
    HttpServletResponse response,
    FilterChain chain,
    Authentication authResult
) throws IOException, ServletException {
    super.successfulAuthentication(request, response, chain, authResult);

    log.info("✅ successfulAuthentication called. Auth: {}", authResult);
    log.info("✅ SecurityContext: {}", SecurityContextHolder.getContext().getAuthentication());

    // 세션 확인
    HttpSession session = request.getSession(false);
    log.info("✅ Session: {}", session);
}
```

<img width="692" height="65" alt="image" src="https://github.com/user-attachments/assets/66484061-1586-48b0-8324-2966e05718fa" />


- 실제 로그가 이렇게 나왔다는 것은 원래 흐름대로 잘 작동한다는 뜻인데... 여기서 더 미궁에 빠졌다.
- 그래서 추가로 알아보니 SecurityContextPersistenceFilter라는 녀석이 “SecurityContext라는 녀석을 영속화 하는 책임을 가진다”라는 사실을 알게되어 공부해보았다.
  - SecurityContextPersistenceFilter는 필터 앞단(2,3번째)에 위치해 SecurityContext를 영속화한다.
  - SecurityContextRepository 인터페이스 구현체를 통해 사용자의 SecurityContext 객체를 생성, 저장, 조회한다

<br>

필터의 흐름은 아래와 같다.
  1. 요청이 들어오면 `SecurityContextPersistenceFilter`가 맨 앞단에서 처리
  2. `SecurityContextRepository.loadContext()`를 호출해 SecurityContext를 세션에서 로드.
  3. `SecurityContextHolder.setContext()`로 ThreadLocal에 저장.
  4. 필터 체인 실행 (인증 로직 포함, OauthCallbackFilter가 여기서 실행 중).
  5. 필터 체인이 끝나면 finally에서 `SecurityContextRepository.saveContext()`를 호출 → 세션에 `SPRING_SECURITY_CONTEXT` 속성 저장.
  6. ThreadLocal에서 SecurityContext 제거.

 
<br>


- successfulAuthentication()에서 SecurityContextRepository.saveContext()가 일어나더라도, 실제 세션 저장은 최종적으로 필터가 해준다.
- 만약 인증이 된 요청의 경우 session.getAttribute(”SPRING_SECURITY_CONTEXT” )를 통해 값을 가져와서 SecurityContextHolder에 저장을 해서 사용한다. 
- 결국 SecurityContextPersistenceFilter를 사용해야 내가 원하는 결과를 얻을 수 있다.
- 그래서 SecurityConfig의 `@EnableWebSecurity(debug = true)` 로 두고 실행했봤더니

```java
Security filter chain: [
  DisableEncodeUrlFilter
  WebAsyncManagerIntegrationFilter
  SecurityContextHolderFilter
  CorsFilter
  CsrfFilter
  LogoutFilter
  OAuthCallbackFilter
  ConcurrentSessionFilter
  RequestCacheAwareFilter
  SecurityContextHolderAwareRequestFilter
  AnonymousAuthenticationFilter
  SessionManagementFilter
  ExceptionTranslationFilter
  AuthorizationFilter
]
```

- SecurityContextPersistenceFilter는 없고 SecurityContextHolderFilter가 있다. 
- 그래서 둘의 차이를 검색해보니 Spring Security 5.x에서 SecurityContextPersistenceFilter를 사용하고, 6.x 부터 SecurityContextHolderFilter를 사용한다고 공식문서에 나와있다.

https://docs.spring.io/spring-security/reference/servlet/authentication/session-management.html

<br>
<br>

<aside>

> In Spring Security 5, the default behavior is for the [`[SecurityContext](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html#servlet-authentication-securitycontext)`](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html#servlet-authentication-securitycontext) to automatically be saved to the [`[SecurityContextRepository](https://docs.spring.io/spring-security/reference/servlet/authentication/persistence.html#securitycontextrepository)`](https://docs.spring.io/spring-security/reference/servlet/authentication/persistence.html#securitycontextrepository) using the [`[SecurityContextPersistenceFilter](https://docs.spring.io/spring-security/reference/servlet/authentication/session-management.html#securitycontextpersistencefilter)`](https://docs.spring.io/spring-security/reference/servlet/authentication/session-management.html#securitycontextpersistencefilter). Saving must be done just prior to the `HttpServletResponse` being committed and just before `SecurityContextPersistenceFilter`. Unfortunately, automatic persistence of the `SecurityContext` can surprise users when it is done prior to the request completing (i.e. just prior to committing the `HttpServletResponse`). It also is complex to keep track of the state to determine if a save is necessary causing unnecessary writes to the `SecurityContextRepository` (i.e. `HttpSession`) at times.

> For these reasons, the `SecurityContextPersistenceFilter` has been deprecated to be replaced with the `SecurityContextHolderFilter`. In Spring Security 6, the default behavior is that [the `SecurityContextHolderFilter`](https://docs.spring.io/spring-security/reference/servlet/authentication/persistence.html#securitycontextholderfilter) will only read the `SecurityContext` from `SecurityContextRepository` and populate it in the `SecurityContextHolder`. Users now must explicitly save the `SecurityContext` with the `SecurityContextRepository` if they want the `SecurityContext` to persist between requests. This removes ambiguity and improves performance by only requiring writing to the `SecurityContextRepository` (i.e. `HttpSession`) when it is necessary.

### **How it works**

> In summary, when `requireExplicitSave` is `true`, Spring Security sets up [the `SecurityContextHolderFilter`](https://docs.spring.io/spring-security/reference/servlet/authentication/persistence.html#securitycontextholderfilter) instead of [the `SecurityContextPersistenceFilter`](https://docs.spring.io/spring-security/reference/servlet/authentication/persistence.html#securitycontextpersistencefilter)

</aside>

<br>
<br>

- 기존의 SecurityContextPersistenceFilter는 요청마다 SecurityContext 자동으로 객체를 생성, 저장, 조회를 했다면
- SecurityContextHolderFilter는 저장을 할때 명시적으로 repository.save()를 해주어야한다.
- 그래서 자동으로 원하던 흐름에서 SecurityContext가 자동저장이 안되던 것이었다.

```java
.securityContext(context -> context
	.requireExplicitSave(false) //true는 수동
	.securityContextRepository(securityContextRepository())
)
```

- SecurityConfig에 해당코드를 추가하니 잘 작동한다.

```java
Security filter chain: [
  DisableEncodeUrlFilter
  WebAsyncManagerIntegrationFilter
  SecurityContextPersistenceFilter
  CorsFilter
  CsrfFilter
  LogoutFilter
  OAuthCallbackFilter
  ConcurrentSessionFilter
  RequestCacheAwareFilter
  SecurityContextHolderAwareRequestFilter
  AnonymousAuthenticationFilter
  SessionManagementFilter
  ExceptionTranslationFilter
  AuthorizationFilter
]
```

- 해당 설정을 할경우 SecurityContextPersistenceFilter를 사용하여 기존처럼 자동저장을 한다.


***


## 📖 참고한 자료

https://0soo.tistory.com/152
https://amagrammer91.tistory.com/200

[[https://okimaru.tistory.com/entry/Spring-Security-6-버전으로-올라가면서-변경된-SecurityContext-설정](https://okimaru.tistory.com/entry/Spring-Security-6-%EB%B2%84%EC%A0%84%EC%9C%BC%EB%A1%9C-%EC%98%AC%EB%9D%BC%EA%B0%80%EB%A9%B4%EC%84%9C-%EB%B3%80%EA%B2%BD%EB%90%9C-SecurityContext-%EC%84%A4%EC%A0%95)](https://okimaru.tistory.com/entry/Spring-Security-6-%EB%B2%84%EC%A0%84%EC%9C%BC%EB%A1%9C-%EC%98%AC%EB%9D%BC%EA%B0%80%EB%A9%B4%EC%84%9C-%EB%B3%80%EA%B2%BD%EB%90%9C-SecurityContext-%EC%84%A4%EC%A0%95)

https://docs.spring.io/spring-security/reference/servlet/authentication/session-management.html
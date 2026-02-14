## 🧠 문제 1

- 세션의 SecurityContext 정보를 역직렬화 하기 위해서 다른 모듈이 의존성을 가져야하는 문제


### 🔎 원인 분석

- 세션을 통해 인가를 하는 과정에서 세션의 역직렬화를 통해 Authentication정보가 필요한데, 다른 애플리케이션에서 해당 정보가 없어서 역직렬화를 하지못함
 


### 🛠 해결

- 인증모듈의 RedisConfig코드를 그대로 가져와 똑같은 Mixin설정을 했다.
- Spring-Security-core 의존성을 추가했다.

<br>
<br>

그런데 이렇게하니 쓸모없는 의존성 클래스들이 많아지게 되었다.

***



## 🧠 문제 2

- 쓸모없는 의존성으로 인한 문제
 

### 🛠 두번째 해결

- Authentication을 저장할때 Custom으로 만든 Authentication을 사용하도록 변경
- SecurityContext를 redis에 저장할때 class type을 안넣도록 설정

```java
@JsonInclude(JsonInclude.Include.NON_NULL)
public class UserAuthentication implements Authentication {

	private final String userId;
	private final String username;
	private final Collection<? extends GrantedAuthority> authorities;
	private boolean authenticated = true;

	public UserAuthentication(String userId, String username,
		Collection<? extends GrantedAuthority> authorities) {
		this.userId = userId;
		this.username = username;
		this.authorities = authorities;
	}

	@Override
	public Collection<? extends GrantedAuthority> getAuthorities() {
		return authorities;
	}

	@Override
	public Object getCredentials() {
		return null;
	}

	@Override
	public Object getDetails() {
		return null;
	}

	@Override
	public Object getPrincipal() {
		return new UserPrincipal(userId, username);
	}

	@Override
	@JsonIgnore
	public boolean isAuthenticated() {
		return authenticated;
	}

	@Override
	public void setAuthenticated(boolean authenticated) {
		this.authenticated = authenticated;
	}

	@Override
	public String getName() {
		return null;
	}

}
```
- `JsonInclude.Include.NON_NULL` 설정으로 인해 아래와 같은 정보만 저장되게 된다. 

```JSON
"authentication":{
	"authorities":[{"authority":"ROLE_BUYER"}],
	"principal":{"userId":"ab920969-b742-4bce-82f0-5a984e472f7a","username":"kildong hong"}
}
```

또한 기존에 사용하던 `GenericJackson2JsonRedisSerializer`대신 `Jackson2JsonRedisSerializer`사용으로 `@class` 정보를 넣지 않도록 했다.
```java
@Configuration
@EnableRedisHttpSession
public class RedisConfig {

	@Bean
	public RedisSerializer<Object> springSessionDefaultRedisSerializer() {
		ObjectMapper objectMapper = new ObjectMapper();

		objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
		objectMapper.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.ANY);
		objectMapper.deactivateDefaultTyping(); //클래스 정보를 추가하지 않도록

		return new Jackson2JsonRedisSerializer<>(Object.class);
	}

}
```

확실히 기존에 사용하던 Mixin이 존재하던 클래스에 비해 깔끔해졌다.
추가로 역직렬화시 클래스정보가 필요없어서 의존성도 제거 가능해졌다.



<br>
<br>

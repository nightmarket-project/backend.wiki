## 🧠 문제 1

- User Domain 객체가 직렬화 되지 않는 문제 발생 


### ⚠️ 에러 메세지

- `Caused by: java.io.NotSerializableException: store.nightmarket.domain.user.model.User`
- `org.springframework.data.redis.serializer.SerializationException: Cannot serialize`


### 🔎 원인 분석

- 에러를 읽었을 때 User 도메인이 직렬화가 되지 않는다고 나온다.
 


### 🛠 첫번째 해결

- 첫번째로 User Domain과 해당 Domain에 속한 VO 객체들에게 전부 Serializable 인터페이스를 implements 해주었다.
    - 그러나 해당 방법은 redis 직렬화가 필요한 객체마다 적용을 해주어야 하는데,
    - 한번에 관리가 어렵다고 판단하여 한번에 관리가 가능한 Config Class를 생성하여 관리하기로 했다.

```java
@Configuration
@EnableRedisHttpSession
public class RedisConfig {
	
	@Bean
	public RedisSerializer<Object> springSessionDefaultRedisSerializer() {
		return new GenericJackson2JsonRedisSerializer(new ObjectMapper());
	}
	
}
```

해당 Config 클래스를 생성하여 관리하기로 했지만 여전히 문제가 발생했다.

<br>
<br>


***



## 🧠 문제 2

- GenericJackson2JsonRedisSerializer등록 후에도 여전히 직렬화가 안된다..
 


### ⚠️ 에러 메세지

- `org.springframework.data.redis.serializer.SerializationException: Could not read JSON:Cannot construct instance of store.nightmarket.domain.user.model.User (no Creators, like default constructor, exist): cannot deserialize from Object value (no delegate- or property-based Creator)`


### 🔎 원인 분석

- 이번엔 기본 생성자가 없어서 역직렬화가 안된다고 나온다.


### 🛠 두번째 해결

- User와 해당 VO에 기본생성자를 만들어주었다.

<br>
<br>


***


## 🧠 문제 3

- 세션에 저장된 정보를 역직렬화하는 과정에서 문제 발생


- SecurityContext에 대한 정보가 역직렬화가 되지 않음


### ⚠️ 에러 메세지

- `org.springframework.data.redis.serializer.SerializationException: Could not read JSON:Cannot construct instance of org.springframework.security.authentication.UsernamePasswordAuthenticationToken (no Creators, like default constructor, exist): cannot deserialize from Object value (no delegate- or property-based Creator)
at [Source: REDACTED (StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION disabled); line: 1, column: 184] (through reference chain: org.springframework.security.core.context.SecurityContextImpl["authentication"])`
- `SPRING_SECURITY_CONTEXT did not contain a SecurityContext but contained`


### 🔎 원인 분석

- 해당 에러를 읽어봤을때 UsernamePasswordAuthenticationToken의 경우 기본 생성자가 없어서 역직렬화가 안된다고 나온다.
- 그로인해 제대로 Spring Security Context가 복원이 되지 않아서 아래의 에러도 발생했다.
 

## 🛠 해결 방법

- Spring Session은 인증 시 Session에서 해당 SecurityContext값을 가져오는데,
- 현재 Session을 Redis에 저장하기 때문에 SecurityContext값이 역직렬화가 안되는 문제다.
- User Domain의 경우 직접 만든 Class이므로 Default Constructor를 만들어 주면 되지만
- UsernamePasswordAuthenticationToken와 포함된 SimpleGrantedAuthority는 직접적으로 기본생성자를 달아 줄 수가 없기 때문에, `@JsonCreator` 등으로 명시적으로 해당 형태로 직렬/역직렬화 하도록 해주었다.
- 추가로 직렬화를 할땐 보통 getter를 사용하고, 역직렬화를 할땐 default constructor를 사용한다.

```java
@Configuration
@EnableRedisHttpSession
public class RedisConfig {

	@Bean
	public RedisSerializer<Object> springSessionDefaultRedisSerializer() {
		ObjectMapper objectMapper = new ObjectMapper();

		objectMapper.addMixIn(UsernamePasswordAuthenticationToken.class,
			UsernamePasswordAuthenticationTokenMixin.class);
		objectMapper.addMixIn(SimpleGrantedAuthority.class, SimpleGrantedAuthorityMixin.class);

		objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
		// private 필드에도 접근이 가능해서 getter 없이도 직렬화 가능
		objectMapper.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.ANY);
		objectMapper.activateDefaultTyping(
			LaissezFaireSubTypeValidator.instance, // 모든 클래스 허용
			ObjectMapper.DefaultTyping.NON_FINAL,
			JsonTypeInfo.As.PROPERTY
		);

		return new GenericJackson2JsonRedisSerializer(objectMapper);
	}

	@JsonTypeInfo(use = JsonTypeInfo.Id.CLASS)
	@JsonAutoDetect(fieldVisibility = JsonAutoDetect.Visibility.ANY)
	@JsonIgnoreProperties({"authenticated"}) //해당 필드 무시
	public static abstract class UsernamePasswordAuthenticationTokenMixin {

		@JsonCreator
		public UsernamePasswordAuthenticationTokenMixin(
			@JsonProperty("principal") Object principal,
			@JsonProperty("credentials") Object credentials,
			@JsonProperty("authorities") Collection<? extends GrantedAuthority> authorities) {
		}

	}

	@JsonAutoDetect(fieldVisibility = JsonAutoDetect.Visibility.ANY)
	public static abstract class SimpleGrantedAuthorityMixin {

		@JsonCreator
		public SimpleGrantedAuthorityMixin(@JsonProperty("authority") String authority) {
		}

	}

}
```

---

## 📚 추가로 알게된 사실

- 직렬화를 할때는 getter를 사용하고, 역직렬화를 할땐 default constructor를 사용한다.
- default constructor가 있어야지 해당 클래스의 정보를 읽고 java reflection을 통해 해당 필드값들을 주입하여 역직렬화를 하게 된다.
- 그래서 default constructor가 필요했던 것이다.
- ObjectMapper가 역직렬화 할땐 1. 기본생성자 확인 2. 생성자 위임 여부확인 3. @JsonCreator여부
- 해당 순서로 역직렬화를 하기 때문에 잘 알아두자.

---
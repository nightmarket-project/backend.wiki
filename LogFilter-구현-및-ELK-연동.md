## 1️⃣ELK란

> `E`lastic Search + `L`ogStash + `K`ibana를 통칭하여 부르는 말이다.
> 

**Elastic Search**

- ElasticSearch는 Apache Lucene 기반으로 개발한 분산 검색엔진으로, 
Logstash를 통해 수신된 데이터를 저장소에 저장한다
- 데이터를 중심부에 저장하여 예상되는 항목을 검색하고 예상치 못한 항목을 밝혀낼 수 있다.
- 정형, 비정형, 위치정보, 메트릭 등 원하는 방법으로 다양한 유형의 검색을 수행하고 결합할 수 있다.

**Logstash**

- 오픈소스 서버측 데이터 처리 파이프라인으로, 다양한 소스에서 동시에 데이터를 수집하고 변환하여 stash 보관소로 보낸다.
- 수집할 로그를 선정해서, 지정된 대상 서버(ElasticSearch)에 인덱싱하여 전송하는 역할을 담당하는 소프트웨어
- 크게 3단계의 과정을 통해 작업을 수행한다
    - 입력(Input) : 데이터 저장소로 부터 데이터를 입력받는
    - 필터(filter) : 데이터를 확장, 변경, 필터링 및 삭제 처리하는 가공
    - 출력 (Output) : 위 두 과정을 거친 데이터를 elasticsearch로  전송

**Kibana**

- 데이터를 시각적으로 탐색하고 실시간으로 분석 할 수 있다.
- 모니터링 도구

추가로 여기에 beats를 사용하여 보통 ELK 스택이라고 부른다.


## 2️⃣Docker-Compose를 통한 ELK 설치 및 설정

보통 세 애플리케이션을 하나의 기술 스택으로 사용하기 때문에 docker-compose를 사용하여 관리하는 것이 편하다.

물론 AWS에 ELK 스택이 존재하지만, 비용문제로 인해 부득이 하게 Docker를 사용하게 되었다.

설정 파일들의 폴더구조는 아래와 같다.

- elk
    - docker-compose.yml
    - logstash
        - config
            - logstash.yml
            - pipelines.yml
        - pipeline
            - logstash.conf

`docker-compose.yml`

```yaml
version: "3.9"
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.14.3
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - ES_JAVA_OPTS=-Xms1g -Xmx1g
      - xpack.security.enabled=false
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - es_data:/usr/share/elasticsearch/data
    ports:
      - "9200:9200"

  kibana:
    image: docker.elastic.co/kibana/kibana:8.14.3
    container_name: kibana
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch

  logstash:
    image: docker.elastic.co/logstash/logstash:8.14.3
    container_name: logstash
    ports:
      - "5044:5044"  # Beats 등 input 포트
      - "9600:9600"  # Logstash 모니터링 API
    volumes:
      - ./logstash/pipeline:/usr/share/logstash/pipeline
      - ./logstash/config:/usr/share/logstash/config
    depends_on:
      - elasticsearch

volumes:
  es_data:
```

`logstash.yml`

```yaml
http.host: "0.0.0.0"
xpack.monitoring.enabled: false
```

`pipelines.yml`

```yaml
- pipeline.id: main
  path.config: "/usr/share/logstash/pipeline/logstash.conf"
  pipeline.workers: 1
```

`logstash.conf`

```yaml
input {
  tcp {
    port => 5044
    codec => json_lines
  }
}

filter {
  # 필요하면 grok, mutate 필터 등 파싱 규칙 추가
}

output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "my-logs-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
}
```
이렇게 파일들을 만들어 놓은뒤 `docker compose up`으로 실행을 하면 된다.


## 3️⃣ 실행

`docker compose up`을 통해 실행을 하고난 후, [`[localhost:9200](http://localhost:9200/)`](http://localhost:9200) 을 쳐보면

<img width="445" height="389" alt="image" src="https://github.com/user-attachments/assets/4e8a1678-2b66-4291-b556-bc94db1b893d" />

이렇게 Elastic Search가 정상적으로 작동한다고 응답을 받을 수 있다.

그리고 `localhost:5601` 을 입력할 경우 kibana화면을 통해 검색을 할 수 있다.

<img width="448" height="443" alt="image" src="https://github.com/user-attachments/assets/e2b798fb-8c8c-47ce-ae81-99ea061fa0da" />

이렇게 화면이 뜨게 되고 우리는 `Discover` 를 통해서 저장된 데이터들을 볼 수 있다. 물론 지금은 설정이 되어있지 않아서 아무것도 없다.


## 4️⃣ Spring Logback ELK 연동

- **Spring Boot의 로깅 스택**
    - 개발 시에는 **SLF4J (Simple Logging Facade for Java)** API를 사용해서 로깅 코드를 작성한다. 런타임에 바인딩된 실제 로깅 구현체(Logback, Log4j 등)가 SLF4J 호출을 받아 실제 로그를 남긴다.
    - Spring Boot는 기본적으로 **Logback**을 사용한다.
- **목표**
    - Logback을 통해 애플리케이션 로그를 **Logstash(ELK)**로 전송해 ElasticSearch에서 인덱싱/검색 가능하도록 만들고, Kibana로 모니터링할 수 있게 한다.

`logback-spring.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="true">

    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <appender name="LOGSTASH" class="net.logstash.logback.appender.LogstashTcpSocketAppender">
        <destination>localhost:5044</destination>
        <encoder class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">
            <providers>
                <timestamp/>
                <version/>
                <logLevel/>
                <loggerName/>
                <threadName/>
                <message/>
                <logstashMarkers/>
                <arguments/>
                <mdc/>
                <context/>
            </providers>
        </encoder>
    </appender>

    <!-- root logger -->
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="LOGSTASH"/>
    </root>

</configuration>

```

- **appender**: Logback에서 로그 이벤트를 전달할 대상(콘솔, 파일, 원격서버 등)을 말한다.
    - `name = “CONSOLE”` 로 되어있는 곳은 `ConsoleAppender` 를 통해 콘솔에 출력된다.
    - `name = “LOGSTASH”` 로 되어있는 곳은 `LogstashTcpSocketAppender`를 통해 콘솔에 출력된다.
        - 5044 포트를 통해 TCP 통신을 해서 해당 Appender를 사용한다.
- **encoder**: 로그 이벤트를 어떤 형식(텍스트, JSON 등)으로 직렬화할 것인지 결정.
    - ELK 연동 시 **JSON 인코딩**이 중요하다(ElasticSearch에 적합한 구조로 전송되기 때문).
    - 콘솔의 경우 그냥 출력하면 되기 때문에 pattern 태그를 통해 해당 형식으로 출력한다.
    - logstash의 경우 `LoggingEventCompositeJsonEncoder` 나 `LogstashEncoder` 를 사용한다.
        - 해당 예시에선 아래의 다양한 태그들을 통해 찍고싶은 부분만 찍게 할 수 있다.
        - `LogstashEncoder`를 사용해도 자동으로 알아서 찍어준다.
        - 중요한건 **`JSON 형식으로 Encoding`**된다는 것이다.
        - Elastic Search는 저장된 데이터의 검색을 빠르게 하기위해 Indexing이란 작업을 한다. 해당 작업은 JSON을 기반으로 하기 때문에 Logstash에서 elastic search로 데이터를 보낼때 JSON형태로 보내주어야 인덱싱 작업이 수월하다.
        - 우리가 ELK 스택으로 Log 데이터를 관리하는 이유도 효율적인 모니터링을 통한 즉각 대응 이란 사실을 잊지 말자!
- **mdc**: MDC(Mapped Diagnostic Context)
    - MSA에서는 한 요청이 여러 서비스(예: API Gateway → Auth → Order → Payment → Inventory)를 거치며 처리된다.
    - 각 서비스가 자체 로그를 남기면, 전체의 연관된 흐름을 보는 것이 어렵기 때문에
    - MDC는 요청별로 `traceId`나 `spanId`같은 정보를 로그에 자동으로 포함시켜, 분산 환경에서도 요청 단위로 로그를 추적할 수 있게 해준다.
    - 예를들어, traceId를 검색하게 되면 한 요청에 속한 모든 로그를 추적할 수 있게 된다.
    - 우리는 MSA환경에서 ELK를 통해 로그를 수집하여 효과적인 모니터링을 하는 것이 목적이므로 해당 기술은 필수적이다.
    - 과거에는 sleuth를 사용했지만,  springboot 2.x 이후 micrometer를 사용한다.
        - `implementation 'org.springframework.boot:spring-boot-starter-actuator`
        - `'implementation 'io.micrometer:micrometer-tracing-bridge-brave'`


## 5️⃣ Log를 찍는 곳

로그 수집 대상은 크게 다음 세 가지로 분류했다:

1. **예외 처리**: GlobalExceptionHandler에서 ErrorLog 형태로 처리
2. **데이터 인입(통신 로그)**:
    - HTTP Request/Response (Filter 기반 AccessLog)
    - 외부 API (FeignClient 등)
    - MQ 통신 (Kafka, RabbitMQ 등)
3. **특이 케이스**: 서비스별 비즈니스 로그 또는 성능 로그 등 (CustomLog)


## 6️⃣ Log 형식

위에서 찍는 부분을 분류했을때

예외처리의 경우 일종의 ErrorLog, 특이케이스의 경우 CustomLog, 데이터 인입의 경우 CommunicationLog와 같은 통신로그의 형태로 구조화하는 것이 좋다고 판단되어 아래와 같이 로그 클래스들을 구현했다.

```java
@Getter
@SuperBuilder
public abstract class CommunicationLog {
	private TypeEnum eventType;
}

@Getter
@SuperBuilder
public class AccessLog extends CommunicationLog {
	private final String uri;
	private final String method;
	private final int status;
	private final long responseTimeMs;
	private final Map<String, String> requestHeaders;
	private final Map<String, String> responseHeaders;
	private final String requestBody;
	private final String responseBody;
}

@Getter
@SuperBuilder
public class FeignLog extends CommunicationLog {
	private final String uri;
	private final String method;
	private final int status;
	private final long responseTimeMs;
	private final Map<String, String> requestHeaders;
	private final Map<String, String> responseHeaders;
	private final String requestBody;
	private final String responseBody;
}
```

Request와 Response를 한번에 담는 편이 가독성이 뛰어나기 때문에 해당 구조로 설계했다.

현재는 Access와 Feign 둘다 형식이 똑같지만, 추후에 달라질 수 있기에 일단 분리를 해 두었다.

나중에 Kafka도 추가할경우를 대비해 공통인 CommunicationLog(통신의 의미)로 추상화 하였다.


## 7️⃣ 공통 Log 진입점

여러 메소드마다 각각의 로깅 형식으로 직접 로그를 찍게 되면 중복 코드가 늘어나고, 로깅 포맷이 일관되지 않을 위험이 있다.

따라서 공통적으로 처리할 수 있는 로깅 진입점을 하나 두고, 모든 로그는 이 클래스를 통해 찍히도록 설계했다

```java
public class CustomLogger {

	private static final Logger log = LoggerFactory.getLogger(CustomLogger.class);
	private static final ObjectMapper objectMapper = JacksonUtils.enhancedObjectMapper();

	public static void log(CommunicationLog communicationLog) {
		Map<String, Object> map = objectMapper.convertValue(communicationLog, new TypeReference<>() {
		});
		log.info("{} {}", communicationLog.getEventType().toString(), StructuredArguments.value("event", map));
	}

}
```

`CustomLogger`는 모든 로그의 공통 진입점으로, 로깅 시 다음과 같은 특징을 가진다:

- **ObjectMapper 설정**
    
    `enhancedObjectMapper()`를 사용했다.
    
    이는 일반적인 `ObjectMapper`를 직접 Bean으로 등록해 사용할 때 필요한 여러 세팅(예: `JavaTimeModule` 등록, `FAIL_ON_UNKNOWN_PROPERTIES` 비활성화 등)이 기본으로 적용되어 있어, 날짜/시간 직렬화나 알 수 없는 필드 무시 등 다양한 케이스에서 안정적으로 동작한다.
    
- **데이터 변환**
    
    `convertValue()`를 통해 어떤 형태의 `CommunicationLog`든 Map 형태로 변환한다.
    
    이로써 각 로그 클래스(`AccessLog`, `FeignLog`)가 가진 다양한 필드를 공통된 구조로 변환할 수 있다.
    
- **StructuredArguments 활용**
    
    `StructuredArguments.value("event", map)`을 사용하여 로그 데이터를 구조화했다.
    
    이렇게 하면 Logstash나 Elasticsearch에서 해당 로그를 파싱하기 쉬워지고, 키 기반으로 검색 및 필터링이 가능하다.
    
    즉, 단순 문자열 로그가 아닌 **구조화된 JSON 로그(Structured Log)** 형태로 남기게 되는 것이다.
    

이러한 구조 덕분에, 서비스 내 어떤 부분에서 로그를 찍더라도 동일한 포맷과 구조로 남게 되며,

ELK(Stack)에서 손쉽게 검색·분석할 수 있는 **일관된 로깅 시스템**을 구축할 수 있다.


## 8️⃣ 로그 필터 구현(HTTP)

HTTP 요청은 보통 **WAS → Filter → DispatcherServlet → Interceptor → Controller** 순으로 처리된다.

우리 서비스는 MSA 아키텍쳐이고,  **모든 HTTP 요청/응답을 전역적으로 로깅**하고자 했기 때문에,

스프링 내부 동작 이후에만 개입하는 **Interceptor** 대신 **Filter**를 사용하기로 했다.


### ⚠️문제: Request/Response Body는 한 번만 읽을 수 있다

우리가 구현할 로그 필터는 Request와 Response의 값을 읽어서 로깅을 하는 역할이다.

그런데 여기서 문제는, request와 response의 Body는 각각 `InputStream`과 `OutputStream`으로 구성되어 있다.

이 스트림들은 **한 번 읽거나 쓰면 다시 사용할 수 없는 일회용**이기 때문에,

로그를 남기기 위해 Body를 읽어버리면 이후 로직에서 더 이상 해당 내용을 사용할 수 없게 된다.

예를 들어, Filter에서 Request Body를 읽어버리면 컨트롤러의 `@RequestBody`나 `HttpMessageConverter`는 더 이상 데이터를 읽을 수 없다.

---

### ✅해결책: ContentCachingWrapper 활용

이 문제를 해결하기 위해 스프링은 `ContentCachingRequestWrapper`와 `ContentCachingResponseWrapper`를 제공한다.

이 클래스들은 내부적으로 요청이나 응답의 Stream을 읽을 때, 그 내용을 **ByteArrayOutputStream 형태로 캐싱(caching)** 해둔다.

즉, 한 번 읽은 Body를 이후에도 `getContentAsByteArray()`로 다시 꺼내 쓸 수 있다.

이를 활용하면, **이전 Filter에서 Body를 읽더라도 이후 Filter나 Controller에서 동일한 내용을 다시 사용할 수 있다.**

우리 서비스는 Filter 기반으로 Access Log를 남기기 때문에, 요청과 응답을 로깅하는 `AccessLogFilter` 앞단에

모든 요청과 응답을 `ContentCachingWrapper`로 감싸주는 별도의 Filter를 하나 더 등록했다.

필터의 순서는 다음과 같다. `ContentCachingWrapperFilter` → `AccessLogFilter`

```java
public class ContentCachingFilter implements Filter {

	@Override
	public void doFilter(
		ServletRequest servletRequest,
		ServletResponse servletResponse,
		FilterChain filterChain
	) throws IOException, ServletException {

		ContentCachingRequestWrapper wrappedRequest =
			new ContentCachingRequestWrapper((HttpServletRequest)servletRequest);

		ContentCachingResponseWrapper wrappedResponse =
			new ContentCachingResponseWrapper((HttpServletResponse)servletResponse);

		filterChain.doFilter(wrappedRequest, wrappedResponse);
		wrappedResponse.copyBodyToResponse();
	}

}
```

여기서 중요한게 반드시 `copyBodyToResponse()` 를 사용해야 한다. `ContentCachingResponseWrapper`는 응답 데이터를 즉시 클라이언트로 전달하지 않는다.

대신 내부의 `ByteArrayOutputStream`에 임시 저장해두기 때문에, Filter에서 로그를 남긴 뒤 반드시 `copyBodyToResponse()`를 호출해야 한다.

이 메서드를 호출하지 않으면 **캐시된 응답이 실제로 클라이언트에게 전달되지 않는다.**

즉, 응답 Body를 읽은 뒤 복사하지 않으면 브라우저는 빈 응답을 받게 된다.

```java
public class AccessLogFilter extends OncePerRequestFilter {

	@Override
	protected void doFilterInternal(
		HttpServletRequest request,
		HttpServletResponse response,
		FilterChain filterChain
	) throws ServletException, IOException {

		long start = System.currentTimeMillis();
		filterChain.doFilter(request, response);
		long duration = System.currentTimeMillis() - start;

		if (request instanceof ContentCachingRequestWrapper req
			&& response instanceof ContentCachingResponseWrapper res) {

			AccessLog logEvent = buildAccessLog(req, res, duration);
			CustomLogger.log(logEvent);

		}

	}

	private AccessLog buildAccessLog(ContentCachingRequestWrapper req, ContentCachingResponseWrapper res,
		long elapsedTime) {
		return AccessLog.builder()
			.eventType(TypeEnum.ACCESS)
			.uri(req.getRequestURI())
			.method(req.getMethod())
			.status(res.getStatus())
			.responseTimeMs(elapsedTime)
			.requestHeaders(extractHeaders(req))
			.responseHeaders(extractHeaders(res))
			.requestBody(readRequestBody(req))
			.responseBody(readResponseBody(res))
			.build();
	}

	private Map<String, String> extractHeaders(HttpServletRequest request) {
		Map<String, String> headers = new LinkedHashMap<>();
		Enumeration<String> names = request.getHeaderNames();
		while (names.hasMoreElements()) {
			String name = names.nextElement();
			headers.put(name, request.getHeader(name));
		}
		return headers;
	}

	private Map<String, String> extractHeaders(HttpServletResponse response) {
		Map<String, String> headers = new LinkedHashMap<>();
		for (String name : response.getHeaderNames()) {
			headers.put(name, response.getHeader(name));
		}
		return headers;
	}

	private String readRequestBody(ContentCachingRequestWrapper request) {
		try {
			byte[] buf = request.getContentAsByteArray();

			if (buf.length == 0 && request.getContentLength() > 0) {
				buf = StreamUtils.copyToByteArray(request.getInputStream());
			}

			if (buf.length == 0)
				return null;

			String encoding = Optional.of(request.getCharacterEncoding()).orElse(StandardCharsets.UTF_8.name());

			return new String(buf, encoding);
		} catch (Exception e) {
			return null;
		}
	}

	private String readResponseBody(ContentCachingResponseWrapper response) {
		try {
			byte[] buf = response.getContentAsByteArray();

			if (buf.length == 0)
				return null;

			String encoding = Optional.of(response.getCharacterEncoding()).orElse(StandardCharsets.UTF_8.name());

			return new String(buf, encoding);
		} catch (Exception e) {
			return null;
		}
	}

}`
```

해당 로그필터를 구현하면서 제일 어려웠던 일은 request body를 읽어와서 파싱하는 부분이다.

```java
@Override
public int read() throws IOException {
	int ch = this.is.read(); //is는 ServletInputStream
	if (ch != -1 && !this.overflow) {
		if (contentCacheLimit != null && cachedContent.size() == contentCacheLimit) {
			this.overflow = true;
			handleContentOverflow(contentCacheLimit);
		}
		else {
			cachedContent.write(ch);
		}
	}
	return ch;
}

@Override
public int read(byte[] b) throws IOException {
	int count = this.is.read(b);
	writeToCache(b, 0, count);
	return count;
}

private void writeToCache(final byte[] b, final int off, int count) throws IOException{
	if (!this.overflow && count > 0) {
		if (contentCacheLimit != null &&
				count + cachedContent.size() > contentCacheLimit) {
			this.overflow = true;
			cachedContent.write(b, off, contentCacheLimit - cachedContent.size());
			handleContentOverflow(contentCacheLimit);
			return;
		}
		cachedContent.write(b, off, count);
	}
}
```

`ContentCachingRequestWrapper`의 내부 동작을 보면, `getInputStream().read()`가 호출될 때마다 `cachedContent.write()`를 통해 Body가 캐싱된다.

즉, **InputStream이 실제로 읽히기 전까지는 캐싱된 Body가 존재하지 않는다.**

문제는 대부분의 경우 InputStream이 읽히는 시점이 `@RequestBody`를 통해 `HttpMessageConverter`가 객체로 매핑할 때라는 점이다.

```java
try {
	byte[] buf = request.getContentAsByteArray();

	if (buf.length == 0 && request.getContentLength() > 0) {
		buf = StreamUtils.copyToByteArray(request.getInputStream());
	}

	if (buf.length == 0)
		return null;

	String encoding = Optional.of(request.getCharacterEncoding()).orElse(StandardCharsets.UTF_8.name());

	return new String(buf, encoding);
} catch (Exception e) {
	return null;
}
```

이때는 `getInputStream()`을 통해 직접 한 번 읽어 캐싱을 유도해야 한다.

이 과정을 거치면 `ContentCachingRequestWrapper` 내부의 `cachedContent`가 채워지고, Controller에서도 동일한 Request Body를 정상적으로 읽을 수 있다.

단, **이 작업은 반드시 `ContentCachingRequestWrapper`로 감싸진 상태에서만 수행해야 한다.**

그렇지 않으면 원본 Stream이 그대로 소비되어 이후 로직에서 Body를 읽을 수 없게 된다.


## 9️⃣ Feign 로깅

Feign package의 `Logger`를 상속해서 `FeignLogger`를 구현했다. 핵심 아이디어는 **Feign의 Response에서 Request 정보(및 body)를 함께 가져올 수 있기 때문에** `logAndRebufferResponse()` 한 곳에서 Request/Response를 동시에 읽고 로그를 남기도록 한 것이다.

```java
public class FeignLogger extends Logger {

	@Override
	protected void log(String configKey, String format, Object... args) {
	}

	@Override
	protected void logRequest(String configKey, Level logLevel, Request request) {
	}

	@Override
	protected Response logAndRebufferResponse(String configKey, Level logLevel, Response response, long elapsedTime)
		throws IOException {

		byte[] requestBodyData = response.request().body();

		byte[] responseBodyData = (response.body() == null) ?
			null : Util.toByteArray(response.body().asInputStream());

		String requestBody = parseBody(requestBodyData, response.request().charset());
		String responseBody = parseBody(responseBodyData, response.charset());

		FeignLog logData = FeignLog.builder()
			.eventType(TypeEnum.FEIGN)
			.uri(response.request().url())
			.method(response.request().httpMethod().name())
			.status(response.status())
			.responseTimeMs(elapsedTime)
			.requestHeaders(extractHeaders(response.request().headers()))
			.responseHeaders(extractHeaders(response.headers()))
			.requestBody(requestBody)
			.responseBody(responseBody)
			.build();

		CustomLogger.log(logData);

		return response.toBuilder().body(responseBodyData).build();
	}

	private Map<String, String> extractHeaders(Map<String, Collection<String>> headers) {
		if (headers == null)
			return Collections.emptyMap();
		return headers.entrySet().stream()
			.collect(Collectors.toMap(Map.Entry::getKey, e -> String.join(",", e.getValue())));
	}

	private String parseBody(byte[] data, Charset charset) {
		if (data == null || data.length == 0)
			return null;
		return new String(data, charset == null ? StandardCharsets.UTF_8 : charset);
	}

}
```

### log()와 logRequest() 미구현 이유

- `log()`는 단순 포맷/형식 보조용 메서드다. 우리는 모든 로깅을 중앙 `CustomLogger`로 추상화했기 때문에 여기서 별도 처리를 할 필요가 없어 비워뒀다.
- `logRequest()`를 따로 구현하지 않은 이유는 **Request와 Response를 함께 담은 하나의 통합 로그(FeignLog)를 원했기 때문**이다. Feign의 `Response`는 원본 `Request` 참조를 갖고 있으므로, 응답 시점에 Request 정보까지 함께 가져와 한 번에 기록하는 편이 깔끔하다.

### logAndRebufferResponse()에서 한 번에 처리하는 이유

- 원래 Response의 body를 읽으면 Stream이므로 소모되지만,
- `logAndRebufferResponse()`는 읽은 바디를 다시 `toBuilder().body(...)`로 재구성해 반환함으로써, 이후 Feign 호출자(클라이언트)가 응답 바디를 정상적으로 읽을 수 있도록 보장한다.
    
    ```java
    // logAndRebufferResponse() 내부 코드
    byte[] bodyData = Util.toByteArray(response.body().asInputStream());
    ... ...
    return response.toBuilder().body(bodyData).build();
    ```
    
- 따라서 안전하게 Stream을 처리하는 해당 클래스에서 로그를 남기는 것이 좋다.


## 1️⃣0️⃣ Filter 등록 순서와 AutoConfiguration 적용

앞서 언급했듯, Filter는 다음과 같은 순서로 실행되어야 한다. ContentCachingWrapperFilter → AccessLogFilter

`ContentCachingWrapperFilter`는 요청과 응답의 Stream을 캐싱하기 때문에, 그 이후 단계의 `AccessLogFilter`가 Body를 안전하게 읽을 수 있다.

만약 순서가 바뀌면, 캐싱이 이루어지지 않은 상태에서 Stream을 읽게 되어 Body가 사라지거나, 컨트롤러에서 데이터를 읽지 못하는 문제가 발생할 수 있다.

이 순서를 보장하기 위해, `@AutoConfiguration`을 사용하여 **FilterRegistrationBean**을 명시적으로 등록했다.

```java
@AutoConfiguration
public class LoggingAutoConfiguration {

	@Bean
	public FilterRegistrationBean<Filter> contentCachingFilter() {
		FilterRegistrationBean<Filter> registration = new FilterRegistrationBean<>();
		registration.setFilter(new ContentCachingFilter());
		registration.setOrder(Integer.MIN_VALUE);
		registration.addUrlPatterns("/*");
		return registration;
	}

	@Bean
	public FilterRegistrationBean<Filter> loggingFilter() {
		FilterRegistrationBean<Filter> registration = new FilterRegistrationBean<>();
		registration.setFilter(new AccessLogFilter());
		registration.setOrder(Integer.MIN_VALUE + 1);
		registration.addUrlPatterns("/*");
		return registration;
	}

}
```

그런데 단순히 `@Configuration`만 선언하면, 해당 설정은 **직접 포함된 애플리케이션에만 적용**되기 때문에 전역 필터로써 사용할 수 없다.

우리는 **공통 로깅 모듈**로서, 다른 애플리케이션(도메인)에서도 자동으로 이 Filter들이 적용되길 원했기 때문에 **Spring Boot의 AutoConfiguration**을 사용했다.

`LoggingAutoConfiguration`을 자동 구성 대상으로 인식시키기 위해, 아래의 파일을 생성해야 한다:

`src/main/resources/META-INF.spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 에 아래의 내용을 넣어야한다.

```java
store.nightmarket.logging.config.LoggingAutoConfiguration 
//해당 AutoConfiguration 클래스의 위치
```

이 설정은 Spring Boot가 애플리케이션 구동 시 해당 AutoConfiguration 클래스를 자동으로 감지하고 로드하도록 해준다.

즉, **별도의 Bean 등록 없이도 모든 애플리케이션의 HTTP 요청/응답을 전역적으로 로깅할 수 있게 된다.**

만약 이 파일을 누락한다면, `LoggingAutoConfiguration`이 자동으로 로드되지 않아 Filter가 전역적으로 등록되지 않는다.

결과적으로 **“모든 HTTP 요청/응답을 전역적으로 로깅한다”는 목표를 달성할 수 없게 된다.**



## 1️⃣1️⃣ Kibana 모니터링

`localhost:5601`로 접속해 Kibana 화면에 들어가면, 

상단 메뉴의 **Discover** 탭에서 Logstash를 통해 수집된 로그들을 조회할 수 있다.

여기서 검색창에 `"Access"`라는 키워드를 입력하면, `eventType`이 `Access`로 설정된 로그들만 필터링되어 표시된다.

이는 우리가 **CustomLogger에서 StructuredArguments를 사용**하고, **Logback JSON Encoder를 통해 로그를 JSON 형태로 변환**했기 때문에 가능한 일이다.

<img width="1800" height="700" alt="image" src="https://github.com/user-attachments/assets/67e9055e-13a1-476d-83f4-fff025ad5b6b" />

Access키워드로 검색한 화면

---

### ✅JSON 구조화의 이유

하나의 로그를 클릭하면 Kibana에서 Table 형태(필드별 계층 구조)로 상세 데이터를 볼 수 있다.

예를 들어, 아래와 같은 형태로 필드가 트리 구조로 표현된다:

```
event.requestHeaders.content-type
event.requestHeaders.user-agent
event.responseHeaders.status
```

이처럼 Elasticsearch는 **JSON 문서의 중첩 구조를 그대로 인덱싱**하기 때문에, `event.requestHeaders.*`와 같이 계층적으로 데이터를 탐색하고 검색할 수 있다.

즉, 우리가 로그를 단순 문자열로 남기는 대신 **JSON 형태로 인코딩한 이유는 Elasticsearch의 인덱싱 및 검색 기능을 최대로 활용하기 위함**이다.

<img width="768" height="588" alt="image" src="https://github.com/user-attachments/assets/3e4141c7-4778-4a9d-9e25-2ecf668e2c66" />

Log 하나를 클릭해서 Table형태로 본 화면이다.

---

### ⚠️인덱스 매핑(Index Mapping) 주의사항

Kibana의 **Stack Management → Index Management** 메뉴로 이동하면, 현재 Elasticsearch에 존재하는 인덱스들의 매핑 구조(mapping)를 확인할 수 있다.

<img width="846" height="773" alt="image" src="https://github.com/user-attachments/assets/72998918-2c7f-4296-9e0a-44647bbca3f1" />

index mapping 화면

이 매핑은 **Logstash가 로그 데이터를 처음 수집할 때 자동으로 생성**된다.

즉, Logstash가 전송한 JSON 구조를 보고 Elasticsearch가 각 필드의 타입(`keyword`, `text`, `long`, `object` 등)을 **자동으로 추론**해 매핑 테이블을 만든다.

문제는 여기서 발생한다 

- 로그 구조(필드명 또는 타입)가 변경되면, 기존 매핑과 새 데이터의 구조가 맞지 않게 된다.
- Elasticsearch는 기존 매핑에 없는 필드나 타입이 충돌하는 데이터는 자동으로 인덱싱하지 않고 드랍(drop)한다.
- 즉, Logstash → Elasticsearch 전송 자체는 성공하더라도, **매핑 불일치로 인해 Kibana에 로그가 표시되지 않을 수 있다.**

---

### 🛠️ 매핑 변경 시 대처 방법

만약 로그 구조를 변경했다면, 반드시 다음 단계를 수행해야 한다:

1. **기존 인덱스 삭제**
    
    ```
    DELETE logstash-* //적용해 놓은 이름 마다 다르다. 필자의 경우 my-logs-* 이다.
    ```
    
    (혹은 `logstash-2025.10.30`처럼 날짜 기반 인덱스만 부분 삭제)
    
2. **Logstash 재시작 또는 새로운 인덱스 생성**
    - 새로운 로그가 유입되면 Elasticsearch가 다시 구조를 분석해 새로운 매핑을 자동 생성한다.
3. **Kibana Index Pattern 갱신**
    - Kibana의 “Index Pattern” 화면에서 “Refresh field list”를 클릭하면 새 매핑 구조가 반영된다.

---

### 매핑을 직접 정의

자동 매핑(dynamic mapping)은 편리하지만, 운영 환경에서는 **매핑 충돌로 로그 누락이 발생하기 쉬움**.

이를 방지하기 위해 Elasticsearch에서는 명시적 매핑(Explicit Mapping)을 미리 정의할 수 있다.

예를 들어, `access-log-template.json`을 다음과 같이 작성해 매핑을 고정할 수 있다:

```json
{
  "index_patterns": ["logstash-*"],
  "mappings": {
    "properties": {
      "event": {
        "properties": {
          "uri": { "type": "keyword" },
          "status": { "type": "integer" },
          "requestHeaders": { "type": "object", "enabled": true },
          "responseTimeMs": { "type": "long" }
        }
      }
    }
  }
}

```

이렇게 하면 Elasticsearch가 로그 구조를 바꿔도 자동으로 새로운 매핑을 생성하지 않으며,

**예상치 못한 인덱싱 충돌이나 로그 누락을 방지**할 수 있다.

---
Logback 설정 방법을 정리하였습니다. 
Logback 설정에 따라 특정 로그를 따로 file에 저장 할 수도 있습니다.
그리고 로그 종류를 분리하여(sql log와 sql 외의 로그) file로 저장할 수 있습니다. 

그리고 RollingFileAppender 를 이용해 로그 파일을 롤링할 수도 있습니다. 


---

## JPA 환경설정 파일 셋팅: application.yml

> 목적
- Spring Boot 에서 SQL 쿼리 기록 


### JPA 쿼리 로깅 방법 
> 표준 출력 방법 - 비추천
- 비추천 이유
  - 로깅 프레임워크의 최적화 없이 직접적으로 모든 것을 시스템 콜을 사용하는 `표준 출력`으로 넘긴다. 그리고, placeholder 파라미터를 남기지 않는다.
- 셋팅 방법
   - application.properties 에 추가 
   ```
   spring.jpa.show-sql=true
   ```
   - SQL을 보기 좋게 정렬하여 출력  
   ```
   spring.jpa.properties.hibernate.format_sql=true
   ```

> Logger를 통한 방법
- 작동 방법
  - 구성된 addendper로 로그가 전송된다.
- 셋팅 방법  
  - SQL 쿼리 기록   
    ```
    logging.level.org.hibernate.SQL=DEBUG
    ```
  - placeholder 파라미터 기록 
    ```
    logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE 
    ```
  - SQL을 보기 좋게 정렬하여 출력  
    ```
    spring.jpa.properties.hibernate.format_sql=true
    ```

### 작동 방법

Spring/Hibernate 클래스 에는 SQL 생성/매개변수 설정을 로깅하는 코드가 있다.
해당 로그레벨이 DEBUG/TRACE로 설정되어 있어서, 로그 레벨을 변경해주면 SQL문을 볼 수 있다.


### 실제 로그 확인

1. [DEBUG] [Test worker] [org.hibernate.SQL]  이 부분은 `org.hibernate.SQL: debug` 셋팅
2. Hibernate: 이 부분은 `spring.jpa.properties.hibernate.show_sql=true` 셋팅 
- 2번 방법은 사용하지 않고, Logger를 이용한 1번 방법만 사용하였다.

```log
15:46:21.696 [DEBUG] [Test worker] [org.hibernate.SQL] - 
    select
        sidedish0_.sidedish_id as sidedish1_2_,
        sidedish0_.description as descript2_2_,
        sidedish0_.name as name3_2_,
        sidedish0_.price as price4_2_,
        sidedish0_.stock_quantity as stock_qu5_2_ 
    from
        sidedish sidedish0_
Hibernate: 
    select
        sidedish0_.sidedish_id as sidedish1_2_,
        sidedish0_.description as descript2_2_,
        sidedish0_.name as name3_2_,
        sidedish0_.price as price4_2_,
        sidedish0_.stock_quantity as stock_qu5_2_ 
    from
        sidedish sidedish0_
```

> logback.xml 을 DEBUG모드로 설정 
- 아래 내용을 추가로 볼 수 있다. 쿼리의 실행과정을 단계 별로 볼 수 있다.     
DB 쿼리의 실행과정을 볼 수 있어서 처음 JPA를 시작할 때 확인해보면 좋다.
  - HQL AST
  - SQL AST
  - parse() HQL

---

## about logback 

> Logback 아키텍처를 구성하는 3가지 클래스 
1. Logger
2. Appender 
3. Layout

> Logger
- 로그 메세지의 컨텍스트 
- 애플리케이션이 로그 메세지를 생성하기 위해 상호 작용하는 클래스 

> Appender
- 최종 목적지에 로그 메세지 배치 
- Logger는 둘 이상의 Appender를 가질 수 있다

> Layout
- 출력할 메세지를 준비
- 메세지 형식 지정을 위한 사용자 정의 클래스 생성 지원
- 기존 클래스에 강력한 구성 옵션 지원

### 설정

> 의존성 설정
- Logback은 SLF4J(Simple Logging Facade for Java)를 기본 인터페이스로 사용
- [ ] 내 프로젝트 같은 경우는 따로 의존성 설정을 해주지 않았는데 logback과 slf4j 관련 jar 파일이 추가되어 있다. 왜일까?


> 클래스패스
- 런타임을 위한 클래스 경로에 logback-classic.jar  이 필요
- pom.xml 에 테스트 종속성으로 추가
- [ ] 이것도 자동으로 되었다. 왜일까?

> Logback 작동방식 
- logback.xml 예시
```xml
<configuration>
  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
      <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
    </encoder>
  </appender>

  <root level="debug">
    <appender-ref ref="STDOUT" />
  </root>
</configuration>
```
- logger를 사용하는 코드
```java
public class Example {
    private static final Logger logger 
      = LoggerFactory.getLogger(Example.class);

    public static void main(String[] args) {
        logger.info("Example log from {}", Example.class.getSimpleName());
    }
}
```

1. 클래스 이름 ConsoleAppender 를 참조하는 STDOUT 이라는 Appender 가 있고
2. 로그 메세지 형식을 설명하는 패턴이 있다.
3. 코드에서 Logger 객체를 생성하고, info() 메서드를 통해 메세지 전달

### Logger Context

> 일반적 logging context
1. Logback에 메세지를 기록하려면 SLF4J나 Logback에서 Logger를 초기화한다
```java
private static final Logger logger = LoggerFacotory.getLogger(Example.class);
```
2. 그리고 사용한다. 
```java
 logger.info("Example log from {}", Example.class.getSimpleName());
```

- 모든 로거 는 사전 정의된 루트 로거의 자손이다.
- Logger 에 레벨이 명시적으로 할당되지 않은 경우 가장 가까운 조상의 레벨을 상속
- 루트 로거의 기본값은  DEBUG

> 매개변수화 된 메세지
- 중괄호 {}는 모든 Object 를 허용 하고 해당 toString() 메서드를 사용하여 로그 메시지가 필요한지 확인한 후에만 메시지를 빌드한다.
- 메모리 할당, 개체 직렬화, 문자열 연결, 추후 가비지 컬렉터가 수반된다.
```java
log.debug("Current count is {}", count);
```


---
 
## about logback.xml 

### 구성정보 

> 구성정보 찾는 방식
1. classpath에서 logback-test.xml , logback.groovy(java9이하) , logback.xml 이라는 이름의 파일을 순서대로 검색
2. 라이브러리가 해당 파일을 찾지 못하면 Java의 ServiceLoader 를 사용하여 com.qos.logback.classic.spi.Configurator 의 구현자를 찾는다.
3. 구성 파일을 찾을 수 없으면 ConsoleAppender  를 만들고 루트 로거와 연결하도록 자체 구성

> logback 3가지 컴포넌트 
1. `logback-core` :  핵심 코어 컴포넌트
2. `logback-classic` :  slf4j에서 사용 가능하도록 만든 플러그인 컴포넌트
3. `logback-access` :  HTTP 요청에 대해 강력한 디버깅 기능을 제공하는 컴포넌트


### configuration 태그 

> logback.xml 예시
- 토이 프로젝트 logback.xml    
    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE configuration>
    <configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <layout class="ch.qos.logback.classic.PatternLayout">
            <Pattern>%d{HH:mm:ss.SSS} [%-5level] [%thread] [%logger{36}] - %m%n</Pattern>
        </layout>
    </appender>

    <root level="DEBUG">
        <appender-ref ref="STDOUT" />
    </root>
    </configuration>
    ```

> configuration 태그 구성요소
1. `root`     : 최대 1개 
2. `appender` : 0개 이상  
3. `logger`   : 0개 이상  


<br><br>

### 태그 구성요소 상세 설명

> appender 태그
- `name`  : appender 이름 명시
- `class` : 인스턴스화 할 appender 클래스 명시
```xml
  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <layout class="ch.qos.logback.classic.PatternLayout">
      <Pattern>%d{HH:mm:ss.SSS} [%-5level] [%thread] [%logger{36}] - %m%n</Pattern>
    </layout>
  </appender>
```
- `encoder`
- `filter`

> logger 태그
- `name`  : logger 이름 명시
- `level` : log level 설정
  - 보통 옵션 : TRACE, DEBUG, INFO, WARN, ERROR, ALL, OFF (ALL < TRACE < DEBUG < INFO < WARN < ERROR < OFF)
  - INHERITED , NULL(같다) : 상속하는 상위 로거의 level을 따름
- `additivity` : appender 태크의 누적관련 속성 cumulative의 true/false 설정
- 종속 태그 `appender-ref`
  - 해당 태그를 0개 이상 포함 가능.
  - 각 <appender-ref> 태그로 포함된 appender는 로거에 추가 됨
- 특별한 셋팅이 없을 경우 root logger의 level, appender-ref 셋팅을 상속한다. 

- 예시
  - appender-ref는 지정하지 않았으므로, root logger의 것을 상속.
```xml
 <logger name="com.baeldung.logback" level="INFO" /> 
 <logger name="com.baeldung.logback.tests" level="WARN" /> 
```

> root 태그 
- 가장 최상단의 로거이므로 level 값으로 INHERITED/NULL을 가질 수 없다
  ```xml
  <root level="DEBUG">
    <appender-ref ref="STDOUT" />
  </root>
  ```

### Troubleshooting Configuration

- logback.xml은 복잡해질 수 있으므로 트러블슈팅을 위해 기본 제공하는 메커니즘이 있다.
- Logback이 configuration을 처리할 때 디버그 정보를 볼 수 있다.
```xml
<configuration debug="true">
  ...
</configuration>
```

### 자동 Reloading configuration 

> 매개변수
- `scan` : application이 실행되는 동안 로깅 구성 reload하도록 설정 할 수 있다.
- `scanPeriod` : 미설정 시 기본 60초 
- 예시
```xml
<configuration scan="true" scanPeriod="15 seconds">
  ...
</configuration>
```

### 변수 사용
- 구성파일에 변수를 사용할 수 있다.
- 구성 스크립트 내/외부에서 변수 정의 가능.
- 구성스크립트 내부 변수 정의 예시
```xml
<property name="LOG_DIR" value="/var/log/application" />
<appender name="FILE" class="ch.qos.logback.core.FileAppender">
    <file>${LOG_DIR}/tests.log</file>
    <append>true</append>
    <encoder>
        <pattern>%-4relative [%thread] %-5level %logger{35} - %msg%n</pattern>
    </encoder>
</appender>
```
- 외부 변수 정의 예시
  - 시스템 속성 사용 
  - 명령줄에서 LOG_DIR 값을 설정
   ```s
   $ java -DLOG_DIR=/var/log/application com.myproject.logback.LogbackTests
   ```

---

## Appender

- Logger는 LoggingEvents를 Appender 들에게 전달한다.
- Appender는 실제 로깅 작업 수행 
- 파일, 콘솔 외에도 다양하게 Appender를 수행할 수 있는 곳들이 있다.

> ConsoleAppender
- System.out  또는 System.err 에 메시지를 추가
- OutputStreamWriter 를 사용하여 I/O를 버퍼링


> FileAppender
- 예시
```xml
    <appender name="FILE" class="ch.qos.logback.core.FileAppender">
        <file>tests.log</file>
        <append>true</append>
        <encoder>
            <pattern>%-4relative [%thread] %-5level %logger{35} - %msg%n</pattern>
        </encoder>
    </appender>
```
- 관련태그
  - `append`
    - true: 파일의 기존 내용 뒤에 append
    - false : 파일에 덮어 쓴다. 기존 내용 삭제됨.
  

- 전체 logback.xml 예시
  - com.baeldung.logback.tests logger 는 tests.log와 콘솔에 모두 로깅이 기록된다.
  - 이유는 Appender는 누적되기 때문이다. additivity 옵션을 사용할지 않으면 기본 true이다.
  - 누적을 원하지 않는 경우에는 `additivity="false"`로 셋팅해준다. 
  
```xml
  <configuration debug="true">
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <!-- encoders are assigned the type
             ch.qos.logback.classic.encoder.PatternLayoutEncoder by default -->
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <appender name="FILE" class="ch.qos.logback.core.FileAppender">
        <file>tests.log</file>
        <append>true</append>
        <encoder>
            <pattern>%-4relative [%thread] %-5level %logger{35} - %msg%n</pattern>
        </encoder>
    </appender>
    
    <logger name="com.baeldung.logback" level="INFO" /> 
    <logger name="com.baeldung.logback.tests" level="WARN" additivity="true"> 
        <appender-ref ref="FILE" /> 
    </logger> 

    <root level="debug">
        <appender-ref ref="STDOUT" />
    </root>
</configuration>
```

> RollingFileAppender
- 날짜, 로그파일 크기에 따라 log파일 rolling 
- 예시
```xml
<property name="LOG_FILE" value="LogFile" />
<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <file>${LOG_FILE}.log</file>
    <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
        <!-- daily rollover -->
        <fileNamePattern>${LOG_FILE}.%d{yyyy-MM-dd}.gz</fileNamePattern>

        <!-- keep 30 days' worth of history capped at 3GB total size -->
        <maxHistory>30</maxHistory>
        <totalSizeCap>3GB</totalSizeCap>
    </rollingPolicy>
    <encoder>
        <pattern>%-4relative [%thread] %-5level %logger{35} - %msg%n</pattern>
    </encoder>
</appender> 
```
- 관련 태그
  - rollingPolicy : TimeBasedRollingPolicy로 30일마다 file을 gz으로 압축해 분리할 수 있다.
  - 분리되면, RollingFileAppender는 새로운 LogFile.log에 로그를 쓴다.
  - rollingPolicy에 대한 것은 다양하게 있으며, 공식문서 참고.
  - https://logback.qos.ch/manual/appenders.html#onRollingPolicies

> Custom Appender
- Logback의 기본 어펜더 클래스 중 하나를 확장하여 커스텀 어펜더를 생성
- 참고 : https://www.baeldung.com/custom-logback-appender

---

## Layout
- 로그 메세지를 형식화한다.
- 커스텀 layout을 만드는 것도 가능  : https://logback.qos.ch/manual/layouts.html#writingYourOwnLayout
  

---

## 기타 할 수 있는 설정
- SQL문 로그를 기타 로그 파일과 분리

---

## 결론! 설정한 logback.xml 파일

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration>
<configuration debug="true">
  <!--ConsoleAppender-->
  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <layout class="ch.qos.logback.classic.PatternLayout">
      <Pattern>%d{HH:mm:ss.SSS} [%-5level] [%thread] [%logger{36}] - %m%n</Pattern>
    </layout>
  </appender>

  <!--FileAppender-->
  <property name="LOG_DIR" value="C:/_NDATA" />
  <appender name="FILE" class="ch.qos.logback.core.FileAppender">
    <file>${LOG_DIR}/sidedish_tests.log</file>
    <append>true</append>
    <layout>
      <pattern>%d{HH:mm:ss.SSS} [%-5level] [%thread] [%logger{36}] - %msg%n</pattern>
    </layout>
  </appender>


  <!-- 1. Output SQL to console-->
  <logger name="org.hibernate.SQL" additivity="true" level="DEBUG" >
    <appender-ref ref="FILE"/>
  </logger>

  <!-- 2. Output SQL parameters-->
  <logger name="org.hibernate.type.descriptor.sql.BasicBinder" additivity="true" level="TRACE" >
    <appender-ref ref="FILE"/>
  </logger>

  <root level="DEBUG">
    <appender-ref ref="STDOUT" />
  </root>
</configuration>
```

---

> 참고자료
- sql 셋팅법 정리 : https://www.baeldung.com/sql-logging-spring-boot
- about logback : https://www.baeldung.com/logback
- 공식메뉴얼 : https://logback.qos.ch/manual/appenders.html
- Logging 스프링 공식 메뉴얼 : https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.logging
 - 색깔 지정등도 할 수 있다.


> 추가적으로 알게 된 키워드
- 표준 스트림 , 표준 출력 
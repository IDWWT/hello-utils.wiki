## 1. Spring 과 Spring Boot

#### Spring 

기존 기술의 복잡성을 줄인 프레임워크

#### Spring Boot

Spring 으로 애플리케이션을 만들 때 필요한 설정을 간편하게 처리해주는 별도의 프레임워크. 

- 배포 시 별도의 외장 웹 서버 설치하여 프로젝트를 War 파일로 빌드하여 배포했어야 하는데, Spring Boot 는 자체 내장 웹서버를 가지고 있어 빠르고 간편하게 배포 가능하다.
- 독립적으로 실행 가능한 Jar 파일로 프로젝트를 빌드할 수 잇어 클라우드 서비스 및 도커와 같은 가상화 환경에 빠르게 배포 가능. 



## 2. JPA

Java Persistence API

1. SQL 문이 아닌 Method 를 통해 DB 를 조작할 수 있다. 내부적으로는 쿼리를 생성하여 DB 를 조작하지만, 개발자가 신경쓰지 않아도 된다. 
2. 매핑하는 정보가 Class 로 명시 되었기 때문에 ERD 를 보는 의존도를 낮출 수 있고 유지보수 및 리팩토링에 유리하다. 
3. 복잡하고 무거운 Query 는 속도를 위해 별도의 튜닝이 필요하기 때문에 결국 SQL 문을 써야할 수도 있다. 
4. SQL 이 아닌 객체 중심으로 개발할 수 있다. 

```
귀찮은 문제들은 JPA 에게 맡기고 더 좋은 객체 모델링과 더 많은 테스트를 작성하는데 우리의 시간을 보내자. 개발자는 SQL Mapper 가 아니다. - 김영한
```



## 3. Gradle

빌드도구는 소스코드를 실행 가능한 애플리케이션으로 만들어주는 도구를 말한다. 빌드 도구는 개발자가 스크립트를 작성하여 다양한 작업을 수행할 수 있게 해준다.

1. 소스코드를 컴파일하거나 패키징할 수 있다.
2. 테스트를 자동으로 수행하거나 의존성 주입 및 배포 작업을 할 수 있다.



빌드도구에 따라 스크립트 작성 시 사용하는 문법이 다르다. 

- **앤트** > XML 스크립트 (라이브러리 자동 업데이트 기능이 없음. 레거시)
- **메이븐** > XML 스크립트 기반. pom.xml 파일로 의존성을 관리한다. 
- **그래들** > Groovy 문법사용. Build.gradle 에 스크립트를 작성함. 
  - 스크립트가 훨씬 간결함
  - Gradle 은 캐싱을 하기 때문에 다른 빌드 도구보다 빌드 속도가 빠르다. (Build Cache 이용할 경우 Maven 과 최대 100배 차이남)
  - 멀티 프로젝트 빌드 기능이 있음



## 4. application.yml

Spring Boot 프로젝트에서는 일반적으로 프로젝트의 각종 설정을 application.properties 또는 application.yml 파일을 통해 하게 된다. 



#### properties 

각 줄마다 key=value 형태로 이뤄져 있음

```
# DB Setting
spring.datasource.driver-class-name=oracle.jdbc.driver.OracleDriver
spring.datasource.url=jdbc:oracle:thin:@localhost:1521:orcl
spring.datasource.username=username
spring.datasource.password=password
```



#### yml

들여쓰기로 구분되는 구조 및 key: value 의 형태로 이뤄져 있음

```
# DB Setting
spring:
  datasource:
    driver-class-name: oracle.jdbc.driver.OracleDriver
    url: jdbc:oracle:thin:@localhost:1521:orcl
    username: username
    password: password
```





## 5. Spring Boot 폴더 구조

![img](https://velog.velcdn.com/images/sunil1369/post/4991bee8-9790-4fc3-9797-6fe58df5f655/image.png)

#### Web Layer

- 대표 : @Controller 
- 외부 요청과 응답에 대한 전반적인 영역을 의미한다. 



#### Service Layer

- @Service
- 일반적으로 컨트롤러와 저장소의 중간에 위치한다.
- @Transactional 과 도메인간의 연산 순서를 보장해준다.



#### Repository Layer 

- @Repository
- DB 와 같은 데이터 저장소에 접근하는 영역



#### DTOs

- DTO(Data Transfer Object) 는 계층간의 데이터 교환을 위한 객체를 이야기한다.
- DTO 클래스란 ? >> Request 와 Response 용 클래스로, 자주 변경이 필요한 클래스이다. View Layer 와 DB Layer 를 철저하게 분리하기 위해 Entity 클래스와 DTO 클래스를 분리한다. 



#### Domain Model

- @Entity
- 개발대상(= 도메인) 을 모든 사람이 동일한 관점에서 이해할 수 있고 공유할 수 있도록 단순화 한 것을 도메인 모델이라고 한다.
- 비즈니스 로직 처리



![img](https://velog.velcdn.com/images/sunil1369/post/32bc9865-b6bb-43d3-b6ae-0d8be33ada8d/image.png)

1. Client 에서 DTO 를 통해 요청을 보낸다.
2. DTO 를 통해 Controller 에 도착하면 Controller 에서는 Service 를 호출한다.
3. Service 에서 비즈니스 로직을 처리한다. (DB 에 접근해야 하는경우 Repository 로 이동하여 접근을 한다.)
4. Repository 는 DB 에 접근하는 소스코드가 존재한다. DB 에 접근하고 쿼리문을 통한 트랜잭션 실행할 경우 Domain 을 호출한다.
5. Domain 은 DB 테이블과 직접 매핑되는 비즈니스 로직들이 존재한다. 



for more informaiton ▾

#### [스프링(Spring) MVC 동작 구조 및 스프링 컨테이너](https://codevang.tistory.com/248)

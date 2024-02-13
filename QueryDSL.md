# QueryDSL

JPA 에서 복잡한 쿼리, 동적 쿼리를 구현하는데 있어 한계가 있는데, 이러한 문제점을 해결할 수 있는 것이 QueryDSL 이다.

QueryDSL 을 통해 자바 코드로 SQL 문을 작성할 수 있어 컴파일 시에 오류를 발생시켜 잘못된 쿼리가 실행되는 것을 방지할 수 있다. 



```java
@Override
    public List<Util> getList(UtilSearch utilSearch) {
        return jpaQueryFactory.selectFrom(util)
                .limit(utilSearch.getSize())
                .offset(utilSearch.getOffset())
                .orderBy(util.id.desc())
                .fetch();
    }
```



### Spring Boot 에서 QueryDsl 을 사용하는 방법

1. **Spring Data Jpa Custom Repository**
2. QueryRepositorySupport
3. **JPAQueryFactory**



#### Spring Data Jpa Custom Repository

1. entity 클래스 생성

2. JpaRepository 인터페이스 생성
3. Custom repository 인터페이스 및 구현 클래스 생성

```java
//UtilRepository.java
public interface UtilRepository extends JpaRepository<Util, Long>, UtilRepositoryCustom {
	
}

//UtilRepositoryCustom.java
public interface UtilRepositoryCustom {
    List<Util> getList(UtilSearch utilSearch);
}

//UtilRepositoryImpl.java
@RequiredArgsConstructor
@Repository
public class UtilRepositoryImpl implements UtilRepositoryCustom{
  // 주의 : 커스텀 구현클래스 명은 반드시 Interface 이름 + Impl 로 만들어야 한다
  // JPA 에서 해당 이름으로 생성된 클래스를 기준으로 객체를 주입해주기 때문

    private final JPAQueryFactory jpaQueryFactory;

    @Override
    public List<Util> getList(UtilSearch utilSearch) {
        return jpaQueryFactory.selectFrom(util)
                .limit(utilSearch.getSize())
                .offset(utilSearch.getOffset())
                .orderBy(util.id.desc())
                .fetch();
    }
}

```



#### JPAQueryFactory

JPAQueryFactory 는 JPA 기반으로 쿼리 작성을 더욱 편리하게 해주며 EntityManager 를 기반으로 JPA 쿼리를 생성하고 실행하는 기능을 제공해준다. -> 가장 많이 사용한다.

```java 
//QueryDslConfig.java
@Configuration

public class QueryDslConfig {
    @PersistenceContext
    public EntityManager em;

    @Bean
    public JPAQueryFactory jpaQueryFactory() {
        return new JPAQueryFactory(em);
    }
}
```



Spring boot 에서 JPAQueryFactory 를 빈으로 등록하고 repository 패키지 내의 Spring Data JPA Repository 들이 이 빈을 주입받아 QueryDSL 을 사용하여 쿼리를 작성할 수 있도록 설정함

- @Configuration : Spring 의 설정 클래스임을 나타내는 어노테이션
- @Bean : 빈으로 등록해줌
  - 빈으로 등록한다 = 객체를 Spring IoC 컨테이너에 등록한다. 
  - bean = Spring 에서 관리되는 객체.
  - 객체를 Spring 빈으로 등록하면
    - Spring 은 해당 빈의 라이프 사이클을 관리한다
    - 필요에 따라 의존성 주입을 통해 다른 빈과의 관계를 설정한다
    - IoC 컨테이너에 의해 생성되고 관리되므로 필요할 때마다 애플리케이션에서 가져와 사용할 수 있다. 



## QueryDSL 설정

QueryDSL 설정 방법은 Gradle 및 IntelliJ 버전에 따라 상이함😭



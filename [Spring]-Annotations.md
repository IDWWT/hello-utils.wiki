# Annotations

어노테이션을 사용하면 코드가 깔끔해지고 재사용이 가능하다.

- 컴파일러에게 코드 작성 문법 에러를 체크하도록 정보를 제공
- 개발 툴이 빌드나 배치 시 코드를 자동으로 생성할 수 있도록 정보를 제공
- 런타임 시 특정 기능을 실행하도록 정보를 제공



#### @SpringBootApplication

```java
@SpringBootApplication
public class HellocodeApplication {

	public static void main(String[] args) {
		SpringApplication.run(HellocodeApplication.class, args);
	}
}
```

- SpringBoot 를 자동으로 실행시켜주는 어노테이션



#### @RestController

Spring 에서 Controller 중 View 로 응답하지 않는 Controller 를 의미한다,

이 어노테이션을 사용하면 method 의 반환 결과를 JSON 형태로 반환한다.



#### @Service

Service class 에서 쓰이는 어노테이션. 비즈니스 로직을 수행하는 Class 라는 것을 나타냄.



#### @Repository

DB 에 접근하는 method 를 가지고 있는 Class 에서 쓰인다.

[@Repository, @Service 어노테이션](https://codevang.tistory.com/258)



#### @RequestMapping

어떤 URL 을 어떤 method 가 처리할 지 매핑해주는 어노테이션

```java
@RequestMapping("/")
public String index(Model model) {
    model.addAttribute("list", bannerService.listAll());

	return "index";
}
```



#### @GetMapping

@RequestMapping(Method=RequestMethod.GET)과 같은 역할을 한다.

```java
@GetMapping("/utils/{utilId}")
    public UtilResponse get(@PathVariable("utilId") Long utilId) {
        return utilService.get(utilId);
    }
```



#### @PathVariable

```java
@GetMapping("/api/posts/{id}")   
public PostResponseDto getPost(@PathVariable Long id) {
	return postService.getPost(id);
}
```

- method 파라미터 앞에 사용하면서 해당 URL 에서 {특정값} 을 변수로 받아올 수 있다.
- HTTP 요청에 대해 매핑되는 request parameter 값이 자동으로 binding 된다.



#### @NoArgsConstructor

기본생성자를 자동으로 추가한다. 

```java
@NoArgsConstructor(access = AccessLevel.PROTECTED)
```

위와같이 기본생성자의 접근 권한을 protected 로 제한할 수도 있다. (접근제한자 protected : 자식 클래스가 아닌 다른 패키지에 소속된 클래스는 접근할 수 없다)



#### @RequiredArgsConstructor

final 이 붙거나 @NotNull 이 붙은 필드의 생성자를 자동으로 생성해주는 어노테이션 (생성자는 final 필드의 최종 초기화를 마쳐야 하는데, 만약 초기화되지 않은 final 필드를 그대로 남겨두면 컴파일 에러가 발생한다.)



#### @Builder

어떤 필드에 어떤 값을 채워야할지 명확하게 정하여 객체 생성 시점에 값을 채워준다.

```java
    @Builder
    public Util(String title,
                String description,
                String code,
                User user,
                LanguageCd languageCd,
                CategoryCd categoryCd) {
        this.title = title;
        this.description = description;
        this.code = code;
        this.user = user;
        this.languageCd = languageCd;
        this.categoryCd = categoryCd;
        this.createdAt = LocalDateTime.now();
    }
```





#### @Entity

실제 DB 테이블과 매핑될 Class 임을 명시한다. 



#### @ModelAttribute

```java
@GetMapping("/utils")
    public List<UtilResponse> getList(@ModelAttribute UtilSearch utilSearch) {
        return utilService.getList(utilSearch);
    }
```



1. 객체를 자동으로 생성한다 (UtilSearch 클래스를 자동으로 생성한다. 이때 UtilSearch 에는 getter 와 setter 가 만들어져있어야 한다)
2. 생성된 오브젝트에 HTTP 로 요청된 값들을 자동으로 바인딩한다. (setter 를 통해 멤버변수에 binding 됨)


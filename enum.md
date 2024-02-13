# enum

열거 타입은 상수 데이터들의 집합이다. (static final)



필드값을 추가하여 Enum 요소에 특정값을 매핑한다.

```java
    JAVASCRIPT("JS"),
    TYPESCRIPT("TS"),
    PYTHON("PY"),
    JAVA("JA");
    
    private final String languageCode;
```



```
많은 테이블이 Status 와 같은 컬럼을 가지고 있고,이는 여러가지 상태값을 가지고 있다 (e.g. 30410). 

컬럼을 설명하는 데이터 표준 정의서와 같은 엑셀파일이 존재하지만, 궁긍하면 엑셀파일에서 검색해야하는 번거로움이 있다. DB 에는 기존과 같이 코드값으로 존재하되 30410, 30420 같은 숫자가 무엇을 나타내는지 잘 알아볼 수 있는 방법은 없을까 ? 
```



Java 에는 Converter 를 이용해 상태값을 Enum 으로 변경해서 매핑할 수  있다. 



### 1. Enum 클래스 생성

```java
@Getter
@RequiredArgsConstructor
public enum LanguageCd {
    JAVASCRIPT("JS"),
    TYPESCRIPT("TS"),
    PYTHON("PY"),
    JAVA("JA");

    private final String languageCode;

    public static LanguageCd ofCode(String dbData) {
        return Arrays.stream(LanguageCd.values())
                .filter(value -> value.getLanguageCode().equals(dbData))
                .findAny()
                .orElseThrow(() -> new IllegalArgumentException("Not exist programming language code."));
    }
}
```

- values() : enum 의 요소들을 순서대로 enum 타입의 배열로 리턴

Enum 에서 ofCode 메서드를 통해 DB 에서 데이터를 읽어 JPA Entity 로 매핑할 때 Enum 과 DB 테이블의 값이 자동으로 컨버팅 된다. 



###  2. Converter 코드 작성

```java
@Converter
public class CategoryCdConverter implements AttributeConverter<CategoryCd, String> {
    @Override
    public String convertToDatabaseColumn(CategoryCd attribute) { // JAVASCRIPT > JS
        if(attribute == null) {
            return null;
        }
        return attribute.getCategoryCode();
    }

    @Override
    public CategoryCd convertToEntityAttribute(String dbData) { // JS > JAVASCRIPT
        if(dbData == null){
            return null;
        }
        return CategoryCd.ofCode(dbData);
    }
}
```

- AttributeConverter<X, Y>를 implements 해준다 > 
  - X : Entity Attribute
  - Y : Database Column



###  3. Entity 에 Enum 필드 추가

```java
@Getter
@Entity
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Util {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;

    private String description;

    @Column(length = 3000)
    private String code;

    @ManyToOne
    @JoinColumn
    private User user;

    @Convert(converter = LanguageCdConverter.class)
    private LanguageCd languageCd;

    @Convert(converter = CategoryCdConverter.class)
    private CategoryCd categoryCd;

    private LocalDateTime createdAt;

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
}
```

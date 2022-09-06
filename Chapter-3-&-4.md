# 3장. 영속성 관리

<aside>
💡 영속성 관리의 핵심은 영속성 컨텍스트에서 발생한 중간 작업을 DB에 동기화하는 것

</aside>

## 가. 엔티티 조회

- JPQL 사용하여 조회할 경우, `EntityManager::flush` 를 자동 호출하여 영속성 컨텍스트와 DB의 동기화를 완료한다. 이후 JPQL에 대한 SQL이 생성되어 DB에 질의한다.
- JPQL을 사용하지 않는 경우, EntityManger::find를 호출하여 엔티티를 조회한다. 만약 1차 캐시에 해당 엔티티가 존재한다면 DB에 질의하지 않고 1차 캐시로부터 조회 결과를 받아온다.
    
    →  `EntityManager::flush` 는 호출되지 않기 때문에 영속성 컨텍스트와 DB 간 동기화 과정은 발생하지 않는다.
    

## 나. 엔티티 등록

- `EntityTransaction::commit` 호출에 따라 `EntityManager::flush`를 자동 호출하여 영속성 컨텍스트와 DB의 동기화 과정을 거친다.  첫번째 작업은 `1차 캐시`에 엔티티를 저장하고 동시에 `쓰기 지연 저장소`에 해당 엔티티에 대한 생성 SQL을 보내는 것이다. 두번째 작업은 `쓰기 지연 저장소`에 쌓인 SQL을 DB에 한꺼번에 전달하는 것이다. 이후 `DB commit`이 발생하여 엔티티 등록 작업이 마무리된다.
    
    → 동기화 흐름을 이해할 때, `EntityTransaction::commit`과 `DB commit`을 명확히 구분할 필요가 있다
    

## 다. 엔티티 수정

- 엔티티 등록 과정처럼 `EntityTransaction::commit`, `EntityManager::flush` 호출에 따라 동기화 과정이 발생한다. 동기화 과정의 첫번째 작업은 `1차 캐쉬`에 저장된 엔티티와 `스냅샷` 으로 저장된 엔티티를 비교하여 변경된 부분에 대한 수정 SQL을 작성해서 `쓰기 지연 저장소`에 보내는 것이다. 두번째 작업과 그 이후 작업은 엔티티 등록 작업과 동일하다.

## 라. 엔티티 삭제

- 마찬가지로 `EntityTransaction::commit`, `EntityManager::flush` 호출에 따라 동기화 과정이 발생한다. 해당 엔티티를 영속성 컨텍스트에서 제거하고 동시에 `쓰기 지연 저장소`에 삭제 SQL을 보낸다. 이후 과정은 엔티티 등록 및 수정 작업과 동일하다.

## 마. 추가 질문

- p104의 그림 3.11을 참고하면 flush가 두 번 보인다. 엔티티 수정 작업 흐름 중 em.flush()는 총 두 번 호출되는가?
- JPQL로 엔티티를 조회할 경우에도 1차 캐시를 참조하는가?

# 4장. 엔티티 맵핑
<aside>
💡 스스로 간단한 요구사항을 정의하고, 요구사항에 따라 엔티티를 직접 맵핑해보자.

</aside>

## 가. 요구사항 정의

- 요구사항을 아래와 같이 정의해보자
    
    ```
    1. 아래의 요청의 request parameters에 대해 로그를 쌓고 싶다
    '/api/height/range?monthAfterBirth=<생후개월>&height=<cm 단위의 신장>&sex=<성별>'
    2. 로그에는 반드시 로그 데이터의 생성 날짜시간에 대한 데이터가 포함되어야 한다
    ```
    

## 나. 엔티티 설계와 맵핑

- 기본키는 GeneratedValue(default=Auto)를 사용했다. RDB로 MySQL을 사용하므로 전략은 Identity로 자동 채택된다.
- Enum 값이 중간에 추가되더라도 큰 문제가 발생하지 않도록 EnumType은 STRING을 채택했다
- 로그의 생성 날짜시간은 `@CreationTimestamp` 활용하여 어플리케이션에서 생성하여 자동으로 주입된다
    
    ```java
    @Entity
    @Getter
    @NoArgsConstructor
    public class HeightRangeRequestLog {
    
        @Id
        @GeneratedValue
        private Long id;
    
        private Integer month;
    
        private Float height;
    
        @Enumerated(EnumType.STRING)
        private Sex sex;
    
        @CreationTimestamp
        private LocalDateTime createdAt;
    }
    ```
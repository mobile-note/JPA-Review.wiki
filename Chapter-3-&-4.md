# 질문 정리
- **엔티티 매니저를 쓰레드 간 공유하면 안되는 이유는?**  

   → 만진: 동시성 이슈가 발생하기 때문이다. 여러 쓰레드가 하나의 엔티티 매니저를 공유하게 되면 엔티티 매니저 내부의 영속성 컨텍스트에 캐싱되고 있는 데이터가 의도치 않게 변경된 상태에서 DB에 동기화(flush)될 수 있다. 


- **비영속과 준영속의 공통점과 차이점은?** 

   → 성우: 공통점은 두 상태 모두 영속성 컨텍스트에서 관리하지 않는다는 것이다. 차이점은 준영속은 반드시 식별자 값을 갖는 반면 비영속은 식별자 값을 갖지 않을 수도 있다. 기본키 생성 전략을 Identity로 채택한다면 식별자 값의 생성을 DB에 맡기기 때문에 비영속 상태의 엔티티는 식별자 값을 갖지 않는다.


- **p104의 그림 3.11을 참고하면 flush가 두 번 보인다. 엔티티 수정 작업 흐름 중 em.flush()는 총 두 번 호출되는가?**

    → 재우: 첫번째 flush의 경우 EntityManager::flush가 호출되는 것이고 두 번째 flush는 동일 메소드를 호출하는 것이 아니라 DB로 flush된다는 의미로 이해하는 것이 자연스럽다.


- **JPQL로 엔티티를 조회할 경우에도 1차 캐시를 참조하는가?** 

    → 만진: JPQL의 경우 엔티티 조회 시 DB에 직접 질의하지만 조회하려는 엔티티가 1차 캐시에 저장되어 있다면 1차 캐시의 값을 우선적으로 사용한다.


- **기본키 자동 생성 시 발생할 수 있는 문제와 그 해결책은?**

    → 재우: 비지니스 로직이 기본키의 순차적 생성에 의존하고 있는 상황에서 롤백에 따라 일부 엔티티의 기본키가 순차적으로 생성되지 않는다면, 일부 비지니스 로직이 의도치 않은 결과를 낳을 수 있다. 이러한 경우 `innodb_auto_inc_lock_mode`를 설정하여, 롤백의 상황에서도 엔티티의 기본키를 순차적으로 생성할 수 있다.


- **IDENTITY 기본키 생성 전략 으로 생성된 엔티티 인스턴스의 경우 쓰기 지연이 발생하지 않는데, 이 부분을 보완할 수 있는 방법이 있는가?**

    → 성우: 기본키 생성 전략을 바꿔 보는게 하나의 선택지다. Table 전략 선택을 고민해보자. 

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



# 4장. 엔티티 맵핑
<aside>
💡 스스로 간단한 요구사항을 정의하고, 요구사항에 따라 엔티티를 맵핑해보자.

</aside>

## 가. 요구사항 정의

- 요구사항을 아래와 같이 정의해보자
    
    ```
    1. 아래의 HTTP 요청의 request parameters에 대해 로그를 찍고 싶다.
       '/api/height/range?monthAfterBirth=<생후개월>&height=<cm 단위의 신장>&sex=<성별>'
    2. 로그에는 반드시 로그 데이터의 생성 날짜시간에 대한 데이터가 포함되어야 한다
    ```
    

## 나. 엔티티 설계와 맵핑

- 기본키는 GeneratedValue(default=Auto)를 사용했다. RDB로 MySQL을 사용하므로 전략은 Identity로 자동 채택된다.
- Enum 값이 중간에 추가되더라도 큰 문제가 발생하지 않도록 EnumType은 STRING을 채택했다
- 로그의 생성 날짜시간은 `@CreationTimestamp` 활용하여 어플리케이션에서 생성하여 자동으로 주입된다
    
    ```java
    @Entity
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

# 12장. 스프링 데이터 JPA
## 가. 질문 정리
- Spring Data JPA가 제공하는 공통 인터페이스(JpaRepository)가 자동으로 구현되는 흐름은?


- SimpleJpaRepository에 `@Repository` 가 붙게 됨으로써 JPA 예외를 스프링이 추상화한 예외로 변경된다고 한다. 이렇게 예외를 변경할 때의 이점은 무엇인가?
    

- SimpleJpaRepository를 보면 클래스 범위에서 다음과 같은 트랜잭션 어노테이션(`@Transactional(readOnly = true)` )이 붙는다. 클래스 범위에서 기본값으로 `readOnly = true`를 지정한 의도는 무엇인가?
    

- 트랙잭션이 적용된 서비스에 트랜잭션이 적용된 레파지토리가 사용되었을 경우, 영속성 컨텍스트의 생애주기는 어떤 트랜잭션을 따라가는가?
    

# 13장. 웹 애플리케이션과 영속성 관리
<aside>
💡 스프링에서 제공하는 OSIV 활용하여 서비스 계층에서만 영속성 객체를 갱신하고, 프리젠테이션 계층에서는 영속 상태를 지속하여 지연로딩할 수 있도록 설정하는 것이 최선이다

</aside>

## 가. 질문 정리
- 스프링 컨테이너가 Multi Thread 환경에서 영속성 컨텍스트에서 관리하는 객체를 Thread Safe하게 관리할 수 있는 이유는 무엇인가?
    
     트랜잭션 별로 다른 영속성 컨테스트가 생성되는데, 스프링 컨테이너는 쓰레드 별로 트랜잭션을 할당한다. 따라서 쓰레드 간 영속성 컨텍스트가 겹치지 않기 때문에 영속성 컨텍스트에서 관리하는 객체는 Thread Safe하게 관리된다.
    
- Repository, Service, Controller의 주요 컴포넌트의 흐름에서 영속성 컨텍스트에서 관리되는 객체의 상태가 어떻게 변하는가?
    
     영속성 컨텍스트는 트랜잭션의 시작에 따라 생성되고 트랜잭션이 종료에 따라 제거된다. 일반적으로 트랜잭션은 Service의 메소드별로 시작되고 종료됨으로, Service와 해당 Service에 의존하는 Repository에서 영속성 컨텍스트의 객체는 영속상태가 된다. 하지만 Service의 트랜잭션이 종료되고 반환되어 Controller로 전달된 객체는 준영속 상태가 된다.
    
- 글로벌 페치 전략에서 즉시로딩 설정 시 발생하는 N+1 이슈를 해결하기 위해 fetch join을 어떻게 활용할 수 있는가?
    
    Team 객체와 Member 객체가 연관되어 있을 때, Team과 Member 객체를 즉시 로딩으로 조회할 때 N+1 이슈가 발생한다. 이 때 , Member 객체를 대상으로 fetch join을 설정하면 하나의 쿼리만으로 Team과 Member를 조회할 수 있다.
    
    ```sql
    // JPQL
    select 
    from  Member m
    join fetch m.team
    
    // SQL
    select m.*, t.*
    from Member m
    join Team t on m.team_id=t.id
    ```

## 나. Fetch Join vs 스프링 제공 OSIV

- 프리젠테이션 계층에 필요한 엔티티에 대해 Fetch Join을 활용하여 특정 메소드를 repository에 정의한다면 추가적으로 발생하는 요구사항에 손쉽게 대응이 가능하다. 다만 이런식으로 repository 안에 요구사항에 최적화된 메소드를 늘려가다 보면 repository와 controller 사이에 강한 의존관계가 만들어 진다.
- 스프링이 제공하는 OSIV(Open Session In View)를 활용하면 지연로딩을 활용하여 적재적소에 필요한 객체를 프리젠테이션 객체에 제공할 수 있다. 기존 OSIV와 스프링 제공 OSIV의 공통점은 프리젠테이션 계층에서 영속성 컨텍스트가 종료되지 않았기 때문에 영속성 객체를 조회할 수 있다는 것이다. 반면 차이점은 스프링 제공 OSIV의 경우 프리젠테이션 계층에서 엔티티에 대한 갱신이 불가능하다는 것이다. 이러한 차이점으로 인해 스프링 제공 OSIV를 활용해도 계층 간 역할을 침범하지 않도록 작업할 수 있다.
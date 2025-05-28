## 1. 계층별 DTO 명명
**Interface ( controller )**
- IN  : Request 
- OUT : Response 

**Application ( Facade )**
- IN  : Criteria
- OUT : Result

**Domain ( Domain )**
- IN  : Command
- OUT : Info 

## 2. Entity, Domain 나누기
엔티티 : XXXEntity  
도메인 : XXX

## 3. Infra Repository 설정 
**Infra.XXXJpaRepositoryCustom**
```java
public interface XXXRepositoryCustom {   
}
```
- Querydsl Interface 클래스 
  

**Infra.XXXJpaRepositoryCustomImpl**
```java
@Repository
@RequiredArgsConstructor
public class XXXRepositoryCustomImpl implements XXXRepositoryCustom {
    private final JPAQueryFactory queryFactory;
    ...
```
- Querydsl Interface 구현 클래스 
  

**Infra.XXXJpaReposiory**
```java
public interface XXXJpaRepository extends JpaRepository<XXXEntity,Long>, XXXRepositoryCustom {
}
```
- JPA Repository
  
## 메소드 포맷
```java
    public record Domain(
            RecurringRules recurringRules,
            List<LocalDate> eventDates
    ) {
    
    }
```
  
  
## Find, Get
- Find : NULL 반환 가능  
- Get  : NULL 반환 시 Exception 발생 
  
## 계층별 유효성 검증
- INTERFACE : NULL 체크
- DOMAIN    : 값에 대한 검증 ex ) REGEX, 날짜 순서  



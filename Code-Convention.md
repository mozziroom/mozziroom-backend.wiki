## 1. 계층별 DTO 명명
**Interface ( controller )**
- IN  : Request 
- OUT : Response 
<br> 

**Application ( Facade )**
- IN  : Criteria
- OUT : Result
<br> 

**Domain ( Domain )**
- IN  : Command
- OUT : Info 
<br> 

## 2. Entity, Domain 나누기
엔티티 : XXXEntity  
도메인 : XXX
<br><br> 

## 3. Infra Repository 설정 
### Infra.XXXJpaRepositoryCustom
```java
public interface XXXRepositoryCustom {   
}
```
Querydsl Interface 클래스 
<br><br> 

### Infra.XXXJpaRepositoryCustomImpl
```java
@Repository
@RequiredArgsConstructor
public class XXXRepositoryCustomImpl implements XXXRepositoryCustom {
    private final JPAQueryFactory queryFactory;
    ...
```
Querydsl Interface 구현 클래스 
<br><br> 


### Infra.XXXJpaReposiory
```java
public interface XXXJpaRepository extends JpaRepository<XXXEntity,Long>, XXXRepositoryCustom {
}
```
JPA Repository
<br><br>  

## 4. 메소드 포맷
```java
    public record Domain(
            RecurringRules recurringRules,
            List<LocalDate> eventDates
    ) {
    
    }
```
<br> 
  
## 5. Find, Get
- Find : NULL 반환 가능  
- Get  : NULL 반환 시 Exception 발생 
<br> 
  
## 6. 계층별 유효성 검증
- INTERFACE : NULL 체크
- DOMAIN    : 값에 대한 검증 ex ) REGEX, 날짜 순서  
<br> 


## 1. DTO Naming 
**Interface ( controller )**
- IN  : Request 
- OUT : Response 

**Application ( Facade )**
- IN  : Criteria
- OUT : Result

**Domain ( Domain )**
- IN  : Command
- OUT : Info 

## 2. Entity <-> Domain 
엔티티 : XXXEntity  
도메인 : XXX

## 3. Querydsl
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


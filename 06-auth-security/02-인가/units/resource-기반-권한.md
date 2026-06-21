# Resource 기반 권한

## 학습 목표

Resource 기반 권한이 사용자 역할뿐 아니라 특정 리소스의 소유자, 조직, 상태, 공유 설정을 기준으로 접근을 결정한다는 점을 이해한다. Ownership check, ACL, policy, tenant boundary, object-level authorization을 설명할 수 있어야 한다.

## 핵심 개념

Resource 기반 권한은 “이 사용자가 이 특정 객체에 접근할 수 있는가”를 판단한다. 같은 `CUSTOMER` role이라도 자신의 주문은 볼 수 있지만 다른 사용자의 주문은 볼 수 없다. 이 차이는 role만으로 표현할 수 없다.

Ownership check는 가장 기본적인 resource authorization이다. `order.userId == currentUserId`처럼 리소스의 소유자와 principal을 비교한다. 조직 서비스에서는 `resource.organizationId`가 사용자의 소속 조직 목록에 포함되는지도 확인한다.

ACL(Access Control List)은 리소스별로 사용자나 그룹의 권한을 저장하는 방식이다. 문서 공유, 프로젝트 멤버 권한처럼 리소스마다 접근자가 다를 때 사용한다. ACL은 유연하지만 조회 비용과 캐시 무효화가 복잡하다.

Policy 기반 접근 제어는 role, resource, action, context를 조합한다. “프로젝트 멤버이고 문서가 archived가 아니며 action이 edit이면 허용” 같은 규칙을 코드나 정책 엔진으로 표현한다.

## 동작 원리

요청이 들어오면 서버는 먼저 인증된 principal을 얻고, 대상 resource를 조회한다. 그 다음 resource owner, tenant id, ACL entry, 상태를 확인해 action 허용 여부를 판단한다. 접근 불가 리소스에 403을 줄지 404로 숨길지는 보안 정책으로 정한다.

목록 조회에서는 resource 조건을 query에 포함하는 것이 중요하다. 모든 주문을 조회한 뒤 메모리에서 필터링하면 데이터 노출과 성능 문제가 생긴다. `where user_id = :currentUserId` 또는 tenant 조건을 DB query에 넣는다.

캐시를 쓸 때도 권한 scope가 포함되어야 한다. `/orders/123` 응답을 user id 없이 공유 캐시에 저장하면 다른 사용자가 볼 수 있다. cache key와 policy에 principal/tenant를 반영한다.

## 백엔드 실무 연결

협업 도구에서 문서 조회 API는 단순 `hasRole('USER')`로 충분하지 않다. 사용자가 해당 workspace member인지, 문서가 private인지, 공유 링크가 있는지, 편집 권한인지 조회 권한인지 확인해야 한다. 이런 규칙은 resource 기반 policy로 분리해 테스트한다.

OWASP Top 10의 Broken Access Control은 객체 수준 권한 검사 누락을 주요 위험으로 다룬다. Google Zanzibar 논문은 대규모 resource relationship 기반 권한 시스템을 설명한다. 이 내용을 반영하면 복잡한 SaaS 권한은 단순 role보다 relationship tuple과 policy 평가가 필요할 수 있다.

## 예시

```java
public OrderDetail getOrder(Long orderId, Long currentUserId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    if (!order.isOwnedBy(currentUserId)) {
        throw new AccessDeniedException("not owner");
    }
    return OrderDetail.from(order);
}
```

```sql
select *
from orders
where id = :orderId
  and user_id = :currentUserId;
```

## 흔한 실수

1. Role만 확인하고 소유권을 보지 않는다.

```java
@PreAuthorize("hasRole('USER')")
public OrderDetail getOrder(Long orderId) { ... }
```

로그인한 모든 사용자가 다른 주문을 조회할 수 있다. resource owner를 확인한다.

2. 목록을 전부 읽은 뒤 필터링한다.

```java
orderRepository.findAll().stream()
    .filter(o -> o.isOwnedBy(userId))
```

데이터 노출과 성능 문제가 있다. query 조건에 권한 범위를 넣는다.

3. Tenant 조건을 일부 query에만 넣는다.

멀티테넌트 데이터 침범이 발생한다. tenant boundary를 repository/specification 공통 계층에 강제한다.

4. ACL 변경 후 캐시를 무효화하지 않는다.

권한이 제거된 사용자가 캐시된 리소스를 계속 볼 수 있다. 권한 변경 이벤트와 cache key를 설계한다.

## 체크 질문

- Resource 기반 권한이 Role 기반 권한만으로 해결되지 않는 이유는 무엇인가?
- 목록 API에서 권한 조건을 query에 넣어야 하는 이유는 무엇인가?
- ACL 방식의 장점과 운영 복잡도는 무엇인가?
- 403 대신 404로 숨기는 정책은 어떤 상황에서 고려할 수 있는가?

## 요약

Resource 기반 권한은 특정 객체의 소유자, 조직, ACL, 상태를 기준으로 action 허용 여부를 결정한다. 안전한 구현은 단건 조회와 목록 조회 모두에서 resource 조건을 강제하고, 캐시와 tenant boundary까지 권한 범위에 포함한다.

## 참고 출처

- https://owasp.org/Top10/A01_2021-Broken_Access_Control/ : 객체 수준 접근 제어 누락과 IDOR 위험을 반영했다.
- https://research.google/pubs/pub48190/ : Zanzibar의 관계 기반 resource authorization 모델을 반영했다.
- https://owasp.org/www-project-application-security-verification-standard/ : object-level authorization 검증 요구사항을 반영했다.

## 자체 검수

이 유닛은 ownership check, ACL, tenant boundary, object-level authorization, policy처럼 Resource 기반 권한에 특화했다. 예시와 실수도 주문 소유권, query-level 권한 조건, ACL 캐시 무효화에 집중되어 Role 기반 권한 유닛과 다르다.

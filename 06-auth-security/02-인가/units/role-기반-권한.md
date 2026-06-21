# Role 기반 권한

## 학습 목표

Role 기반 권한(RBAC)이 사용자에게 역할을 부여하고 역할별 허용 기능을 관리하는 접근 제어 방식임을 이해한다. Role, permission, authority, least privilege, role explosion, separation of duties를 백엔드 API 권한 설계에 적용할 수 있어야 한다.

## 핵심 개념

RBAC(Role-Based Access Control)는 사용자와 권한 사이에 role을 두는 방식이다. `ADMIN`, `SELLER`, `CUSTOMER`, `CS_AGENT` 같은 role을 사용자에게 부여하고, role마다 API 접근 권한을 연결한다. NIST RBAC 모델은 사용자, 역할, 권한, 세션의 관계를 정의한다.

Permission은 실제 행동 권한이다. `ORDER_READ`, `ORDER_CANCEL`, `REFUND_APPROVE`처럼 기능 단위로 정의한다. Role은 permission 묶음이고, API는 최종적으로 permission이나 authority를 검사한다. role만 검사하면 기능이 늘어날수록 세밀한 제어가 어려워진다.

Least privilege는 필요한 최소 권한만 부여하는 원칙이다. 고객센터 직원에게 주문 조회 권한은 필요할 수 있지만 환불 승인 권한은 별도 승인자가 가져야 한다. 모든 운영자에게 `ADMIN`을 주면 사고 범위가 커진다.

Role explosion은 역할이 너무 많아지는 문제다. 지역, 부서, 기능, 등급을 모두 role 이름에 섞으면 `SEOUL_REFUND_MANAGER_LEVEL2` 같은 역할이 폭증한다. 이 경우 role과 attribute 또는 resource policy를 분리해야 한다.

## 동작 원리

로그인 후 `Authentication`에는 사용자의 role 또는 permission이 authority로 들어간다. API gateway나 애플리케이션은 endpoint별 요구 authority와 현재 사용자의 authority를 비교한다. `hasRole("ADMIN")`은 보통 `ROLE_ADMIN` authority를 확인한다.

권한 변경은 캐시와 토큰 수명에 영향을 받는다. 세션 기반이면 다음 요청이나 세션 갱신 때 반영하기 쉽지만, JWT에 role을 넣으면 access token이 만료될 때까지 오래된 role이 남을 수 있다. 중요한 권한 변경은 세션 강제 만료나 짧은 token TTL을 함께 사용한다.

Role과 permission 매핑은 DB, 코드 enum, IAM 시스템 중 하나로 관리할 수 있다. DB 관리형은 운영 변경이 쉽고, 코드 enum은 리뷰와 배포 추적이 쉽다. 민감 권한은 변경 이력과 승인 절차가 필요하다.

## 백엔드 실무 연결

관리자 주문 화면에서 `ORDER_READ`와 `ORDER_CANCEL`을 분리하면 조회 담당자는 주문을 볼 수만 있고 취소하지 못한다. 환불은 `REFUND_APPROVE`를 따로 두고 2인 승인 같은 업무 규칙을 추가할 수 있다. Role은 업무 직무를 나타내고, permission은 API 실행 단위를 나타내도록 나누는 것이 유지보수에 유리하다.

OWASP ASVS는 접근 제어가 서버 측에서 강제되어야 하고 최소 권한을 적용해야 한다고 설명한다. NIST RBAC 문서는 role-permission-user 관계와 역할 계층을 정의한다. 이 내용을 반영해 role 설계는 메뉴 표시가 아니라 서버 권한 검사와 감사 로그의 기준이 되어야 한다.

## 예시

```java
@PreAuthorize("hasAuthority('ORDER_CANCEL')")
public void cancelOrder(Long orderId) {
    orderService.cancel(orderId);
}
```

```sql
insert into role_permissions(role, permission) values
('CS_AGENT', 'ORDER_READ'),
('ORDER_MANAGER', 'ORDER_READ'),
('ORDER_MANAGER', 'ORDER_CANCEL');
```

## 흔한 실수

1. 모든 운영자에게 ADMIN을 준다.

```sql
update users set role = 'ADMIN' where department = 'CS';
```

조회 담당자도 환불, 계정 정지, 권한 변경을 할 수 있다. 업무별 permission으로 나눈다.

2. 프론트 메뉴 숨김만으로 role을 처리한다.

```javascript
if (role !== 'ADMIN') hideRefundButton();
```

API 직접 호출을 막지 못한다. 서버에서 authority를 검사한다.

3. JWT role 변경 즉시 반영을 기대한다.

토큰에 오래된 role이 남을 수 있다. 짧은 TTL, token revoke, introspection을 고려한다.

4. Role 이름에 모든 조건을 넣는다.

역할이 폭증한다. 지역/소유권/부서 속성은 ABAC 또는 resource policy로 분리한다.

## 체크 질문

- Role과 permission을 분리하면 어떤 장점이 있는가?
- Least privilege 원칙을 관리자 API에 적용하면 어떤 설계가 필요한가?
- JWT에 role을 넣을 때 권한 변경 반영이 늦어질 수 있는 이유는 무엇인가?
- Role explosion이 발생하면 어떤 대안을 검토할 수 있는가?

## 요약

Role 기반 권한은 사용자에게 역할을 부여하고 역할별 permission을 통해 기능 접근을 제어한다. 실무에서는 최소 권한, role-permission 분리, 권한 변경 반영, role explosion 방지를 함께 고려해야 한다.

## 참고 출처

- https://csrc.nist.gov/projects/role-based-access-control : RBAC의 사용자, 역할, 권한 모델을 반영했다.
- https://owasp.org/www-project-application-security-verification-standard/ : 서버 측 접근 제어와 최소 권한 검증 기준을 반영했다.
- https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html : authority 기반 method security 예시를 반영했다.

## 자체 검수

이 유닛은 RBAC, role, permission, authority, least privilege, role explosion처럼 Role 기반 권한에 특화했다. 예시와 실수도 `ORDER_CANCEL`, ADMIN 남발, JWT role 반영 지연을 다뤄 resource 기반 권한 문서와 구별된다.

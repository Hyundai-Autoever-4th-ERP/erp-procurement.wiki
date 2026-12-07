# erp-procurement

현대파츠 부품 ERP의 **구매(Procurement) 서비스**입니다.
공급사를 관리하고, 본사 창고로 들어올 부품을 공급사에 발주(PO)합니다.

## 서비스 요약

| 항목 | 내용 |
| --- | --- |
| 담당 기능 | 공급사 관리, 구매 발주 작성·조회·확정·취소, 입고(예정) |
| 기술 | Java 25, Spring Boot 4.1, Spring Data JPA, PostgreSQL 17 |
| 포트 | 8084 (Gateway 경유 `/api/v1/vendors`, `/api/v1/purchase-orders`) |
| 인증·인가 | Gateway에서 인증, 서비스는 토큰의 역할(role)로 인가만 |

**발주 상태 흐름**
```
DRAFT(작성 중) → CONFIRMED(확정) → RECEIVED(입고 완료)
DRAFT, CONFIRMED → CANCELLED(취소)
```

## 문서

### 기술 정리
- [[동시성 문제와 해결]]: 갱신 손실, 확인 후 실행, 초과 판매, 중복 처리, 데드락과 해결 방법

### 설계 결정
- (예정) 발주번호 채번 방식
- (예정) 가격 스냅샷: 발주 품목에 단가를 복사해 두는 이유
- (예정) 인증은 Gateway, 서비스는 인가만

### 트러블슈팅
- (예정)
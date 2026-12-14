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

### 발주 수정 시 단가 기준

발주에 이미 있던 품번은 작성 시 저장한 이름과 단가를 유지한다. 수량을 바꿀 때마다 현재 단가를 적용하면 기존 발주 금액까지 의도치 않게 달라질 수 있다. 새로 추가한 품번만 Item에 조회한다.

### 품목 추가가 실패할 때

새 품번이 404라면 등록 여부와 대소문자를 확인한다. 409라면 사용 중단 여부를 확인한다. 수정 요청에 품목 목록을 포함하면 전체를 교체하므로 유지할 줄도 함께 보낸다.

[발주 처리 코드](https://github.com/Hyundai-Autoever-4th-ERP/erp-procurement/blob/develop/src/main/java/erp/procurement/purchaseorder/PurchaseOrderService.java) · [개발 서버 명세](https://cog-erp.duckdns.org/docs/procurement)

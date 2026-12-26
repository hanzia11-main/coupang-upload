# 쿠팡 API와 등록 항목

## 쿠팡 API

주소의 앞부분은 `https://api-gateway.coupang.com`이다.

| 용도 | 방식 | 경로 |
|---|---|---|
| 출고지 조회, 연결 확인 | GET | `/v2/providers/marketplace_openapi/apis/api/v2/vendor/shipping-place/outbound` |
| 반품지 조회 | GET | `/v2/providers/openapi/apis/api/v5/vendors/{업체코드}/returnShippingCenters` |
| 카테고리 추천 | POST | `/v2/providers/openapi/apis/api/v1/categorization/predict` |
| 고시정보·필수 옵션 | GET | `/v2/providers/seller_api/apis/api/v1/marketplace/meta/category-related-metas/display-category-codes/{코드}` |
| 상품 임시저장 | POST | `/v2/providers/seller_api/apis/api/v1/marketplace/seller-products` |
| 등록 상태 조회 | GET | `/v2/providers/seller_api/apis/api/v1/marketplace/seller-products/{등록상품ID}` |

**조회 조건:** 출고지는 `pageSize=50&pageNum=1`, 반품지는 `pageNum=1&pageSize=50`. 응답 목록은 출고지가 `content`, 반품지가 `data.content`에 있다.

**서명**

```
시각   = UTC, yyMMdd'T'HHmmss'Z'
서명   = HMAC-SHA256(Secret Key, 시각 + 방식 + 경로 + 조회조건)  → 16진수. 조회조건 앞의 ?는 넣지 않는다
헤더   = Authorization: CEA algorithm=HmacSHA256, access-key=…, signed-date=…, signature=…
         X-Requested-By: 업체코드
         X-MARKET: KR
```

HTTP 상태가 200이어도 본문의 `code`가 `200`이나 `SUCCESS`가 아니면 실패다.

## 등록 항목

- 고시정보는 카테고리마다 다르다. 조회한 유형 중 엑셀의 `고시 유형`과 같은 것을 쓴다. 정하지 못하면 사람이 고른다. **첫 번째 유형을 자동으로 고르지 않는다.**
- 필수 옵션은 조회 결과에서 `required`가 `MANDATORY`인 것이다.
- 값은 엑셀에서 옮긴다. 없으면 비워 두고 "입력할 항목"으로 보여준다. 지어내지 않는다.
- 고시정보의 A/S·연락처 칸은 전송 직전에 환경설정 값으로 채운다.

## 요청과 응답 항목

| 조회 | 보내는 것 / 읽는 항목 |
|---|---|
| 출고지 | `content[]`의 `outboundShippingPlaceCode`, `shippingPlaceName`, `usable`, `placeAddresses[]` |
| 반품지 | `data.content[]`의 `returnCenterCode`, `shippingPlaceName`, `usable`, `placeAddresses[]` |
| 주소 `placeAddresses[]` | `addressType`이 `ROADNAME`인 것을 먼저 쓴다. `companyContactNumber`, `returnZipCode`, `returnAddress`, `returnAddressDetail`, `countryCode` |
| 카테고리 추천 | 보냄: `productName`, `productDescription`(주요 특징) / 읽음: `data.predictedCategoryId`, `data.predictedCategoryName` |
| 고시정보 | `data.noticeCategories[]`의 `noticeCategoryName`, `noticeCategoryDetailNames[].noticeCategoryDetailName` |
| 옵션 | `data.attributes[]`의 `attributeTypeName`, `required`, `dataType`, `basicUnit`, `usableUnits` |
| 구비서류 | `data.requiredDocuments[]`의 `templateName`, `required`. `MANDATORY`가 있으면 WING에서 확인하라고 알린다 |
| 상품 임시저장 | `data`가 등록상품 ID. 거절 사유는 `message`, `errorItems[].attributes[]`의 `attributeTypeName`, `message` |
| 등록 상태 | `data.statusName` |

- `usable`이 `false`인 출고지·반품지는 쓰지 않는다. 해외 출고지는 `countryCode`가 `KR`이 아니다.
- 저장해 둔 곳을 계속 쓸 수 있으면 유지하고, 아니면 하나뿐인 곳을 저장한다. 여러 곳이면 사용자가 고른다.

## 엑셀 값 옮기기

- 고시 항목은 같은 이름의 열, `고시:항목이름` 열 순서로 찾는다.
- 없으면 비슷한 열을 쓴다: 크기·치수 → `크기`, `규격` / 제조자·수입자 → `제조자 또는 수입자` / 소재·재질 → `소재`, `재질` / 구성 → `구성품` / 품명 → `상품명` / 제조국, 색상, 모델명 → 같은 이름
- 옵션 값이 숫자만 있고 `basicUnit`이 있으면 단위를 붙인다. 단위가 `usableUnits`에 없으면 빈 항목으로 알린다.

## 세부 규칙

- 출고지 응답에는 `code`가 없을 수 있다. `code`가 **있을 때만** 성공 값인지 검사한다.
- 단위 검사는 `dataType`이 `NUMBER`인 옵션에만 한다. `basicUnit`이 `없음`이면 단위를 붙이지 않는다.
- 고시정보의 전화번호 칸은 `A/S 연락처`로만 채운다. 저장되어 있지 않으면 반품지 연락처로 대신하지 말고 예시 값(`seller.md`)을 쓰고, 본인 번호로 바꾸라고 알린다.

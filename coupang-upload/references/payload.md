# 전송 내용

## 전송 내용의 고정값

| 항목 | 값 |
|---|---|
| `requested` | **항상 `false`** (임시저장. 판매 승인 요청은 하지 않는다) |
| `sellerProductName`, `displayProductName` | 고른 상품명 |
| `generalProductName`, `itemName` | 엑셀의 상품명 |
| `originalPrice`, `salePrice` | 엑셀의 판매가격 |
| `maximumBuyCount` | 엑셀의 재고 |
| `unitCount` / `adultOnly` | `1` / `EVERYONE` |
| `images` | 대표 1장, `imageType: REPRESENTATION`, `vendorPath`에 이미지 주소 |
| `contents` | `contentsType: TEXT`, 상세 이미지 주소를 넣은 `<img>` HTML |
| `notices` / `attributes` | 등록 항목(`coupang-api.md`)에서 채운 고시정보 / 필수 옵션 |
| `searchTags` | 검색어 |
| 배송비 | 무료배송(`FREE`)이면 `0` |

**배송 방법과 출고지를 맞춘다**

| 실제 발송 | 출고지 | `deliveryMethod` | `overseasPurchased` / `pccNeeded` |
|---|---|---|---|
| 국내 | 국내 주소 | `SEQUENCIAL` | `NOT_OVERSEAS_PURCHASED` / `false` |
| 해외 구매대행 | 해외 주소 | `AGENT_BUY` | `OVERSEAS_PURCHASED` / `true` |

해외 출고지에 `SEQUENCIAL`로 보내면 쿠팡이 거절한다.

## 전체 틀

아래 항목을 빠뜨리거나 이름을 바꾸지 않는다. `<…>`는 채울 값, 나머지는 그대로 쓴다. 금액, 재고, 일수, 카테고리 코드는 **숫자**, 출고지·반품지 코드는 **문자**로 보낸다.

```json
{
  "displayCategoryCode": "<숫자: 카테고리 코드>",
  "sellerProductName": "<고른 상품명>",
  "displayProductName": "<고른 상품명. 고르지 않았으면 이 항목을 뺀다>",
  "vendorId": "<업체코드>",
  "vendorUserId": "<WING 사용자 ID>",
  "brand": "<브랜드>",
  "generalProductName": "<엑셀 상품명>",
  "saleStartedAt": "<지금, 한국 시간 yyyy-MM-ddTHH:mm:ss>",
  "saleEndedAt": "2099-12-31T23:59:59",
  "deliveryMethod": "<배송 방법>",
  "deliveryCompanyCode": "<택배사 코드>",
  "deliveryChargeType": "<배송비 유형: FREE 또는 NOT_FREE>",
  "deliveryCharge": "<숫자: 배송비. FREE면 0>",
  "freeShipOverAmount": 0,
  "deliveryChargeOnReturn": "<숫자: 초도 반품배송비>",
  "remoteAreaDeliverable": "<도서산간: Y 또는 N>",
  "unionDeliveryType": "NOT_UNION_DELIVERY",
  "returnCenterCode": "<반품지 코드>",
  "returnChargeName": "<반품지 이름>",
  "companyContactNumber": "<반품지 연락처>",
  "returnZipCode": "<반품지 우편번호>",
  "returnAddress": "<반품지 주소>",
  "returnAddressDetail": "<반품지 상세주소>",
  "returnCharge": "<숫자: 반품 배송비>",
  "outboundShippingPlaceCode": "<출고지 코드>",
  "requested": false,
  "items": [{
    "searchTags": ["<검색어. 없으면 이 항목을 뺀다>"],
    "itemName": "<엑셀 상품명>",
    "originalPrice": "<숫자: 판매가격>",
    "salePrice": "<숫자: 판매가격>",
    "maximumBuyCount": "<숫자: 재고>",
    "maximumBuyForPerson": 0,
    "maximumBuyForPersonPeriod": 1,
    "outboundShippingTimeDay": "<숫자: 출고 소요일>",
    "unitCount": 1,
    "adultOnly": "EVERYONE",
    "taxType": "<TAX 또는 FREE>",
    "parallelImported": "NOT_PARALLEL_IMPORTED",
    "overseasPurchased": "<위 배송 방법 표>",
    "pccNeeded": "<참/거짓: 위 배송 방법 표>",
    "externalVendorSku": "<상품ID>",
    "barcode": "<바코드. 없으면 빈 글자>",
    "emptyBarcode": "<참/거짓: 바코드가 없으면 true>",
    "emptyBarcodeReason": "<바코드가 없는 사유. 있으면 빈 글자>",
    "certifications": [{ "certificationType": "<인증 유형>", "certificationCode": "" }],
    "images": [{ "imageOrder": 0, "imageType": "REPRESENTATION", "vendorPath": "<대표 이미지 주소>" }],
    "notices": [{ "noticeCategoryName": "<고시 유형>", "noticeCategoryDetailName": "<고시 항목>", "content": "<값>" }],
    "attributes": [{ "attributeTypeName": "<옵션 이름>", "attributeValueName": "<값>" }],
    "contents": [{ "contentsType": "TEXT", "contentDetails": [{ "detailType": "TEXT", "content": "<html><div><img src=\"상세 이미지 주소\"></div></html>" }] }]
  }]
}
```

- `notices`는 고른 유형의 항목을 모두 넣는다. `attributes`는 필수 옵션을 모두 넣는다.
- HTML에 넣는 주소의 `&`는 `&amp;`로 바꾼다.
- 엑셀에 `배송비`, `반품 배송비`, `출고 소요일`, `과세 유형` 열이 있으면 환경설정보다 우선한다. 최종 배송비가 0이면 `FREE`, 0보다 크면 `NOT_FREE`로 보낸다.

## 검사와 전송 사이

- 검사할 때 전송 내용의 지문을 남긴다: Secret Key를 쓴 HMAC-SHA256, `saleStartedAt`은 빼고 계산.
- 보내기 직전에 내용을 다시 만들어 지문이 다르면 보내지 않고 다시 검사하게 한다.
- 결과 파일과 화면에는 업체코드, WING ID, 출고지·반품지 값, A/S 연락처를 가린 사본만 남긴다.

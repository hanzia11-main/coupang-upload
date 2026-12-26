# Google Drive 이미지 주소

## 이미지 주소 (Google Drive)

- OAuth 클라이언트 유형은 **웹 애플리케이션**, PKCE 사용, 범위는 `https://www.googleapis.com/auth/drive`다.
- 리디렉션 주소: `http://127.0.0.1:3000/o/<사무실 id>/api/seller/google/callback` (`localhost`로 접속하면 그 주소도 등록)
- 이미지 폴더 안에 `날짜_상품폴더이름_번호` 폴더(예: `20261226_01_P029_패브릭티슈커버_1`, 날짜는 한국 시간)를 만들어 대표·상세 2장을 올린다.
- 같은 이름의 폴더가 있으면 번호를 하나 올린다.
- 두 파일을 "링크가 있는 누구나 보기"로 바꾼다.
- 주소 형식: `https://drive.google.com/uc?export=download&id=파일ID`
- 로그인 없이 이미지가 열리는지 확인한다. 안 열리면 실패다.

## 요청 주소

| 용도 | 방식 | 주소 |
|---|---|---|
| 로그인 화면 | 새 창 | `https://accounts.google.com/o/oauth2/v2/auth` (`access_type=offline`, `prompt=consent`, `state`, PKCE `S256`) |
| 토큰 받기·갱신 | POST | `https://oauth2.googleapis.com/token` |
| 연결 해제 | POST | `https://oauth2.googleapis.com/revoke` |
| 폴더 확인·조회·만들기 | GET, POST | `https://www.googleapis.com/drive/v3/files` |
| 이미지 올리기 | POST | `https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart` |
| 링크 공개 | POST | `https://www.googleapis.com/drive/v3/files/{파일ID}/permissions` (`role: reader`, `type: anyone`) |

- `state`는 한 번만, 10분 안에 쓸 수 있게 한다.
- 올린 이미지는 `07_작업기록/이미지기록.json`에 남겨 같은 이미지를 다시 올리지 않는다. 파일 ID는 공개하기 전에 적는다.

## 연결이 안 될 때

| 증상 | 확인할 것 |
|---|---|
| `redirect_uri_mismatch` | 지금 쓰는 클라이언트의 「승인된 리디렉션 URI」에 화면에 나온 주소가 있는지. 클라이언트를 새로 만들면 다시 등록해야 한다 |
| `403 access_denied` | 로그인한 계정이 테스트 사용자에 있는지 |
| 연결 요청 만료 | 열린 Google 창을 모두 닫고 「Google 계정 연결」부터 다시 |
| Drive 폴더 확인 실패 | 프로젝트에서 Google Drive API를 켰는지, 폴더 ID가 맞는지 |

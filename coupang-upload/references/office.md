# 사무실에 연결하기

메인 프로그램 `90_메인프로그램/server.js`가 사무실 폴더의 `office.json`을 읽어 연결한다. 메인 프로그램은 고치지 않는다.

## 파일

| 위치 | 내용 |
|---|---|
| `office.json` | `id`가 접속 주소(`/o/아이디/`), `entry`가 서버 프로그램 |
| `04_직원/agents.json` | 직원 목록. 8명까지, `id`는 서로 다르게 |
| `06_프로그램/office.js` | 서버 기능. `entry`가 가리키는 파일 |
| `06_프로그램/ui.js` | 화면 기능. 있으면 자동으로 불러온다 |

`06_프로그램`에서 브라우저로 보내는 파일은 `ui.js` 하나뿐이다. 화면 코드는 이 파일에 모은다.

## office.js의 모양

```js
module.exports = ({ app, root, agents, samples, logs, broadcast, options = {} }) => {
  // app: 이 사무실만의 라우터. app.post('/api/…')로 기능을 붙인다
  // root: 사무실 폴더 경로, broadcast(): 직원 상태가 바뀌면 부른다
  return {
    snapshot: () => ({ state: {} }), // { 직원id: { status: 'idle|working|done|error', task: '글자' } }
    close() {}                       // 오피스를 끌 때 정리
  };
};
```

- 테스트에서 가짜 응답과 임시 금고를 쓸 수 있게 `options.fetch`, `options.vaultDir`를 받는다.
- JSON 요청은 **10KB까지**다. 엑셀과 사진은 파일마다 `application/octet-stream`으로 나눠 보낸다.
- 화면의 POST 요청에는 `X-Office: local` 머리말을 붙이고, 서버는 없으면 거절한다.

## ui.js

- `document.querySelector('.workspace')` 안에 화면을 덧붙인다. 사무실 그림과 직원 화면은 그대로 둔다.
- 요청 주소는 `/`로 시작하지 않는 상대 주소(`api/…`)로 쓴다.
- 폴더 선택은 `<input type="file" webkitdirectory>`를 쓴다.
- `ui.js`만 바꿨으면 새로고침(F5), 서버 파일을 바꿨으면 오피스를 다시 켠다.

## 사무실을 복사했을 때

- `office.json`의 `id`가 다른 사무실과 같으면 하나만 열린다. 복사본은 `id`를 바꾼다.
- `id`가 바뀌면 Google 리디렉션 주소도 `http://127.0.0.1:3000/o/<id>/api/seller/google/callback`으로 바뀐다. Google Cloud에 새 주소를 추가해야 한다. 화면에 실제 주소를 보여 준다.
- 전송 기록은 사무실마다 따로 남는다. 다른 사무실에서 올린 상품은 중복으로 막지 못하므로 사용자에게 알린다.

## 메인 프로그램에 정해져 있는 것

- `office.json`의 `type`이 `shop-v4`이면 직원 상태가 화면에 항상 "대기"로 나온다. 진행 상황은 팝업으로 보여 준다.
- `shop-v4`에서 「실습파일 열기」를 누르면 `document`에 `choose-practice` 이벤트가 생긴다. 이때 상품 폴더 선택 창을 연다.

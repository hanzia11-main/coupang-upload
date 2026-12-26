# AI 상품명과 검색어

## 상품명과 검색어 (AI)

- AI에게 주는 것: 상품명, 브랜드, 주요 특징, 소재, 색상, 규격, 구성품, 수량, 사이즈, 사용 방법, 관리 방법
- AI에게 주지 않는 것: 판매자 정보, 가격, 재고, 상품ID
- 받는 것: 상품명 후보 3개(각 100자 이내), 검색어 최대 20개(각 20자 이내)
- 최고, 최저, 1위, 무료, 완벽, 특가, 할인, 인기, 추천이 든 후보는 버린다.
- 사람이 고른 상품명만 보낸다.

## Claude Code 실행

내 컴퓨터에 로그인된 Claude Code를 쓴다. 동작을 확인한 옵션은 아래와 같다. 버전에 따라 다를 수 있으니 `claude --help`로 먼저 확인한다.

```
claude -p --input-format stream-json --output-format stream-json --verbose
  --model <모델> --effort <수준> --json-schema <결과 형식>
  --tools "" --strict-mcp-config --safe-mode --no-session-persistence
```

- `--tools ""`로 파일 수정과 명령 실행을 막는다.
- 요청 글은 명령줄이 아니라 표준입력으로 보낸다.
- 결과 형식: `{ "titles": ["…"], "tags": ["…"] }`
- 실패하면 이유를 알리고 엑셀 상품명으로 계속할 수 있게 한다.
- 실행 파일은 `where.exe claude.exe`, `%USERPROFILE%\.local\bin\claude.exe` 순서로 찾는다.
- 출력은 한 줄에 JSON 하나다. `type`이 `result`인 줄의 `structured_output`이 결과다.

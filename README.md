# 스레드 추출기

스레드(Threads)에서 보고 있는 팔로워 · 팔로잉 · 게시물 · 답글 · 좋아요 · 검색 결과 목록을 자동으로 스크롤하며 모아 CSV · 엑셀 · JSON으로 내보내는 크롬 확장입니다.
2026년 10월 9일 크롬 웹스토어에 공개했고, 웹스토어 기준 사용자는 82명입니다(2026.12).

- 설치: [크롬 웹스토어](https://chromewebstore.google.com/detail/khnagfmboloejibgelaknfappkgccohb)
- 안내 페이지: https://echidna08.github.io/threads-tool-site/

> 이 저장소는 안내 · 개인정보처리방침 · 이용약관 페이지용입니다. 확장 소스 코드는 비공개입니다.

![스레드 추출기 화면](https://echidna08.github.io/images/threads-1.png)

## 이 저장소의 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 사용 안내 |
| `privacy.html` | 개인정보처리방침 |
| `terms.html` | 이용약관 |

## 개발 노트

| 항목 | 내용 |
|---|---|
| 기간 | 2026.10 출시, 운영 중 |
| 인원 | 1인 개발 |
| 역할 | 기획 · 설계 · 검증 · 출시 · 판매 (코드 작성은 Claude Code) |
| 기술 | Chrome Extension (MV3), WXT, React 19, TypeScript, Tailwind v4, shadcn/ui, IndexedDB (Dexie), ExcelJS, Supabase Auth, Supabase PostgreSQL |

**구조**
확장(TypeScript · React) → Google 로그인(Supabase Auth) → 이용권 조회(Supabase PostgreSQL). 수집한 데이터는 브라우저(IndexedDB)에만 저장하고 서버로 보내지 않습니다.

**만든 방식**
코드는 Claude Code(AI 에이전트)가 작성했고, 저는 아래 판단과 검증을 맡았습니다.

- 수집 방식: 스레드 내부 쿼리 이름에 의존하면 깨진다는 점을 보고, 응답 JSON 구조를 탐색하는 방식으로 바꾸기로 정했습니다.
- 데이터 위치: 모은 데이터를 서버로 보내지 않고 사용자 브라우저(IndexedDB)에만 두는 구조로 정했습니다.
- 이용권: 재설치나 다른 PC에서도 유지되도록 라이선스 키 대신 로그인으로 확인하는 방식을 설계하고 검증했습니다.

**해결한 문제**

- **문제:** 스레드 내부 GraphQL 쿼리 이름에 맞춰 수집하면, 스레드가 이름을 바꾸는 순간 수집이 깨짐
  **해결:** 페이지의 fetch/XHR 응답을 가로챈 뒤, 쿼리 이름 대신 JSON 구조를 탐색해 사용자 · 게시물 모양의 객체를 찾도록 변경
- **문제:** 목록 응답에는 게시물 조회수가 들어 있지 않음
  **해결:** 조회수는 글 페이지 HTML에만 실려 오는 것을 확인하고, 글 페이지를 하나씩 받아 표에 채우는 기능 추가
- **문제:** 결제한 사용자가 확장을 다시 설치하거나 다른 PC에서 쓰면 이용권이 사라짐
  **해결:** 라이선스 키 대신 결제한 이메일로 로그인하면 서버의 이용권 표를 확인해 자동으로 켜지게 함
- **문제:** "결제했는데 무료 계정이에요"라는 별점 1점 제보
  **해결:** 당일 DB를 확인해 이용권 등록 단계의 문제로 좁히고, 구매자부터 쓸 수 있게 수동 등록과 보상을 한 뒤 같은 날 결제 웹훅을 수정. 답장 약 2시간 반 뒤 실제로 켜진 것을 DB 기록으로 확인. 이후 새 상품은 실결제로 먼저 검증

자세한 내용: [포트폴리오](https://echidna08.github.io/#/projects/threads-tool)

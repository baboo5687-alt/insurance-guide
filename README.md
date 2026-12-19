# 보험 가입 가이드 (자가진단) — 초안

지영님(DB손해보험 보험설계사)의 「보험 가입 가이드」 고객 자가진단 1페이지입니다.
모바일 우선 카드형 스텝 방식이며, 순수 HTML/CSS/JS 한 파일(`index.html`)로 동작합니다.

- 라이브: https://baboo5687-alt.github.io/insurance-guide/
- 저장소: `baboo5687-alt/insurance-guide` (public, GitHub Pages / main / root)
- 상담 신청 폼(Google Form): 「DB손해보험 보험가이드 상담 신청」
  - formId: `1bV4pezJr8XUwfuESfr9utrAZkXghyiDUJufWoKekkxs`
  - viewform: https://docs.google.com/forms/d/e/1FAIpQLSc6Q35C5Zl69sygQnUEYGPM1fXK4tS6Japf_B11KrFhryrR5A/viewform
- 신청 명단 시트(Google Sheet): 「DB손해보험_보험가이드_상담신청」
  - spreadsheetId: `1IzuiWiEydo6UX_XBb6jAy8az03RpMEHJjbbhoElx8pE`
  - https://docs.google.com/spreadsheets/d/1IzuiWiEydo6UX_XBb6jAy8az03RpMEHJjbbhoElx8pE/edit

> ⚠️ **심의 전 초안입니다.** 푸터의 `모집종사자 · 설계사 등록번호: ○○○○○` 와 `광고심의필: 제 ○○○호 (유효기간 ~ ○○○)` 는
> 준법감시팀 심의를 받은 뒤 채워 넣는 자리표시자입니다. 실제 고객에게 쓰기 전에 심의가 필요합니다.
> 회사명·상품명·확정 보험료·수익률·과장 표현은 넣지 않았습니다.

## 질문 갈래

1. **Q1 지금 보험에 관심이 있으세요?**
   - 아니요 → 종료 화면(「지금은 관심이 없으시군요. 괜찮습니다.」 + 처음으로)
   - 네 → Q2
2. **Q2 실손의료비(병원비 보험)에 가입되어 있으세요?** (있어요 / 없어요 / 잘 모르겠어요)
   - 있어요 → Q3
   - 없어요·잘 모르겠어요 → Q2-1
3. **Q2-1 실손의료비(병원비 보험), 준비해 보시겠어요?**
   - 지금은 원하지 않아요 → 종료 화면
   - 네, 준비해 보고 싶어요 → Q3
4. **Q3 지금 나에게 필요하다고 느끼는 보장은 무엇인가요?** (복수 선택)
   - 암 / 뇌혈관(뇌졸중·뇌출혈) / 심장(협심증·심근경색) / 수술비 / 간병·치매 / 상해·후유장해 / 잘 모르겠음
   - 「잘 모르겠음」은 단독 선택
5. **Q4 지금 생각하시는 월 보험료대는 어느 정도인가요?**
   - 3만 원 이하 / 3~5만 원 / 5~10만 원 / 10만 원 이상 / 잘 모르겠음
6. **결과 카드** — 고른 항목 요약 + 항목별 「왜 필요한지 한 줄」·「그래서 상담에서 확인할 것」 + 상담 신청 폼(이름·연락처·개인정보 4요소 동의)
7. **완료 화면** — 「신청되었습니다. 확인 후 연락드리겠습니다.」 + 영업일 기준 안내 자리표시자

진행 표시는 실손 있음 갈래 4단계(1/4 ~ 4/4), 실손 없음·모름 갈래 5단계(1/5 ~ 5/5)로 자동 계산됩니다.

## 문구·항목 고치는 방법

`index.html` 안 `<script>` 상단의 **`COPY` 객체 하나만** 고치면 됩니다.

- 질문 문구: `COPY.questions.q1~q4` 의 `title` / `sub` / `options[].label` / `options[].desc`
- 보장 항목·가격 구간: `COPY.questions.q3.options` / `COPY.questions.q4.options`
  - `v` 는 Google Form 선택지와 글자가 같아야 응답이 정확히 쌓입니다.
  - `why`(왜 필요한지) / `check`(상담에서 확인할 것)도 같은 항목에 들어 있습니다.
- 종료·완료 화면: `COPY.ends` / `COPY.done`
- 상담 폼 문구·동의 문구: `COPY.result`
- 구글 폼 주소·entry ID: `GOOGLE_FORM_URL` / `ENTRY`
- 푸터 자리표시자(모집종사자·심의필): `index.html` 하단 `<footer>` 안

## 신청 접수 흐름

- 페이지의 「상담 신청하기」 → Google Form `formResponse` 로 POST (no-cors) → 응답은 Google Form에 저장됩니다.
- Google Sheet 「DB손해보험_보험가이드_상담신청」 은 헤더(신청일시·이름·연락처·실손 가입 여부·실손 가입 의향·관심 보장·희망 보험료대·상태·메모)만 있는 빈 표입니다.
  응답을 시트에 옮겨 적고 새 신청을 알리는 예약 작업 `scheduled-actions/📋-보험가이드-신청-알림`(30분 간격)을 준비해 두었습니다. `scheduled-action register scheduled-actions/📋-보험가이드-신청-알림` 으로 등록하면 동작합니다.

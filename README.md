# 아침 브리핑 대시보드 (피클 시안)

지과장이 매일 아침 06:00에 구글 드라이브 `20 AI 에이전트 > 02 리포트·리서치`에 저장하는 아침 브리핑
(`YYYY-MM-DD_아침브리핑.md`)을 한 화면에서 보는 정적 대시보드. 피클·지과장·뮤대리 3안 비교용 **피클 시안**.

- 라이브: https://newrangx.github.io/morning-briefing-dashboard/
- 저장소: https://github.com/newrangx/morning-briefing-dashboard (Public, GitHub Pages `main /`)
- 데이터: `data/briefing.json` (화면이 읽는 구조화 데이터 + 원문 마크다운)

## 화면 구성

1. **상단 요약** — 날짜·조회 범위, 오늘 일정 / 우선 처리 / 기한 경과 할 일 / 확인 필요 메일 건수
2. **오늘 우선 처리 3건** — 번호·시간·캘린더 태그, 완료 체크
3. **캘린더** — 오늘·내일을 `개인` / `뉴랑 디자인` / `가족` 3개 캘린더 색으로 구분, 날짜별 건수 칩
4. **할 일** — Google Tasks: 오늘 마감(없음), 기한 경과 미완료(D+n 경과 표시), `100일 실행` 목록 미확인 메모
5. **날씨** — 현재 기온·최고/최저·습도·풍속, 특보 / 강수 / 대기질(PM10·PM2.5)
6. **중요 메일** — 지난 24시간 중요 2건과 확인할 조치, 제외한 광고·뉴스레터
7. **마감 · 체크포인트** — 브리핑 원문에서 뽑은 시간 마감·확인 필요 항목·내일 일정·미확인 항목
8. **원문 드로어** — `원문` 버튼으로 지과장 브리핑 마크다운을 그대로 본다. 헤더를 오른쪽(PC)·아래(모바일)로 밀거나 `닫기`·배경 클릭·Esc로 닫힌다.

디자인 기준: 라이트 기본 + 다크 토글, Pretendard, 저채도 슬레이트 톤, 2중 박스 대신 구분선 + 제목(제목 옆 아이콘),
강조 버튼·선택 상태는 옅게, 미사여구 배제. 체크 상태와 테마는 이 브라우저의 `localStorage`에만 저장된다(180일 지나면 체크 기록은 새로 시작).

## 데이터 갱신 방법

1. 지과장 브리핑 문서를 내려받아 `data/briefing.json`을 새 날짜 내용으로 바꾼다.
   스키마: `date` · `weekday` · `generatedAt` · `author` · `range` · `source{}` · `weather{}` · `calendars{legend[],days[]}` ·
   `priority[]` · `tasks{todayDueLabel,overdue[],unclassified}` · `mail{account,window,items[],excluded}` · `checkpoints[]` · `raw`
2. 체크 기록 키가 `morning-briefing-check-YYYY-MM-DD`라 날짜별로 자동으로 새로 시작한다.
3. 커밋·푸시 → GitHub Pages 자동 반영(1분 안팎).

## 파일

- `index.html` — 화면(단일 파일, 외부 스크립트 없음 · Pretendard CDN만)
- `data/briefing.json` — 2026-12-18(금) 지과장 아침 브리핑 구조화 데이터와 원문
- `preview/` — 라이브 검수 스크린샷

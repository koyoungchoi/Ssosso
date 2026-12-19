# 매일 출석·퀴즈 보드 (웹 버전)

매일 챙기는 출석체크·퀴즈 정답을 한 화면에서 보고 체크할 수 있는 정적 웹페이지입니다.
GitHub Pages로 무료 호스팅되며, `quiz.json`만 갱신하면 모든 기기에서 최신 정답으로 자동 반영됩니다.

- **라이브 주소**: https://koyoungchoi.github.io/daily-attendance/
- **저장소**: https://github.com/koyoungchoi/daily-attendance

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 보드 화면 (진행률·연속 출석·누적 완료, 정답 길게 눌러 복사, 앱 추가/삭제, **정답 새로고침** 버튼) |
| `quiz.json` | 그날의 퀴즈 정답 데이터. 페이지가 열릴 때와 새로고침 시 `no-store`로 읽어옴 |
| `README.md` | 이 문서 |

## `quiz.json` 형식

```json
{
  "date": "2026-12-19",
  "updated_at": "2026-12-19T12:00:00+09:00",
  "note": "자정 직후 12월 20일 퀴즈는 아직 미공개라 12월 19일 기준입니다. 매일 오전 10시에 자동 갱신됩니다.",
  "items": [
    { "id": "shinhan-super-sol", "name": "신한 슈퍼SOL 출석퀴즈", "hint": "오늘의 OX 퀴즈", "answer": "O" }
  ]
}
```

- `date`: 정답 기준일 (`YYYY-MM-DD`)
- `updated_at`: 마지막 갱신 시각 (ISO 8601, KST)
- `note`: 화면 아래 안내 문구
- `items[].id`: 체크 기록(`localStorage`)과 연결되는 고정 ID — 바꾸지 마세요
- `items[].answer`: 정답. 미확인이면 빈 문자열 `""`

## 갱신 방법

```bash
git clone https://github.com/koyoungchoi/daily-attendance.git
# quiz.json 수정 후
git add quiz.json && git commit -m "퀴즈 정답 갱신: YYYY-MM-DD" && git push
```

GitHub Pages가 push 후 1~2분 내 반영합니다. 사용자는 페이지의 **정답 새로고침** 버튼을 누르거나 페이지를 다시 열면 최신 정답을 받습니다.

## 동작 메모

- 정답·체크 상태는 브라우저 `localStorage`에 저장되며, `quiz.json`을 못 불러오면(오프라인 등) 마지막으로 받은 정답 → 내장 기본값 순으로 대체합니다.
- 다크 모드, 모바일 반응형, 외부 CDN 없음.

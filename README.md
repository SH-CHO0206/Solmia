# 쏠미아 오디션 위클리

국내·일본·해외 오케스트라의 수석·부수석·단원 모집 공고를 매주 모아 우리말로 정리한 페이지입니다.
인스타그램·카카오톡에 올릴 카드 이미지(세로 4:5, 정사각 1:1)도 페이지에서 바로 만들 수 있습니다.

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 페이지 전체 (HTML·CSS·스크립트 한 파일) |
| `hero.jpg` | 상단 대표 이미지 |
| `postings.json` | 공고 데이터. 매주 이 파일만 바꾸면 페이지가 갱신됩니다 |
| `competitions.json` | 국내외 콩쿠르 데이터 (콩쿠르 탭) |
| `.nojekyll` | GitHub Pages가 파일을 그대로 내보내도록 하는 빈 파일 |

## GitHub Pages로 올리기

1. GitHub에서 새 저장소를 만듭니다 (예: `solmia-audition-weekly`, Public).
2. 이 폴더의 파일 네 개를 저장소 맨 위에 올립니다 (Add file → Upload files).
3. 저장소의 Settings → Pages에서 Source를 `Deploy from a branch`, Branch를 `main` / `(root)`로 정하고 저장합니다.
4. 1~2분 뒤 `https://<GitHub 아이디>.github.io/solmia-audition-weekly/` 주소로 열립니다.

## 매주 갱신하기

`postings.json`만 새 파일로 바꿔 올리면 됩니다. 페이지는 열 때마다 오늘(한국 날짜)과 마감일을 비교해
D-day와 "모집 중" 여부를 스스로 계산합니다.

`postings.json`은 공고 하나가 한 줄인 배열이며, 각 항목의 키는 다음과 같습니다.
`id, region(국내/해외), org, place(일본은 "일본 "으로 시작), family(현악·목관·금관·타악), instruments, position(수석·부수석·단원), position_detail, deadline(YYYY-MM-DD), period, audition, note, closed("Y" 또는 ""), url`

## 콩쿠르 데이터

`competitions.json`은 콩쿠르 하나가 한 항목인 배열입니다.
`id, name, region(국내/해외), place(일본은 "일본 "으로 시작), audience(학생·전공자·일반부), audience_detail, family(건반·현악·목관·금관·타악·성악·실내악·작곡·지휘), instruments, deadline(YYYY-MM-DD, 미정이면 ""), period, event, influence(세계 주요/국제 공인/전통·공공/일반), influence_reason, note, url, last_checked`

영향력은 WFIMC 회원 여부와 병무청 예술요원 편입 인정 목록 등 공개 자료로 나눈 참고 기준이며 공식 순위가 아닙니다.

## 주의

- 공고는 각 기관 원문을 바탕으로 정리했습니다. 마감일·자격·접수 방법은 지원 전에 꼭 원문에서 확인하세요.
- `index.html`을 내 컴퓨터에서 더블클릭해 열면 브라우저 보안 때문에 `postings.json`을 못 읽을 수 있습니다. GitHub Pages에 올린 주소로 확인하세요.

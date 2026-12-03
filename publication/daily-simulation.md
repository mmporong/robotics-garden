# 일간 시뮬레이션 리서치 발행 계약

하루에 한 편만 발행한다. 주제는 로봇 시뮬레이션으로 제한한다.

허용 범위는 시뮬레이터, 합성 데이터, 디지털 트윈, 물리 엔진, 시뮬레이션 기반 학습·평가·검증, Sim-to-Real이다. Isaac Sim, Isaac Lab, NVIDIA Cosmos, OpenUSD와 연결되는 NVIDIA 공식 기술 자료·문서·프로젝트도 원문 후보로 사용할 수 있다. VLA·로봇 파운데이션 모델·강화학습 조작 정책 논문은 시뮬레이션을 학습 환경, 데이터 생성, 평가 벤치마크, 실물 전이 검증 가운데 하나로 실제로 사용하면 범위 안이다. 제품 소식만 옮기거나 시뮬레이션을 전혀 쓰지 않는 로봇 조작·내비게이션 논문은 제외한다.

## 후보 우선순위

후보는 아래 순위대로 찾는다. 위 순위에서 중복되지 않고 원문 검증이 가능한 후보가 하나라도 있으면 아래 순위로 내려가지 않는다. 같은 순위 안에서는 실물 로봇 실험이 있는 논문, Isaac Sim·Isaac Lab·MuJoCo를 쓴 논문, 최근 3개월 안에 나온 논문을 먼저 고른다.

1. 조작 정책 학습과 실물 적용: 양팔 조작, VLA, 로봇 파운데이션 모델(RFM), 강화학습 조작 정책을 Isaac Sim·Isaac Lab·MuJoCo 같은 시뮬레이션에서 학습·미세조정·평가하거나 Sim-to-Real로 실물에 옮긴 논문.
2. 조작 정책 검증과 조작용 시뮬레이션: 시뮬레이션 평가 점수와 실물 성공률의 대응, Real-to-Sim 평가, 조작 벤치마크·과제 환경, 조작 시연 합성 데이터 생성, 접촉이 많은 조작의 물리 엔진 정확도와 도메인 랜덤화.
3. 그 밖의 로봇 시뮬레이션: 보행, 내비게이션, 센서 시뮬레이션, 시뮬레이터 인프라 등. 1·2순위 후보가 모두 중복되거나 원문 검증이 안 될 때만 고른다.

검색은 1순위 키워드(예: bimanual manipulation sim-to-real, VLA simulation benchmark, robot foundation model fine-tuning, Isaac Lab manipulation reinforcement learning, MuJoCo dexterous manipulation)부터 시작한다. 결과 summary에 고른 후보의 순위를 `선정 순위: N순위`로 적고, 2·3순위를 골랐다면 위 순위를 건너뛴 이유를 한 줄로 적는다. 우선순위는 주제 선정에만 쓰고, 본문에 채용·직무·회사 맥락을 쓰지 않는다.

## 발행 절차

1. 최신 논문과 공식 원문을 웹에서 위 우선순위대로 조사하고 `content/research` 전체의 대표 원문 URL·제목·핵심 논지와 중복되지 않는 후보 하나를 고른다.
2. 논문이면 논문 원문을 대표 출처로 쓴다. 공식 기술 자료를 고르면 NVIDIA·OpenUSD의 공식 문서나 프로젝트 페이지를 대표 출처로 쓴다. 블로그 재인용과 검색 결과 페이지는 대표 출처로 쓰지 않는다.
3. 본문은 frontmatter와 HTML 태그를 제외하고 6,000~10,800자를 실효 범위로 삼는다. 원리가 요구하면 16,200자까지 허용한다. 정의 → 작동 원리 → 검증 조건과 수치 → 실패 조건과 한계 → 시뮬레이션 작업에 적용할 판단 순서로 쓴다.
   frontmatter 태그에는 `로봇시뮬레이션`과 Isaac Sim·Isaac Lab·Cosmos·OpenUSD 등 실제 글의 대상 기술을 넣는다.
4. 본문 끝 `<!-- src-block -->` 뒤에는 `출처 — URL` 형식으로 대표 원문 URL을 정확히 하나 둔다.
5. 원문의 핵심 그림·실험 프레임·공식 데모 등 논지를 뒷받침하는 미디어를 하나 이상 사용하고 재배포 조건과 캡션 출처를 확인한다. 새 설명 도식이 필요하면 publish 스킬의 archify 계약을 따른다.
6. 어려운 용어는 첫 등장 한 번에만 쉬운 한국어 `<abbr title="…">` 설명을 붙이고 `$HOME/.claude/skills/publish/scripts/audit_terms.py`로 후보를 전부 판정한다.
7. 수행하지 않은 실습·측정·경험을 만들지 않는다. 공식 자료의 수치와 기능 범위를 검증하고, 마케팅 표현을 성능 보장으로 넓히지 않는다.
8. `npm test`와 `npx quartz build`를 통과시키고 생성된 자료 색인에서 새 글의 slug와 대표 원문을 확인한다. 변경 파일만 스테이징해 한글 Conventional Commit으로 커밋하고 `origin main`에 push한다.
   push 직전에 `git fetch origin main`을 실행한다. 원격에 오늘 날짜의 `publish: true` 리서치가 생겼다면 새 글을 push하지 않고 `success/already_published`로 끝낸다. 다른 원격 커밋 때문에 rebase가 필요하면 최신 `origin/main`에 재배치한 뒤 오늘 글을 다시 확인한다. 이 자동화가 시작될 때부터 있던 글을 수정하거나 삭제하지 않는다.
9. GitHub Pages 공개 URL에서 제목과 고유 문장을 확인한다. 후보가 없을 때만 `hold/no_candidate`, 작성·검증·push·배포 문제가 생기면 해당 failure로 끝낸다.

## 브라우저 검증을 하지 않을 때

예약 실행처럼 브라우저를 열지 않는 무인 발행이면 브라우저 검증을 통과한 것처럼 기록하지 않는다. 작성 패스와 별도의 검증 패스를 유지하면서 새 리서치 Markdown 한 편과 그 글이 참조하는 PNG·JPG·JPEG·GIF·WebP·AVIF 정적 이미지 추가만 허용한다. 원문이 제공한 SVG는 XML 검사에서 스크립트·애니메이션·링크·이벤트·외부 URL이 하나도 없는 정적 원그림일 때만 허용한다. 기존 글·기존 자산·Quartz·설정·패키지·CSS·JavaScript를 바꾸지 않고 script·iframe·object·embed·동영상·새 도식 HTML을 넣지 않는다.

본문 분량, 대표 원문 하나, 중복, denylist, 어려운 용어의 첫 등장 설명, 이미지 실제 디코딩, 라이선스와 캡션 출처, `npm test`, `npx quartz build`, 빌드 HTML, `references.json`, 공개 HTML과 공개 미디어 응답 검증은 그대로 수행한다. 검증 기록은 worktree 밖에 둔다. success summary에는 `브라우저 상호작용 검증 미실행: <사유>`와 `콘텐츠 전용 게이트 PASS`를 모두 적는다.

`publication/socialnav_queue.json`의 이전 예약 큐는 이번 시뮬레이션 일간 흐름의 입력이 아니다.

# robotics-garden

로보틱스·피지컬 AI를 공부하며 쌓은 학습 노트와 외부 연구 정리를 발행하는 학습 가든이에요.

- 사이트: https://mmporong.github.io/robotics-garden/
- 기반: [Quartz v5](https://quartz.jzhao.xyz/) 포크 (커뮤니티 플러그인을 `quartz.config.yaml`로 구성)
- 배포: `main` 푸시 또는 조회수 수집 성공 → GitHub Actions가 빌드해 GitHub Pages로 자동 배포

## 콘텐츠 구조

| 경로                   | 내용                                              | 작성 방식                                                                                                                                                                                                            |
| ---------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `content/physical-ai/` | 학습 노트 — 부트캠프에서 배우고 실습한 기록       | private 리포(physical-ai-lab)의 노트 중 `publish: true`만 `tools/publish_garden.py`가 동기화. **이 폴더는 매 동기화마다 통째로 재생성되므로 여기에서 직접 고치면 다음 동기화 때 사라진다** — 영구 수정은 소스 노트에 |
| `content/research/`    | 리서치 — 외부 연구·논문·아티클을 읽고 소화한 정리 | 이 리포에 직접 작성 (동기화 대상 아님)                                                                                                                                                                               |
| `content/assets/`      | 글에 임베드하는 이미지·GIF                        | 동기화가 건드리지 않는 공용 폴더. 글에서 `../assets/파일명`으로 참조                                                                                                                                                 |
| `content/index.md`     | 홈 랜딩 피드의 마운트 지점 (`#home-feed`)         | 실제 렌더는 `quartz/components/Head.tsx`의 스크립트가 담당                                                                                                                                                           |

일간 리서치는 매일 08:00 KST에 시뮬레이션 분야에서 한 편을 발행해요. Isaac Sim·Isaac Lab·Cosmos·OpenUSD 관련 논문과 NVIDIA 공식 기술 자료도 다뤄요. 후보는 양팔·VLA·로봇 파운데이션 모델·강화학습 조작 정책을 시뮬레이션에서 학습·평가하거나 실물로 옮긴 논문을 먼저 고르고, 조작 정책 검증·조작용 시뮬레이션, 그 밖의 로봇 시뮬레이션 순으로 내려가요. 매주 월요일 07:00 KST에는 직전 인사이트 이후의 시뮬레이션 자료를 비교한 주간 종합 인사이트를 발행해요. 새 재료가 두 편 미만이면 주간 발행을 보류해요.

Windows 작업 스케줄러에서 `tools/garden_publish.py`를 실행해요. `publication/daily-simulation.md`와 `publication/weekly-insight.md`에 주제와 검증 조건을 두며, 이전 소셜 내비게이션 대기열은 자동 공개하지 않아요. 대기·보류 원고는 `publish: false`와 `draft: true`로 보존해 사이트·검색·자료 색인에서 제외해요. 원고 파일명을 유지해도 자료실에는 실제 발행일을 표시해요.

브라우저 연결을 사용할 수 없는 무인 실행에서는 새 글 한 편과 그 글의 정적 이미지 추가만 허용해요. 원문·용어·미디어·빌드 HTML·자료 색인을 확인하고, 작성과 분리한 검토를 거쳐 발행해요. 화면 코드·기존 글·상호작용 자료가 바뀌면 이 방식으로 발행하지 않아요. 실행 결과에는 브라우저 상호작용 검증을 하지 못했다는 사실을 남겨요.

## 홈 랜딩 피드

홈(`/`)은 카드형 피드 페이지예요. `Head.tsx`의 스크립트가 `static/contentIndex.json`을 읽어 피처드 히어로, 카테고리 탭, 아티클 리스트, 인기글·태그 목록을 보여 줘요. 새 글은 발행하면 피드에 나타나요.

글은 한 페이지에 10편씩 보여요. 넓은 목록에서는 현재 페이지 주변 번호와 처음·마지막 페이지를 표시하고, 좁은 목록에서는 페이지 선택 메뉴로 이동해요. 주제별 글의 편수는 글에 달린 모든 태그를 기준으로 세며, 같은 태그는 한 글에서 한 번만 세요. 주제를 누르면 해당 태그의 글이 열리고, 모든 주제 보기는 발행된 글로 생성한 태그 색인을 보여 줘요.

인기순은 한국 시간 기준 이번 달 조회수 증가분으로 정해요. 누적 카운터와 `data/views_history.jsonl` 이력은 보존하고, `quartz/static/views.json`의 `monthly` 집계만 월마다 새로 계산해요. 같은 조회수면 최근 글이 먼저 나와요. 홈에는 순위와 글 날짜만 표시하며, 조회 횟수와 집계 상태는 표시하지 않아요. 이번 달 자료가 없거나 불러오기에 실패하면 최근 글을 보여 줘요.

조회수는 매일 05:00 KST 예약 작업으로 수집해요. GitHub 실행 지연과 일간 관측 간격 때문에 자정 기준의 정확한 방문 시각까지 나누지는 못해요. 기존 글은 이전 관측값과의 양의 차이를 더하고, 이번 달 발행된 새 글은 첫 관측값부터 포함해요. 관측 이력이 없는 과거 글은 첫 값을 기준으로 삼아요. API 오류가 난 글은 이전 값을 유지하며, 전체 수집 실패나 빈 글 목록은 갱신·배포하지 않아요.

로컬 검증은 `python3 -m unittest discover -s tools -p 'test_*.py'`로 실행해요. API 호출 없이 기존 스냅샷의 월별 집계를 다시 만들려면 `python3 tools/collect_views.py --rebuild`를 사용해요. 이 명령은 수집 시각과 이력을 바꾸지 않아요.

## 글쓰기 규칙

- 스타일 기준: [STYLE_GUIDE.md](STYLE_GUIDE.md)와 현재 publish 스킬 — 담백한 해요체로 학습 내용을 설명하며, 일간 리서치는 본문 6,000~10,800자, 필요한 경우 16,200자까지 작성해요. 논문 원그림·실험 프레임·저자 공식 미디어를 우선해요.
- 이미지 캡션: 이미지 바로 다음 줄(빈 줄 없이)에 `<em><span>설명</span><span class="cap-src">(출처: 제작자)</span></em>` — 항상 한 줄로 렌더되고 출처는 잘리지 않아요. 인용 이미지는 저작권법상 인용 요건(비평·연구 목적, 정당한 범위, 출처 명시)을 지켜요
- frontmatter 필수: `publish: true`, `title`, `date`, `tags`(실무 용어 5개 안팎), `description`

## 커스터마이징이 사는 곳 (배포 안전 영역)

배포는 `.quartz/` 플러그인을 매번 새로 받으므로, 커밋되는 곳만 배포에 반영돼요.

- `quartz.config.yaml` — 플러그인·테마 색상·탐색기(제목 physical-ai, 폴더 정렬)
- `quartz/styles/custom.scss` — 명판 시그니처, 탐색기 폴더 스크롤(3.5개 높이), 이미지 캡션, 홈 피드 스타일
- `quartz/components/Head.tsx` — 사이드바 프로필 주입, 홈 피드 렌더러

## 로컬 실행

Windows 자동 발행 예약은 PowerShell에서 아래처럼 등록해요. 매일·매주 예약 시각에 로그인된 PC에서 실행하며, 놓친 예약은 실행 가능한 상태가 되면 이어서 처리해요. 다른 기기의 기존 예약은 별도로 중지해야 해요. 발행은 최신 원격에서 만든 작업 트리에서 수행하고, 같은 주기의 중복 발행을 확인해요. 로그와 최종 상태는 `%LOCALAPPDATA%\robotics-garden-publish\`에 남겨요.

발행 작업은 Claude Code CLI(`claude.exe`)를 무인 모드로 실행하므로 예약 PC에 CLI를 설치하고 로그인해 둬야 해요. `--smoke`는 실제 발행과 같은 명령·기본 모델로 구조화 결과가 돌아오는지 확인해요.

```powershell
cd "$HOME/robotics-garden"
python tools/garden_publish.py --mode daily --dry-run
python tools/garden_publish.py --mode weekly --dry-run
python tools/garden_publish.py --smoke
./tools/register_garden_publish.ps1
```

아래 명령은 사이트를 로컬에서 미리 볼 때 사용해요.

```bash
npx quartz build --serve   # http://localhost:8080
```

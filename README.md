<div align="center">

# 리그 오브 레전드 밸런스 조정 보조 도구

**다음 패치에 어느 챔피언이 조정될지 공개 데이터로 예측하고, 근거와 주의할 점을 함께 보여 주는 도구**

[![ci](https://github.com/SangMyeong5426/LOL_BALANCE_PROJECT/actions/workflows/ci.yml/badge.svg)](https://github.com/SangMyeong5426/LOL_BALANCE_PROJECT/actions/workflows/ci.yml)
<img alt="Python 3.11" src="https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white">
<img alt="scikit-learn 1.8" src="https://img.shields.io/badge/scikit--learn-1.8-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
<img alt="LangChain 1.4" src="https://img.shields.io/badge/LangChain-1.4-1C3C3C?style=flat-square&logo=langchain&logoColor=white">
<img alt="Gradio 6.27" src="https://img.shields.io/badge/Gradio-6.27-F97316?style=flat-square">
<img alt="Ollama" src="https://img.shields.io/badge/Ollama-로컬%20모델-111113?style=flat-square&logo=ollama&logoColor=white">
<img alt="License MIT" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square">

[소개](#소개) · [동작 방식](#동작-방식) · [주요 기능](#주요-기능) · [화면](#화면) · [시스템 구성](#시스템-구성) · [저장소 구조](#저장소-구조) · [시작하기](#시작하기) · [시험](#시험) · [결과](#결과) · [협업 규칙](#협업-규칙) · [문서](#문서) · [개발 타임라인](#개발-타임라인)

**[브라우저에서 예측 결과 보기 →](https://sangmyeong5426.github.io/LOL_BALANCE_PROJECT/)**

</div>

![predict 실행 화면](docs/img/predict.svg)

## 소개

리그 오브 레전드는 2주마다 챔피언의 강약을 조정한다(너프는 약화, 버프는 강화). 이 도구는 챔피언 173종 가운데 다음 패치에 조정될 후보를 공개 데이터로 좁히고, 후보로 꼽은 근거와 조정할 때 주의할 점을 함께 보여 준다. 패치를 만드는 사람의 판단을 돕는 보조 도구이며, 최종 판단은 사람이 한다.

과거 패치로 되짚어 보니 어느 쪽으로 조정할지는 잘 구분했다(AUC 0.900, 승률만 봤을 때는 0.796). 누구를 조정할지는 맞힌 비율이 27.4%로, 무작위로 골랐을 때(15.0%)의 1.8배에 그쳤다.

순위에 경고를 붙이는 이유는 아지르(Azir)를 보면 알 수 있다. `16_13` 패치에서 아지르의 승률은 173종 중 172위라 지표만 보면 명백한 버프 대상이다. 그런데 프로 경기에 자주 나오는 챔피언이라 버프하면 프로 경기에서의 비중이 크게 오른다. 순위만 봐서는 이런 부작용을 알 수 없다.

| 경고 | 근거 |
| --- | --- |
| 버프하면 대회 출전이 크게 오른다 | 프로 경기에 자주 나오는 챔피언은 버프 뒤 프로 픽·밴율이 조정 전보다 35% 올랐다(중앙값). 그 외 챔피언은 움직이지 않았다 |
| 지나치게 내려갈 수 있다 | 프로 픽·밴율이 높은 상태에서 너프한 챔피언은 16%가 승률 48% 아래로 내려갔다 |
| 이 패치는 아이템이 크게 바뀌었다 | 정답지(실제 조정 기록)에는 아이템 변경이 없다. 승률 변화를 챔피언 조정 때문이라고만 읽으면 안 된다 |

> [!NOTE]
> - 개인 프로젝트이며 Riot Games가 만들거나 보증한 도구가 아니다. 배포 페이지에 Riot Games 법적 고지를 싣는다.
> - 배포 페이지에는 `16_13` 패치까지의 자료로 낸 예측만 싣는다. 그 뒤 패치는 Riot 개인 키로 직접 모은 경기로 예측하는데, 키 규정상 공개할 수 없어 로컬 화면에서만 본다([ADR 0010](docs/adr/0010-riot-api-direct-aggregation.md#키는), [ADR 0019](docs/adr/0019-production-key-limits-and-public-scope.md)).

### 증명하지 않는 것

- 개발사보다 밸런스를 잘 잡는다고 주장하지 않는다. 개발사의 판단을 예측할 뿐, 옳고 그름은 평가하지 않는다.
- 예측이 정확하다고 전제하지 않는다. 정확도는 측정해서 밝힐 대상이다.
- 개발사의 내부 프로세스를 안다고 말하지 않는다. 공개 데이터에서 관측한 패턴일 뿐이다.
- 이 도구가 밸런스 조정을 대신할 수 있다고 보지 않는다. 사람의 판단을 보조할 뿐이다.

통계 검정을 통과하지 못해 철회한 주장도 이유와 함께 [측정 결과](docs/results/README.md)에 남겨 두었다.

## 동작 방식

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/flow-dark.png">
  <img src="docs/images/flow.png" alt="동작 흐름도. u.gg·Riot API와 Oracle's Elixir에서 패치 × 챔피언 패널을 만들고, Data Dragon과 패치 노트로 만든 정답지를 붙인다. 검색이 닮은 사례를 찾아 예측에 넘기고, 예측 단계가 너프 후보 5종과 버프 후보 5종을 근거·경고와 함께 보여 준다. 규칙과 판단은 LLM이 미리 만들어 저장소에 둔 텍스트다" width="100%">
</picture>

- **패널**: u.gg의 승률·픽률·밴율, Oracle's Elixir의 프로 픽·밴율, 정답지를 패치 × 챔피언 한 표로 합친다(`panel.py`, 52패치 8,767행). 출처마다 세는 방식이 다르므로 서로 다른 출처의 값을 한 시계열에 잇지 않는다.
- **정답지**: 패치마다 어느 챔피언이 어느 방향으로 조정됐는지를 Data Dragon(Riot이 공개하는 게임 데이터)의 버전 diff와 공식 위키 패치 노트로 정리했다. 실제 조정 결과 1,719건이 들어 있다. 버그 수정은 밸런스를 바꾸려는 조정이 아니므로 `adjust`로 따로 분류한다([ADR 0015](docs/adr/0015-bug-fixes-are-not-balance-intent.md)).
- **검색(RAG)**: 지표가 비슷한 과거 기록을 찾는 사례 검색(수치 k-NN), 패치 노트를 찾는 노트 검색(BM25), 챔피언의 지표를 꺼내는 수치 조회로 나뉜다. 검색 도구가 기준 패치(`as_of`) 뒤의 정보를 막으므로 미래 정보는 검색 대상에 들어가지 않는다.
- **예측**: 후보 목록과 방향 예측에 서로 다른 방법을 쓴다. 너프 후보 5종과 버프 후보 5종은 부스팅 모델의 점수로 고르고, 사례 검색이 찾은 닮은 사례를 근거로 붙인다. 너프인지 버프인지는 닮은 사례가 어느 쪽이었는지로 예측했을 때 가장 잘 구분됐다(AUC 0.900). 성능은 `15_13` 패치를 경계로 앞은 학습, 뒤는 평가에 쓰는 시간순 분할로 잰다. 무작위로 나누면 미래 정보가 학습에 섞이기 때문이다.
- **LLM 산출물**: 방향 라벨, 밸런스 규칙 12개(`rules/`), 판단 314건(`ground_truth/rag/`)은 Claude와 대화하며 만들어 저장소에 텍스트로 두었다. 코드가 이 텍스트를 읽어 채점하고 실행할 때 LLM API를 부르지 않으므로, API 키가 없어도 같은 숫자가 나온다([ADR 0003](docs/adr/0003-llm-provider-and-calling-convention.md)).
- **직접 집계**: u.gg 아카이브가 `16_15` 패치에서 끊겨 그 뒤 패치는 Riot API로 경기를 받아 승률·픽률·밴율을 직접 센다. 패치가 나오기 전에 예측 목록을 커밋해 두고 나온 뒤에 채점한다(`score-prediction`, [ADR 0012](docs/adr/0012-predicting-with-direct-aggregation.md)).

## 주요 기능

| 기능 | 명령 | 하는 일 |
| --- | --- | --- |
| 후보 예측 | `./scripts/predict --score` | 너프 후보와 버프 후보를 5종씩 근거·경고와 함께 보여 주고, 실제 결과로 채점한다 |
| 근거 펼쳐 보기 | `./scripts/ask Senna 16_13` | 세 가지 검색 결과와 당시 개발사 설명을 한 화면에 모아 보여 준다. 실제 결과는 `--answer`를 붙여야 나온다 |
| 해설과 후속 질문 | `./scripts/app` | 후보·경고·해설을 보고 이어서 질문하는 화면(Gradio). 해설은 로컬 모델이 쓰고, 숫자와 인용은 코드가 대조한다 |
| 배포 페이지 | `./scripts/make-site` | 페이지가 읽을 정적 API(`docs/site/api/v1/`)를 만든다. 페이지는 이 API만 읽는다([ADR 0016](docs/adr/0016-static-api-and-local-qa.md)) |
| 직접 집계 | `./scripts/fetch-riot` | Riot 개인 키로 경기를 모아 패치별로 센다. 경기마다 최종 아이템도 기록해, 챔피언의 주요 아이템이 바뀌면 경고한다([ADR 0011](docs/adr/0011-champion-item-usage.md)) |
| 하루 한 번 수집 | `./scripts/install-riot-daily` | macOS launchd 사용자 작업이 매시간 확인해, 맥이 깨어 있을 때 하루 한 번 현재 패치의 경기를 더 모은다 |
| 측정 | `./scripts/run-report` · `run-metrics` · `run-effect` | 예측 방법별 성능, 분류 지표와 부트스트랩 구간, 조정의 효과를 계산한다 |

## 화면

![배포 페이지](docs/img/site.png)

배포 페이지에서 패치를 골라 후보를 읽은 뒤, 「실제 결과 보기」를 켜서 맞춰 볼 수 있다. 카드를 누르면 그 챔피언의 이력과 조정 효과가 나온다.

![ask 실행 화면](docs/img/ask.svg)

`ask`는 세 가지 검색 결과를 한 화면에 모아 보여 준다. 지표는 수치 조회, 조정 이력은 노트 검색, 닮은 사례는 사례 검색으로 찾은 것이다.

## 시스템 구성

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-dark.png">
  <img src="docs/images/architecture.png" alt="실행 구성도. 공개 데이터를 수집 스크립트가 data/에 쌓고, src/lol_balance가 분석과 예측을 한다. make-site가 정적 API를 만들어 GitHub Actions로 GitHub Pages에 배포하고, 로컬 화면(Gradio, 7861)은 Ollama 로컬 모델로 해설을 쓴다" width="100%">
</picture>

- 상시 서버는 없다. 계산은 `src/lol_balance`에 모으고, `scripts/`의 실행 파일로 부른다.
- `main`의 `docs/site/`가 바뀌면 GitHub Actions(`pages.yml`)가 정적 API의 형식과 공개 범위를 테스트한 뒤 GitHub Pages에 배포한다.
- 로컬 화면과 에이전트는 기본으로 로컬 모델(`ollama:qwen3.5:9b`)을 써서 API 키가 필요 없다([ADR 0009](docs/adr/0009-agent-framework-and-local-model.md)).

| 영역 | 기술 |
| --- | --- |
| 통계·ML | numpy 2.4, scikit-learn 1.8 (부스팅, 로지스틱 회귀, k-NN) |
| 검색(RAG) | BM25 노트 검색, 수치 k-NN 사례 검색, 수치 조회 |
| LLM | Claude와 대화하며 만든 라벨·규칙·판단을 텍스트로 저장. 예측·채점 때는 호출하지 않는다 |
| 에이전트·화면 | LangChain 1.4, langchain-ollama 1.1, Gradio 6.27, langgraph-checkpoint-sqlite 3.1 |
| 수집 | beautifulsoup4 4.14, pydantic 2.13, Riot API(개인 키, 선택) |
| 품질 | pytest, ruff, mypy, pre-commit, GitHub Actions, Docker |

벡터 DB는 쓰지 않는다. 사례 검색과 노트 검색은 이미 벡터 공간 모델이고, 3,843×256 밀집 행렬을 전부 훑어도 0.06 ms라 도입할 이득이 없다. 밀집 임베딩, 하이브리드, MMR은 시험해 봤지만 나아지지 않았고, 재순위는 상위 정렬이 이미 좋아 넣지 않았다([근거](docs/glossary.md#재순위하이브리드mmr-은-왜-안-하나-2026-09-01)).

## 저장소 구조

| 경로 | 내용 |
| --- | --- |
| [`src/lol_balance/`](src/lol_balance/) | 수집, 파싱, 패널, 예측, 평가. 에이전트는 [`agent/`](src/lol_balance/agent/) |
| [`scripts/`](scripts/) | 실행 진입점(수집, 라벨링, 예측, 리포트, 검증, 화면) |
| [`ground_truth/`](ground_truth/) | 정답지(실제 조정 결과)와 LLM 판단, 미리 적어 둔 예측 |
| [`rules/`](rules/) | 밸런스 규칙 |
| [`tests/`](tests/) | 테스트 |
| [`docs/`](docs/) | 결과, 결정 기록, 명세, 용어, 배포 페이지(`docs/site/`), 그림(`docs/img/`, `docs/images/`) |
| `data/` · `runs/` | 원자료와 산출물. 커밋하지 않는다 |

## 시작하기

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
pre-commit install
./scripts/check-all                 # 테스트 721개 · 검사 13개
```

API 키는 필요하지 않다. clone 직후에는 `data/`가 비어 있어 데이터가 필요한 검사는 실패가 아니라 건너뜀으로 나온다. 예측까지 해 보려면 자료를 받아 패널을 만든다.

```bash
./scripts/fetch-ddragon && ./scripts/fetch-ugg && ./scripts/fetch-patchnotes
./scripts/build-panel
./scripts/predict --score           # 너프·버프 후보 5종씩, 채점까지
./scripts/ask Senna 16_13           # 세 가지 검색 결과와 당시 개발사 설명
```

프로 픽·밴율까지 쓰려면 [Oracle's Elixir CSV](docs/spec/data-sources.md#20232026--확보-완료)를 내려받아 `data/oracle/`에 둔다. 이 자료가 없으면 프로 경기 지표 없이 패널을 만든다.

### 직접 집계(선택)

u.gg 아카이브가 끊긴 뒤의 패치는 Riot 개인 키로 경기를 받아 직접 센다. 키는 `.env`의 `RIOT_API_KEY`에 둔다. 직접 집계를 하지 않아도 아래 [결과](#결과)는 그대로 나온다.

```bash
./scripts/fetch-riot 16_18 --since 2026-09-11 --per-region 1000   # 키 필요
./scripts/run-riot-check 16_18                                    # 키 불필요
./scripts/run-builds 16_17                                        # 챔피언별 주요 아이템 · 키 불필요
./scripts/install-riot-daily                                      # 하루 한 번 현재 패치를 더 쌓는다
```

환경 변수는 `.env.example`에 정리해 두었고 모두 선택이다: `ANTHROPIC_API_KEY`, `LOL_BALANCE_LLM_MODEL`, `LOL_BALANCE_SEED`, `LOL_BALANCE_AGENT_MODEL`, `RIOT_API_KEY`, `OPENAI_API_KEY`.

### 로컬 화면 띄우기

```bash
ollama pull qwen3.5:9b && ollama serve
./scripts/app                       # http://127.0.0.1:7861
./scripts/score-agent               # 저장한 판단 기록을 채점만 한다
./scripts/score-qa                  # 후속 질문의 답을 코드로 다시 대조한다 (모델 없이)
```

- 화면은 <http://127.0.0.1:7861>에서 연다.
- 해설과 후속 질문을 쓰려면 `ollama serve`가 떠 있어야 한다. 다른 제공자를 쓰려면 모델 칸에 `제공자:모델`을 적고 그 제공자의 LangChain 통합 패키지와 키를 따로 넣는다. 자세한 사용법은 [`docs/agent.md`](docs/agent.md)에 있다.

### 다른 기계에서 다시 만들어 보기(Docker)

Python 3.11.15와 버전을 고정한 의존성을 담은 이미지다. 서버를 띄우는 용도가 아니라 테스트와 계산을 다시 돌려 보는 용도다. 자료와 키는 이미지에 넣지 않고 실행할 때 붙인다.

```bash
docker build -t lol-balance .
docker run --rm lol-balance                                   # 테스트 — 자료 없이 돈다
docker run --rm -v "$PWD/data:/app/data:ro" lol-balance ./scripts/make-site --check
docker run --rm -v "$PWD/data:/app/data:ro" lol-balance ./scripts/run-report
./scripts/check-docker              # 위를 한 번에 — 이미지에 키 · 자료가 없는지도 본다
```

같은 자료를 붙여 확인했을 때 배포 페이지의 정적 API 파일 202개가 바이트까지 같았고, `run-report`의 표도 한 글자 다르지 않았다([extension 3단계](docs/extension.md)). 로컬 화면과 로컬 모델은 이미지에서 돌리지 않는다.

## 시험

`./scripts/check-all`이 아래 검사를 빠른 것부터 차례로 돌린다. `--quick`을 붙이면 오래 걸리는 누출·재현 검사를 건너뛴다.

| 검사 | 확인하는 내용 | 필요한 자료 |
| --- | --- | --- |
| ruff · ruff format · mypy | 형식과 타입 | — |
| 문서 링크 · 굵은 글씨 | 문서 안의 링크가 끊기지 않았는지, 굵은 글씨가 GitHub에서 제대로 보이는지 | — |
| AGENTS ≡ CLAUDE | 두 규칙 문서가 한 글자도 다르지 않은지 | — |
| 테스트 | `pytest` 전체 | — |
| README 수치 | README에 적은 테스트·검사·규칙·라벨·ADR 수가 실제와 같은지 | 패널 |
| 라벨 충돌 · 노트 검색 | 정답지 라벨이 자동 판정과 충돌하는지, 노트 검색이 정답을 얼마나 찾는지 | 패널 · 노트 |
| 배포 페이지 | 커밋된 정적 API가 지금 코드·자료로 만든 것과 바이트까지 같은지 | 패널 |
| 누출 · 재현 | 라벨을 섞으면 성능이 기준선으로 떨어지는지, 패널을 다시 만들어도 같은지 | 패널 |

CI(`ci.yml`)는 `main` push와 PR마다 원자료 없이 돌릴 수 있는 검사(형식, 타입, 테스트와 커버리지 90% 이상, 규칙 문서, 링크, 굵은 글씨)와 Docker 이미지 빌드·테스트를 실행한다.

## 결과

①과 ②는 `15_13` 패치 앞쪽으로 학습하고 뒤쪽으로 평가한 백테스트에서 가장 좋았던 값이다. ③은 인접한 두 패치를 비교해 조정 뒤의 승률 변화를 잰 값이다. 대괄호는 부트스트랩으로 구한 95% 구간으로, ①은 평가 패치 20개를, ③은 조정 사례를 다시 뽑았다.

| 과제 | 결과 | 기준선 | 배수 · 검정 |
| --- | ---: | ---: | ---: |
| ① 누가 조정되나 | R-정확도 27.4% [23.5, 31.3] | 15.0% | 1.8배 |
| ①′ 누가 너프되나 | R-정확도 22.9% [15.7, 29.8] | 3.4% | **6.7배** |
| ② 너프인가 버프인가 | AUC **0.900** | 0.796 | — |
| ③ 효과, 승률이 의도대로 움직였나 | 너프 79.5% · 버프 73.4% | — | 차이 [−0.9, +13.1]%p |
| ③′ 효과, 균형에 가까워졌나 | **버프 63.1%** · 너프 53.3% | 50.5% | **버프만** [+7.5, +17.9]%p |

- **R-정확도**는 한 패치에서 실제로 조정된 수만큼 상위 후보를 뽑았을 때 맞힌 비율이다. **AUC**는 너프된 챔피언과 버프된 챔피언을 하나씩 골랐을 때 너프 쪽 점수가 더 높을 확률이다(찍으면 0.5).
- 기준선은 ①·①′에서 무작위로 찍었을 때, ②에서 승률 순으로 줄 세웠을 때, ③′에서 조정되지 않은 챔피언의 값이다.
- 수치는 모두 스크립트(`run-report`, `run-effect`, `run-metrics`)로 계산했다. 39개 arm(비교한 예측 방법)의 전체 표와 나머지 지표(PR-AUC, MCC, Brier)는 [`docs/results/README.md`](docs/results/README.md)에 있다.

![기준선 대비 배수. 누가 조정되나 1.8배, 누가 너프되나 6.7배, 누가 버프되나 4.3배](docs/img/lift.svg)

> [!IMPORTANT]
> 공개 지표만으로 어느 쪽으로 조정할지는 잘 구분되지만, 누구를 조정할지는 잘 구분되지 않는다. 구간도 넓다(①′는 14%p). 개발사가 공개한 기준은 플레이어를 실력에 따라 네 집단으로 나눠 보는데, 공개 데이터로는 그중 둘만 볼 수 있다. 나머지 둘을 보지 못한 것이 ①의 결과에 얼마나 영향을 주는지는 아직 모른다([근거](docs/results/README.md#모집단-넷-중-둘만-본다)).

버프 299건을 프로 경기에 자주 나오는 챔피언과 그 외로 나눠 조정 뒤의 변화를 쟀다. 솔랭 승률은 두 집단이 거의 같게 올랐지만(+0.73%p, +0.75%p), 프로 픽·밴율은 자주 나오는 챔피언만 올랐다. 승률표만 보면 이 차이가 보이지 않는다.

![버프 뒤 솔랭 승률은 두 집단이 비슷하게 오르지만 프로 픽·밴율은 자주 나오는 챔피언만 35% 오른다](docs/img/buff-asymmetry.svg)

### LLM과 RAG를 어디에 썼나

RAG는 자료를 찾는 검색부와 찾은 자료를 읽고 판단하는 생성부로 나눠 따로 쟀다. 묶어서 재면 어느 쪽이 효과를 냈는지 알 수 없기 때문이다.

| 구분 | 하는 일 | 결과 |
| --- | --- | --- |
| 검색부 | 사례 검색 · 노트 검색 · 수치 조회 | 노트 검색 MRR@10 **0.946** · Recall@10 **99.2%** |
| 생성부 | 검색 결과를 읽고 0~100점과 근거를 적는다 | AUC 0.830 (닮은 사례의 다수결은 0.850) |

- **노트 검색**은 원하는 노트를 찾아내는 성능은 좋지만 예측 점수에는 쓰지 않는다. 노트가 비슷한 사례의 다수결은 기준선 안팎이었고, 피처로 넣어도 평가 성능이 오르지 않았다. 세 가지 검색 가운데 점수를 내는 데 쓴 것은 사례 검색뿐이며, 표의 ② AUC 0.900이 그 결과다.
- **Claude가 제안한 규칙**은 AUC 0.837로 로지스틱 회귀와 사실상 같았다. Claude가 판단할 때 정답을 기억하고 있었는지도 검정했다. 지표를 빼고 이름과 패치만 주면 AUC 0.505로 찍기와 구별되지 않았다.
- **에이전트**(`B8`, 로컬 모델)에는 다수결과 똑같이 닮은 사례 25종을 주고 판단을 맡겼는데 다수결보다 낮았다(AUC 0.727 대 0.854, 차이의 95% 구간 −0.191 ~ −0.067). 그래서 예측은 통계 모델에 맡기고, 에이전트에는 그 결과를 해설하는 일을 맡긴다([결과](docs/results/README.md#같은-이웃으로-다시-쟀다--에이전트-b8-2026-09-18)).

### 틀린 것을 어떻게 잡아냈나

수치가 좋아지면 먼저 의심한다. 아홉 종류의 새 피처를 붙였더니 「누가 너프되나」의 성능이 피처 묶음 22개 중 20개에서 올랐다. 그런데 아무 뜻 없는 난수 열만 넣어도 +0.006 ~ +0.029가 올랐다. 새 피처의 효과라고 볼 수 없어 채택하지 않았다.

| 처음 적은 주장 | 철회한 이유 |
| --- | --- |
| 너프가 버프보다 의도한 방향으로 잘 움직인다 | 차이 +6.0%p의 95% 구간이 [−0.9, +13.1]%p로 0을 포함한다 |
| 승률을 균형(50%)에 가깝게 만드는 효과는 버프가 너프의 4배다 | 버프의 효과(+12.7%p)를 잡음과 구별되지 않는 너프의 값(+2.8%p)으로 나눈 숫자였다 |
| LLM의 판단이 다수결을 못 이겼다 | 둘의 입력이 달랐다. 조정 방향이 기록된 닮은 사례를 LLM은 중앙값 2종, 다수결은 25종 봤다. 입력을 맞춰 다시 잰 것이 위의 에이전트 결과다 |

패치가 나오기 전에 예측 목록을 커밋해 두고 나온 뒤에 채점하는 전향 평가도 점검했다. 커밋 시각을 정답지 공개 시각과 비교하니(`check-registration-order`) 목록 여섯 개 중 두 개가 정답지보다 늦었고, 방향까지 맞힌 다섯 종 가운데 네 종이 그 두 목록에서 나왔다. 제때 커밋한 네 개만 보면 기준선 수준이다. 개발하며 막혔던 문제와 그것을 찾아낸 방법은 [`docs/lessons.md`](docs/lessons.md)에 있다.

### 만든 순서

| 단계 | 한 일 | 가능해진 일 |
| --- | --- | --- |
| 1 | 주제를 지금의 것으로 바꾸고, 예측에 쓸 수 있는 패치를 셌다([ADR 0002](docs/adr/0002-prediction-point-coverage-criterion.md)) | 기준선 정하기 |
| 2 | 정답지를 만들었다 | 예측 채점 |
| 3 | 자료를 패널 한 표로 모았다 | 패치마다 같은 조건으로 비교 |
| 4 | 통계 베이스라인과 시간순 분할을 먼저 정했다 | 새 방법이 베이스라인을 넘었는지 판정 |
| 5 | 누출 검정, 부트스트랩 구간, 고정 묶음(바꾸지 않는 평가 경기 목록)을 넣었다([ADR 0013](docs/adr/0013-frozen-evaluation-snapshots.md)) | 신호와 잡음 구분 |
| 6 | LLM 산출물을 텍스트로 저장했다 | API 키 없이 재현 |
| 7 | 검색부와 생성부를 나눴다([ADR 0006](docs/adr/0006-rag-generation-and-contamination-control.md)) | 어느 쪽이 효과를 냈는지 따로 측정 |
| 8 | 직접 집계로 다음 패치를 예측해 두고 나중에 채점했다 | 과거에서 잰 성능이 앞으로도 나오는지 확인 |
| 9 | 근거·경고·에이전트를 붙였다 | 순위와 함께 판단 재료 제공 |

## 협업 규칙

- 최신 `main`에서 짧은 수명의 브랜치를 만들어 작업하고, `main`에 바로 커밋하지 않는다. 브랜치 접두사는 `feat/`, `fix/`, `refactor/`, `docs/`, `test/`, `chore/`, `data/`, `exp/`다.
- 커밋 메시지는 Conventional Commits(`<type>(<scope>): <summary>`)를 따른다.
- 되돌린 시도와 실패를 지우지 않는다. 기술 결정은 후보를 비교해 ADR로 남긴다.
- 자세한 규칙은 [`AGENTS.md`](AGENTS.md)에 있다. `CLAUDE.md`와 같은 문서다.

## 문서

| 문서 | 내용 |
| --- | --- |
| [`docs/site/`](docs/site/) | 배포 페이지와 정적 API(`api/v1/` — 패치별 후보, 챔피언 이력, 조정 효과) |
| [`docs/results/`](docs/results/README.md) | 전체 측정 결과. 실패한 시도와 철회한 주장도 함께 남겼다 |
| [`docs/lessons.md`](docs/lessons.md) | 개발하며 막혔던 문제. 오류 없이 결과만 틀리던 결함 넷을 무엇이 찾아냈는지 적었다 |
| [`docs/investigations.md`](docs/investigations.md) | 미뤄 뒀다가 결론을 낸 조사 기록 |
| [`docs/spec/`](docs/spec/data-sources.md) | 데이터를 어디서 어떤 형식으로 받는지 |
| [`docs/agent.md`](docs/agent.md) | 에이전트(`B8`)의 화면, 해설, 코드 대조, 평가 |
| [`docs/output-comparison.md`](docs/output-comparison.md) | 로컬 모델과 GPT-4.1 mini의 방향 판단을 비교하는 선택 실험 |
| [`docs/extension.md`](docs/extension.md) | 확장할 때 지킬 규칙. 공개 범위, 계산 위치, 단계별 완료 기준 |
| [`docs/followups.md`](docs/followups.md) | 나중에 확인할 일 |
| [`docs/adr/`](docs/adr/README.md) | 기술 결정 기록 19건 |
| [`docs/glossary.md`](docs/glossary.md) | 용어집. 문서에서는 여기 있는 말만 쓴다 |
| [`AGENTS.md`](AGENTS.md) | 작업 규칙. 무엇을 만들고 무엇을 만들지 않는지 |

## 개발 타임라인

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/timeline-dark.png">
  <img src="docs/images/timeline.png" alt="개발 타임라인 gantt. 2026-08-24 첫 커밋부터 11-18까지 커밋 392건(작업 328, 머지 64)을 코드, 스크립트, 테스트, 정답지·규칙, 배포 페이지·그림, 문서, 설정·CI, 머지 레인에 놓았다. 08-31 배포 페이지, 09-18 직접 집계·에이전트" width="100%">
</picture>

- main 브랜치의 git 기록으로 그렸다(2026-11-18 21:20, 커밋 `3ad84566` 기준). 커밋은 392건(작업 328, 머지 64)이고 모두 박상명이 했다.
- 레인은 작업 커밋이 바꾼 파일의 폴더로 나눴다. 한 커밋이 여러 레인에 걸치면 레인마다 셌고, 머지 커밋은 따로 한 레인에 놓았다.
- 막대는 그 레인의 첫 커밋부터 마지막 커밋까지이고, 눈금 하나가 커밋 한 건이다.
- 이정표의 08-31은 배포 페이지(`docs/site/index.html`)가, 09-18은 직접 집계 ADR([0010](docs/adr/0010-riot-api-direct-aggregation.md))과 에이전트 코드(`src/lol_balance/agent/`)가 처음 들어온 날이다.

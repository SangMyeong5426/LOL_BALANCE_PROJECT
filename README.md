<div align="center">

# 리그 오브 레전드 밸런스 조정 보조 도구

**다음 패치에 어느 챔피언이 조정될지 공개 데이터로 예측하고, 근거와 주의할 점을 함께 내는 도구**

[![ci](https://github.com/SangMyeong5426/LOL_BALANCE_PROJECT/actions/workflows/ci.yml/badge.svg)](https://github.com/SangMyeong5426/LOL_BALANCE_PROJECT/actions/workflows/ci.yml)
<img alt="Python 3.11" src="https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white">
<img alt="scikit-learn 1.8" src="https://img.shields.io/badge/scikit--learn-1.8-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
<img alt="LangChain 1.4" src="https://img.shields.io/badge/LangChain-1.4-1C3C3C?style=flat-square&logo=langchain&logoColor=white">
<img alt="Gradio 6.27" src="https://img.shields.io/badge/Gradio-6.27-F97316?style=flat-square">
<img alt="Ollama" src="https://img.shields.io/badge/Ollama-로컬%20모델-111113?style=flat-square&logo=ollama&logoColor=white">
<img alt="License MIT" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square">

[소개](#소개) · [동작 방식](#동작-방식) · [주요 기능](#주요-기능) · [화면](#화면) · [시스템 구성](#시스템-구성) · [저장소 구조](#저장소-구조) · [시작하기](#시작하기) · [시험](#시험) · [결과](#결과) · [협업 규칙](#협업-규칙) · [문서](#문서) · [개발 타임라인](#개발-타임라인)

**[브라우저에서 돌려 보기 →](https://sangmyeong5426.github.io/LOL_BALANCE_PROJECT/)**

</div>

![predict 실행 화면](docs/img/predict.svg)

## 소개

리그 오브 레전드는 챔피언 173종의 강약을 2주마다 조정한다(너프는 약화, 버프는 강화). 이 도구는 다음 패치에 어느 챔피언이 조정될지를 공개 데이터로 예측하고, 그 근거와 주의할 점을 함께 낸다. 조정 여부의 최종 판단은 사람이 한다.

Azir의 사례가 이 도구의 목적을 보여 준다. 승률이 173종 중 172위라 지표만 보면 명백한 버프 대상이다. 그런데 프로 경기에 자주 나오는 챔피언이라 버프하면 대회에서의 비중이 크게 오른다. 순위만으로는 이 판단을 할 수 없다. 그래서 이 도구는 후보 순위와 함께 경고를 낸다.

| 경고 | 근거 |
| --- | --- |
| 버프하면 대회 출전이 크게 오른다 | 프로 경기에 자주 나오는 챔피언을 버프하면 대회 출전이 +35%, 그 외는 움직이지 않는다 |
| 지나치게 내려갈 수 있다 | 프로 픽·밴율이 높을 때의 너프는 16%가 승률 48% 아래로 간다 |
| 이 패치는 아이템이 크게 바뀌었다 | 아이템 변경은 정답지에 없다. 승률 변화를 챔피언 조정으로만 읽으면 안 된다 |

> [!NOTE]
> - 개인 프로젝트이며 Riot Games가 만들거나 보증한 도구가 아니다. 배포 페이지에 Riot Games 법적 고지를 싣는다.
> - 원자료(`data/`)와 산출물(`runs/`)은 커밋하지 않는다. 정답지(`ground_truth/`)와 규칙(`rules/`)만 커밋한다.
> - 배포 페이지는 u.gg 아카이브 구간(`16_13` 패치까지)만 싣는다. 그 뒤 직접 집계는 개인 키 규정상 공개 페이지에 올리지 않고 로컬 화면에서만 본다([ADR 0010](docs/adr/0010-riot-api-direct-aggregation.md#키는), [ADR 0019](docs/adr/0019-production-key-limits-and-public-scope.md)).

### 증명하지 않는 것

- 우리가 개발사보다 밸런스를 잘 잡는다. 판단을 예측하는 것이지 평가가 아니다
- 예측이 정확하다. 정확도는 측정 대상이지 전제가 아니다
- 개발사의 내부 프로세스가 이렇다. 관측된 패턴일 뿐이다
- 이 도구로 밸런스를 대신 잡을 수 있다. 판단을 보조할 뿐이다

주장했다가 검정을 못 넘어 물린 것들도 이유와 함께 [results](docs/results/README.md)에 남아 있다.

## 동작 방식

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/flow-dark.png">
  <img src="docs/images/flow.png" alt="동작 흐름도. u.gg·Riot API와 Oracle's Elixir에서 패치 × 챔피언 패널을 만들고, Data Dragon과 패치 노트로 만든 정답지를 붙인다. 검색이 닮은 사례를 찾아 예측에 넘기고, 예측이 너프 5·버프 5 후보를 근거·경고와 함께 낸다. 규칙과 판단은 LLM이 미리 만들어 저장소에 둔 텍스트다" width="100%">
</picture>

- **패널**: u.gg의 승률·픽률·밴율, Oracle's Elixir의 프로 픽·밴율, 정답지를 패치 × 챔피언 한 표로 합친다(`panel.py`, 52패치 8,767행). 출처가 다른 값을 한 시계열에 잇지 않는다.
- **정답지**: 패치마다 어느 챔피언이 실제로 어느 방향으로 조정됐는지를 Data Dragon 버전 diff와 공식 위키 패치 노트로 만든다. 실제 조정 결과 1,719건이다. 버그 수정은 밸런스 의도가 아니라 `adjust`로 가른다([ADR 0015](docs/adr/0015-bug-fixes-are-not-balance-intent.md)).
- **검색(RAG)**: 사례 검색(수치 k-NN), 노트 검색(BM25), 수치 조회 셋이다. 검색 경계는 `as_of`로 도구가 지켜, 예측하려는 패치 뒤의 정보는 검색 대상에 없다.
- **예측**: 부스팅과 사례 검색으로 너프 후보 5종, 버프 후보 5종을 낸다. 시간순 분할(`15_13` 앞뒤)로 학습하고 평가한다. 무작위 분할은 미래 정보가 과거로 새므로 쓰지 않는다.
- **LLM 산출물**: 방향 라벨, 밸런스 규칙 12개(`rules/`), 판단 314건(`ground_truth/rag/`)은 대화로 만들어 저장소에 텍스트로 두고 코드가 읽어 채점한다. 실행 때 LLM API를 부르지 않으므로 키 없이 같은 숫자가 나온다([ADR 0003](docs/adr/0003-llm-provider-and-calling-convention.md)).
- **직접 집계**: u.gg 아카이브가 `16_15`에서 끊겨 그 뒤 패치는 Riot 개인 키로 직접 센다. 패치가 나오기 전에 목록을 커밋해 두고 나온 뒤에 채점한다(`score-prediction`, [ADR 0012](docs/adr/0012-predicting-with-direct-aggregation.md)).

## 주요 기능

| 기능 | 명령 | 하는 일 |
| --- | --- | --- |
| 후보 예측 | `./scripts/predict --score` | 너프·버프 후보 5종씩과 근거·경고를 내고, 실제 결과로 채점한다 |
| 근거 펼쳐 보기 | `./scripts/ask Senna 16_13` | 검색기 셋의 결과와 그때 개발사가 한 말을 한 화면에 편다. `--answer`를 붙이기 전까지 실제 결과는 보여 주지 않는다 |
| 해설과 후속 질문 | `./scripts/app` | 후보·경고·해설·후속 질문 화면(Gradio). 해설은 로컬 모델이 쓰고, 숫자와 인용은 코드가 대조한다 |
| 배포 페이지 | `./scripts/make-site` | 정적 API(`docs/site/api/v1/`)를 만든다. 페이지는 이 API만 읽는다([ADR 0016](docs/adr/0016-static-api-and-local-qa.md)) |
| 직접 집계 | `./scripts/fetch-riot` | Riot 개인 키로 경기를 모아 패치별로 센다. 경기마다 최종 아이템도 남겨 챔피언별 주요 아이템 변화를 경고한다([ADR 0011](docs/adr/0011-champion-item-usage.md)) |
| 하루 한 번 수집 | `./scripts/install-riot-daily` | macOS launchd 사용자 작업으로 매시간 확인하고, 맥이 깨어 있을 때 하루 한 번 현재 패치를 더 쌓는다 |
| 측정 | `./scripts/run-report` · `run-metrics` · `run-effect` | arm 비교, 분류 지표·부트스트랩 구간, 조정의 효과를 낸다 |

## 화면

![배포 페이지](docs/img/site.png)

배포 페이지에서 패치를 고르고 후보를 읽은 뒤, 실제 결과를 켜서 맞춰 볼 수 있다. 카드를 누르면 그 챔피언의 이력과 조정 효과가 나온다.

![ask 실행 화면](docs/img/ask.svg)

`ask`가 검색부 셋을 한 화면에 편다. 지표는 수치 조회, 조정 이력은 노트 검색, 닮은 사례는 사례 검색이 찾아온 것이다.

## 시스템 구성

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-dark.png">
  <img src="docs/images/architecture.png" alt="실행 구성도. 공개 데이터를 수집 스크립트가 data/에 쌓고, src/lol_balance가 분석과 예측을 한다. make-site가 정적 API를 만들어 GitHub Actions로 GitHub Pages에 배포하고, 로컬 화면(Gradio, 7861)은 Ollama 로컬 모델로 해설을 쓴다" width="100%">
</picture>

- 서버는 없다. 계산은 `src/lol_balance`에 모으고, 진입점은 `scripts/`의 실행 파일이다.
- 배포 페이지는 `main`의 `docs/site/`가 바뀌면 GitHub Actions(`pages.yml`)가 정적 API 계약 테스트를 돌린 뒤 GitHub Pages로 올린다.
- 로컬 화면과 에이전트는 기본으로 로컬 모델(`ollama:qwen3.5:9b`)을 써서 API 키가 필요 없다([ADR 0009](docs/adr/0009-agent-framework-and-local-model.md)).

| 영역 | 기술 |
| --- | --- |
| 통계·ML | numpy 2.4, scikit-learn 1.8 (부스팅, 로지스틱 회귀, k-NN) |
| 검색(RAG) | BM25 노트 검색, 수치 k-NN 사례 검색, 수치 조회. 벡터 DB는 쓰지 않는다 |
| LLM | 라벨·규칙·판단을 대화로 만들어 텍스트로 저장. 실행 때 호출하지 않는다 |
| 에이전트·화면 | LangChain 1.4, langchain-ollama 1.1, Gradio 6.27, langgraph-checkpoint-sqlite 3.1 |
| 수집 | beautifulsoup4 4.14, pydantic 2.13, Riot API(개인 키, 선택) |
| 품질 | pytest, ruff, mypy, pre-commit, GitHub Actions, Docker |

벡터 DB는 쓰지 않는다. 검색 둘 다 이미 벡터 공간 모델이고, 밀집 행렬 3,843×256을 전수 스캔해도 0.06 ms라 도입할 이득이 없다. 밀집 임베딩, 재순위, 하이브리드, MMR도 대 봤고 쓰지 않는다([근거](docs/glossary.md#재순위하이브리드mmr-은-왜-안-하나-2026-09-01)).

## 저장소 구조

| 경로 | 무엇 |
| --- | --- |
| [`src/lol_balance/`](src/lol_balance/) | 수집, 파싱, 패널, 예측, 평가. 에이전트는 [`agent/`](src/lol_balance/agent/) |
| [`scripts/`](scripts/) | 실행 진입점(수집, 라벨링, 예측, 리포트, 검증, 화면) |
| [`ground_truth/`](ground_truth/) | 정답지. 실제 조정 결과(커밋한다) |
| [`rules/`](rules/) | 밸런스 규칙(커밋한다) |
| [`tests/`](tests/) | 테스트 |
| [`docs/`](docs/) | 결과, 결정 기록, 명세, 용어, 배포 페이지(`docs/site/`), 그림(`docs/img/`) |
| `data/` · `runs/` | 원자료와 산출물. 커밋하지 않는다 |

## 시작하기

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
pre-commit install
./scripts/check-all                 # 테스트 720개 · 검사 13개
```

API 키는 필요하지 않다. clone 직후 `data/`는 비어 있고, 데이터가 필요한 검사는 건너뛴 것으로 기록하며 실패로 세지 않는다. 자료를 받아 패널을 만들고 예측하려면 차례로 실행한다.

```bash
./scripts/fetch-ddragon && ./scripts/fetch-ugg && ./scripts/build-panel
./scripts/predict --score           # 너프·버프 후보 5종씩, 채점까지
./scripts/ask Senna 16_13           # 검색기 셋 + 그때 개발사가 한 말
```

### 직접 집계(선택)

u.gg 아카이브 뒤의 패치는 Riot 개인 키로 직접 센다. 키는 `.env`의 `RIOT_API_KEY`에 둔다. 기존 결과는 이것 없이 그대로 나온다.

```bash
./scripts/fetch-riot 16_18 --since 2026-09-11 --per-region 1000   # 키 필요
./scripts/run-riot-check 16_18                                    # 키 불필요
./scripts/run-builds 16_17                                        # 챔피언별 주요 아이템 · 키 불필요
./scripts/install-riot-daily                                      # 하루 한 번 현재 패치를 더 쌓는다
```

`.env.example`에는 변수 이름만 있다: `ANTHROPIC_API_KEY`, `LOL_BALANCE_LLM_MODEL`, `LOL_BALANCE_SEED`, `LOL_BALANCE_AGENT_MODEL`, `RIOT_API_KEY`, `OPENAI_API_KEY`. 모두 선택이다.

### 로컬 화면 띄우기

```bash
ollama pull qwen3.5:9b && ollama serve
./scripts/app                       # http://127.0.0.1:7861
./scripts/score-agent               # 저장한 판단 기록을 채점만 한다
./scripts/score-qa                  # 후속 질문의 답을 코드로 다시 대조한다 (모델 없이)
```

- 화면은 <http://127.0.0.1:7861>에서 연다.
- `ollama serve`가 떠 있어야 해설과 후속 질문이 돈다. 다른 제공자를 쓰려면 모델 칸에 `제공자:모델`을 적고 그 제공자의 LangChain 통합 패키지와 키를 따로 넣는다. 쓰는 법은 [`docs/agent.md`](docs/agent.md)에 있다.

### 다른 기계에서 다시 만들어 보기(Docker)

파이썬 3.11.15와 고정한 의존성을 담은 이미지다. 자료와 키는 이미지에 넣지 않고 실행할 때 붙인다. 서버가 아니라 테스트와 계산을 다시 돌려 보는 용도다.

```bash
docker build -t lol-balance .
docker run --rm lol-balance                                   # 테스트 — 자료 없이 돈다
docker run --rm -v "$PWD/data:/app/data:ro" lol-balance ./scripts/make-site --check
docker run --rm -v "$PWD/data:/app/data:ro" lol-balance ./scripts/run-report
./scripts/check-docker              # 위를 한 번에 — 이미지에 키 · 자료가 없는지도 본다
```

같은 자료를 붙이면 배포 페이지의 정적 API 202개가 바이트까지 같고, `run-report`의 표가 한 글자도 다르지 않다. 로컬 화면과 로컬 모델은 이미지 밖이다([extension 3단계](docs/extension.md)).

## 시험

`./scripts/check-all`이 아래 검사를 빠르고 정적인 것부터 차례로 돌린다. `--quick`은 느린 둘(누출, 재현)을 건너뛴다.

| 검사 | 무엇을 보나 | 자료 필요 |
| --- | --- | --- |
| ruff · ruff format · mypy | 형식과 타입 | — |
| 문서 링크 · 굵은 글씨 | 문서의 안쪽 링크가 가는지, 굵은 글씨 표시가 GitHub에서 닫히는지 | — |
| AGENTS ≡ CLAUDE | 두 규칙 문서가 한 글자도 다르지 않은지 | — |
| 테스트 | `pytest` 전체 | — |
| README 수치 | README에 적은 테스트·검사·규칙·라벨·ADR 수가 실제와 같은지 | 패널 |
| 라벨 충돌 · 노트 검색 | 정답지 라벨 충돌, 노트 검색 성적 | 패널 · 노트 |
| 배포 페이지 | 커밋된 정적 API가 지금 코드·자료로 만든 것과 바이트까지 같은지 | 패널 |
| 누출 · 재현 | 라벨을 섞으면 성적이 무너지는지, 데이터를 다시 만들면 같은지 | 패널 |

CI(`ci.yml`)는 push와 PR마다 원자료 없이 도는 검사(형식, 타입, 테스트와 커버리지 90% 이상, 규칙 문서, 링크, 굵은 글씨)와 Docker 이미지 빌드·테스트를 돌린다.

## 결과

시간순 분할(`15_13` 앞뒤) 백테스트다. 대괄호는 평가 패치 20개를 부트스트랩한 95% 구간이다. 표의 수치는 전부 스크립트(`run-report`, `run-effect`, `run-metrics`)가 낸 값이고, 전체 비교표 39개 arm과 지표 전량(PR-AUC, MCC, Brier)은 [`docs/results/README.md`](docs/results/README.md)에 있다.

| 과제 | 최고 성적 | 기준선 | 배수 · 검정 |
| --- | ---: | ---: | ---: |
| ① 누가 조정되나 | R-정확도 27.4% [23.5, 31.3] | 15.0% | 1.8배 |
| ①′ 누가 너프되나 | R-정확도 22.9% [15.7, 29.8] | 3.4% | **6.7배** |
| ② 너프인가 버프인가 | AUC **0.900** | 0.796 | — |
| ③ 효과, 의도대로 갔나 | 너프 79.5% · 버프 73.4% | — | 차이 [−0.9, +13.1]%p |
| ③′ 효과, 균형에 가까워졌나 | **버프 63.1%** · 너프 53.3% | 50.5% | **버프만** [+7.5, +17.9]%p |

![기준선 대비 배수](docs/img/lift.svg)

> [!IMPORTANT]
> 누구를 조정할지는 공개 지표로 잘 구분되지 않는다. 어느 쪽으로 조정할지는 잘 구분된다. 구간 폭이 넓다(①′는 14%p). 개발사는 모집단 넷을 따로 보는데 공개 데이터로 잡히는 것은 둘이고, 그 결손이 ①의 성적을 얼마나 설명하는지는 재지 못했다([근거](docs/results/README.md#모집단-넷-중-둘만-본다)).

버프 299건을 두 집단으로 나눠 조정 뒤의 변화를 쟀다. 솔랭 승률은 양쪽이 거의 같게 오르지만(+0.73%p, +0.75%p) 프로 경기에서는 한쪽만 움직인다. 승률표만 보면 이 차이가 보이지 않는다.

![버프의 비대칭](docs/img/buff-asymmetry.svg)

### LLM과 RAG를 어디에 썼나

검색(RAG)을 검색부와 생성부로 나눠 따로 쟀다. 묶어 재면 어느 쪽이 값을 했는지 알 수 없다.

| | 무엇을 하나 | 결과 |
| --- | --- | --- |
| 검색부 | 사례 검색 · 노트 검색 · 수치 조회 | 노트 검색 MRR@10 **0.946** · Recall@10 **99.2%** |
| 생성부 | 검색 결과를 읽고 0~100점과 근거를 매긴다 | AUC 0.830 (다수결 0.850) |

- 점수를 내는 것은 사례 검색뿐이다. 노트 검색은 찾는 성적이 가장 좋지만 예측에는 안 들어간다. 이웃 다수결로도 피처로도 재 봤고 둘 다 기준선을 못 넘었다.
- 대화로 뽑은 규칙은 AUC 0.837로 로지스틱 회귀와 사실상 같다. 판단자가 답을 기억하는지도 검정했다. 지표를 빼고 이름과 패치만 주면 AUC 0.505로 찍기와 구별되지 않는다.
- 에이전트(`B8`)에 다수결과 같은 이웃 25종을 주고 판단만 맡겼는데 졌다(0.727 대 0.854, 95% 구간 −0.191 ~ −0.067). 그래서 예측은 통계 모델에 두고, 에이전트에는 베이스라인을 해설하는 일을 맡긴다([results](docs/results/README.md#같은-이웃으로-다시-쟀다--에이전트-b8-2026-09-18)).

### 틀린 것을 어떻게 잡아냈나

수치가 좋아지면 먼저 의심한다. 새 피처를 아홉 갈래 붙였더니 「누가 너프되나」가 묶음 22개 중 20개에서 올랐다. 아무 뜻 없는 난수 열을 같은 수만큼 넣어 보니 같은 크기로 올랐다(+0.006 ~ +0.029). 열을 더하기만 해도 오르는 것이었다.

| 적었던 것 | 왜 물렸나 |
| --- | --- |
| 「의도대로로 보면 너프가 낫다」 | 차이 +6.0%p의 구간이 [−0.9, +13.1]%p로 0을 품는다 |
| 「균형으로 보면 버프가 4배 낫다」 | 실수(+12.7%p)와 잡음(+2.8%p)의 비였다 |
| 「판단이 다수결을 못 이겼다」 | 두 arm의 입력이 달랐다. 판단자가 본 이웃은 중앙값 2종, 다수결은 25종 |

전향 평가에서는 굳힌 시각을 정답지 공개 시각과 견주니 여섯 벌 중 둘이 늦었고, 방향까지 맞은 다섯 중 넷이 그 둘에서 나왔다(`check-registration-order`). 앞선 네 벌만 보면 기준선 수준이다. 막혔던 것과 무엇이 그것을 잡아냈는지는 [`docs/lessons.md`](docs/lessons.md)에 있다.

### 만든 순서

| 단계 | 한 것 | 그때부터 할 수 있게 된 것 |
| --- | --- | --- |
| 1 | 주제를 바꾸고 쓸 수 있는 패치를 셌다([ADR 0002](docs/adr/0002-prediction-point-coverage-criterion.md)) | 기준선을 정한다 |
| 2 | 정답지를 만들었다 | 성적을 잰다 |
| 3 | 패널로 모았다 | 패치마다 같은 조건으로 겨룬다 |
| 4 | 통계 베이스라인과 시간순 분할을 먼저 그었다 | 넘었는지 판정한다 |
| 5 | 누출 검정, 부트스트랩 구간, 고정 묶음을 넣었다([ADR 0013](docs/adr/0013-frozen-evaluation-snapshots.md)) | 신호와 잡음을 가른다 |
| 6 | LLM 산출물을 텍스트로 두었다 | 키 없이 재현한다 |
| 7 | 검색부와 생성부를 갈랐다([ADR 0006](docs/adr/0006-rag-generation-and-contamination-control.md)) | 어느 쪽이 값을 했는지 따로 잰다 |
| 8 | 직접 집계로 앞으로 예측하고 뒤에 채점했다 | 되짚은 성적이 앞으로도 나오는지 본다 |
| 9 | 근거·경고·에이전트를 붙였다 | 순위 말고 판단 재료를 낸다 |

## 협업 규칙

- 작업은 최신 `main`에서 짧은 수명의 브랜치를 만들어 하고, `main`에 바로 커밋하지 않는다. 브랜치 접두사는 `feat/`, `fix/`, `refactor/`, `docs/`, `test/`, `chore/`, `data/`, `exp/`다.
- 커밋 메시지는 Conventional Commits(`<type>(<scope>): <summary>`)를 따른다.
- 되돌린 시도와 실패를 지우지 않는다. 기술 결정은 후보를 비교해 ADR로 남긴다.
- 자세한 규칙은 [`AGENTS.md`](AGENTS.md)에 있다. `CLAUDE.md`와 같은 문서다.

## 문서

| 문서 | 내용 |
| --- | --- |
| [`docs/site/`](docs/site/) | 배포 페이지와 정적 API(`api/v1/` — 패치별 후보, 챔피언 이력, 조정 효과) |
| [`docs/results/`](docs/results/README.md) | 측정 결과 전량. 실패한 시도와 물린 주장이 같이 있다 |
| [`docs/lessons.md`](docs/lessons.md) | 막혔던 것들. 조용히 틀리고 있던 결함 넷을 무엇이 잡아냈는가 |
| [`docs/investigations.md`](docs/investigations.md) | 미뤄 뒀다가 닫은 것들 |
| [`docs/spec/`](docs/spec/data-sources.md) | 데이터를 어디서 어떤 형식으로 받는가 |
| [`docs/agent.md`](docs/agent.md) | 에이전트(`B8`). 화면, 해설, 코드 대조, 평가 |
| [`docs/output-comparison.md`](docs/output-comparison.md) | 에이전트 출력 비교 |
| [`docs/extension.md`](docs/extension.md) | 확장 작업 규칙. 공개 범위, 계산은 한 곳, 단계별 완료 기준 |
| [`docs/followups.md`](docs/followups.md) | 확인할 것 |
| [`docs/adr/`](docs/adr/README.md) | 기술 결정 기록 19건 |
| [`docs/glossary.md`](docs/glossary.md) | 용어. 여기 있는 말만 쓴다 |
| [`AGENTS.md`](AGENTS.md) | 작업 규칙. 무엇을 만들고 무엇을 안 하는가 |

## 개발 타임라인

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/timeline-dark.png">
  <img src="docs/images/timeline.png" alt="개발 타임라인 gantt. 2026-08-24 첫 커밋부터 11-18까지 커밋 392건(작업 328, 머지 64)을 코드, 스크립트, 테스트, 정답지·규칙, 배포 페이지·그림, 문서, 설정·CI, 머지 레인에 놓았다. 08-31 배포 페이지, 09-18 직접 집계·에이전트" width="100%">
</picture>

- main 브랜치의 git 기록으로 그렸다(2026-11-18 21:20, 커밋 `3ad84566` 기준). 커밋은 392건(작업 328, 머지 64)이고 모두 박상명이 했다.
- 레인은 작업 커밋이 바꾼 파일의 폴더로 나눴다. 한 커밋이 여러 레인에 걸치면 레인마다 센다. 머지 커밋은 따로 한 레인에 놓았다.
- 막대는 그 레인의 첫 커밋부터 마지막 커밋까지이고, 눈금 하나가 커밋 한 건이다.
- 이정표의 08-31은 배포 페이지(`docs/site/index.html`)가, 09-18은 직접 집계 ADR([0010](docs/adr/0010-riot-api-direct-aggregation.md))과 에이전트 코드(`src/lol_balance/agent/`)가 처음 들어온 날이다.

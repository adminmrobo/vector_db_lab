**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 벡터 DB 연구실 — 표에 담기지 않는 말을 저장하는 법 (vector_db_lab)

> 영화 별점은 표에 넣으면 되는데, 리뷰와 SNS 글의 "뜻"은 어디에 어떻게 저장해야 찾을 수 있을까?

조수 하루가 처음으로 인턴 교육을 맡았습니다. 하루는 긴장한 채 인턴 시아·모아에게 질문을 던지며 수업을 이끌고, 막히면 초파리 연구원과 주판봇이 실험으로 돕고, 단계마다 박사가 정리합니다. 방청석의 X1~X3는 떨리는 하루를 걱정하며 지켜봅니다.
관계형 DB(표·SQL)의 한계와 자연어 데이터의 특징에서 출발해, 임베딩 → 벡터 DB 색인 → LLM과 RAG → 현장 사례까지 다섯 장, 특강 두 장(어텐션·트랜스포머 3D, 코사인 실전·지식 그래프·온톨로지), 실전 연습장으로 갑니다. 모든 장에 직접 움직이는 실험 도구(동적 대시보드, 6·7장은 3D 포함)가 4~5개씩 있습니다.

- 사이트: https://adminmrobo.github.io/vector_db_lab/
- 저장소: https://github.com/adminmrobo/vector_db_lab
- 연결 강좌: [데이터베이스 설계](https://adminmrobo.github.io/data_base_design/) · [인공지능과 자연어 데이터 분석](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 분야: 인공지능 (자연어 처리 · 임베딩 · 벡터 검색 · LLM · RAG)

글 · 안상선 (www.ahnboat.xyz) · (주)M-Robo 대표

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 목차

| 장 | 파일 | 단계와 실험 도구 | 대결 |
|---|---|---|---|
| 목차 | `index.html` | 3줄 안내 · 식구와 이야기 · 인포그래픽 그림 아홉 개 대응표 · 미리 보기(글자 vs 뜻) · 대결 전적 · 데이터 | — |
| 1 표에 담기지 않는 말 | `01_why_not_table.html` | 1-1 SQL 실습실 · 1-2 LIKE 검색기 · 1-3 SNS 태그 규칙 설계기 · 1-4 자연어 특징 카드 9장 | LIKE 하나 vs 동의어 사전 → F 초파리 승 |
| 2 말을 좌표로 | `02_embedding.html` | 2-1 낱말 세기 vs 뜻 좌표 · 2-2 임베딩 해부실 + 낱말 지도 · 2-3 화살표 두 개(세 가지 자) · 2-4 의미 검색기 | 코사인 vs 길이 그대로 내적 → F 초파리 승 |
| 3 벡터 창고 | `03_vector_store.html` | 3-1 레코드·용량 계산기 · 3-2 서랍 색인(IVF) · 3-3 길 찾기 그래프(HNSW) · 3-4 메타데이터 필터 · 3-5 어디에 저장할까 | 전수 비교 vs IVF → R 주판봇 승 |
| 4 찾아서 답하는 AI | `04_llm_rag.html` | 4-1 아주 작은 언어 모델·LLM 혼자 답하기 · 4-2 RAG 시뮬레이터 · 4-3 조각 크기 실험실 · 4-4 하이브리드 검색 · 4-5 오래된 문서 점검표 | 벡터만 vs 뜻+글자 섞기 → F 초파리 승 |
| 5 현장 사례 | `05_cases.html` | 5-1 영화 추천기 · 5-2 SNS 상황실(광고·새 이야기) · 5-3 챗봇 기억 창고 · 5-4 도입 판단 도우미 | 글자 겹침 vs 좌표 → R 주판봇 승 |
| 6 LLM은 찾은 자료를 어떻게 읽나 (특강) | `06_attention_3d.html` | 6-1 3D 창고 지도·프롬프트 줄 · 6-2 토큰·위치 나선 3D · 6-3 어텐션 3D(Q·K·V, Q 변환) · 6-4 트랜스포머 3층 탑(머리 셋, 인과 마스크) · 6-5 다음 말 고르기 | 근거 2개 vs 5개 → F 초파리 승 |
| 7 좌표와 관계 (특강) | `07_graph_ontology.html` | 7-1 코사인 점수 분포·문턱 · 7-2 지식 그래프 3D · 7-3 GraphRAG · 7-4 온톨로지로 범위 정하기·규칙 검사 · 7-5 질문별 도구 고르기 | 벡터만 vs GraphRAG → R 주판봇 승 |
| 마지막 장 · 실전 연습장 | `practice/index.html` | 랩플릭스 운영실: 리뷰 검색 창구 · 고객센터 RAG 창구 · SNS 상황실 · 창고 관리실 (미션 12개) | — |

## 핵심 숫자 (code/analysis.js 재현)

| 무엇 | 값 |
|---|---|
| LIKE '%재밌%'로 "재밌다는 리뷰" 찾기 | 17개 찾음, 정밀도 82.4%, 재현율 11.6% (정답 121개) |
| 여덟 가지 뜻 검색 F1 평균: LIKE 하나 / 동의어 사전 / 좌표 검색 / 길이 그대로 내적 | 0.442 / 0.831 / 0.842 / 0.719 |
| 점 5,000개, 서랍 색인 nprobe 1·4 | 재현율 79.8%·99.8%, 비교 138·406번 (전수 5,000번) |
| 그래프 색인 ef 10·40 | 재현율 97.2%·99.7%, 비교 111·204번 |
| RAG 정답률 (k 3, α 0.5): 조각 80·150·250자 | 81% · 94% · 94% |
| RAG k 1 맞힌 질문: 벡터만 / 섞기(α 0.3) | 10 / 13 (질문 16개) |
| 24차원 리뷰 좌표 483개, 서랍 16개 nprobe 1·4·8 (고차원 확인) | 재현율 62.9%·85.0%·92.5% |
| 정답 조각에 머문 어텐션 (근거 1·2·5개, 교육용) | 85.7% · 55.7% · 49.5% |
| 여러 걸음 질문 6개: 벡터만(조각 2개) / GraphRAG(2걸음) | 5 / 6 |
| 둘째 주 광고 걸러내기 F1: 글자 겹침 / 좌표 | 0.818 / 0.963 (문턱은 첫 주로 맞춤) |

## 데이터와 숫자 표시 원칙

- **모든 데이터는 가상입니다.** 영화 8편, 리뷰 483개, SNS 글 139개, 가상 OTT 「랩플릭스」 안내 문서 12개와 질문 16개를 `code/make_data.py`가 만듭니다. 리뷰마다 "무엇을 좋다·나쁘다고 했나" 이름표가 있어 검색을 채점합니다.
- **교육용 임베딩:** 사람이 뜻을 정한 289개 낱말, 24차원(차원마다 "재미", "감동" 같은 이름) — `code/lexicon.py`. 실제 임베딩 모델(384~1,536차원, 이름 없음)의 원리를 눈으로 보이게 만든 설명용입니다. 부정어("안", "~지 않")는 바로 옆 낱말의 "좋고 나쁨"을 뒤집습니다. 이 사전은 이 연구실 데이터의 말투를 알고 만든 것이라, 좌표 검색 점수는 실제 모델이 처음 보는 데이터를 찾을 때보다 후할 수 있습니다(설명용 비교).
- 페이지 안 모든 실험은 `build/vlab.js`로 브라우저에서 직접 계산하고, 같은 계산을 `code/analysis.js`가 `data/results.json`에 남깁니다(본문 숫자의 원본).
- 4·5장에서 **LLM이 문장을 쓰는 부분은 미리 적어 둔 답으로 흉내** 냅니다. 찾기·점수·정답 판정은 실제 계산입니다.
- 6장의 **어텐션은 교육용 좌표로 흉내 낸 설명용**입니다(Q = K = V, Q 변환·세 머리 규칙·다음 말의 사전 확률은 사람이 정한 가정). 벡터 DB 검색(모델 밖)과 어텐션(모델 안)은 다른 곳에서 일어난다는 점을 짚습니다.
- 7장의 지식 그래프(점 45개·사실 37개)와 온톨로지(클래스 37개)는 랩플릭스 안내 문서에서 사람이 뽑은 설명용입니다(`code/make_graph.py`).
- 3장의 점 5,000개는 설명용 2차원 점 구름이고, 그래프 색인은 HNSW를 두 층으로 줄인 설명용 구현입니다.
- 숫자는 교육용 예시이며 실제 서비스 운영·투자 권고가 아닙니다.

## 폴더

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 다시 만들기

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 저작권

캐릭터(박사·조수 하루·초파리 연구원·주판봇·인턴 시아·인턴 모아·X1~X3)의 이름·설정·그림 저작권은 안상선에게 있으며 허락 없이 쓸 수 없습니다. 영화·리뷰·SNS 글·랩플릭스 문서는 이 연구실이 만든 가상 데이터입니다. 페이지 본문과 코드의 라이선스는 저자가 정합니다.

---

<a id="en"></a>

# Vector DB Lab — how to store words a table can't hold (vector_db_lab)

> Movie ratings fit in a table, but how and where do you store the "meaning" of reviews and SNS posts so you can search for them?

Assistant Haru leads an intern training session for the first time. Haru guides the class by posing questions to interns Sia and Moa; when they get stuck, the Fruit Fly Researcher and AbaBot help with experiments, and the Doctor summarizes at each step. From the gallery, X1–X3 watch, worried about the nervous Haru.
Starting from the limits of relational DBs (tables and SQL) and the nature of natural-language data, the course moves through embeddings → vector DB indexes → LLM and RAG → field cases in five chapters, two special chapters (attention and Transformer in 3D; cosine in practice, knowledge graphs, ontologies), and a practice arena. Every chapter has 4–5 interactive experiment tools (dynamic dashboards; Chapters 6–7 include 3D).

- Site: https://adminmrobo.github.io/vector_db_lab/index.en.html
- Repository: https://github.com/adminmrobo/vector_db_lab
- Related courses: [Database Design](https://adminmrobo.github.io/data_base_design/) · [AI and Natural-Language Data Analysis](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Field: Artificial intelligence (natural language processing · embeddings · vector search · LLM · RAG)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Add `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Stages and experiment tools | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · cast and story · correspondence table for nine infographic images · preview (letters vs. meaning) · showdown record · data | — |
| 1 Words a table can't hold | `01_why_not_table.html` | 1-1 SQL lab · 1-2 LIKE search tool · 1-3 SNS tag rule design tool · 1-4 nine natural-language feature cards | LIKE only vs. synonym dictionary → F Fruit Fly wins |
| 2 Words as coordinates | `02_embedding.html` | 2-1 Counting words vs. meaning coordinates · 2-2 embedding dissection lab + word map · 2-3 two arrows (three axes) · 2-4 semantic search tool | Cosine vs. raw-length dot product → F Fruit Fly wins |
| 3 The vector storage room | `03_vector_store.html` | 3-1 record and capacity calculator · 3-2 bucket index (IVF) · 3-3 route-finding graph (HNSW) · 3-4 metadata filter · 3-5 where should it be stored? | Full comparison vs. IVF → R AbaBot wins |
| 4 AI that searches and then answers | `04_llm_rag.html` | 4-1 tiny language model · LLM answering alone · 4-2 RAG simulator · 4-3 chunk-size lab · 4-4 hybrid search · 4-5 outdated-document checklist | Vectors only vs. meaning + text mixed → F Fruit Fly wins |
| 5 Field cases | `05_cases.html` | 5-1 movie recommender · 5-2 SNS war room (ads and new stories) · 5-3 chatbot memory storage room · 5-4 adoption judgment helper | Text overlap vs. coordinates → R AbaBot wins |
| 6 How an LLM reads what it finds (special) | `06_attention_3d.html` | 6-1 3D storage map and prompt lines · 6-2 token and position spiral in 3D · 6-3 attention in 3D (Q·K·V, Q transform) · 6-4 three-floor Transformer tower (three heads, causal mask) · 6-5 choosing the next word | 2 evidence pieces vs. 5 → F Fruit Fly wins |
| 7 Coordinates and relations (special) | `07_graph_ontology.html` | 7-1 cosine score distribution and thresholds · 7-2 knowledge graph in 3D · 7-3 GraphRAG · 7-4 scoping and rule checks with an ontology · 7-5 choosing a tool per question | Vectors only vs. GraphRAG → R AbaBot wins |
| Final chapter · Practice arena | `practice/index.html` | LapFlix operations room: review search desk · customer-support RAG desk · SNS war room · storage room (12 missions) | — |

## Key numbers (reproduced by code/analysis.js)

| What | Value |
|---|---|
| Finding "reviews that say it's fun" with LIKE '%fun%' | 17 found, precision 82.4%, recall 11.6% (121 correct) |
| Average F1 across eight meaning-based searches: LIKE only / synonym dictionary / coordinate search / raw-length dot product | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000 dots, drawer index nprobe 1 and 4 | Recall 79.8% and 99.8%, 138 and 406 comparisons (5,000 for a full scan) |
| Graph index ef 10·40 | Recall 97.2%·99.7%, comparisons 111·204 |
| RAG correct rate (k 3, α 0.5): chunks 80·150·250 characters | 81% · 94% · 94% |
| RAG questions correct at k 1: vectors only / mixed (α 0.3) | 10 / 13 (16 questions) |
| 483 24-dimensional review coordinates, 16 buckets nprobe 1·4·8 (high-dimension check) | Recall 62.9%·85.0%·92.5% |
| Attention that stayed on the correct chunk (1, 2, 5 evidence pieces, teaching example) | 85.7% · 55.7% · 49.5% |
| 6 multi-step questions: vectors only (2 chunks) / GraphRAG (2 steps) | 5 / 6 |
| Second-week ad-filter F1: text overlap / coordinates | 0.818 / 0.963 (threshold set using the first week) |

## Data and number-display principles

- **All data is fictional.** 8 movies, 483 reviews, 139 SNS posts, 12 documents of FAQ for the fictional OTT service "LapFlix," and 16 questions are generated by `code/make_data.py`. Each review has a label tag saying what it praised or criticized, which is how searches are graded.
- **Teaching embedding:** 289 words with meanings assigned by people, 24 dimensions (each named, such as "fun" or "moving") — `code/lexicon.py`. This is an explanatory model that makes the principle of real embedding models (384–1,536 dimensions, unnamed) visible. Negation ("not", "isn't") flips the good/bad sense of the adjacent word. Because this dictionary was built knowing the tone of this lab's data, coordinate-search scores may be more generous than a real model's on data it has never seen (for comparison purposes only).
- Every experiment on the page is computed directly in the browser by `build/vlab.js`, and the same computation is saved to `data/results.json` by `code/analysis.js` (the source of the numbers in the text).
- In Chapters 4 and 5, **the part where the LLM writes sentences is imitated with pre-written answers.** Searching, scoring, and judging correct answers are real calculations.
- The **attention in Chapter 6 is an explanatory imitation using teaching coordinates** (Q = K = V, the Q transform, the three-head rule, and the prior probability of the next word are assumptions set by hand). It points out that vector DB search (outside the model) and attention (inside the model) happen in different places.
- The knowledge graph (45 points, 37 facts) and ontology (37 classes) in Chapter 7 are explanatory examples drawn by hand from the LapFlix FAQ documents (`code/make_graph.py`).
- The 5,000 dots in chapter 3 are a 2D point cloud for illustration, and the graph index is a simplified illustrative implementation of HNSW with two layers.
- The numbers are teaching examples, not operating or investment advice for any real service.

## Folder

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Regenerate

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, X1–X3) are copyrighted by Ahn Sangsun and may not be used without permission. The movies, reviews, SNS posts, and LapFlix documents are fictional data created by this lab. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 矢量数据库实验室 — 保存表格装不下的话语的方法 (vector_db_lab)

> 电影评分放进表格就行，但评论和 SNS 帖子的「意思」该存在哪里、怎样存才能找到？

助手夏鲁第一次负责实习生教学。夏鲁一边带着紧张的心情向实习生西娅、茉雅提问，一边主导课程；卡住的时候，果蝇研究员和算盘宝会用实验来帮忙；每个阶段博士都会进行总结。旁听席上的 X1~X3 担心着紧张的夏鲁，静静地看着。
从关系型数据库（表格·SQL）的局限和自然语言数据的特点出发，经过嵌入 → 向量数据库索引 → LLM 与 RAG → 现场案例共五章，加上特别讲座两章（注意力·Transformer 3D、余弦实战·知识图谱·本体），再到实战练习场。每一章都有 4~5 个可直接操作的实验工具（动态仪表盘，第 6、7 章含 3D）。

- 网站：https://adminmrobo.github.io/vector_db_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/vector_db_lab
- 相关课程：[数据库设计](https://adminmrobo.github.io/data_base_design/) · [人工智能与自然语言数据分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 领域：人工智能（自然语言处理 · 嵌入 · 向量搜索 · LLM · RAG）

作者 · 安尚善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会切换到该语言版本。若是直接通过译本网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 阶段与实验工具 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三行说明 · 角色与故事 · 信息图 9 幅图对照表 · 预览（文字 vs 意思） · 对决战绩 · 数据 | — |
| 1 表格装不下的话 | `01_why_not_table.html` | 1-1 SQL 实验室 · 1-2 LIKE 搜索器 · 1-3 SNS 标签规则设计器 · 1-4 自然语言特征卡 9 张 | 单纯 LIKE vs 同义词词典 → F 果蝇胜 |
| 2 把话语变成坐标 | `02_embedding.html` | 2-1 数词频 vs 意思坐标 · 2-2 嵌入解剖实验室 + 词地图 · 2-3 两根箭头（三种轴） · 2-4 语义搜索器 | 余弦 vs 保留长度的内积 → F 果蝇胜 |
| 3 向量仓库 | `03_vector_store.html` | 3-1 记录·容量计算器 · 3-2 抽屉索引（IVF） · 3-3 找路图（HNSW） · 3-4 元数据过滤 · 3-5 存在哪里？ | 全量比较 vs IVF → R 算盘宝胜 |
| 4 找来资料再回答的 AI | `04_llm_rag.html` | 4-1 小型语言模型·LLM 独自回答 · 4-2 RAG 模拟器 · 4-3 切片大小实验室 · 4-4 混合搜索 · 4-5 过时文档检查表 | 仅向量 vs 意思+字词混合 → F 果蝇胜 |
| 5 现场案例 | `05_cases.html` | 5-1 电影推荐器 · 5-2 SNS 监控室（广告·新话题） · 5-3 聊天机器人记忆仓库 · 5-4 引入判断助手 | 字词重叠 vs 坐标 → R 算盘宝胜 |
| 6 LLM 如何读取找到的资料（特别讲座） | `06_attention_3d.html` | 6-1 3D 仓库地图·提示行 · 6-2 词元·位置螺旋 3D · 6-3 注意力 3D（Q·K·V，Q 变换） · 6-4 Transformer 三层塔（三个头，因果掩码） · 6-5 选择下一个词 | 2 个依据 vs 5 个依据 → F 果蝇胜 |
| 7 坐标与关系（特别讲座） | `07_graph_ontology.html` | 7-1 余弦得分分布·阈值 · 7-2 知识图谱 3D · 7-3 GraphRAG · 7-4 用本体划定范围·规则检查 · 7-5 按问题选工具 | 仅向量 vs GraphRAG → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | Wrapflix 运营室：评论搜索窗口 · 客服 RAG 窗口 · SNS 监控室 · 仓库管理室（共 12 个任务） | — |

## 核心数字（由 code/analysis.js 复现）

| 内容 | 数值 |
|---|---|
| 用 LIKE '%好看%' 寻找「好看的评论」 | 找到 17 个，精确率 82.4%，召回率 11.6%（正确答案共 121 个） |
| 八种意思搜索的 F1 平均：单纯 LIKE / 同义词词典 / 坐标搜索 / 保留长度的内积 | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000个点，抽屉索引 nprobe 1·4 | 召回率 79.8%·99.8%，比较 138·406 次（全量 5,000 次） |
| 图索引 ef 10·40 | 召回率 97.2%·99.7%，比较 111·204 次 |
| RAG 正确率（k 3，α 0.5）：切片 80·150·250 字 | 81% · 94% · 94% |
| RAG k 1 答对的问题：仅向量 / 混合（α 0.3） | 10 / 13（共 16 个问题） |
| 24 维评论坐标 483 个，16 个抽屉 nprobe 1·4·8（高维确认） | 召回率 62.9%·85.0%·92.5% |
| 停留在正确切片上的注意力（1·2·5 个依据，教学用） | 85.7% · 55.7% · 49.5% |
| 6 个多步问题：仅向量（2 个切片） / GraphRAG（2 步） | 5 / 6 |
| 第二周广告过滤 F1：字词重叠 / 坐标 | 0.818 / 0.963（阈值按第一周校准） |

## 数据与数字的标注原则

- **所有数据均为虚构。** 8 部电影、483 条评论、139 条 SNS 帖子、虚构 OTT「Wrapflix」的 12 份说明文档和 16 个问题都由 `code/make_data.py` 生成。每条评论都带有「说了什么是好的/坏的」标签，用来为搜索打分。
- **教学用嵌入：** 人工定义了意思的289个词，24维（每一维都有“乐趣”“感动”等名字）—— `code/lexicon.py`。是为了让真实嵌入模型（384~1,536维，无名字）的原理可视化而做的说明用版本。“不”（“不”“没”）会反转相邻词的“好坏”。由于此词典是根据本实验室数据的用语制作的，坐标搜索得分可能比真实模型面对未见数据时偏高（仅作说明性比较）。
- 页面中的所有实验都通过 `build/vlab.js` 在浏览器中直接计算，同样的计算由 `code/analysis.js` 写入 `data/results.json`（正文数字的原始来源）。
- 在第 4、5 章中，**LLM 写句子的部分是以预先写好的答案模拟的**。检索、打分和正确判定是真实计算。
- 第 6 章的**注意力是用教学坐标模拟的说明用内容**（Q = K = V、Q 变换、三个头的规则以及下一个词的先验概率都是人为假设）。强调向量数据库搜索（模型之外）与注意力（模型之内）发生在不同的地方。
- 第 7 章的知识图谱（45 个点、37 条事实）和本体（37 个类）是从 Wrapflix 说明文档中人工提取的说明用内容（`code/make_graph.py`）。
- 第3章中的5,000个点是用于说明的二维点云，图索引是将 HNSW 简化为两层的说明用实现。
- 数字是教学示例，不构成实际服务运营或投资建议。

## 文件夹

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 版权

角色（博士、助手夏鲁、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安尚善所有，未经许可不得使用。电影、评论、SNS 帖子和 Wrapflix 文档是本实验室制作的虚构数据。页面正文和代码的许可条款由作者决定。

---

<a id="ja"></a>

# ベクトルDB研究室 — 表に収まらない言葉を保存する方法 (vector_db_lab)

> 映画の評価は表に入れればいいけど、レビューやSNSの投稿の「意味」はどこにどう保存すれば探せるだろう？

助手のハルが初めてインターン教育を任されました。ハルは緊張しながらインターンのシアとモアに質問を投げかけ、授業を進めます。詰まるとショウジョウバエ研究員とアバボットが実験で助け、各段階で博士がまとめます。観客席のX1〜X3は震えるハルを心配しながら見守っています。
リレーショナルDB（表・SQL）の限界と自然言語データの特徴から出発し、埋め込み → ベクトルDBの索引 → LLMとRAG → 現場の事例まで5つの章、特別講義2つ（アテンション・トランスフォーマーの3D、コサインの実戦・知識グラフ・オントロジー）、そして実戦演習場へ進みます。どの章にも自分で動かせる実験ツール（動的ダッシュボード、6・7章では3Dを含む）が4〜5個ずつあります。

- サイト：https://adminmrobo.github.io/vector_db_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/vector_db_lab
- 関連講座：[データベース設計](https://adminmrobo.github.io/data_base_design/) · [人工知能と自然言語データ分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 分野：人工知能（自然言語処理 · 埋め込み · ベクトル検索 · LLM · RAG）

著 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階と実験ツール | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行のご案内 · 登場人物と物語 · イラスト9点の対応表 · 先取り（文字 vs 意味） · 対決の戦績 · データ | — |
| 1 表に収まらない言葉 | `01_why_not_table.html` | 1-1 SQL実習室 · 1-2 LIKE検索機 · 1-3 SNSタグのルール設計機 · 1-4 自然言語の特徴カード9枚 | LIKE ひとつ vs 同義語辞書 → F ショウジョウバエの勝ち |
| 2 言葉を座標にする | `02_embedding.html` | 2-1 単語を数える vs 意味の座標 · 2-2 埋め込み解剖室＋単語の地図 · 2-3 矢印2本（3つの軸） · 2-4 意味検索機 | コサイン vs 長さのままの内積 → F ショウジョウバエの勝ち |
| 3 ベクトルの倉庫 | `03_vector_store.html` | 3-1 レコード・容量計算機 · 3-2 引き出し索引（IVF） · 3-3 道しるべグラフ（HNSW） · 3-4 メタデータフィルタ · 3-5 どこに保存するか | 全数比較 vs IVF → R アバボットの勝ち |
| 4 探して答えるAI | `04_llm_rag.html` | 4-1 小さな言語モデル・LLM一人で答える · 4-2 RAGシミュレーター · 4-3 かけらのサイズ実験室 · 4-4 ハイブリッド検索 · 4-5 古い文書のチェックリスト | ベクトルだけ vs 意味＋文字の混合 → F ショウジョウバエの勝ち |
| 5 現場の事例 | `05_cases.html` | 5-1 映画おすすめ機 · 5-2 SNS対策室（広告・新しい話題） · 5-3 チャットボットの記憶倉庫 · 5-4 導入判断ヘルパー | 文字の重なり vs 座標 → R アバボットの勝ち |
| 6 LLMは見つけた資料をどう読むか（特別講義） | `06_attention_3d.html` | 6-1 3D倉庫の地図・プロンプトの行 · 6-2 トークンと位置のらせん3D · 6-3 アテンション3D（Q・K・V、Q変換） · 6-4 トランスフォーマー3層の塔（頭3つ、因果マスク） · 6-5 次の言葉を選ぶ | 根拠2つ vs 5つ → F ショウジョウバエの勝ち |
| 7 座標と関係（特別講義） | `07_graph_ontology.html` | 7-1 コサインのスコア分布・基準 · 7-2 知識グラフ3D · 7-3 GraphRAG · 7-4 オントロジーで範囲を決める・ルールチェック · 7-5 質問ごとのツール選び | ベクトルだけ vs GraphRAG → R アバボットの勝ち |
| 最後の章 · 実戦演習場 | `practice/index.html` | ラップフリックス運営室：レビュー検索窓口 · カスタマーセンターRAG窓口 · SNS対策室 · 倉庫管理室（ミッション12個） | — |

## 核心の数字（code/analysis.js で再現）

| 何を | 値 |
|---|---|
| LIKE '%面白%' で「面白いというレビュー」を探す | 17件見つけ、適合率82.4%、再現率11.6%（正解121件） |
| 8通りの意味検索のF1平均：LIKE ひとつ / 同義語辞書 / 座標検索 / 長さのままの内積 | 0.442 / 0.831 / 0.842 / 0.719 |
| 点5,000件、引き出し索引 nprobe 1・4 | 再現率79.8%・99.8%、比較138・406回（全数は5,000回） |
| グラフ索引 ef 10・40 | 再現率97.2%・99.7%、比較111・204回 |
| RAGの正解率（k 3、α 0.5）：かけら 80・150・250字 | 81% · 94% · 94% |
| RAG k 1で正解した質問：ベクトルだけ / 混合（α 0.3） | 10 / 13（質問16件） |
| 24次元のレビュー座標483件、引き出し16個 nprobe 1・4・8（高次元の確認） | 再現率 62.9%・85.0%・92.5% |
| 正解のかけらに留まったアテンション（根拠1・2・5個、教育用） | 85.7% · 55.7% · 49.5% |
| 複数ステップの質問6件：ベクトルだけ（かけら2個）/ GraphRAG（2ステップ） | 5 / 6 |
| 2週目の広告除外のF1：文字の重なり / 座標 | 0.818 / 0.963（基準は最初の週に合わせた） |

## データと数字の表示の原則

- **すべてのデータは架空です。** 映画8本、レビュー483件、SNS投稿139件、架空のOTT「ラップフリックス」の案内文書12件と質問16件を `code/make_data.py` が作ります。レビューごとに「何を良い・悪いと言ったか」のラベルがあり、検索を採点します。
- **教育用埋め込み:** 人が意味を決めた289個の単語、24次元(各次元に「面白さ」「感動」などの名前) — `code/lexicon.py`。実際の埋め込みモデル(384〜1,536次元、名前なし)の原理を目で見えるようにした説明用です。否定語(「ない」「〜ず」)は、すぐ隣の単語の「良し悪し」をひっくり返します。この辞書はこの研究室のデータの言い回しを知ったうえで作ったので、座標検索のスコアは、実際のモデルが初めて見るデータを探すときより甘くなることがあります(説明用の比較)。
- ページ内のすべての実験は `build/vlab.js` でブラウザ上で直接計算し、同じ計算を `code/analysis.js` が `data/results.json` に残します（本文の数字の原本）。
- 4・5章で**LLMが文章を書く部分は、あらかじめ書いておいた答えでまねています**。探すこと・スコアリング・正解判定は実際の計算です。
- 6章の**アテンションは教育用の座標でまねた説明用**です（Q = K = V、Q変換・3つのヘッドの規則・次の言葉の事前確率は人が決めた仮定）。ベクトルDBの検索（モデルの外）とアテンション（モデルの中）は別の場所で起こることを示しています。
- 7章の知識グラフ（点45個・事実37個）とオントロジー（クラス37個）は、ラップフリックスの案内文書から人が抜き出した説明用です（`code/make_graph.py`）。
- 3章の点5,000個は説明用の2次元の点の雲で、グラフ索引はHNSWを2層に減らした説明用の実装です。
- 数字は教育用の例であり、実際のサービス運用や投資の助言ではありません。

## フォルダ

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 著作権

キャラクター(博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3)の名前・設定・イラストの著作権はAhn Sangsunにあり、無断で使うことはできません。映画・レビュー・SNSの投稿・ラップフリックスの文書は、この研究室が作った架空のデータです。ページ本文とコードのライセンスは著者が定めます。

---

<a id="uz"></a>

# Vektor MB laboratoriyasi — jadvalga sig'maydigan so'zni qanday saqlash (vector_db_lab)

> Film yulduzlarini jadvalga yozish oson, lekin sharh va SNS postlarining «ma'nosi»ni qayerda va qanday saqlab, topish mumkin?

Yordamchi Haru birinchi marta stajyorlarni o'qitishni o'z zimmasiga oldi. Haru hayajonda Sia va Moa stajyorlariga savol berib darsni olib boradi, qiynalganda Tadqiqotchi pashsha va AbaBot tajriba bilan yordam beradi, har bosqichda Doktor xulosa chiqaradi. Tomoshabinlar X1–X3 hayajonlangan Harudan xavotirda kuzatadilar.
Relyatsion DB (jadval, SQL) cheklovlaridan va tabiiy til ma'lumotlarining xususiyatlaridan boshlab: embedding → vektor MB indeksi → LLM va RAG → real holatlar, so'ng ikki maxsus bob (diqqat va transformer 3D; kosinus amaliyoti, bilim grafi va ontologiya) va amaliy mashqqa o'tiladi. Har bobda o'zingiz boshqaradigan 4–5 ta tajriba vositasi bor (dinamik panel; 6 va 7-boblarda 3D ham).

- Sayt: https://adminmrobo.github.io/vector_db_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/vector_db_lab
- Bog'liq kurslar: [Ma'lumotlar bazasini loyihalash](https://adminmrobo.github.io/data_base_design/) · [Sun'iy intellekt va tabiiy til ma'lumotlarini tahlil qilish](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Soha: sun'iy intellekt (tabiiy tilni qayta ishlash · embedding · vektor qidiruvi · LLM · RAG)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda o'qiladi.

- Tanlash: sahifa tepasidagi menyudagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqichlar va tajriba vositalari | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qatorli yo'riqnoma · qahramonlar va hikoya · infografika rasmlarining to'qqiz talik moslik jadvali · oldindan ko'rish (matn va ma'no) · bellashuv natijalari · ma'lumotlar | — |
| 1 Jadvalga sig'maydigan so'z | `01_why_not_table.html` | 1-1 SQL mashq xonasi · 1-2 LIKE qidiruvchi · 1-3 SNS teg qoidasi loyihalovchisi · 1-4 tabiiy til xususiyatlari kartasi (9 ta) | Faqat LIKE va lug'at → F Tadqiqotchi pashsha g'olib |
| 2 So'zni koordinataga | `02_embedding.html` | 2-1 so'zlarni sanash va ma'no koordinatasi · 2-2 embedding tahlil xonasi + so'z xaritasi · 2-3 ikki strelka (uch o'lcham) · 2-4 ma'noli qidiruvchi | Kosinus va uzunlikni saqlovchi ichki ko'paytma → F Tadqiqotchi pashsha g'olib |
| 3 Vektor ombori | `03_vector_store.html` | 3-1 yozuv va hajm hisoblagichi · 3-2 javon indeksi (IVF) · 3-3 yo'l topish grafi (HNSW) · 3-4 metama'lumot filtri · 3-5 qayerda saqlash | To'liq taqqoslash va IVF → R AbaBot g'olib |
| 4 Topib javob beradigan AI | `04_llm_rag.html` | 4-1 kichik til modeli · LLM yakka javob beradi · 4-2 RAG simulyatori · 4-3 bo'lak o'lchami tajribasi · 4-4 gibrid qidiruv · 4-5 eski hujjatlar tekshiruvi | Faqat vektor va ma'no+belgini aralashtirish → F Tadqiqotchi pashsha g'olib |
| 5 Real holatlar | `05_cases.html` | 5-1 film tavsiyachi · 5-2 SNS holat xonasi (reklama, yangi hikoya) · 5-3 chatbot xotira ombori · 5-4 joriy etish baholovchisi | Belgi o'xshashligi va koordinata → R AbaBot g'olib |
| 6 LLM topilgan ma'lumotni qanday o'qiydi (maxsus bob) | `06_attention_3d.html` | 6-1 3D ombor xaritasi va so'rov qatorlari · 6-2 token va pozitsiya spiral 3D · 6-3 diqqat 3D (Q·K·V, Q o'zgartirish) · 6-4 transformer 3 qavatli minora (uch bosh, sababiy maska) · 6-5 keyingi so'zni tanlash | 2 manba va 5 manba → F Tadqiqotchi pashsha g'olib |
| 7 Koordinatalar va munosabatlar (maxsus bob) | `07_graph_ontology.html` | 7-1 kosinus ball taqsimoti va chegara · 7-2 bilim grafi 3D · 7-3 GraphRAG · 7-4 ontologiya bilan doira va qoida tekshiruvi · 7-5 savolga qarab vosita tanlash | Faqat vektor va GraphRAG → R AbaBot g'olib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Lapflix boshqaruv xonasi: sharh qidiruv oynasi · mijozlar markazi RAG oynasi · SNS holat xonasi · ombor boshqaruv xonasi (12 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.js qayta hisoblaydi)

| Nima | Qiymat |
|---|---|
| LIKE '%qiziq%' bilan «qiziq deb yozilgan sharhlar» topish | 17 ta topildi, aniqlik 82,4%, eslab qolish 11,6% (to'g'ri 121 ta) |
| Sakkiz xil ma'no qidiruvi F1 o'rtachasi: faqat LIKE / lug'at / koordinata / uzunlikni saqlovchi ichki ko'paytma | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 nuqta, tortmalar indeksi nprobe 1·4 | qamrov 79.8%·99.8%, solishtirish 138·406 marta (to'liq 5 000 marta) |
| Graf indeksi ef 10 va 40 | Eslab qolish 97,2% va 99,7%, taqqoslash 111 va 204 |
| RAG to'g'ri javob (k 3, α 0,5): bo'lak 80, 150, 250 belgi | 81% · 94% · 94% |
| RAG k 1 to'g'ri savollar: faqat vektor / aralashtirish (α 0,3) | 10 / 13 (16 ta savol) |
| 24 o'lchovli 483 ta sharh koordinatasi, javon 16 ta, nprobe 1·4·8 (yuqori o'lchov tekshiruvi) | Eslab qolish 62,9%·85,0%·92,5% |
| To'g'ri bo'lakka qaragan diqqat (1, 2, 5 manba, o'quv uchun) | 85.7% · 55.7% · 49.5% |
| Ko'p qadamli 6 savol: faqat vektor (2 bo'lak) / GraphRAG (2 qadam) | 5 / 6 |
| Ikkinchi hafta reklama filtri F1: belgi o'xshashligi / koordinata | 0.818 / 0.963 (chegara birinchi hafta bo‘yicha sozlangan) |

## Ma'lumotlar va raqamlarni ko'rsatish tamoyili

- **Barcha ma'lumotlar virtual.** 8 ta film, 483 ta sharh, 139 ta SNS posti, virtual OTT «Lapflix» ko'rsatmalari 12 ta hujjat va 16 ta savol `code/make_data.py` yordamida yaratilgan. Har bir sharhda «nimani yaxshi/yomon dedi» belgisi bor, qidiruv shu bo'yicha baholanadi.
- **O'quv embeddinglari:** odam tomonidan ma'nosi belgilangan 289 ta so'z, 24 o'lchov (har bir o'lchovda "qiziqarli", "hissiy" kabi nom) — `code/lexicon.py`. Haqiqiy embedding modeli (384–1 536 o'lchov, nomsiz) mohiyatini ko'z bilan ko'rsatish uchun tushuntirish modeli. Inkor so'zlari ("emas", "-may") yonidagi so'zning "yaxshi-yomon" ma'nosini teskari qiladi. Bu lug'at laboratoriya ma'lumotlari uslubini hisobga olib tuzilgan, shuning uchun koordinata bo'yicha qidiruv ballari haqiqiy model yangi ma'lumotlarda qidirgandagidan yuqoriroq bo'lishi mumkin (tushuntirish uchun solishtirish).
- Sahifadagi barcha tajribalar `build/vlab.js` yordamida brauzerda hisoblanadi, xuddi shu hisob `code/analysis.js` tomonidan `data/results.json` ga yoziladi (matndagi raqamlarning asli).
- 4 va 5-boblarda **LLM matn yozadigan qismi oldindan yozilgan javoblar bilan taqlid qilinadi**. Topish, ball va to'g'ri javobni aniqlash esa haqiqiy hisob.
- 6-bobdagi **diqqat o'quv koordinatalari bilan taqlid qilingan tushuntirish**dir (Q = K = V, Q o'zgartirishi, uch bosh qoidasi va keyingi so'zning oldindan ehtimoli odamlar belgilagan taxmin). Vektor MB qidiruvi (model tashqarisida) va diqqat (model ichida) boshqa joyda ro'y berishi ta'kidlanadi.
- 7-bobdagi bilim grafi (45 nuqta, 37 fakt) va ontologiya (37 sinf) Lapflix ko'rsatma hujjatlaridan odamlar tomonidan ajratib olingan tushuntirish uchun (`code/make_graph.py`).
- 3-bobdagi 5 000 nuqta — tushuntirish uchun 2 o'lchovli nuqtalar bulutidir, grafik indeksi esa HNSW ning ikki qavatga soddalashtirilgan tushuntirish amalga oshirilishidir.
- Raqamlar o'quv misoli, haqiqiy xizmat boshqaruvi yoki investitsiya tavsiyasi emas.

## Papka

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Mualliflik huquqi

Qahramonlar (Doktor, yordamchi Haru, Tadqiqotchi pashsha, AbaBot, stajyor Sia, stajyor Moa, X1–X3) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Filmlar, sharhlar, SNS postlari va Lapflix hujjatlari shu laboratoriya yaratgan virtual ma'lumotlardir. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Лаборатория векторных БД — как хранить то, что не помещается в таблицу (vector_db_lab)

> Оценки фильмов легко поместить в таблицу, но где и как хранить «смысл» отзывов и постов в соцсетях, чтобы их можно было найти?

Ассистент Хару впервые проводит обучение стажёров. Хару, волнуясь, задаёт вопросы стажёрам Сие и Моа и ведёт занятие; если застревают, помогают Исследователь-дрозофила и АбаБот, а на каждом этапе Доктор подводит итог. X1–X3 в зрительном зале наблюдают и переживают за дрожащую Хару.
Начиная с ограничений реляционных БД (таблицы, SQL) и особенностей естественного языка, пять глав: эмбеддинги → индекс векторной БД → LLM и RAG → примеры из практики; два спецкурса (внимание и трансформер в 3D, косинусное сходство на практике, граф знаний и онтология); и практический полигон. В каждой главе 4–5 интерактивных инструментов (динамические панели, в главах 6 и 7 — 3D).

- Сайт: https://adminmrobo.github.io/vector_db_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/vector_db_lab
- Связанные курсы: [Проектирование баз данных](https://adminmrobo.github.io/data_base_design/) · [Искусственный интеллект и анализ естественных данных](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Область: искусственный интеллект (обработка естественного языка · эмбеддинги · векторный поиск · LLM · RAG)

Автор · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в меню в верхней части страницы или в баннере 🌐 в правом нижнем углу выберите язык. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | Этапы и инструменты | Поединок |
|---|---|---|---|
| Оглавление | `index.html` | Пояснение в 3 строках · персонажи и история · соответствие девяти инфографическим изображениям · предпросмотр (буквы против смысла) · счёт поединков · данные | — |
| 1 То, что не помещается в таблицу | `01_why_not_table.html` | 1-1 Практикум SQL · 1-2 Поиск LIKE · 1-3 Проектирование правил для тегов соцсетей · 1-4 Девять карточек признаков естественного языка | LIKE один против словаря синонимов → Ф Дрозофила побеждает |
| 2 Слова как координаты | `02_embedding.html` | 2-1 Подсчёт слов против координат смысла · 2-2 Разбор эмбеддингов + карта слов · 2-3 Две стрелки (три оси) · 2-4 Семантический поиск | Косинус против скалярного произведения без нормировки → Ф Дрозофила побеждает |
| 3 Векторный склад | `03_vector_store.html` | 3-1 Калькулятор записей и ёмкости · 3-2 Индекс-ящики (IVF) · 3-3 Граф поиска пути (HNSW) · 3-4 Фильтр по метаданным · 3-5 Где хранить | Полный перебор против IVF → Р АбаБот побеждает |
| 4 ИИ, который ищет и отвечает | `04_llm_rag.html` | 4-1 Маленькая языковая модель · LLM отвечает сам · 4-2 Симулятор RAG · 4-3 Лаборатория размера фрагментов · 4-4 Гибридный поиск · 4-5 Чек-лист устаревших документов | Только вектор против смеси смысла и букв → Ф Дрозофила побеждает |
| 5 Примеры из практики | `05_cases.html` | 5-1 Рекомендатель фильмов · 5-2 Пульт соцсетей (реклама, новые истории) · 5-3 Память чат-бота · 5-4 Помощник по решению о внедрении | Совпадение букв против координат → Р АбаБот побеждает |
| 6 Как LLM читает найденные материалы (спецкурс) | `06_attention_3d.html` | 6-1 3D-карта склада и строки промпта · 6-2 3D-спираль токенов и позиций · 6-3 3D-внимание (Q·K·V, преобразование Q) · 6-4 Трёхэтажная башня трансформера (три головы, каузальная маска) · 6-5 Выбор следующего слова | 2 источника против 5 → Ф Дрозофила побеждает |
| 7 Координаты и связи (спецкурс) | `07_graph_ontology.html` | 7-1 Распределение косинусных баллов и порог · 7-2 3D-граф знаний · 7-3 GraphRAG · 7-4 Онтология для границ и проверки правил · 7-5 Выбор инструмента под вопрос | Только вектор против GraphRAG → Р АбаБот побеждает |
| Последняя глава · Практический полигон | `practice/index.html` | Пульт Ляпфликс: поиск отзывов · RAG-окно службы поддержки · пульт соцсетей · кладовая (12 заданий) | — |

## Ключевые цифры (воспроизведение code/analysis.js)

| Что | Значение |
|---|---|
| Найти «интересные» отзывы через LIKE '%интересн%' | Найдено 17, точность 82,4%, полнота 11,6% (правильных 121) |
| Средний F1 по восьми смысловым поискам: один LIKE / словарь синонимов / поиск по координатам / скалярное произведение без нормировки | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 точек, индекс ящиков nprobe 1 и 4 | полнота 79,8% и 99,8%, сравнений 138 и 406 (полный перебор — 5 000) |
| Индекс-граф ef 10·40 | Полнота 97,2%·99,7%, сравнений 111·204 |
| Точность RAG (k 3, α 0,5): фрагменты 80·150·250 символов | 81% · 94% · 94% |
| Правильных при k 1: только вектор / смешивание (α 0,3) | 10 из 13 (16 вопросов) |
| 483 координаты отзывов в 24 измерениях, 16 ящиков, nprobe 1·4·8 (проверка многомерности) | Полнота 62,9%·85,0%·92,5% |
| Внимание, задержанное на правильном фрагменте (1·2·5 источников, учебный пример) | 85.7% · 55.7% · 49.5% |
| 6 вопросов с многошаговыми связями: только вектор (2 фрагмента) / GraphRAG (2 шага) | 5 / 6 |
| F1 фильтра рекламы на второй неделе: совпадение букв / координаты | 0.818 / 0.963 (порог подобран по первой неделе) |

## Данные и принципы показа цифр

- **Все данные вымышлены.** 8 фильмов, 483 отзыва, 139 постов в соцсетях, 12 документов поддержки вымышленного онлайн-кинотеатра «Ляпфликс» и 16 вопросов создаёт `code/make_data.py`. У каждого отзыва есть метка «что хвалили или ругали», по которой проверяется поиск.
- **Учебные эмбеддинги:** 289 слов, отобранных людьми, 24 измерения (у каждого есть название, например «развлечение» или «эмоции») — `code/lexicon.py`. Учебная модель, которая делает принцип эмбеддингов наглядным; настоящие модели (384–1 536 измерений) без названий осей. Отрицания («не», «~не») переворачивают «хорошо/плохо» соседнего слова. Словарь составлен под язык данных этой лаборатории, поэтому оценки поиска по координатам на незнакомых данных могут выглядеть мягче, чем у настоящей модели (учебное сравнение).
- Все эксперименты на странице считаются в браузере через `build/vlab.js`, и те же вычисления в `code/analysis.js` записывают результаты в `data/results.json` (источник цифр в тексте).
- В главах 4 и 5 **часть, где LLM пишет текст, имитируется заранее заготовленными ответами**. Поиск, баллы и определение правильности — настоящие вычисления.
- **Внимание в главе 6 — учебная имитация на координатах** (Q = K = V, преобразование Q, правило трёх голов и априорные вероятности следующего слова — допущения, заданные людьми). Поиск в векторной БД (вне модели) и внимание (внутри модели) происходят в разных местах; это подчёркнуто.
- Граф знаний главы 7 (45 узлов, 37 фактов) и онтология (37 классов) вручную извлечены из документов онлайн-кинотеатра «Ляпфликс» для объяснения (`code/make_graph.py`).
- Учебные 5 000 точек в главе 3 — двумерное облако, а граф — упрощённая двухслойная реализация HNSW.
- Цифры — учебные примеры и не являются рекомендацией по эксплуатации или инвестициям.

## Папка

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Пересоздать

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Авторские права

Права на имена и образы персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёр Сия, стажёр Моа, X1–X3) принадлежат Ан Сансуну, их нельзя использовать без разрешения. Фильмы, отзывы, посты в соцсетях и документы «Ляпфликс» — вымышленные данные этой лаборатории. Лицензию на текст страницы и код определяет автор.

---

<a id="vi"></a>

# Phòng thí nghiệm CSDL vector — cách lưu những gì không chứa được trong bảng (vector_db_lab)

> Điểm đánh giá phim thì đưa vào bảng được, nhưng «ý nghĩa» của đánh giá và bài SNS thì lưu ở đâu, thế nào để có thể tìm được?

Trợ lý Haru lần đầu phụ trách đào tạo thực tập sinh. Haru vừa hồi hộp vừa đặt câu hỏi cho thực tập sinh Sia và Moa để dẫn dắt buổi học; khi bị kẹt, Nhà nghiên cứu Ruồi giấm và AbaBot giúp bằng thí nghiệm, còn Tiến sĩ tổng kết từng bước. X1~X3 ở khán đài dõi theo và lo lắng cho Haru.
Bắt đầu từ giới hạn của CSDL quan hệ (bảng·SQL) và đặc điểm của dữ liệu ngôn ngữ tự nhiên, đi qua embedding → chỉ mục CSDL vector → LLM và RAG → ca thực tế trong năm chương, hai chương đặc biệt (attention·transformer 3D, cosine thực hành·đồ thị tri thức·ontology) và bài thực hành cuối. Mỗi chương có 4~5 công cụ thí nghiệm có thể thao tác trực tiếp (bảng động; chương 6·7 có cả 3D).

- Trang web: https://adminmrobo.github.io/vector_db_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/vector_db_lab
- Khóa học liên quan: [Thiết kế cơ sở dữ liệu](https://adminmrobo.github.io/data_base_design/) · [Phân tích dữ liệu AI và ngôn ngữ tự nhiên](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Lĩnh vực: Trí tuệ nhân tạo (xử lý ngôn ngữ tự nhiên · embedding · tìm kiếm vector · LLM · RAG)

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 chọn ngôn ngữ ở menu đầu trang hoặc trong biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bằng chữ (LIKE, từ đầu)

| ④ Quản lý kho | Tệp | Các bước và công cụ thí nghiệm | Đối đầu |
|---|---|---|---|
| Bằng chữ (LIKE, từ đầu) | `index.html` | Ba dòng hướng dẫn · nhân vật và câu chuyện · bảng đối chiếu chín hình minh họa · xem trước (chữ vs ý nghĩa) · thành tích đối đầu · dữ liệu | — |
| 1 Những gì bảng không chứa được | `01_why_not_table.html` | 1-1 Phòng thực hành SQL · 1-2 Máy tìm LIKE · 1-3 Thiết kế quy tắc thẻ SNS · 1-4 Chín thẻ đặc trưng ngôn ngữ tự nhiên | LIKE đơn thuần vs từ điển đồng nghĩa → F Ruồi giấm thắng |
| 2 Biến lời thành tọa độ | `02_embedding.html` | 2-1 Đếm từ vs tọa độ ý nghĩa · 2-2 Phòng mổ embedding + bản đồ từ · 2-3 Hai mũi tên (ba trục) · 2-4 Máy tìm kiếm ngữ nghĩa | Cosine vs tích vô hướng giữ nguyên độ dài → F Ruồi giấm thắng |
| 3 Kho vector | `03_vector_store.html` | 3-1 Máy tính bản ghi·dung lượng · 3-2 Chỉ mục ngăn kéo (IVF) · 3-3 Chỉ mục đường đi đồ thị (HNSW) · 3-4 Bộ lọc metadata · 3-5 Lưu ở đâu | So sánh toàn bộ vs IVF → R AbaBot thắng |
| 4 AI tìm rồi trả lời | `04_llm_rag.html` | 4-1 Mô hình ngôn ngữ nhỏ·LLM trả lời một mình · 4-2 Mô phỏng RAG · 4-3 Phòng thí nghiệm kích thước mảnh · 4-4 Tìm kiếm lai · 4-5 Danh sách kiểm tra tài liệu cũ | Chỉ vector vs trộn ý nghĩa+chữ → F Ruồi giấm thắng |
| 5 Ca thực tế | `05_cases.html` | 5-1 Máy gợi ý phim · 5-2 Phòng theo dõi SNS (quảng cáo·chuyện mới) · 5-3 Kho nhớ của chatbot · 5-4 Trợ lý quyết định áp dụng | Trùng chữ vs tọa độ → R AbaBot thắng |
| 6 LLM đọc tài liệu tìm được như thế nào (chương đặc biệt) | `06_attention_3d.html` | 6-1 Bản đồ kho 3D·dòng prompt · 6-2 Token·xoắn ốc vị trí 3D · 6-3 Attention 3D (Q·K·V, biến đổi Q) · 6-4 Tháp transformer 3 tầng (ba đầu, mặt nạ nhân quả) · 6-5 Chọn từ tiếp theo | 2 căn cứ vs 5 căn cứ → F Ruồi giấm thắng |
| 7 Tọa độ và quan hệ (chương đặc biệt) | `07_graph_ontology.html` | 7-1 Phân bố điểm cosine·ngưỡng · 7-2 Đồ thị tri thức 3D · 7-3 GraphRAG · 7-4 Dùng ontology để định phạm vi·kiểm tra quy tắc · 7-5 Chọn công cụ theo câu hỏi | Chỉ vector vs GraphRAG → R AbaBot thắng |
| Chương cuối · Bài thực hành | `practice/index.html` | Phòng điều hành Lapflix: quầy tìm kiếm đánh giá · quầy RAG trung tâm hỗ trợ · phòng theo dõi SNS · phòng quản lý kho (12 nhiệm vụ) | — |

## Các con số chính (tái hiện bằng code/analysis.js)

| Gì | Giá trị |
|---|---|
| Tìm «đánh giá nói là hay» bằng LIKE '%hay%' | Tìm được 17, độ chính xác 82,4%, recall 11,6% (121 đúng) |
| F1 trung bình tìm kiếm theo tám kiểu ý nghĩa: LIKE đơn thuần / từ điển đồng nghĩa / tìm kiếm tọa độ / tích vô hướng giữ độ dài | 0.442 / 0.831 / 0.842 / 0.719 |
| 5.000 điểm, chỉ mục ngăn kéo nprobe 1·4 | Recall 79,8%·99,8%, so sánh 138·406 lần (toàn bộ 5.000 lần) |
| Chỉ mục đồ thị ef 10·40 | Recall 97,2%·99,7%, so sánh 111·204 lần |
| Tỷ lệ đúng RAG (k 3, α 0,5): mảnh 80·150·250 ký tự | 81% · 94% · 94% |
| RAG k 1 câu đúng: chỉ vector / trộn (α 0,3) | 10 / 13 (16 câu hỏi) |
| 483 tọa độ đánh giá 24 chiều, ngăn kéo 16 cái nprobe 1·4·8 (kiểm tra chiều cao) | Recall 62,9%·85,0%·92,5% |
| Attention dừng ở mảnh đúng (1·2·5 căn cứ, giáo dục) | 85.7% · 55.7% · 49.5% |
| 6 câu hỏi nhiều bước: chỉ vector (2 mảnh) / GraphRAG (2 bước) | 5 / 6 |
| F1 lọc quảng cáo tuần hai: trùng chữ / tọa độ | 0.818 / 0.963 (ngưỡng chỉnh theo tuần đầu) |

## Nguyên tắc về dữ liệu và cách ghi số

- **Toàn bộ dữ liệu là giả.** 8 bộ phim, 483 đánh giá, 139 bài SNS, 12 tài liệu hướng dẫn của OTT ảo «Lapflix» và 16 câu hỏi được tạo bởi `code/make_data.py`. Mỗi đánh giá có nhãn «nó khen hay chê cái gì», dùng để chấm điểm tìm kiếm.
- **Embedding giáo dục:** 289 từ có ý nghĩa do con người xác định, 24 chiều (mỗi chiều có tên như «vui», «xúc động») — `code/lexicon.py`. Đây là phần giải thích được làm để thấy nguyên lý của embedding mô hình thực tế (384~1.536 chiều, không có tên). Từ phủ định («không», «chẳng») lật ngược «hay dở» của từ đứng ngay bên cạnh. Từ điển này được xây dựng dựa trên văn phong dữ liệu của phòng thí nghiệm, nên điểm tìm kiếm tọa độ có thể cao hơn khi mô hình thực tế tìm dữ liệu chưa từng gặp (so sánh mang tính giải thích).
- Mọi thí nghiệm trong trang được tính trực tiếp trên trình duyệt bằng `build/vlab.js`, và cùng phép tính đó được `code/analysis.js` lưu vào `data/results.json` (bản gốc của các con số trong bài).
- Ở chương 4·5, **phần LLM viết câu chữ được bắt chước bằng câu trả lời soạn sẵn**. Việc tìm kiếm·chấm điểm·phán đoán đúng sai là tính toán thực.
- Ở chương 6, **attention là phần giải thích bắt chước bằng tọa độ giáo dục** (Q = K = V, biến đổi Q, quy tắc ba đầu và xác suất từ tiếp theo là giả định do con người đặt). Chương này nhấn mạnh rằng tìm kiếm vector DB (bên ngoài mô hình) và attention (bên trong mô hình) diễn ra ở những nơi khác nhau.
- Đồ thị tri thức (45 điểm·37 sự thật) và ontology (37 lớp) ở chương 7 được con người trích xuất từ tài liệu của Lapflix để giải thích (`code/make_graph.py`).
- Các 5.000 điểm ở chương 3 là đám mây điểm 2 chiều để giải thích, còn chỉ mục đồ thị là bản triển khai HNSW rút gọn còn hai tầng để giải thích.
- Các con số là ví dụ giáo dục, không phải khuyến nghị vận hành hay đầu tư cho dịch vụ thực tế.

## Thư mục

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Tạo lại

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Bản quyền

Bản quyền tên và thiết lập·hình vẽ của nhân vật (Tiến sĩ·Trợ lý Haru·Nhà nghiên cứu Ruồi giấm·AbaBot·Thực tập sinh Sia·Thực tập sinh Moa·X1~X3) thuộc về Ahn Sangsun và không được dùng khi chưa có sự cho phép. Phim·đánh giá·bài SNS·tài liệu Lapflix là dữ liệu giả do phòng thí nghiệm này tạo ra. Giấy phép của nội dung trang và mã nguồn do tác giả quyết định.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vector DB Lab — how to store words a table can't hold (vector_db_lab)

> Movie ratings fit in a table, but how and where do you store the "meaning" of reviews and SNS posts so you can search for them?

Assistant Haru leads an intern training session for the first time. Haru guides the class by posing questions to interns Sia and Moa; when they get stuck, the Fruit Fly Researcher and AbaBot help with experiments, and the Doctor summarizes at each step. From the gallery, X1–X3 watch, worried about the nervous Haru.
Starting from the limits of relational DBs (tables and SQL) and the nature of natural-language data, the course moves through embeddings → vector DB indexes → LLM and RAG → field cases in five chapters, two special chapters (attention and Transformer in 3D; cosine in practice, knowledge graphs, ontologies), and a practice arena. Every chapter has 4–5 interactive experiment tools (dynamic dashboards; Chapters 6–7 include 3D).

- Site: https://adminmrobo.github.io/vector_db_lab/index.en.html
- Repository: https://github.com/adminmrobo/vector_db_lab
- Related courses: [Database Design](https://adminmrobo.github.io/data_base_design/) · [AI and Natural-Language Data Analysis](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Field: Artificial intelligence (natural language processing · embeddings · vector search · LLM · RAG)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Add `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Stages and experiment tools | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · cast and story · correspondence table for nine infographic images · preview (letters vs. meaning) · showdown record · data | — |
| 1 Words a table can't hold | `01_why_not_table.html` | 1-1 SQL lab · 1-2 LIKE search tool · 1-3 SNS tag rule design tool · 1-4 nine natural-language feature cards | LIKE only vs. synonym dictionary → F Fruit Fly wins |
| 2 Words as coordinates | `02_embedding.html` | 2-1 Counting words vs. meaning coordinates · 2-2 embedding dissection lab + word map · 2-3 two arrows (three axes) · 2-4 semantic search tool | Cosine vs. raw-length dot product → F Fruit Fly wins |
| 3 The vector storage room | `03_vector_store.html` | 3-1 record and capacity calculator · 3-2 bucket index (IVF) · 3-3 route-finding graph (HNSW) · 3-4 metadata filter · 3-5 where should it be stored? | Full comparison vs. IVF → R AbaBot wins |
| 4 AI that searches and then answers | `04_llm_rag.html` | 4-1 tiny language model · LLM answering alone · 4-2 RAG simulator · 4-3 chunk-size lab · 4-4 hybrid search · 4-5 outdated-document checklist | Vectors only vs. meaning + text mixed → F Fruit Fly wins |
| 5 Field cases | `05_cases.html` | 5-1 movie recommender · 5-2 SNS war room (ads and new stories) · 5-3 chatbot memory storage room · 5-4 adoption judgment helper | Text overlap vs. coordinates → R AbaBot wins |
| 6 How an LLM reads what it finds (special) | `06_attention_3d.html` | 6-1 3D storage map and prompt lines · 6-2 token and position spiral in 3D · 6-3 attention in 3D (Q·K·V, Q transform) · 6-4 three-floor Transformer tower (three heads, causal mask) · 6-5 choosing the next word | 2 evidence pieces vs. 5 → F Fruit Fly wins |
| 7 Coordinates and relations (special) | `07_graph_ontology.html` | 7-1 cosine score distribution and thresholds · 7-2 knowledge graph in 3D · 7-3 GraphRAG · 7-4 scoping and rule checks with an ontology · 7-5 choosing a tool per question | Vectors only vs. GraphRAG → R AbaBot wins |
| Final chapter · Practice arena | `practice/index.html` | LapFlix operations room: review search desk · customer-support RAG desk · SNS war room · storage room (12 missions) | — |

## Key numbers (reproduced by code/analysis.js)

| What | Value |
|---|---|
| Finding "reviews that say it's fun" with LIKE '%fun%' | 17 found, precision 82.4%, recall 11.6% (121 correct) |
| Average F1 across eight meaning-based searches: LIKE only / synonym dictionary / coordinate search / raw-length dot product | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000 dots, drawer index nprobe 1 and 4 | Recall 79.8% and 99.8%, 138 and 406 comparisons (5,000 for a full scan) |
| Graph index ef 10·40 | Recall 97.2%·99.7%, comparisons 111·204 |
| RAG correct rate (k 3, α 0.5): chunks 80·150·250 characters | 81% · 94% · 94% |
| RAG questions correct at k 1: vectors only / mixed (α 0.3) | 10 / 13 (16 questions) |
| 483 24-dimensional review coordinates, 16 buckets nprobe 1·4·8 (high-dimension check) | Recall 62.9%·85.0%·92.5% |
| Attention that stayed on the correct chunk (1, 2, 5 evidence pieces, teaching example) | 85.7% · 55.7% · 49.5% |
| 6 multi-step questions: vectors only (2 chunks) / GraphRAG (2 steps) | 5 / 6 |
| Second-week ad-filter F1: text overlap / coordinates | 0.818 / 0.963 (threshold set using the first week) |

## Data and number-display principles

- **All data is fictional.** 8 movies, 483 reviews, 139 SNS posts, 12 documents of FAQ for the fictional OTT service "LapFlix," and 16 questions are generated by `code/make_data.py`. Each review has a label tag saying what it praised or criticized, which is how searches are graded.
- **Teaching embedding:** 289 words with meanings assigned by people, 24 dimensions (each named, such as "fun" or "moving") — `code/lexicon.py`. This is an explanatory model that makes the principle of real embedding models (384–1,536 dimensions, unnamed) visible. Negation ("not", "isn't") flips the good/bad sense of the adjacent word. Because this dictionary was built knowing the tone of this lab's data, coordinate-search scores may be more generous than a real model's on data it has never seen (for comparison purposes only).
- Every experiment on the page is computed directly in the browser by `build/vlab.js`, and the same computation is saved to `data/results.json` by `code/analysis.js` (the source of the numbers in the text).
- In Chapters 4 and 5, **the part where the LLM writes sentences is imitated with pre-written answers.** Searching, scoring, and judging correct answers are real calculations.
- The **attention in Chapter 6 is an explanatory imitation using teaching coordinates** (Q = K = V, the Q transform, the three-head rule, and the prior probability of the next word are assumptions set by hand). It points out that vector DB search (outside the model) and attention (inside the model) happen in different places.
- The knowledge graph (45 points, 37 facts) and ontology (37 classes) in Chapter 7 are explanatory examples drawn by hand from the LapFlix FAQ documents (`code/make_graph.py`).
- The 5,000 dots in chapter 3 are a 2D point cloud for illustration, and the graph index is a simplified illustrative implementation of HNSW with two layers.
- The numbers are teaching examples, not operating or investment advice for any real service.

## Folder

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Regenerate

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, X1–X3) are copyrighted by Ahn Sangsun and may not be used without permission. The movies, reviews, SNS posts, and LapFlix documents are fictional data created by this lab. The license for the page text and code is set by the author.

---

<a id="en"></a>

# Vector DB Lab — how to store words a table can't hold (vector_db_lab)

> Movie ratings fit in a table, but how and where do you store the "meaning" of reviews and SNS posts so you can search for them?

Assistant Haru leads an intern training session for the first time. Haru guides the class by posing questions to interns Sia and Moa; when they get stuck, the Fruit Fly Researcher and AbaBot help with experiments, and the Doctor summarizes at each step. From the gallery, X1–X3 watch, worried about the nervous Haru.
Starting from the limits of relational DBs (tables and SQL) and the nature of natural-language data, the course moves through embeddings → vector DB indexes → LLM and RAG → field cases in five chapters, two special chapters (attention and Transformer in 3D; cosine in practice, knowledge graphs, ontologies), and a practice arena. Every chapter has 4–5 interactive experiment tools (dynamic dashboards; Chapters 6–7 include 3D).

- Site: https://adminmrobo.github.io/vector_db_lab/index.en.html
- Repository: https://github.com/adminmrobo/vector_db_lab
- Related courses: [Database Design](https://adminmrobo.github.io/data_base_design/) · [AI and Natural-Language Data Analysis](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Field: Artificial intelligence (natural language processing · embeddings · vector search · LLM · RAG)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Add `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Stages and experiment tools | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · cast and story · correspondence table for nine infographic images · preview (letters vs. meaning) · showdown record · data | — |
| 1 Words a table can't hold | `01_why_not_table.html` | 1-1 SQL lab · 1-2 LIKE search tool · 1-3 SNS tag rule design tool · 1-4 nine natural-language feature cards | LIKE only vs. synonym dictionary → F Fruit Fly wins |
| 2 Words as coordinates | `02_embedding.html` | 2-1 Counting words vs. meaning coordinates · 2-2 embedding dissection lab + word map · 2-3 two arrows (three axes) · 2-4 semantic search tool | Cosine vs. raw-length dot product → F Fruit Fly wins |
| 3 The vector storage room | `03_vector_store.html` | 3-1 record and capacity calculator · 3-2 bucket index (IVF) · 3-3 route-finding graph (HNSW) · 3-4 metadata filter · 3-5 where should it be stored? | Full comparison vs. IVF → R AbaBot wins |
| 4 AI that searches and then answers | `04_llm_rag.html` | 4-1 tiny language model · LLM answering alone · 4-2 RAG simulator · 4-3 chunk-size lab · 4-4 hybrid search · 4-5 outdated-document checklist | Vectors only vs. meaning + text mixed → F Fruit Fly wins |
| 5 Field cases | `05_cases.html` | 5-1 movie recommender · 5-2 SNS war room (ads and new stories) · 5-3 chatbot memory storage room · 5-4 adoption judgment helper | Text overlap vs. coordinates → R AbaBot wins |
| 6 How an LLM reads what it finds (special) | `06_attention_3d.html` | 6-1 3D storage map and prompt lines · 6-2 token and position spiral in 3D · 6-3 attention in 3D (Q·K·V, Q transform) · 6-4 three-floor Transformer tower (three heads, causal mask) · 6-5 choosing the next word | 2 evidence pieces vs. 5 → F Fruit Fly wins |
| 7 Coordinates and relations (special) | `07_graph_ontology.html` | 7-1 cosine score distribution and thresholds · 7-2 knowledge graph in 3D · 7-3 GraphRAG · 7-4 scoping and rule checks with an ontology · 7-5 choosing a tool per question | Vectors only vs. GraphRAG → R AbaBot wins |
| Final chapter · Practice arena | `practice/index.html` | LapFlix operations room: review search desk · customer-support RAG desk · SNS war room · storage room (12 missions) | — |

## Key numbers (reproduced by code/analysis.js)

| What | Value |
|---|---|
| Finding "reviews that say it's fun" with LIKE '%fun%' | 17 found, precision 82.4%, recall 11.6% (121 correct) |
| Average F1 across eight meaning-based searches: LIKE only / synonym dictionary / coordinate search / raw-length dot product | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000 dots, drawer index nprobe 1 and 4 | Recall 79.8% and 99.8%, 138 and 406 comparisons (5,000 for a full scan) |
| Graph index ef 10·40 | Recall 97.2%·99.7%, comparisons 111·204 |
| RAG correct rate (k 3, α 0.5): chunks 80·150·250 characters | 81% · 94% · 94% |
| RAG questions correct at k 1: vectors only / mixed (α 0.3) | 10 / 13 (16 questions) |
| 483 24-dimensional review coordinates, 16 buckets nprobe 1·4·8 (high-dimension check) | Recall 62.9%·85.0%·92.5% |
| Attention that stayed on the correct chunk (1, 2, 5 evidence pieces, teaching example) | 85.7% · 55.7% · 49.5% |
| 6 multi-step questions: vectors only (2 chunks) / GraphRAG (2 steps) | 5 / 6 |
| Second-week ad-filter F1: text overlap / coordinates | 0.818 / 0.963 (threshold set using the first week) |

## Data and number-display principles

- **All data is fictional.** 8 movies, 483 reviews, 139 SNS posts, 12 documents of FAQ for the fictional OTT service "LapFlix," and 16 questions are generated by `code/make_data.py`. Each review has a label tag saying what it praised or criticized, which is how searches are graded.
- **Teaching embedding:** 289 words with meanings assigned by people, 24 dimensions (each named, such as "fun" or "moving") — `code/lexicon.py`. This is an explanatory model that makes the principle of real embedding models (384–1,536 dimensions, unnamed) visible. Negation ("not", "isn't") flips the good/bad sense of the adjacent word. Because this dictionary was built knowing the tone of this lab's data, coordinate-search scores may be more generous than a real model's on data it has never seen (for comparison purposes only).
- Every experiment on the page is computed directly in the browser by `build/vlab.js`, and the same computation is saved to `data/results.json` by `code/analysis.js` (the source of the numbers in the text).
- In Chapters 4 and 5, **the part where the LLM writes sentences is imitated with pre-written answers.** Searching, scoring, and judging correct answers are real calculations.
- The **attention in Chapter 6 is an explanatory imitation using teaching coordinates** (Q = K = V, the Q transform, the three-head rule, and the prior probability of the next word are assumptions set by hand). It points out that vector DB search (outside the model) and attention (inside the model) happen in different places.
- The knowledge graph (45 points, 37 facts) and ontology (37 classes) in Chapter 7 are explanatory examples drawn by hand from the LapFlix FAQ documents (`code/make_graph.py`).
- The 5,000 dots in chapter 3 are a 2D point cloud for illustration, and the graph index is a simplified illustrative implementation of HNSW with two layers.
- The numbers are teaching examples, not operating or investment advice for any real service.

## Folder

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Regenerate

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, X1–X3) are copyrighted by Ahn Sangsun and may not be used without permission. The movies, reviews, SNS posts, and LapFlix documents are fictional data created by this lab. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 矢量数据库实验室 — 保存表格装不下的话语的方法 (vector_db_lab)

> 电影评分放进表格就行，但评论和 SNS 帖子的「意思」该存在哪里、怎样存才能找到？

助手夏鲁第一次负责实习生教学。夏鲁一边带着紧张的心情向实习生西娅、茉雅提问，一边主导课程；卡住的时候，果蝇研究员和算盘宝会用实验来帮忙；每个阶段博士都会进行总结。旁听席上的 X1~X3 担心着紧张的夏鲁，静静地看着。
从关系型数据库（表格·SQL）的局限和自然语言数据的特点出发，经过嵌入 → 向量数据库索引 → LLM 与 RAG → 现场案例共五章，加上特别讲座两章（注意力·Transformer 3D、余弦实战·知识图谱·本体），再到实战练习场。每一章都有 4~5 个可直接操作的实验工具（动态仪表盘，第 6、7 章含 3D）。

- 网站：https://adminmrobo.github.io/vector_db_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/vector_db_lab
- 相关课程：[数据库设计](https://adminmrobo.github.io/data_base_design/) · [人工智能与自然语言数据分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 领域：人工智能（自然语言处理 · 嵌入 · 向量搜索 · LLM · RAG）

作者 · 安尚善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会切换到该语言版本。若是直接通过译本网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 阶段与实验工具 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三行说明 · 角色与故事 · 信息图 9 幅图对照表 · 预览（文字 vs 意思） · 对决战绩 · 数据 | — |
| 1 表格装不下的话 | `01_why_not_table.html` | 1-1 SQL 实验室 · 1-2 LIKE 搜索器 · 1-3 SNS 标签规则设计器 · 1-4 自然语言特征卡 9 张 | 单纯 LIKE vs 同义词词典 → F 果蝇胜 |
| 2 把话语变成坐标 | `02_embedding.html` | 2-1 数词频 vs 意思坐标 · 2-2 嵌入解剖实验室 + 词地图 · 2-3 两根箭头（三种轴） · 2-4 语义搜索器 | 余弦 vs 保留长度的内积 → F 果蝇胜 |
| 3 向量仓库 | `03_vector_store.html` | 3-1 记录·容量计算器 · 3-2 抽屉索引（IVF） · 3-3 找路图（HNSW） · 3-4 元数据过滤 · 3-5 存在哪里？ | 全量比较 vs IVF → R 算盘宝胜 |
| 4 找来资料再回答的 AI | `04_llm_rag.html` | 4-1 小型语言模型·LLM 独自回答 · 4-2 RAG 模拟器 · 4-3 切片大小实验室 · 4-4 混合搜索 · 4-5 过时文档检查表 | 仅向量 vs 意思+字词混合 → F 果蝇胜 |
| 5 现场案例 | `05_cases.html` | 5-1 电影推荐器 · 5-2 SNS 监控室（广告·新话题） · 5-3 聊天机器人记忆仓库 · 5-4 引入判断助手 | 字词重叠 vs 坐标 → R 算盘宝胜 |
| 6 LLM 如何读取找到的资料（特别讲座） | `06_attention_3d.html` | 6-1 3D 仓库地图·提示行 · 6-2 词元·位置螺旋 3D · 6-3 注意力 3D（Q·K·V，Q 变换） · 6-4 Transformer 三层塔（三个头，因果掩码） · 6-5 选择下一个词 | 2 个依据 vs 5 个依据 → F 果蝇胜 |
| 7 坐标与关系（特别讲座） | `07_graph_ontology.html` | 7-1 余弦得分分布·阈值 · 7-2 知识图谱 3D · 7-3 GraphRAG · 7-4 用本体划定范围·规则检查 · 7-5 按问题选工具 | 仅向量 vs GraphRAG → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | Wrapflix 运营室：评论搜索窗口 · 客服 RAG 窗口 · SNS 监控室 · 仓库管理室（共 12 个任务） | — |

## 核心数字（由 code/analysis.js 复现）

| 内容 | 数值 |
|---|---|
| 用 LIKE '%好看%' 寻找「好看的评论」 | 找到 17 个，精确率 82.4%，召回率 11.6%（正确答案共 121 个） |
| 八种意思搜索的 F1 平均：单纯 LIKE / 同义词词典 / 坐标搜索 / 保留长度的内积 | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000个点，抽屉索引 nprobe 1·4 | 召回率 79.8%·99.8%，比较 138·406 次（全量 5,000 次） |
| 图索引 ef 10·40 | 召回率 97.2%·99.7%，比较 111·204 次 |
| RAG 正确率（k 3，α 0.5）：切片 80·150·250 字 | 81% · 94% · 94% |
| RAG k 1 答对的问题：仅向量 / 混合（α 0.3） | 10 / 13（共 16 个问题） |
| 24 维评论坐标 483 个，16 个抽屉 nprobe 1·4·8（高维确认） | 召回率 62.9%·85.0%·92.5% |
| 停留在正确切片上的注意力（1·2·5 个依据，教学用） | 85.7% · 55.7% · 49.5% |
| 6 个多步问题：仅向量（2 个切片） / GraphRAG（2 步） | 5 / 6 |
| 第二周广告过滤 F1：字词重叠 / 坐标 | 0.818 / 0.963（阈值按第一周校准） |

## 数据与数字的标注原则

- **所有数据均为虚构。** 8 部电影、483 条评论、139 条 SNS 帖子、虚构 OTT「Wrapflix」的 12 份说明文档和 16 个问题都由 `code/make_data.py` 生成。每条评论都带有「说了什么是好的/坏的」标签，用来为搜索打分。
- **教学用嵌入：** 人工定义了意思的289个词，24维（每一维都有“乐趣”“感动”等名字）—— `code/lexicon.py`。是为了让真实嵌入模型（384~1,536维，无名字）的原理可视化而做的说明用版本。“不”（“不”“没”）会反转相邻词的“好坏”。由于此词典是根据本实验室数据的用语制作的，坐标搜索得分可能比真实模型面对未见数据时偏高（仅作说明性比较）。
- 页面中的所有实验都通过 `build/vlab.js` 在浏览器中直接计算，同样的计算由 `code/analysis.js` 写入 `data/results.json`（正文数字的原始来源）。
- 在第 4、5 章中，**LLM 写句子的部分是以预先写好的答案模拟的**。检索、打分和正确判定是真实计算。
- 第 6 章的**注意力是用教学坐标模拟的说明用内容**（Q = K = V、Q 变换、三个头的规则以及下一个词的先验概率都是人为假设）。强调向量数据库搜索（模型之外）与注意力（模型之内）发生在不同的地方。
- 第 7 章的知识图谱（45 个点、37 条事实）和本体（37 个类）是从 Wrapflix 说明文档中人工提取的说明用内容（`code/make_graph.py`）。
- 第3章中的5,000个点是用于说明的二维点云，图索引是将 HNSW 简化为两层的说明用实现。
- 数字是教学示例，不构成实际服务运营或投资建议。

## 文件夹

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 版权

角色（博士、助手夏鲁、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安尚善所有，未经许可不得使用。电影、评论、SNS 帖子和 Wrapflix 文档是本实验室制作的虚构数据。页面正文和代码的许可条款由作者决定。

---

<a id="ja"></a>

# ベクトルDB研究室 — 表に収まらない言葉を保存する方法 (vector_db_lab)

> 映画の評価は表に入れればいいけど、レビューやSNSの投稿の「意味」はどこにどう保存すれば探せるだろう？

助手のハルが初めてインターン教育を任されました。ハルは緊張しながらインターンのシアとモアに質問を投げかけ、授業を進めます。詰まるとショウジョウバエ研究員とアバボットが実験で助け、各段階で博士がまとめます。観客席のX1〜X3は震えるハルを心配しながら見守っています。
リレーショナルDB（表・SQL）の限界と自然言語データの特徴から出発し、埋め込み → ベクトルDBの索引 → LLMとRAG → 現場の事例まで5つの章、特別講義2つ（アテンション・トランスフォーマーの3D、コサインの実戦・知識グラフ・オントロジー）、そして実戦演習場へ進みます。どの章にも自分で動かせる実験ツール（動的ダッシュボード、6・7章では3Dを含む）が4〜5個ずつあります。

- サイト：https://adminmrobo.github.io/vector_db_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/vector_db_lab
- 関連講座：[データベース設計](https://adminmrobo.github.io/data_base_design/) · [人工知能と自然言語データ分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 分野：人工知能（自然言語処理 · 埋め込み · ベクトル検索 · LLM · RAG）

著 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階と実験ツール | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行のご案内 · 登場人物と物語 · イラスト9点の対応表 · 先取り（文字 vs 意味） · 対決の戦績 · データ | — |
| 1 表に収まらない言葉 | `01_why_not_table.html` | 1-1 SQL実習室 · 1-2 LIKE検索機 · 1-3 SNSタグのルール設計機 · 1-4 自然言語の特徴カード9枚 | LIKE ひとつ vs 同義語辞書 → F ショウジョウバエの勝ち |
| 2 言葉を座標にする | `02_embedding.html` | 2-1 単語を数える vs 意味の座標 · 2-2 埋め込み解剖室＋単語の地図 · 2-3 矢印2本（3つの軸） · 2-4 意味検索機 | コサイン vs 長さのままの内積 → F ショウジョウバエの勝ち |
| 3 ベクトルの倉庫 | `03_vector_store.html` | 3-1 レコード・容量計算機 · 3-2 引き出し索引（IVF） · 3-3 道しるべグラフ（HNSW） · 3-4 メタデータフィルタ · 3-5 どこに保存するか | 全数比較 vs IVF → R アバボットの勝ち |
| 4 探して答えるAI | `04_llm_rag.html` | 4-1 小さな言語モデル・LLM一人で答える · 4-2 RAGシミュレーター · 4-3 かけらのサイズ実験室 · 4-4 ハイブリッド検索 · 4-5 古い文書のチェックリスト | ベクトルだけ vs 意味＋文字の混合 → F ショウジョウバエの勝ち |
| 5 現場の事例 | `05_cases.html` | 5-1 映画おすすめ機 · 5-2 SNS対策室（広告・新しい話題） · 5-3 チャットボットの記憶倉庫 · 5-4 導入判断ヘルパー | 文字の重なり vs 座標 → R アバボットの勝ち |
| 6 LLMは見つけた資料をどう読むか（特別講義） | `06_attention_3d.html` | 6-1 3D倉庫の地図・プロンプトの行 · 6-2 トークンと位置のらせん3D · 6-3 アテンション3D（Q・K・V、Q変換） · 6-4 トランスフォーマー3層の塔（頭3つ、因果マスク） · 6-5 次の言葉を選ぶ | 根拠2つ vs 5つ → F ショウジョウバエの勝ち |
| 7 座標と関係（特別講義） | `07_graph_ontology.html` | 7-1 コサインのスコア分布・基準 · 7-2 知識グラフ3D · 7-3 GraphRAG · 7-4 オントロジーで範囲を決める・ルールチェック · 7-5 質問ごとのツール選び | ベクトルだけ vs GraphRAG → R アバボットの勝ち |
| 最後の章 · 実戦演習場 | `practice/index.html` | ラップフリックス運営室：レビュー検索窓口 · カスタマーセンターRAG窓口 · SNS対策室 · 倉庫管理室（ミッション12個） | — |

## 核心の数字（code/analysis.js で再現）

| 何を | 値 |
|---|---|
| LIKE '%面白%' で「面白いというレビュー」を探す | 17件見つけ、適合率82.4%、再現率11.6%（正解121件） |
| 8通りの意味検索のF1平均：LIKE ひとつ / 同義語辞書 / 座標検索 / 長さのままの内積 | 0.442 / 0.831 / 0.842 / 0.719 |
| 点5,000件、引き出し索引 nprobe 1・4 | 再現率79.8%・99.8%、比較138・406回（全数は5,000回） |
| グラフ索引 ef 10・40 | 再現率97.2%・99.7%、比較111・204回 |
| RAGの正解率（k 3、α 0.5）：かけら 80・150・250字 | 81% · 94% · 94% |
| RAG k 1で正解した質問：ベクトルだけ / 混合（α 0.3） | 10 / 13（質問16件） |
| 24次元のレビュー座標483件、引き出し16個 nprobe 1・4・8（高次元の確認） | 再現率 62.9%・85.0%・92.5% |
| 正解のかけらに留まったアテンション（根拠1・2・5個、教育用） | 85.7% · 55.7% · 49.5% |
| 複数ステップの質問6件：ベクトルだけ（かけら2個）/ GraphRAG（2ステップ） | 5 / 6 |
| 2週目の広告除外のF1：文字の重なり / 座標 | 0.818 / 0.963（基準は最初の週に合わせた） |

## データと数字の表示の原則

- **すべてのデータは架空です。** 映画8本、レビュー483件、SNS投稿139件、架空のOTT「ラップフリックス」の案内文書12件と質問16件を `code/make_data.py` が作ります。レビューごとに「何を良い・悪いと言ったか」のラベルがあり、検索を採点します。
- **教育用埋め込み:** 人が意味を決めた289個の単語、24次元(各次元に「面白さ」「感動」などの名前) — `code/lexicon.py`。実際の埋め込みモデル(384〜1,536次元、名前なし)の原理を目で見えるようにした説明用です。否定語(「ない」「〜ず」)は、すぐ隣の単語の「良し悪し」をひっくり返します。この辞書はこの研究室のデータの言い回しを知ったうえで作ったので、座標検索のスコアは、実際のモデルが初めて見るデータを探すときより甘くなることがあります(説明用の比較)。
- ページ内のすべての実験は `build/vlab.js` でブラウザ上で直接計算し、同じ計算を `code/analysis.js` が `data/results.json` に残します（本文の数字の原本）。
- 4・5章で**LLMが文章を書く部分は、あらかじめ書いておいた答えでまねています**。探すこと・スコアリング・正解判定は実際の計算です。
- 6章の**アテンションは教育用の座標でまねた説明用**です（Q = K = V、Q変換・3つのヘッドの規則・次の言葉の事前確率は人が決めた仮定）。ベクトルDBの検索（モデルの外）とアテンション（モデルの中）は別の場所で起こることを示しています。
- 7章の知識グラフ（点45個・事実37個）とオントロジー（クラス37個）は、ラップフリックスの案内文書から人が抜き出した説明用です（`code/make_graph.py`）。
- 3章の点5,000個は説明用の2次元の点の雲で、グラフ索引はHNSWを2層に減らした説明用の実装です。
- 数字は教育用の例であり、実際のサービス運用や投資の助言ではありません。

## フォルダ

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 著作権

キャラクター(博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3)の名前・設定・イラストの著作権はAhn Sangsunにあり、無断で使うことはできません。映画・レビュー・SNSの投稿・ラップフリックスの文書は、この研究室が作った架空のデータです。ページ本文とコードのライセンスは著者が定めます。

---

<a id="uz"></a>

# Vektor MB laboratoriyasi — jadvalga sig'maydigan so'zni qanday saqlash (vector_db_lab)

> Film yulduzlarini jadvalga yozish oson, lekin sharh va SNS postlarining «ma'nosi»ni qayerda va qanday saqlab, topish mumkin?

Yordamchi Haru birinchi marta stajyorlarni o'qitishni o'z zimmasiga oldi. Haru hayajonda Sia va Moa stajyorlariga savol berib darsni olib boradi, qiynalganda Tadqiqotchi pashsha va AbaBot tajriba bilan yordam beradi, har bosqichda Doktor xulosa chiqaradi. Tomoshabinlar X1–X3 hayajonlangan Harudan xavotirda kuzatadilar.
Relyatsion DB (jadval, SQL) cheklovlaridan va tabiiy til ma'lumotlarining xususiyatlaridan boshlab: embedding → vektor MB indeksi → LLM va RAG → real holatlar, so'ng ikki maxsus bob (diqqat va transformer 3D; kosinus amaliyoti, bilim grafi va ontologiya) va amaliy mashqqa o'tiladi. Har bobda o'zingiz boshqaradigan 4–5 ta tajriba vositasi bor (dinamik panel; 6 va 7-boblarda 3D ham).

- Sayt: https://adminmrobo.github.io/vector_db_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/vector_db_lab
- Bog'liq kurslar: [Ma'lumotlar bazasini loyihalash](https://adminmrobo.github.io/data_base_design/) · [Sun'iy intellekt va tabiiy til ma'lumotlarini tahlil qilish](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Soha: sun'iy intellekt (tabiiy tilni qayta ishlash · embedding · vektor qidiruvi · LLM · RAG)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda o'qiladi.

- Tanlash: sahifa tepasidagi menyudagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqichlar va tajriba vositalari | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qatorli yo'riqnoma · qahramonlar va hikoya · infografika rasmlarining to'qqiz talik moslik jadvali · oldindan ko'rish (matn va ma'no) · bellashuv natijalari · ma'lumotlar | — |
| 1 Jadvalga sig'maydigan so'z | `01_why_not_table.html` | 1-1 SQL mashq xonasi · 1-2 LIKE qidiruvchi · 1-3 SNS teg qoidasi loyihalovchisi · 1-4 tabiiy til xususiyatlari kartasi (9 ta) | Faqat LIKE va lug'at → F Tadqiqotchi pashsha g'olib |
| 2 So'zni koordinataga | `02_embedding.html` | 2-1 so'zlarni sanash va ma'no koordinatasi · 2-2 embedding tahlil xonasi + so'z xaritasi · 2-3 ikki strelka (uch o'lcham) · 2-4 ma'noli qidiruvchi | Kosinus va uzunlikni saqlovchi ichki ko'paytma → F Tadqiqotchi pashsha g'olib |
| 3 Vektor ombori | `03_vector_store.html` | 3-1 yozuv va hajm hisoblagichi · 3-2 javon indeksi (IVF) · 3-3 yo'l topish grafi (HNSW) · 3-4 metama'lumot filtri · 3-5 qayerda saqlash | To'liq taqqoslash va IVF → R AbaBot g'olib |
| 4 Topib javob beradigan AI | `04_llm_rag.html` | 4-1 kichik til modeli · LLM yakka javob beradi · 4-2 RAG simulyatori · 4-3 bo'lak o'lchami tajribasi · 4-4 gibrid qidiruv · 4-5 eski hujjatlar tekshiruvi | Faqat vektor va ma'no+belgini aralashtirish → F Tadqiqotchi pashsha g'olib |
| 5 Real holatlar | `05_cases.html` | 5-1 film tavsiyachi · 5-2 SNS holat xonasi (reklama, yangi hikoya) · 5-3 chatbot xotira ombori · 5-4 joriy etish baholovchisi | Belgi o'xshashligi va koordinata → R AbaBot g'olib |
| 6 LLM topilgan ma'lumotni qanday o'qiydi (maxsus bob) | `06_attention_3d.html` | 6-1 3D ombor xaritasi va so'rov qatorlari · 6-2 token va pozitsiya spiral 3D · 6-3 diqqat 3D (Q·K·V, Q o'zgartirish) · 6-4 transformer 3 qavatli minora (uch bosh, sababiy maska) · 6-5 keyingi so'zni tanlash | 2 manba va 5 manba → F Tadqiqotchi pashsha g'olib |
| 7 Koordinatalar va munosabatlar (maxsus bob) | `07_graph_ontology.html` | 7-1 kosinus ball taqsimoti va chegara · 7-2 bilim grafi 3D · 7-3 GraphRAG · 7-4 ontologiya bilan doira va qoida tekshiruvi · 7-5 savolga qarab vosita tanlash | Faqat vektor va GraphRAG → R AbaBot g'olib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Lapflix boshqaruv xonasi: sharh qidiruv oynasi · mijozlar markazi RAG oynasi · SNS holat xonasi · ombor boshqaruv xonasi (12 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.js qayta hisoblaydi)

| Nima | Qiymat |
|---|---|
| LIKE '%qiziq%' bilan «qiziq deb yozilgan sharhlar» topish | 17 ta topildi, aniqlik 82,4%, eslab qolish 11,6% (to'g'ri 121 ta) |
| Sakkiz xil ma'no qidiruvi F1 o'rtachasi: faqat LIKE / lug'at / koordinata / uzunlikni saqlovchi ichki ko'paytma | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 nuqta, tortmalar indeksi nprobe 1·4 | qamrov 79.8%·99.8%, solishtirish 138·406 marta (to'liq 5 000 marta) |
| Graf indeksi ef 10 va 40 | Eslab qolish 97,2% va 99,7%, taqqoslash 111 va 204 |
| RAG to'g'ri javob (k 3, α 0,5): bo'lak 80, 150, 250 belgi | 81% · 94% · 94% |
| RAG k 1 to'g'ri savollar: faqat vektor / aralashtirish (α 0,3) | 10 / 13 (16 ta savol) |
| 24 o'lchovli 483 ta sharh koordinatasi, javon 16 ta, nprobe 1·4·8 (yuqori o'lchov tekshiruvi) | Eslab qolish 62,9%·85,0%·92,5% |
| To'g'ri bo'lakka qaragan diqqat (1, 2, 5 manba, o'quv uchun) | 85.7% · 55.7% · 49.5% |
| Ko'p qadamli 6 savol: faqat vektor (2 bo'lak) / GraphRAG (2 qadam) | 5 / 6 |
| Ikkinchi hafta reklama filtri F1: belgi o'xshashligi / koordinata | 0.818 / 0.963 (chegara birinchi hafta bo‘yicha sozlangan) |

## Ma'lumotlar va raqamlarni ko'rsatish tamoyili

- **Barcha ma'lumotlar virtual.** 8 ta film, 483 ta sharh, 139 ta SNS posti, virtual OTT «Lapflix» ko'rsatmalari 12 ta hujjat va 16 ta savol `code/make_data.py` yordamida yaratilgan. Har bir sharhda «nimani yaxshi/yomon dedi» belgisi bor, qidiruv shu bo'yicha baholanadi.
- **O'quv embeddinglari:** odam tomonidan ma'nosi belgilangan 289 ta so'z, 24 o'lchov (har bir o'lchovda "qiziqarli", "hissiy" kabi nom) — `code/lexicon.py`. Haqiqiy embedding modeli (384–1 536 o'lchov, nomsiz) mohiyatini ko'z bilan ko'rsatish uchun tushuntirish modeli. Inkor so'zlari ("emas", "-may") yonidagi so'zning "yaxshi-yomon" ma'nosini teskari qiladi. Bu lug'at laboratoriya ma'lumotlari uslubini hisobga olib tuzilgan, shuning uchun koordinata bo'yicha qidiruv ballari haqiqiy model yangi ma'lumotlarda qidirgandagidan yuqoriroq bo'lishi mumkin (tushuntirish uchun solishtirish).
- Sahifadagi barcha tajribalar `build/vlab.js` yordamida brauzerda hisoblanadi, xuddi shu hisob `code/analysis.js` tomonidan `data/results.json` ga yoziladi (matndagi raqamlarning asli).
- 4 va 5-boblarda **LLM matn yozadigan qismi oldindan yozilgan javoblar bilan taqlid qilinadi**. Topish, ball va to'g'ri javobni aniqlash esa haqiqiy hisob.
- 6-bobdagi **diqqat o'quv koordinatalari bilan taqlid qilingan tushuntirish**dir (Q = K = V, Q o'zgartirishi, uch bosh qoidasi va keyingi so'zning oldindan ehtimoli odamlar belgilagan taxmin). Vektor MB qidiruvi (model tashqarisida) va diqqat (model ichida) boshqa joyda ro'y berishi ta'kidlanadi.
- 7-bobdagi bilim grafi (45 nuqta, 37 fakt) va ontologiya (37 sinf) Lapflix ko'rsatma hujjatlaridan odamlar tomonidan ajratib olingan tushuntirish uchun (`code/make_graph.py`).
- 3-bobdagi 5 000 nuqta — tushuntirish uchun 2 o'lchovli nuqtalar bulutidir, grafik indeksi esa HNSW ning ikki qavatga soddalashtirilgan tushuntirish amalga oshirilishidir.
- Raqamlar o'quv misoli, haqiqiy xizmat boshqaruvi yoki investitsiya tavsiyasi emas.

## Papka

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Mualliflik huquqi

Qahramonlar (Doktor, yordamchi Haru, Tadqiqotchi pashsha, AbaBot, stajyor Sia, stajyor Moa, X1–X3) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Filmlar, sharhlar, SNS postlari va Lapflix hujjatlari shu laboratoriya yaratgan virtual ma'lumotlardir. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Лаборатория векторных БД — как хранить то, что не помещается в таблицу (vector_db_lab)

> Оценки фильмов легко поместить в таблицу, но где и как хранить «смысл» отзывов и постов в соцсетях, чтобы их можно было найти?

Ассистент Хару впервые проводит обучение стажёров. Хару, волнуясь, задаёт вопросы стажёрам Сие и Моа и ведёт занятие; если застревают, помогают Исследователь-дрозофила и АбаБот, а на каждом этапе Доктор подводит итог. X1–X3 в зрительном зале наблюдают и переживают за дрожащую Хару.
Начиная с ограничений реляционных БД (таблицы, SQL) и особенностей естественного языка, пять глав: эмбеддинги → индекс векторной БД → LLM и RAG → примеры из практики; два спецкурса (внимание и трансформер в 3D, косинусное сходство на практике, граф знаний и онтология); и практический полигон. В каждой главе 4–5 интерактивных инструментов (динамические панели, в главах 6 и 7 — 3D).

- Сайт: https://adminmrobo.github.io/vector_db_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/vector_db_lab
- Связанные курсы: [Проектирование баз данных](https://adminmrobo.github.io/data_base_design/) · [Искусственный интеллект и анализ естественных данных](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Область: искусственный интеллект (обработка естественного языка · эмбеддинги · векторный поиск · LLM · RAG)

Автор · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в меню в верхней части страницы или в баннере 🌐 в правом нижнем углу выберите язык. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | Этапы и инструменты | Поединок |
|---|---|---|---|
| Оглавление | `index.html` | Пояснение в 3 строках · персонажи и история · соответствие девяти инфографическим изображениям · предпросмотр (буквы против смысла) · счёт поединков · данные | — |
| 1 То, что не помещается в таблицу | `01_why_not_table.html` | 1-1 Практикум SQL · 1-2 Поиск LIKE · 1-3 Проектирование правил для тегов соцсетей · 1-4 Девять карточек признаков естественного языка | LIKE один против словаря синонимов → Ф Дрозофила побеждает |
| 2 Слова как координаты | `02_embedding.html` | 2-1 Подсчёт слов против координат смысла · 2-2 Разбор эмбеддингов + карта слов · 2-3 Две стрелки (три оси) · 2-4 Семантический поиск | Косинус против скалярного произведения без нормировки → Ф Дрозофила побеждает |
| 3 Векторный склад | `03_vector_store.html` | 3-1 Калькулятор записей и ёмкости · 3-2 Индекс-ящики (IVF) · 3-3 Граф поиска пути (HNSW) · 3-4 Фильтр по метаданным · 3-5 Где хранить | Полный перебор против IVF → Р АбаБот побеждает |
| 4 ИИ, который ищет и отвечает | `04_llm_rag.html` | 4-1 Маленькая языковая модель · LLM отвечает сам · 4-2 Симулятор RAG · 4-3 Лаборатория размера фрагментов · 4-4 Гибридный поиск · 4-5 Чек-лист устаревших документов | Только вектор против смеси смысла и букв → Ф Дрозофила побеждает |
| 5 Примеры из практики | `05_cases.html` | 5-1 Рекомендатель фильмов · 5-2 Пульт соцсетей (реклама, новые истории) · 5-3 Память чат-бота · 5-4 Помощник по решению о внедрении | Совпадение букв против координат → Р АбаБот побеждает |
| 6 Как LLM читает найденные материалы (спецкурс) | `06_attention_3d.html` | 6-1 3D-карта склада и строки промпта · 6-2 3D-спираль токенов и позиций · 6-3 3D-внимание (Q·K·V, преобразование Q) · 6-4 Трёхэтажная башня трансформера (три головы, каузальная маска) · 6-5 Выбор следующего слова | 2 источника против 5 → Ф Дрозофила побеждает |
| 7 Координаты и связи (спецкурс) | `07_graph_ontology.html` | 7-1 Распределение косинусных баллов и порог · 7-2 3D-граф знаний · 7-3 GraphRAG · 7-4 Онтология для границ и проверки правил · 7-5 Выбор инструмента под вопрос | Только вектор против GraphRAG → Р АбаБот побеждает |
| Последняя глава · Практический полигон | `practice/index.html` | Пульт Ляпфликс: поиск отзывов · RAG-окно службы поддержки · пульт соцсетей · кладовая (12 заданий) | — |

## Ключевые цифры (воспроизведение code/analysis.js)

| Что | Значение |
|---|---|
| Найти «интересные» отзывы через LIKE '%интересн%' | Найдено 17, точность 82,4%, полнота 11,6% (правильных 121) |
| Средний F1 по восьми смысловым поискам: один LIKE / словарь синонимов / поиск по координатам / скалярное произведение без нормировки | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 точек, индекс ящиков nprobe 1 и 4 | полнота 79,8% и 99,8%, сравнений 138 и 406 (полный перебор — 5 000) |
| Индекс-граф ef 10·40 | Полнота 97,2%·99,7%, сравнений 111·204 |
| Точность RAG (k 3, α 0,5): фрагменты 80·150·250 символов | 81% · 94% · 94% |
| Правильных при k 1: только вектор / смешивание (α 0,3) | 10 из 13 (16 вопросов) |
| 483 координаты отзывов в 24 измерениях, 16 ящиков, nprobe 1·4·8 (проверка многомерности) | Полнота 62,9%·85,0%·92,5% |
| Внимание, задержанное на правильном фрагменте (1·2·5 источников, учебный пример) | 85.7% · 55.7% · 49.5% |
| 6 вопросов с многошаговыми связями: только вектор (2 фрагмента) / GraphRAG (2 шага) | 5 / 6 |
| F1 фильтра рекламы на второй неделе: совпадение букв / координаты | 0.818 / 0.963 (порог подобран по первой неделе) |

## Данные и принципы показа цифр

- **Все данные вымышлены.** 8 фильмов, 483 отзыва, 139 постов в соцсетях, 12 документов поддержки вымышленного онлайн-кинотеатра «Ляпфликс» и 16 вопросов создаёт `code/make_data.py`. У каждого отзыва есть метка «что хвалили или ругали», по которой проверяется поиск.
- **Учебные эмбеддинги:** 289 слов, отобранных людьми, 24 измерения (у каждого есть название, например «развлечение» или «эмоции») — `code/lexicon.py`. Учебная модель, которая делает принцип эмбеддингов наглядным; настоящие модели (384–1 536 измерений) без названий осей. Отрицания («не», «~не») переворачивают «хорошо/плохо» соседнего слова. Словарь составлен под язык данных этой лаборатории, поэтому оценки поиска по координатам на незнакомых данных могут выглядеть мягче, чем у настоящей модели (учебное сравнение).
- Все эксперименты на странице считаются в браузере через `build/vlab.js`, и те же вычисления в `code/analysis.js` записывают результаты в `data/results.json` (источник цифр в тексте).
- В главах 4 и 5 **часть, где LLM пишет текст, имитируется заранее заготовленными ответами**. Поиск, баллы и определение правильности — настоящие вычисления.
- **Внимание в главе 6 — учебная имитация на координатах** (Q = K = V, преобразование Q, правило трёх голов и априорные вероятности следующего слова — допущения, заданные людьми). Поиск в векторной БД (вне модели) и внимание (внутри модели) происходят в разных местах; это подчёркнуто.
- Граф знаний главы 7 (45 узлов, 37 фактов) и онтология (37 классов) вручную извлечены из документов онлайн-кинотеатра «Ляпфликс» для объяснения (`code/make_graph.py`).
- Учебные 5 000 точек в главе 3 — двумерное облако, а граф — упрощённая двухслойная реализация HNSW.
- Цифры — учебные примеры и не являются рекомендацией по эксплуатации или инвестициям.

## Папка

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Пересоздать

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Авторские права

Права на имена и образы персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёр Сия, стажёр Моа, X1–X3) принадлежат Ан Сансуну, их нельзя использовать без разрешения. Фильмы, отзывы, посты в соцсетях и документы «Ляпфликс» — вымышленные данные этой лаборатории. Лицензию на текст страницы и код определяет автор.

---

<a id="vi"></a>

# Phòng thí nghiệm CSDL vector — cách lưu những gì không chứa được trong bảng (vector_db_lab)

> Điểm đánh giá phim thì đưa vào bảng được, nhưng «ý nghĩa» của đánh giá và bài SNS thì lưu ở đâu, thế nào để có thể tìm được?

Trợ lý Haru lần đầu phụ trách đào tạo thực tập sinh. Haru vừa hồi hộp vừa đặt câu hỏi cho thực tập sinh Sia và Moa để dẫn dắt buổi học; khi bị kẹt, Nhà nghiên cứu Ruồi giấm và AbaBot giúp bằng thí nghiệm, còn Tiến sĩ tổng kết từng bước. X1~X3 ở khán đài dõi theo và lo lắng cho Haru.
Bắt đầu từ giới hạn của CSDL quan hệ (bảng·SQL) và đặc điểm của dữ liệu ngôn ngữ tự nhiên, đi qua embedding → chỉ mục CSDL vector → LLM và RAG → ca thực tế trong năm chương, hai chương đặc biệt (attention·transformer 3D, cosine thực hành·đồ thị tri thức·ontology) và bài thực hành cuối. Mỗi chương có 4~5 công cụ thí nghiệm có thể thao tác trực tiếp (bảng động; chương 6·7 có cả 3D).

- Trang web: https://adminmrobo.github.io/vector_db_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/vector_db_lab
- Khóa học liên quan: [Thiết kế cơ sở dữ liệu](https://adminmrobo.github.io/data_base_design/) · [Phân tích dữ liệu AI và ngôn ngữ tự nhiên](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Lĩnh vực: Trí tuệ nhân tạo (xử lý ngôn ngữ tự nhiên · embedding · tìm kiếm vector · LLM · RAG)

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 chọn ngôn ngữ ở menu đầu trang hoặc trong biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bằng chữ (LIKE, từ đầu)

| ④ Quản lý kho | Tệp | Các bước và công cụ thí nghiệm | Đối đầu |
|---|---|---|---|
| Bằng chữ (LIKE, từ đầu) | `index.html` | Ba dòng hướng dẫn · nhân vật và câu chuyện · bảng đối chiếu chín hình minh họa · xem trước (chữ vs ý nghĩa) · thành tích đối đầu · dữ liệu | — |
| 1 Những gì bảng không chứa được | `01_why_not_table.html` | 1-1 Phòng thực hành SQL · 1-2 Máy tìm LIKE · 1-3 Thiết kế quy tắc thẻ SNS · 1-4 Chín thẻ đặc trưng ngôn ngữ tự nhiên | LIKE đơn thuần vs từ điển đồng nghĩa → F Ruồi giấm thắng |
| 2 Biến lời thành tọa độ | `02_embedding.html` | 2-1 Đếm từ vs tọa độ ý nghĩa · 2-2 Phòng mổ embedding + bản đồ từ · 2-3 Hai mũi tên (ba trục) · 2-4 Máy tìm kiếm ngữ nghĩa | Cosine vs tích vô hướng giữ nguyên độ dài → F Ruồi giấm thắng |
| 3 Kho vector | `03_vector_store.html` | 3-1 Máy tính bản ghi·dung lượng · 3-2 Chỉ mục ngăn kéo (IVF) · 3-3 Chỉ mục đường đi đồ thị (HNSW) · 3-4 Bộ lọc metadata · 3-5 Lưu ở đâu | So sánh toàn bộ vs IVF → R AbaBot thắng |
| 4 AI tìm rồi trả lời | `04_llm_rag.html` | 4-1 Mô hình ngôn ngữ nhỏ·LLM trả lời một mình · 4-2 Mô phỏng RAG · 4-3 Phòng thí nghiệm kích thước mảnh · 4-4 Tìm kiếm lai · 4-5 Danh sách kiểm tra tài liệu cũ | Chỉ vector vs trộn ý nghĩa+chữ → F Ruồi giấm thắng |
| 5 Ca thực tế | `05_cases.html` | 5-1 Máy gợi ý phim · 5-2 Phòng theo dõi SNS (quảng cáo·chuyện mới) · 5-3 Kho nhớ của chatbot · 5-4 Trợ lý quyết định áp dụng | Trùng chữ vs tọa độ → R AbaBot thắng |
| 6 LLM đọc tài liệu tìm được như thế nào (chương đặc biệt) | `06_attention_3d.html` | 6-1 Bản đồ kho 3D·dòng prompt · 6-2 Token·xoắn ốc vị trí 3D · 6-3 Attention 3D (Q·K·V, biến đổi Q) · 6-4 Tháp transformer 3 tầng (ba đầu, mặt nạ nhân quả) · 6-5 Chọn từ tiếp theo | 2 căn cứ vs 5 căn cứ → F Ruồi giấm thắng |
| 7 Tọa độ và quan hệ (chương đặc biệt) | `07_graph_ontology.html` | 7-1 Phân bố điểm cosine·ngưỡng · 7-2 Đồ thị tri thức 3D · 7-3 GraphRAG · 7-4 Dùng ontology để định phạm vi·kiểm tra quy tắc · 7-5 Chọn công cụ theo câu hỏi | Chỉ vector vs GraphRAG → R AbaBot thắng |
| Chương cuối · Bài thực hành | `practice/index.html` | Phòng điều hành Lapflix: quầy tìm kiếm đánh giá · quầy RAG trung tâm hỗ trợ · phòng theo dõi SNS · phòng quản lý kho (12 nhiệm vụ) | — |

## Các con số chính (tái hiện bằng code/analysis.js)

| Gì | Giá trị |
|---|---|
| Tìm «đánh giá nói là hay» bằng LIKE '%hay%' | Tìm được 17, độ chính xác 82,4%, recall 11,6% (121 đúng) |
| F1 trung bình tìm kiếm theo tám kiểu ý nghĩa: LIKE đơn thuần / từ điển đồng nghĩa / tìm kiếm tọa độ / tích vô hướng giữ độ dài | 0.442 / 0.831 / 0.842 / 0.719 |
| 5.000 điểm, chỉ mục ngăn kéo nprobe 1·4 | Recall 79,8%·99,8%, so sánh 138·406 lần (toàn bộ 5.000 lần) |
| Chỉ mục đồ thị ef 10·40 | Recall 97,2%·99,7%, so sánh 111·204 lần |
| Tỷ lệ đúng RAG (k 3, α 0,5): mảnh 80·150·250 ký tự | 81% · 94% · 94% |
| RAG k 1 câu đúng: chỉ vector / trộn (α 0,3) | 10 / 13 (16 câu hỏi) |
| 483 tọa độ đánh giá 24 chiều, ngăn kéo 16 cái nprobe 1·4·8 (kiểm tra chiều cao) | Recall 62,9%·85,0%·92,5% |
| Attention dừng ở mảnh đúng (1·2·5 căn cứ, giáo dục) | 85.7% · 55.7% · 49.5% |
| 6 câu hỏi nhiều bước: chỉ vector (2 mảnh) / GraphRAG (2 bước) | 5 / 6 |
| F1 lọc quảng cáo tuần hai: trùng chữ / tọa độ | 0.818 / 0.963 (ngưỡng chỉnh theo tuần đầu) |

## Nguyên tắc về dữ liệu và cách ghi số

- **Toàn bộ dữ liệu là giả.** 8 bộ phim, 483 đánh giá, 139 bài SNS, 12 tài liệu hướng dẫn của OTT ảo «Lapflix» và 16 câu hỏi được tạo bởi `code/make_data.py`. Mỗi đánh giá có nhãn «nó khen hay chê cái gì», dùng để chấm điểm tìm kiếm.
- **Embedding giáo dục:** 289 từ có ý nghĩa do con người xác định, 24 chiều (mỗi chiều có tên như «vui», «xúc động») — `code/lexicon.py`. Đây là phần giải thích được làm để thấy nguyên lý của embedding mô hình thực tế (384~1.536 chiều, không có tên). Từ phủ định («không», «chẳng») lật ngược «hay dở» của từ đứng ngay bên cạnh. Từ điển này được xây dựng dựa trên văn phong dữ liệu của phòng thí nghiệm, nên điểm tìm kiếm tọa độ có thể cao hơn khi mô hình thực tế tìm dữ liệu chưa từng gặp (so sánh mang tính giải thích).
- Mọi thí nghiệm trong trang được tính trực tiếp trên trình duyệt bằng `build/vlab.js`, và cùng phép tính đó được `code/analysis.js` lưu vào `data/results.json` (bản gốc của các con số trong bài).
- Ở chương 4·5, **phần LLM viết câu chữ được bắt chước bằng câu trả lời soạn sẵn**. Việc tìm kiếm·chấm điểm·phán đoán đúng sai là tính toán thực.
- Ở chương 6, **attention là phần giải thích bắt chước bằng tọa độ giáo dục** (Q = K = V, biến đổi Q, quy tắc ba đầu và xác suất từ tiếp theo là giả định do con người đặt). Chương này nhấn mạnh rằng tìm kiếm vector DB (bên ngoài mô hình) và attention (bên trong mô hình) diễn ra ở những nơi khác nhau.
- Đồ thị tri thức (45 điểm·37 sự thật) và ontology (37 lớp) ở chương 7 được con người trích xuất từ tài liệu của Lapflix để giải thích (`code/make_graph.py`).
- Các 5.000 điểm ở chương 3 là đám mây điểm 2 chiều để giải thích, còn chỉ mục đồ thị là bản triển khai HNSW rút gọn còn hai tầng để giải thích.
- Các con số là ví dụ giáo dục, không phải khuyến nghị vận hành hay đầu tư cho dịch vụ thực tế.

## Thư mục

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Tạo lại

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Bản quyền

Bản quyền tên và thiết lập·hình vẽ của nhân vật (Tiến sĩ·Trợ lý Haru·Nhà nghiên cứu Ruồi giấm·AbaBot·Thực tập sinh Sia·Thực tập sinh Moa·X1~X3) thuộc về Ahn Sangsun và không được dùng khi chưa có sự cho phép. Phim·đánh giá·bài SNS·tài liệu Lapflix là dữ liệu giả do phòng thí nghiệm này tạo ra. Giấy phép của nội dung trang và mã nguồn do tác giả quyết định.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 矢量数据库实验室 — 保存表格装不下的话语的方法 (vector_db_lab)

> 电影评分放进表格就行，但评论和 SNS 帖子的「意思」该存在哪里、怎样存才能找到？

助手夏鲁第一次负责实习生教学。夏鲁一边带着紧张的心情向实习生西娅、茉雅提问，一边主导课程；卡住的时候，果蝇研究员和算盘宝会用实验来帮忙；每个阶段博士都会进行总结。旁听席上的 X1~X3 担心着紧张的夏鲁，静静地看着。
从关系型数据库（表格·SQL）的局限和自然语言数据的特点出发，经过嵌入 → 向量数据库索引 → LLM 与 RAG → 现场案例共五章，加上特别讲座两章（注意力·Transformer 3D、余弦实战·知识图谱·本体），再到实战练习场。每一章都有 4~5 个可直接操作的实验工具（动态仪表盘，第 6、7 章含 3D）。

- 网站：https://adminmrobo.github.io/vector_db_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/vector_db_lab
- 相关课程：[数据库设计](https://adminmrobo.github.io/data_base_design/) · [人工智能与自然语言数据分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 领域：人工智能（自然语言处理 · 嵌入 · 向量搜索 · LLM · RAG）

作者 · 安尚善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会切换到该语言版本。若是直接通过译本网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 阶段与实验工具 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三行说明 · 角色与故事 · 信息图 9 幅图对照表 · 预览（文字 vs 意思） · 对决战绩 · 数据 | — |
| 1 表格装不下的话 | `01_why_not_table.html` | 1-1 SQL 实验室 · 1-2 LIKE 搜索器 · 1-3 SNS 标签规则设计器 · 1-4 自然语言特征卡 9 张 | 单纯 LIKE vs 同义词词典 → F 果蝇胜 |
| 2 把话语变成坐标 | `02_embedding.html` | 2-1 数词频 vs 意思坐标 · 2-2 嵌入解剖实验室 + 词地图 · 2-3 两根箭头（三种轴） · 2-4 语义搜索器 | 余弦 vs 保留长度的内积 → F 果蝇胜 |
| 3 向量仓库 | `03_vector_store.html` | 3-1 记录·容量计算器 · 3-2 抽屉索引（IVF） · 3-3 找路图（HNSW） · 3-4 元数据过滤 · 3-5 存在哪里？ | 全量比较 vs IVF → R 算盘宝胜 |
| 4 找来资料再回答的 AI | `04_llm_rag.html` | 4-1 小型语言模型·LLM 独自回答 · 4-2 RAG 模拟器 · 4-3 切片大小实验室 · 4-4 混合搜索 · 4-5 过时文档检查表 | 仅向量 vs 意思+字词混合 → F 果蝇胜 |
| 5 现场案例 | `05_cases.html` | 5-1 电影推荐器 · 5-2 SNS 监控室（广告·新话题） · 5-3 聊天机器人记忆仓库 · 5-4 引入判断助手 | 字词重叠 vs 坐标 → R 算盘宝胜 |
| 6 LLM 如何读取找到的资料（特别讲座） | `06_attention_3d.html` | 6-1 3D 仓库地图·提示行 · 6-2 词元·位置螺旋 3D · 6-3 注意力 3D（Q·K·V，Q 变换） · 6-4 Transformer 三层塔（三个头，因果掩码） · 6-5 选择下一个词 | 2 个依据 vs 5 个依据 → F 果蝇胜 |
| 7 坐标与关系（特别讲座） | `07_graph_ontology.html` | 7-1 余弦得分分布·阈值 · 7-2 知识图谱 3D · 7-3 GraphRAG · 7-4 用本体划定范围·规则检查 · 7-5 按问题选工具 | 仅向量 vs GraphRAG → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | Wrapflix 运营室：评论搜索窗口 · 客服 RAG 窗口 · SNS 监控室 · 仓库管理室（共 12 个任务） | — |

## 核心数字（由 code/analysis.js 复现）

| 内容 | 数值 |
|---|---|
| 用 LIKE '%好看%' 寻找「好看的评论」 | 找到 17 个，精确率 82.4%，召回率 11.6%（正确答案共 121 个） |
| 八种意思搜索的 F1 平均：单纯 LIKE / 同义词词典 / 坐标搜索 / 保留长度的内积 | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000个点，抽屉索引 nprobe 1·4 | 召回率 79.8%·99.8%，比较 138·406 次（全量 5,000 次） |
| 图索引 ef 10·40 | 召回率 97.2%·99.7%，比较 111·204 次 |
| RAG 正确率（k 3，α 0.5）：切片 80·150·250 字 | 81% · 94% · 94% |
| RAG k 1 答对的问题：仅向量 / 混合（α 0.3） | 10 / 13（共 16 个问题） |
| 24 维评论坐标 483 个，16 个抽屉 nprobe 1·4·8（高维确认） | 召回率 62.9%·85.0%·92.5% |
| 停留在正确切片上的注意力（1·2·5 个依据，教学用） | 85.7% · 55.7% · 49.5% |
| 6 个多步问题：仅向量（2 个切片） / GraphRAG（2 步） | 5 / 6 |
| 第二周广告过滤 F1：字词重叠 / 坐标 | 0.818 / 0.963（阈值按第一周校准） |

## 数据与数字的标注原则

- **所有数据均为虚构。** 8 部电影、483 条评论、139 条 SNS 帖子、虚构 OTT「Wrapflix」的 12 份说明文档和 16 个问题都由 `code/make_data.py` 生成。每条评论都带有「说了什么是好的/坏的」标签，用来为搜索打分。
- **教学用嵌入：** 人工定义了意思的289个词，24维（每一维都有“乐趣”“感动”等名字）—— `code/lexicon.py`。是为了让真实嵌入模型（384~1,536维，无名字）的原理可视化而做的说明用版本。“不”（“不”“没”）会反转相邻词的“好坏”。由于此词典是根据本实验室数据的用语制作的，坐标搜索得分可能比真实模型面对未见数据时偏高（仅作说明性比较）。
- 页面中的所有实验都通过 `build/vlab.js` 在浏览器中直接计算，同样的计算由 `code/analysis.js` 写入 `data/results.json`（正文数字的原始来源）。
- 在第 4、5 章中，**LLM 写句子的部分是以预先写好的答案模拟的**。检索、打分和正确判定是真实计算。
- 第 6 章的**注意力是用教学坐标模拟的说明用内容**（Q = K = V、Q 变换、三个头的规则以及下一个词的先验概率都是人为假设）。强调向量数据库搜索（模型之外）与注意力（模型之内）发生在不同的地方。
- 第 7 章的知识图谱（45 个点、37 条事实）和本体（37 个类）是从 Wrapflix 说明文档中人工提取的说明用内容（`code/make_graph.py`）。
- 第3章中的5,000个点是用于说明的二维点云，图索引是将 HNSW 简化为两层的说明用实现。
- 数字是教学示例，不构成实际服务运营或投资建议。

## 文件夹

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 版权

角色（博士、助手夏鲁、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安尚善所有，未经许可不得使用。电影、评论、SNS 帖子和 Wrapflix 文档是本实验室制作的虚构数据。页面正文和代码的许可条款由作者决定。

---

<a id="en"></a>

# Vector DB Lab — how to store words a table can't hold (vector_db_lab)

> Movie ratings fit in a table, but how and where do you store the "meaning" of reviews and SNS posts so you can search for them?

Assistant Haru leads an intern training session for the first time. Haru guides the class by posing questions to interns Sia and Moa; when they get stuck, the Fruit Fly Researcher and AbaBot help with experiments, and the Doctor summarizes at each step. From the gallery, X1–X3 watch, worried about the nervous Haru.
Starting from the limits of relational DBs (tables and SQL) and the nature of natural-language data, the course moves through embeddings → vector DB indexes → LLM and RAG → field cases in five chapters, two special chapters (attention and Transformer in 3D; cosine in practice, knowledge graphs, ontologies), and a practice arena. Every chapter has 4–5 interactive experiment tools (dynamic dashboards; Chapters 6–7 include 3D).

- Site: https://adminmrobo.github.io/vector_db_lab/index.en.html
- Repository: https://github.com/adminmrobo/vector_db_lab
- Related courses: [Database Design](https://adminmrobo.github.io/data_base_design/) · [AI and Natural-Language Data Analysis](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Field: Artificial intelligence (natural language processing · embeddings · vector search · LLM · RAG)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Add `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Stages and experiment tools | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · cast and story · correspondence table for nine infographic images · preview (letters vs. meaning) · showdown record · data | — |
| 1 Words a table can't hold | `01_why_not_table.html` | 1-1 SQL lab · 1-2 LIKE search tool · 1-3 SNS tag rule design tool · 1-4 nine natural-language feature cards | LIKE only vs. synonym dictionary → F Fruit Fly wins |
| 2 Words as coordinates | `02_embedding.html` | 2-1 Counting words vs. meaning coordinates · 2-2 embedding dissection lab + word map · 2-3 two arrows (three axes) · 2-4 semantic search tool | Cosine vs. raw-length dot product → F Fruit Fly wins |
| 3 The vector storage room | `03_vector_store.html` | 3-1 record and capacity calculator · 3-2 bucket index (IVF) · 3-3 route-finding graph (HNSW) · 3-4 metadata filter · 3-5 where should it be stored? | Full comparison vs. IVF → R AbaBot wins |
| 4 AI that searches and then answers | `04_llm_rag.html` | 4-1 tiny language model · LLM answering alone · 4-2 RAG simulator · 4-3 chunk-size lab · 4-4 hybrid search · 4-5 outdated-document checklist | Vectors only vs. meaning + text mixed → F Fruit Fly wins |
| 5 Field cases | `05_cases.html` | 5-1 movie recommender · 5-2 SNS war room (ads and new stories) · 5-3 chatbot memory storage room · 5-4 adoption judgment helper | Text overlap vs. coordinates → R AbaBot wins |
| 6 How an LLM reads what it finds (special) | `06_attention_3d.html` | 6-1 3D storage map and prompt lines · 6-2 token and position spiral in 3D · 6-3 attention in 3D (Q·K·V, Q transform) · 6-4 three-floor Transformer tower (three heads, causal mask) · 6-5 choosing the next word | 2 evidence pieces vs. 5 → F Fruit Fly wins |
| 7 Coordinates and relations (special) | `07_graph_ontology.html` | 7-1 cosine score distribution and thresholds · 7-2 knowledge graph in 3D · 7-3 GraphRAG · 7-4 scoping and rule checks with an ontology · 7-5 choosing a tool per question | Vectors only vs. GraphRAG → R AbaBot wins |
| Final chapter · Practice arena | `practice/index.html` | LapFlix operations room: review search desk · customer-support RAG desk · SNS war room · storage room (12 missions) | — |

## Key numbers (reproduced by code/analysis.js)

| What | Value |
|---|---|
| Finding "reviews that say it's fun" with LIKE '%fun%' | 17 found, precision 82.4%, recall 11.6% (121 correct) |
| Average F1 across eight meaning-based searches: LIKE only / synonym dictionary / coordinate search / raw-length dot product | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000 dots, drawer index nprobe 1 and 4 | Recall 79.8% and 99.8%, 138 and 406 comparisons (5,000 for a full scan) |
| Graph index ef 10·40 | Recall 97.2%·99.7%, comparisons 111·204 |
| RAG correct rate (k 3, α 0.5): chunks 80·150·250 characters | 81% · 94% · 94% |
| RAG questions correct at k 1: vectors only / mixed (α 0.3) | 10 / 13 (16 questions) |
| 483 24-dimensional review coordinates, 16 buckets nprobe 1·4·8 (high-dimension check) | Recall 62.9%·85.0%·92.5% |
| Attention that stayed on the correct chunk (1, 2, 5 evidence pieces, teaching example) | 85.7% · 55.7% · 49.5% |
| 6 multi-step questions: vectors only (2 chunks) / GraphRAG (2 steps) | 5 / 6 |
| Second-week ad-filter F1: text overlap / coordinates | 0.818 / 0.963 (threshold set using the first week) |

## Data and number-display principles

- **All data is fictional.** 8 movies, 483 reviews, 139 SNS posts, 12 documents of FAQ for the fictional OTT service "LapFlix," and 16 questions are generated by `code/make_data.py`. Each review has a label tag saying what it praised or criticized, which is how searches are graded.
- **Teaching embedding:** 289 words with meanings assigned by people, 24 dimensions (each named, such as "fun" or "moving") — `code/lexicon.py`. This is an explanatory model that makes the principle of real embedding models (384–1,536 dimensions, unnamed) visible. Negation ("not", "isn't") flips the good/bad sense of the adjacent word. Because this dictionary was built knowing the tone of this lab's data, coordinate-search scores may be more generous than a real model's on data it has never seen (for comparison purposes only).
- Every experiment on the page is computed directly in the browser by `build/vlab.js`, and the same computation is saved to `data/results.json` by `code/analysis.js` (the source of the numbers in the text).
- In Chapters 4 and 5, **the part where the LLM writes sentences is imitated with pre-written answers.** Searching, scoring, and judging correct answers are real calculations.
- The **attention in Chapter 6 is an explanatory imitation using teaching coordinates** (Q = K = V, the Q transform, the three-head rule, and the prior probability of the next word are assumptions set by hand). It points out that vector DB search (outside the model) and attention (inside the model) happen in different places.
- The knowledge graph (45 points, 37 facts) and ontology (37 classes) in Chapter 7 are explanatory examples drawn by hand from the LapFlix FAQ documents (`code/make_graph.py`).
- The 5,000 dots in chapter 3 are a 2D point cloud for illustration, and the graph index is a simplified illustrative implementation of HNSW with two layers.
- The numbers are teaching examples, not operating or investment advice for any real service.

## Folder

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Regenerate

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, X1–X3) are copyrighted by Ahn Sangsun and may not be used without permission. The movies, reviews, SNS posts, and LapFlix documents are fictional data created by this lab. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 矢量数据库实验室 — 保存表格装不下的话语的方法 (vector_db_lab)

> 电影评分放进表格就行，但评论和 SNS 帖子的「意思」该存在哪里、怎样存才能找到？

助手夏鲁第一次负责实习生教学。夏鲁一边带着紧张的心情向实习生西娅、茉雅提问，一边主导课程；卡住的时候，果蝇研究员和算盘宝会用实验来帮忙；每个阶段博士都会进行总结。旁听席上的 X1~X3 担心着紧张的夏鲁，静静地看着。
从关系型数据库（表格·SQL）的局限和自然语言数据的特点出发，经过嵌入 → 向量数据库索引 → LLM 与 RAG → 现场案例共五章，加上特别讲座两章（注意力·Transformer 3D、余弦实战·知识图谱·本体），再到实战练习场。每一章都有 4~5 个可直接操作的实验工具（动态仪表盘，第 6、7 章含 3D）。

- 网站：https://adminmrobo.github.io/vector_db_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/vector_db_lab
- 相关课程：[数据库设计](https://adminmrobo.github.io/data_base_design/) · [人工智能与自然语言数据分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 领域：人工智能（自然语言处理 · 嵌入 · 向量搜索 · LLM · RAG）

作者 · 安尚善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会切换到该语言版本。若是直接通过译本网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 阶段与实验工具 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三行说明 · 角色与故事 · 信息图 9 幅图对照表 · 预览（文字 vs 意思） · 对决战绩 · 数据 | — |
| 1 表格装不下的话 | `01_why_not_table.html` | 1-1 SQL 实验室 · 1-2 LIKE 搜索器 · 1-3 SNS 标签规则设计器 · 1-4 自然语言特征卡 9 张 | 单纯 LIKE vs 同义词词典 → F 果蝇胜 |
| 2 把话语变成坐标 | `02_embedding.html` | 2-1 数词频 vs 意思坐标 · 2-2 嵌入解剖实验室 + 词地图 · 2-3 两根箭头（三种轴） · 2-4 语义搜索器 | 余弦 vs 保留长度的内积 → F 果蝇胜 |
| 3 向量仓库 | `03_vector_store.html` | 3-1 记录·容量计算器 · 3-2 抽屉索引（IVF） · 3-3 找路图（HNSW） · 3-4 元数据过滤 · 3-5 存在哪里？ | 全量比较 vs IVF → R 算盘宝胜 |
| 4 找来资料再回答的 AI | `04_llm_rag.html` | 4-1 小型语言模型·LLM 独自回答 · 4-2 RAG 模拟器 · 4-3 切片大小实验室 · 4-4 混合搜索 · 4-5 过时文档检查表 | 仅向量 vs 意思+字词混合 → F 果蝇胜 |
| 5 现场案例 | `05_cases.html` | 5-1 电影推荐器 · 5-2 SNS 监控室（广告·新话题） · 5-3 聊天机器人记忆仓库 · 5-4 引入判断助手 | 字词重叠 vs 坐标 → R 算盘宝胜 |
| 6 LLM 如何读取找到的资料（特别讲座） | `06_attention_3d.html` | 6-1 3D 仓库地图·提示行 · 6-2 词元·位置螺旋 3D · 6-3 注意力 3D（Q·K·V，Q 变换） · 6-4 Transformer 三层塔（三个头，因果掩码） · 6-5 选择下一个词 | 2 个依据 vs 5 个依据 → F 果蝇胜 |
| 7 坐标与关系（特别讲座） | `07_graph_ontology.html` | 7-1 余弦得分分布·阈值 · 7-2 知识图谱 3D · 7-3 GraphRAG · 7-4 用本体划定范围·规则检查 · 7-5 按问题选工具 | 仅向量 vs GraphRAG → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | Wrapflix 运营室：评论搜索窗口 · 客服 RAG 窗口 · SNS 监控室 · 仓库管理室（共 12 个任务） | — |

## 核心数字（由 code/analysis.js 复现）

| 内容 | 数值 |
|---|---|
| 用 LIKE '%好看%' 寻找「好看的评论」 | 找到 17 个，精确率 82.4%，召回率 11.6%（正确答案共 121 个） |
| 八种意思搜索的 F1 平均：单纯 LIKE / 同义词词典 / 坐标搜索 / 保留长度的内积 | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000个点，抽屉索引 nprobe 1·4 | 召回率 79.8%·99.8%，比较 138·406 次（全量 5,000 次） |
| 图索引 ef 10·40 | 召回率 97.2%·99.7%，比较 111·204 次 |
| RAG 正确率（k 3，α 0.5）：切片 80·150·250 字 | 81% · 94% · 94% |
| RAG k 1 答对的问题：仅向量 / 混合（α 0.3） | 10 / 13（共 16 个问题） |
| 24 维评论坐标 483 个，16 个抽屉 nprobe 1·4·8（高维确认） | 召回率 62.9%·85.0%·92.5% |
| 停留在正确切片上的注意力（1·2·5 个依据，教学用） | 85.7% · 55.7% · 49.5% |
| 6 个多步问题：仅向量（2 个切片） / GraphRAG（2 步） | 5 / 6 |
| 第二周广告过滤 F1：字词重叠 / 坐标 | 0.818 / 0.963（阈值按第一周校准） |

## 数据与数字的标注原则

- **所有数据均为虚构。** 8 部电影、483 条评论、139 条 SNS 帖子、虚构 OTT「Wrapflix」的 12 份说明文档和 16 个问题都由 `code/make_data.py` 生成。每条评论都带有「说了什么是好的/坏的」标签，用来为搜索打分。
- **教学用嵌入：** 人工定义了意思的289个词，24维（每一维都有“乐趣”“感动”等名字）—— `code/lexicon.py`。是为了让真实嵌入模型（384~1,536维，无名字）的原理可视化而做的说明用版本。“不”（“不”“没”）会反转相邻词的“好坏”。由于此词典是根据本实验室数据的用语制作的，坐标搜索得分可能比真实模型面对未见数据时偏高（仅作说明性比较）。
- 页面中的所有实验都通过 `build/vlab.js` 在浏览器中直接计算，同样的计算由 `code/analysis.js` 写入 `data/results.json`（正文数字的原始来源）。
- 在第 4、5 章中，**LLM 写句子的部分是以预先写好的答案模拟的**。检索、打分和正确判定是真实计算。
- 第 6 章的**注意力是用教学坐标模拟的说明用内容**（Q = K = V、Q 变换、三个头的规则以及下一个词的先验概率都是人为假设）。强调向量数据库搜索（模型之外）与注意力（模型之内）发生在不同的地方。
- 第 7 章的知识图谱（45 个点、37 条事实）和本体（37 个类）是从 Wrapflix 说明文档中人工提取的说明用内容（`code/make_graph.py`）。
- 第3章中的5,000个点是用于说明的二维点云，图索引是将 HNSW 简化为两层的说明用实现。
- 数字是教学示例，不构成实际服务运营或投资建议。

## 文件夹

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 版权

角色（博士、助手夏鲁、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安尚善所有，未经许可不得使用。电影、评论、SNS 帖子和 Wrapflix 文档是本实验室制作的虚构数据。页面正文和代码的许可条款由作者决定。

---

<a id="ja"></a>

# ベクトルDB研究室 — 表に収まらない言葉を保存する方法 (vector_db_lab)

> 映画の評価は表に入れればいいけど、レビューやSNSの投稿の「意味」はどこにどう保存すれば探せるだろう？

助手のハルが初めてインターン教育を任されました。ハルは緊張しながらインターンのシアとモアに質問を投げかけ、授業を進めます。詰まるとショウジョウバエ研究員とアバボットが実験で助け、各段階で博士がまとめます。観客席のX1〜X3は震えるハルを心配しながら見守っています。
リレーショナルDB（表・SQL）の限界と自然言語データの特徴から出発し、埋め込み → ベクトルDBの索引 → LLMとRAG → 現場の事例まで5つの章、特別講義2つ（アテンション・トランスフォーマーの3D、コサインの実戦・知識グラフ・オントロジー）、そして実戦演習場へ進みます。どの章にも自分で動かせる実験ツール（動的ダッシュボード、6・7章では3Dを含む）が4〜5個ずつあります。

- サイト：https://adminmrobo.github.io/vector_db_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/vector_db_lab
- 関連講座：[データベース設計](https://adminmrobo.github.io/data_base_design/) · [人工知能と自然言語データ分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 分野：人工知能（自然言語処理 · 埋め込み · ベクトル検索 · LLM · RAG）

著 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階と実験ツール | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行のご案内 · 登場人物と物語 · イラスト9点の対応表 · 先取り（文字 vs 意味） · 対決の戦績 · データ | — |
| 1 表に収まらない言葉 | `01_why_not_table.html` | 1-1 SQL実習室 · 1-2 LIKE検索機 · 1-3 SNSタグのルール設計機 · 1-4 自然言語の特徴カード9枚 | LIKE ひとつ vs 同義語辞書 → F ショウジョウバエの勝ち |
| 2 言葉を座標にする | `02_embedding.html` | 2-1 単語を数える vs 意味の座標 · 2-2 埋め込み解剖室＋単語の地図 · 2-3 矢印2本（3つの軸） · 2-4 意味検索機 | コサイン vs 長さのままの内積 → F ショウジョウバエの勝ち |
| 3 ベクトルの倉庫 | `03_vector_store.html` | 3-1 レコード・容量計算機 · 3-2 引き出し索引（IVF） · 3-3 道しるべグラフ（HNSW） · 3-4 メタデータフィルタ · 3-5 どこに保存するか | 全数比較 vs IVF → R アバボットの勝ち |
| 4 探して答えるAI | `04_llm_rag.html` | 4-1 小さな言語モデル・LLM一人で答える · 4-2 RAGシミュレーター · 4-3 かけらのサイズ実験室 · 4-4 ハイブリッド検索 · 4-5 古い文書のチェックリスト | ベクトルだけ vs 意味＋文字の混合 → F ショウジョウバエの勝ち |
| 5 現場の事例 | `05_cases.html` | 5-1 映画おすすめ機 · 5-2 SNS対策室（広告・新しい話題） · 5-3 チャットボットの記憶倉庫 · 5-4 導入判断ヘルパー | 文字の重なり vs 座標 → R アバボットの勝ち |
| 6 LLMは見つけた資料をどう読むか（特別講義） | `06_attention_3d.html` | 6-1 3D倉庫の地図・プロンプトの行 · 6-2 トークンと位置のらせん3D · 6-3 アテンション3D（Q・K・V、Q変換） · 6-4 トランスフォーマー3層の塔（頭3つ、因果マスク） · 6-5 次の言葉を選ぶ | 根拠2つ vs 5つ → F ショウジョウバエの勝ち |
| 7 座標と関係（特別講義） | `07_graph_ontology.html` | 7-1 コサインのスコア分布・基準 · 7-2 知識グラフ3D · 7-3 GraphRAG · 7-4 オントロジーで範囲を決める・ルールチェック · 7-5 質問ごとのツール選び | ベクトルだけ vs GraphRAG → R アバボットの勝ち |
| 最後の章 · 実戦演習場 | `practice/index.html` | ラップフリックス運営室：レビュー検索窓口 · カスタマーセンターRAG窓口 · SNS対策室 · 倉庫管理室（ミッション12個） | — |

## 核心の数字（code/analysis.js で再現）

| 何を | 値 |
|---|---|
| LIKE '%面白%' で「面白いというレビュー」を探す | 17件見つけ、適合率82.4%、再現率11.6%（正解121件） |
| 8通りの意味検索のF1平均：LIKE ひとつ / 同義語辞書 / 座標検索 / 長さのままの内積 | 0.442 / 0.831 / 0.842 / 0.719 |
| 点5,000件、引き出し索引 nprobe 1・4 | 再現率79.8%・99.8%、比較138・406回（全数は5,000回） |
| グラフ索引 ef 10・40 | 再現率97.2%・99.7%、比較111・204回 |
| RAGの正解率（k 3、α 0.5）：かけら 80・150・250字 | 81% · 94% · 94% |
| RAG k 1で正解した質問：ベクトルだけ / 混合（α 0.3） | 10 / 13（質問16件） |
| 24次元のレビュー座標483件、引き出し16個 nprobe 1・4・8（高次元の確認） | 再現率 62.9%・85.0%・92.5% |
| 正解のかけらに留まったアテンション（根拠1・2・5個、教育用） | 85.7% · 55.7% · 49.5% |
| 複数ステップの質問6件：ベクトルだけ（かけら2個）/ GraphRAG（2ステップ） | 5 / 6 |
| 2週目の広告除外のF1：文字の重なり / 座標 | 0.818 / 0.963（基準は最初の週に合わせた） |

## データと数字の表示の原則

- **すべてのデータは架空です。** 映画8本、レビュー483件、SNS投稿139件、架空のOTT「ラップフリックス」の案内文書12件と質問16件を `code/make_data.py` が作ります。レビューごとに「何を良い・悪いと言ったか」のラベルがあり、検索を採点します。
- **教育用埋め込み:** 人が意味を決めた289個の単語、24次元(各次元に「面白さ」「感動」などの名前) — `code/lexicon.py`。実際の埋め込みモデル(384〜1,536次元、名前なし)の原理を目で見えるようにした説明用です。否定語(「ない」「〜ず」)は、すぐ隣の単語の「良し悪し」をひっくり返します。この辞書はこの研究室のデータの言い回しを知ったうえで作ったので、座標検索のスコアは、実際のモデルが初めて見るデータを探すときより甘くなることがあります(説明用の比較)。
- ページ内のすべての実験は `build/vlab.js` でブラウザ上で直接計算し、同じ計算を `code/analysis.js` が `data/results.json` に残します（本文の数字の原本）。
- 4・5章で**LLMが文章を書く部分は、あらかじめ書いておいた答えでまねています**。探すこと・スコアリング・正解判定は実際の計算です。
- 6章の**アテンションは教育用の座標でまねた説明用**です（Q = K = V、Q変換・3つのヘッドの規則・次の言葉の事前確率は人が決めた仮定）。ベクトルDBの検索（モデルの外）とアテンション（モデルの中）は別の場所で起こることを示しています。
- 7章の知識グラフ（点45個・事実37個）とオントロジー（クラス37個）は、ラップフリックスの案内文書から人が抜き出した説明用です（`code/make_graph.py`）。
- 3章の点5,000個は説明用の2次元の点の雲で、グラフ索引はHNSWを2層に減らした説明用の実装です。
- 数字は教育用の例であり、実際のサービス運用や投資の助言ではありません。

## フォルダ

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 著作権

キャラクター(博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3)の名前・設定・イラストの著作権はAhn Sangsunにあり、無断で使うことはできません。映画・レビュー・SNSの投稿・ラップフリックスの文書は、この研究室が作った架空のデータです。ページ本文とコードのライセンスは著者が定めます。

---

<a id="uz"></a>

# Vektor MB laboratoriyasi — jadvalga sig'maydigan so'zni qanday saqlash (vector_db_lab)

> Film yulduzlarini jadvalga yozish oson, lekin sharh va SNS postlarining «ma'nosi»ni qayerda va qanday saqlab, topish mumkin?

Yordamchi Haru birinchi marta stajyorlarni o'qitishni o'z zimmasiga oldi. Haru hayajonda Sia va Moa stajyorlariga savol berib darsni olib boradi, qiynalganda Tadqiqotchi pashsha va AbaBot tajriba bilan yordam beradi, har bosqichda Doktor xulosa chiqaradi. Tomoshabinlar X1–X3 hayajonlangan Harudan xavotirda kuzatadilar.
Relyatsion DB (jadval, SQL) cheklovlaridan va tabiiy til ma'lumotlarining xususiyatlaridan boshlab: embedding → vektor MB indeksi → LLM va RAG → real holatlar, so'ng ikki maxsus bob (diqqat va transformer 3D; kosinus amaliyoti, bilim grafi va ontologiya) va amaliy mashqqa o'tiladi. Har bobda o'zingiz boshqaradigan 4–5 ta tajriba vositasi bor (dinamik panel; 6 va 7-boblarda 3D ham).

- Sayt: https://adminmrobo.github.io/vector_db_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/vector_db_lab
- Bog'liq kurslar: [Ma'lumotlar bazasini loyihalash](https://adminmrobo.github.io/data_base_design/) · [Sun'iy intellekt va tabiiy til ma'lumotlarini tahlil qilish](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Soha: sun'iy intellekt (tabiiy tilni qayta ishlash · embedding · vektor qidiruvi · LLM · RAG)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda o'qiladi.

- Tanlash: sahifa tepasidagi menyudagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqichlar va tajriba vositalari | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qatorli yo'riqnoma · qahramonlar va hikoya · infografika rasmlarining to'qqiz talik moslik jadvali · oldindan ko'rish (matn va ma'no) · bellashuv natijalari · ma'lumotlar | — |
| 1 Jadvalga sig'maydigan so'z | `01_why_not_table.html` | 1-1 SQL mashq xonasi · 1-2 LIKE qidiruvchi · 1-3 SNS teg qoidasi loyihalovchisi · 1-4 tabiiy til xususiyatlari kartasi (9 ta) | Faqat LIKE va lug'at → F Tadqiqotchi pashsha g'olib |
| 2 So'zni koordinataga | `02_embedding.html` | 2-1 so'zlarni sanash va ma'no koordinatasi · 2-2 embedding tahlil xonasi + so'z xaritasi · 2-3 ikki strelka (uch o'lcham) · 2-4 ma'noli qidiruvchi | Kosinus va uzunlikni saqlovchi ichki ko'paytma → F Tadqiqotchi pashsha g'olib |
| 3 Vektor ombori | `03_vector_store.html` | 3-1 yozuv va hajm hisoblagichi · 3-2 javon indeksi (IVF) · 3-3 yo'l topish grafi (HNSW) · 3-4 metama'lumot filtri · 3-5 qayerda saqlash | To'liq taqqoslash va IVF → R AbaBot g'olib |
| 4 Topib javob beradigan AI | `04_llm_rag.html` | 4-1 kichik til modeli · LLM yakka javob beradi · 4-2 RAG simulyatori · 4-3 bo'lak o'lchami tajribasi · 4-4 gibrid qidiruv · 4-5 eski hujjatlar tekshiruvi | Faqat vektor va ma'no+belgini aralashtirish → F Tadqiqotchi pashsha g'olib |
| 5 Real holatlar | `05_cases.html` | 5-1 film tavsiyachi · 5-2 SNS holat xonasi (reklama, yangi hikoya) · 5-3 chatbot xotira ombori · 5-4 joriy etish baholovchisi | Belgi o'xshashligi va koordinata → R AbaBot g'olib |
| 6 LLM topilgan ma'lumotni qanday o'qiydi (maxsus bob) | `06_attention_3d.html` | 6-1 3D ombor xaritasi va so'rov qatorlari · 6-2 token va pozitsiya spiral 3D · 6-3 diqqat 3D (Q·K·V, Q o'zgartirish) · 6-4 transformer 3 qavatli minora (uch bosh, sababiy maska) · 6-5 keyingi so'zni tanlash | 2 manba va 5 manba → F Tadqiqotchi pashsha g'olib |
| 7 Koordinatalar va munosabatlar (maxsus bob) | `07_graph_ontology.html` | 7-1 kosinus ball taqsimoti va chegara · 7-2 bilim grafi 3D · 7-3 GraphRAG · 7-4 ontologiya bilan doira va qoida tekshiruvi · 7-5 savolga qarab vosita tanlash | Faqat vektor va GraphRAG → R AbaBot g'olib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Lapflix boshqaruv xonasi: sharh qidiruv oynasi · mijozlar markazi RAG oynasi · SNS holat xonasi · ombor boshqaruv xonasi (12 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.js qayta hisoblaydi)

| Nima | Qiymat |
|---|---|
| LIKE '%qiziq%' bilan «qiziq deb yozilgan sharhlar» topish | 17 ta topildi, aniqlik 82,4%, eslab qolish 11,6% (to'g'ri 121 ta) |
| Sakkiz xil ma'no qidiruvi F1 o'rtachasi: faqat LIKE / lug'at / koordinata / uzunlikni saqlovchi ichki ko'paytma | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 nuqta, tortmalar indeksi nprobe 1·4 | qamrov 79.8%·99.8%, solishtirish 138·406 marta (to'liq 5 000 marta) |
| Graf indeksi ef 10 va 40 | Eslab qolish 97,2% va 99,7%, taqqoslash 111 va 204 |
| RAG to'g'ri javob (k 3, α 0,5): bo'lak 80, 150, 250 belgi | 81% · 94% · 94% |
| RAG k 1 to'g'ri savollar: faqat vektor / aralashtirish (α 0,3) | 10 / 13 (16 ta savol) |
| 24 o'lchovli 483 ta sharh koordinatasi, javon 16 ta, nprobe 1·4·8 (yuqori o'lchov tekshiruvi) | Eslab qolish 62,9%·85,0%·92,5% |
| To'g'ri bo'lakka qaragan diqqat (1, 2, 5 manba, o'quv uchun) | 85.7% · 55.7% · 49.5% |
| Ko'p qadamli 6 savol: faqat vektor (2 bo'lak) / GraphRAG (2 qadam) | 5 / 6 |
| Ikkinchi hafta reklama filtri F1: belgi o'xshashligi / koordinata | 0.818 / 0.963 (chegara birinchi hafta bo‘yicha sozlangan) |

## Ma'lumotlar va raqamlarni ko'rsatish tamoyili

- **Barcha ma'lumotlar virtual.** 8 ta film, 483 ta sharh, 139 ta SNS posti, virtual OTT «Lapflix» ko'rsatmalari 12 ta hujjat va 16 ta savol `code/make_data.py` yordamida yaratilgan. Har bir sharhda «nimani yaxshi/yomon dedi» belgisi bor, qidiruv shu bo'yicha baholanadi.
- **O'quv embeddinglari:** odam tomonidan ma'nosi belgilangan 289 ta so'z, 24 o'lchov (har bir o'lchovda "qiziqarli", "hissiy" kabi nom) — `code/lexicon.py`. Haqiqiy embedding modeli (384–1 536 o'lchov, nomsiz) mohiyatini ko'z bilan ko'rsatish uchun tushuntirish modeli. Inkor so'zlari ("emas", "-may") yonidagi so'zning "yaxshi-yomon" ma'nosini teskari qiladi. Bu lug'at laboratoriya ma'lumotlari uslubini hisobga olib tuzilgan, shuning uchun koordinata bo'yicha qidiruv ballari haqiqiy model yangi ma'lumotlarda qidirgandagidan yuqoriroq bo'lishi mumkin (tushuntirish uchun solishtirish).
- Sahifadagi barcha tajribalar `build/vlab.js` yordamida brauzerda hisoblanadi, xuddi shu hisob `code/analysis.js` tomonidan `data/results.json` ga yoziladi (matndagi raqamlarning asli).
- 4 va 5-boblarda **LLM matn yozadigan qismi oldindan yozilgan javoblar bilan taqlid qilinadi**. Topish, ball va to'g'ri javobni aniqlash esa haqiqiy hisob.
- 6-bobdagi **diqqat o'quv koordinatalari bilan taqlid qilingan tushuntirish**dir (Q = K = V, Q o'zgartirishi, uch bosh qoidasi va keyingi so'zning oldindan ehtimoli odamlar belgilagan taxmin). Vektor MB qidiruvi (model tashqarisida) va diqqat (model ichida) boshqa joyda ro'y berishi ta'kidlanadi.
- 7-bobdagi bilim grafi (45 nuqta, 37 fakt) va ontologiya (37 sinf) Lapflix ko'rsatma hujjatlaridan odamlar tomonidan ajratib olingan tushuntirish uchun (`code/make_graph.py`).
- 3-bobdagi 5 000 nuqta — tushuntirish uchun 2 o'lchovli nuqtalar bulutidir, grafik indeksi esa HNSW ning ikki qavatga soddalashtirilgan tushuntirish amalga oshirilishidir.
- Raqamlar o'quv misoli, haqiqiy xizmat boshqaruvi yoki investitsiya tavsiyasi emas.

## Papka

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Mualliflik huquqi

Qahramonlar (Doktor, yordamchi Haru, Tadqiqotchi pashsha, AbaBot, stajyor Sia, stajyor Moa, X1–X3) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Filmlar, sharhlar, SNS postlari va Lapflix hujjatlari shu laboratoriya yaratgan virtual ma'lumotlardir. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Лаборатория векторных БД — как хранить то, что не помещается в таблицу (vector_db_lab)

> Оценки фильмов легко поместить в таблицу, но где и как хранить «смысл» отзывов и постов в соцсетях, чтобы их можно было найти?

Ассистент Хару впервые проводит обучение стажёров. Хару, волнуясь, задаёт вопросы стажёрам Сие и Моа и ведёт занятие; если застревают, помогают Исследователь-дрозофила и АбаБот, а на каждом этапе Доктор подводит итог. X1–X3 в зрительном зале наблюдают и переживают за дрожащую Хару.
Начиная с ограничений реляционных БД (таблицы, SQL) и особенностей естественного языка, пять глав: эмбеддинги → индекс векторной БД → LLM и RAG → примеры из практики; два спецкурса (внимание и трансформер в 3D, косинусное сходство на практике, граф знаний и онтология); и практический полигон. В каждой главе 4–5 интерактивных инструментов (динамические панели, в главах 6 и 7 — 3D).

- Сайт: https://adminmrobo.github.io/vector_db_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/vector_db_lab
- Связанные курсы: [Проектирование баз данных](https://adminmrobo.github.io/data_base_design/) · [Искусственный интеллект и анализ естественных данных](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Область: искусственный интеллект (обработка естественного языка · эмбеддинги · векторный поиск · LLM · RAG)

Автор · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в меню в верхней части страницы или в баннере 🌐 в правом нижнем углу выберите язык. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | Этапы и инструменты | Поединок |
|---|---|---|---|
| Оглавление | `index.html` | Пояснение в 3 строках · персонажи и история · соответствие девяти инфографическим изображениям · предпросмотр (буквы против смысла) · счёт поединков · данные | — |
| 1 То, что не помещается в таблицу | `01_why_not_table.html` | 1-1 Практикум SQL · 1-2 Поиск LIKE · 1-3 Проектирование правил для тегов соцсетей · 1-4 Девять карточек признаков естественного языка | LIKE один против словаря синонимов → Ф Дрозофила побеждает |
| 2 Слова как координаты | `02_embedding.html` | 2-1 Подсчёт слов против координат смысла · 2-2 Разбор эмбеддингов + карта слов · 2-3 Две стрелки (три оси) · 2-4 Семантический поиск | Косинус против скалярного произведения без нормировки → Ф Дрозофила побеждает |
| 3 Векторный склад | `03_vector_store.html` | 3-1 Калькулятор записей и ёмкости · 3-2 Индекс-ящики (IVF) · 3-3 Граф поиска пути (HNSW) · 3-4 Фильтр по метаданным · 3-5 Где хранить | Полный перебор против IVF → Р АбаБот побеждает |
| 4 ИИ, который ищет и отвечает | `04_llm_rag.html` | 4-1 Маленькая языковая модель · LLM отвечает сам · 4-2 Симулятор RAG · 4-3 Лаборатория размера фрагментов · 4-4 Гибридный поиск · 4-5 Чек-лист устаревших документов | Только вектор против смеси смысла и букв → Ф Дрозофила побеждает |
| 5 Примеры из практики | `05_cases.html` | 5-1 Рекомендатель фильмов · 5-2 Пульт соцсетей (реклама, новые истории) · 5-3 Память чат-бота · 5-4 Помощник по решению о внедрении | Совпадение букв против координат → Р АбаБот побеждает |
| 6 Как LLM читает найденные материалы (спецкурс) | `06_attention_3d.html` | 6-1 3D-карта склада и строки промпта · 6-2 3D-спираль токенов и позиций · 6-3 3D-внимание (Q·K·V, преобразование Q) · 6-4 Трёхэтажная башня трансформера (три головы, каузальная маска) · 6-5 Выбор следующего слова | 2 источника против 5 → Ф Дрозофила побеждает |
| 7 Координаты и связи (спецкурс) | `07_graph_ontology.html` | 7-1 Распределение косинусных баллов и порог · 7-2 3D-граф знаний · 7-3 GraphRAG · 7-4 Онтология для границ и проверки правил · 7-5 Выбор инструмента под вопрос | Только вектор против GraphRAG → Р АбаБот побеждает |
| Последняя глава · Практический полигон | `practice/index.html` | Пульт Ляпфликс: поиск отзывов · RAG-окно службы поддержки · пульт соцсетей · кладовая (12 заданий) | — |

## Ключевые цифры (воспроизведение code/analysis.js)

| Что | Значение |
|---|---|
| Найти «интересные» отзывы через LIKE '%интересн%' | Найдено 17, точность 82,4%, полнота 11,6% (правильных 121) |
| Средний F1 по восьми смысловым поискам: один LIKE / словарь синонимов / поиск по координатам / скалярное произведение без нормировки | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 точек, индекс ящиков nprobe 1 и 4 | полнота 79,8% и 99,8%, сравнений 138 и 406 (полный перебор — 5 000) |
| Индекс-граф ef 10·40 | Полнота 97,2%·99,7%, сравнений 111·204 |
| Точность RAG (k 3, α 0,5): фрагменты 80·150·250 символов | 81% · 94% · 94% |
| Правильных при k 1: только вектор / смешивание (α 0,3) | 10 из 13 (16 вопросов) |
| 483 координаты отзывов в 24 измерениях, 16 ящиков, nprobe 1·4·8 (проверка многомерности) | Полнота 62,9%·85,0%·92,5% |
| Внимание, задержанное на правильном фрагменте (1·2·5 источников, учебный пример) | 85.7% · 55.7% · 49.5% |
| 6 вопросов с многошаговыми связями: только вектор (2 фрагмента) / GraphRAG (2 шага) | 5 / 6 |
| F1 фильтра рекламы на второй неделе: совпадение букв / координаты | 0.818 / 0.963 (порог подобран по первой неделе) |

## Данные и принципы показа цифр

- **Все данные вымышлены.** 8 фильмов, 483 отзыва, 139 постов в соцсетях, 12 документов поддержки вымышленного онлайн-кинотеатра «Ляпфликс» и 16 вопросов создаёт `code/make_data.py`. У каждого отзыва есть метка «что хвалили или ругали», по которой проверяется поиск.
- **Учебные эмбеддинги:** 289 слов, отобранных людьми, 24 измерения (у каждого есть название, например «развлечение» или «эмоции») — `code/lexicon.py`. Учебная модель, которая делает принцип эмбеддингов наглядным; настоящие модели (384–1 536 измерений) без названий осей. Отрицания («не», «~не») переворачивают «хорошо/плохо» соседнего слова. Словарь составлен под язык данных этой лаборатории, поэтому оценки поиска по координатам на незнакомых данных могут выглядеть мягче, чем у настоящей модели (учебное сравнение).
- Все эксперименты на странице считаются в браузере через `build/vlab.js`, и те же вычисления в `code/analysis.js` записывают результаты в `data/results.json` (источник цифр в тексте).
- В главах 4 и 5 **часть, где LLM пишет текст, имитируется заранее заготовленными ответами**. Поиск, баллы и определение правильности — настоящие вычисления.
- **Внимание в главе 6 — учебная имитация на координатах** (Q = K = V, преобразование Q, правило трёх голов и априорные вероятности следующего слова — допущения, заданные людьми). Поиск в векторной БД (вне модели) и внимание (внутри модели) происходят в разных местах; это подчёркнуто.
- Граф знаний главы 7 (45 узлов, 37 фактов) и онтология (37 классов) вручную извлечены из документов онлайн-кинотеатра «Ляпфликс» для объяснения (`code/make_graph.py`).
- Учебные 5 000 точек в главе 3 — двумерное облако, а граф — упрощённая двухслойная реализация HNSW.
- Цифры — учебные примеры и не являются рекомендацией по эксплуатации или инвестициям.

## Папка

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Пересоздать

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Авторские права

Права на имена и образы персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёр Сия, стажёр Моа, X1–X3) принадлежат Ан Сансуну, их нельзя использовать без разрешения. Фильмы, отзывы, посты в соцсетях и документы «Ляпфликс» — вымышленные данные этой лаборатории. Лицензию на текст страницы и код определяет автор.

---

<a id="vi"></a>

# Phòng thí nghiệm CSDL vector — cách lưu những gì không chứa được trong bảng (vector_db_lab)

> Điểm đánh giá phim thì đưa vào bảng được, nhưng «ý nghĩa» của đánh giá và bài SNS thì lưu ở đâu, thế nào để có thể tìm được?

Trợ lý Haru lần đầu phụ trách đào tạo thực tập sinh. Haru vừa hồi hộp vừa đặt câu hỏi cho thực tập sinh Sia và Moa để dẫn dắt buổi học; khi bị kẹt, Nhà nghiên cứu Ruồi giấm và AbaBot giúp bằng thí nghiệm, còn Tiến sĩ tổng kết từng bước. X1~X3 ở khán đài dõi theo và lo lắng cho Haru.
Bắt đầu từ giới hạn của CSDL quan hệ (bảng·SQL) và đặc điểm của dữ liệu ngôn ngữ tự nhiên, đi qua embedding → chỉ mục CSDL vector → LLM và RAG → ca thực tế trong năm chương, hai chương đặc biệt (attention·transformer 3D, cosine thực hành·đồ thị tri thức·ontology) và bài thực hành cuối. Mỗi chương có 4~5 công cụ thí nghiệm có thể thao tác trực tiếp (bảng động; chương 6·7 có cả 3D).

- Trang web: https://adminmrobo.github.io/vector_db_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/vector_db_lab
- Khóa học liên quan: [Thiết kế cơ sở dữ liệu](https://adminmrobo.github.io/data_base_design/) · [Phân tích dữ liệu AI và ngôn ngữ tự nhiên](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Lĩnh vực: Trí tuệ nhân tạo (xử lý ngôn ngữ tự nhiên · embedding · tìm kiếm vector · LLM · RAG)

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 chọn ngôn ngữ ở menu đầu trang hoặc trong biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bằng chữ (LIKE, từ đầu)

| ④ Quản lý kho | Tệp | Các bước và công cụ thí nghiệm | Đối đầu |
|---|---|---|---|
| Bằng chữ (LIKE, từ đầu) | `index.html` | Ba dòng hướng dẫn · nhân vật và câu chuyện · bảng đối chiếu chín hình minh họa · xem trước (chữ vs ý nghĩa) · thành tích đối đầu · dữ liệu | — |
| 1 Những gì bảng không chứa được | `01_why_not_table.html` | 1-1 Phòng thực hành SQL · 1-2 Máy tìm LIKE · 1-3 Thiết kế quy tắc thẻ SNS · 1-4 Chín thẻ đặc trưng ngôn ngữ tự nhiên | LIKE đơn thuần vs từ điển đồng nghĩa → F Ruồi giấm thắng |
| 2 Biến lời thành tọa độ | `02_embedding.html` | 2-1 Đếm từ vs tọa độ ý nghĩa · 2-2 Phòng mổ embedding + bản đồ từ · 2-3 Hai mũi tên (ba trục) · 2-4 Máy tìm kiếm ngữ nghĩa | Cosine vs tích vô hướng giữ nguyên độ dài → F Ruồi giấm thắng |
| 3 Kho vector | `03_vector_store.html` | 3-1 Máy tính bản ghi·dung lượng · 3-2 Chỉ mục ngăn kéo (IVF) · 3-3 Chỉ mục đường đi đồ thị (HNSW) · 3-4 Bộ lọc metadata · 3-5 Lưu ở đâu | So sánh toàn bộ vs IVF → R AbaBot thắng |
| 4 AI tìm rồi trả lời | `04_llm_rag.html` | 4-1 Mô hình ngôn ngữ nhỏ·LLM trả lời một mình · 4-2 Mô phỏng RAG · 4-3 Phòng thí nghiệm kích thước mảnh · 4-4 Tìm kiếm lai · 4-5 Danh sách kiểm tra tài liệu cũ | Chỉ vector vs trộn ý nghĩa+chữ → F Ruồi giấm thắng |
| 5 Ca thực tế | `05_cases.html` | 5-1 Máy gợi ý phim · 5-2 Phòng theo dõi SNS (quảng cáo·chuyện mới) · 5-3 Kho nhớ của chatbot · 5-4 Trợ lý quyết định áp dụng | Trùng chữ vs tọa độ → R AbaBot thắng |
| 6 LLM đọc tài liệu tìm được như thế nào (chương đặc biệt) | `06_attention_3d.html` | 6-1 Bản đồ kho 3D·dòng prompt · 6-2 Token·xoắn ốc vị trí 3D · 6-3 Attention 3D (Q·K·V, biến đổi Q) · 6-4 Tháp transformer 3 tầng (ba đầu, mặt nạ nhân quả) · 6-5 Chọn từ tiếp theo | 2 căn cứ vs 5 căn cứ → F Ruồi giấm thắng |
| 7 Tọa độ và quan hệ (chương đặc biệt) | `07_graph_ontology.html` | 7-1 Phân bố điểm cosine·ngưỡng · 7-2 Đồ thị tri thức 3D · 7-3 GraphRAG · 7-4 Dùng ontology để định phạm vi·kiểm tra quy tắc · 7-5 Chọn công cụ theo câu hỏi | Chỉ vector vs GraphRAG → R AbaBot thắng |
| Chương cuối · Bài thực hành | `practice/index.html` | Phòng điều hành Lapflix: quầy tìm kiếm đánh giá · quầy RAG trung tâm hỗ trợ · phòng theo dõi SNS · phòng quản lý kho (12 nhiệm vụ) | — |

## Các con số chính (tái hiện bằng code/analysis.js)

| Gì | Giá trị |
|---|---|
| Tìm «đánh giá nói là hay» bằng LIKE '%hay%' | Tìm được 17, độ chính xác 82,4%, recall 11,6% (121 đúng) |
| F1 trung bình tìm kiếm theo tám kiểu ý nghĩa: LIKE đơn thuần / từ điển đồng nghĩa / tìm kiếm tọa độ / tích vô hướng giữ độ dài | 0.442 / 0.831 / 0.842 / 0.719 |
| 5.000 điểm, chỉ mục ngăn kéo nprobe 1·4 | Recall 79,8%·99,8%, so sánh 138·406 lần (toàn bộ 5.000 lần) |
| Chỉ mục đồ thị ef 10·40 | Recall 97,2%·99,7%, so sánh 111·204 lần |
| Tỷ lệ đúng RAG (k 3, α 0,5): mảnh 80·150·250 ký tự | 81% · 94% · 94% |
| RAG k 1 câu đúng: chỉ vector / trộn (α 0,3) | 10 / 13 (16 câu hỏi) |
| 483 tọa độ đánh giá 24 chiều, ngăn kéo 16 cái nprobe 1·4·8 (kiểm tra chiều cao) | Recall 62,9%·85,0%·92,5% |
| Attention dừng ở mảnh đúng (1·2·5 căn cứ, giáo dục) | 85.7% · 55.7% · 49.5% |
| 6 câu hỏi nhiều bước: chỉ vector (2 mảnh) / GraphRAG (2 bước) | 5 / 6 |
| F1 lọc quảng cáo tuần hai: trùng chữ / tọa độ | 0.818 / 0.963 (ngưỡng chỉnh theo tuần đầu) |

## Nguyên tắc về dữ liệu và cách ghi số

- **Toàn bộ dữ liệu là giả.** 8 bộ phim, 483 đánh giá, 139 bài SNS, 12 tài liệu hướng dẫn của OTT ảo «Lapflix» và 16 câu hỏi được tạo bởi `code/make_data.py`. Mỗi đánh giá có nhãn «nó khen hay chê cái gì», dùng để chấm điểm tìm kiếm.
- **Embedding giáo dục:** 289 từ có ý nghĩa do con người xác định, 24 chiều (mỗi chiều có tên như «vui», «xúc động») — `code/lexicon.py`. Đây là phần giải thích được làm để thấy nguyên lý của embedding mô hình thực tế (384~1.536 chiều, không có tên). Từ phủ định («không», «chẳng») lật ngược «hay dở» của từ đứng ngay bên cạnh. Từ điển này được xây dựng dựa trên văn phong dữ liệu của phòng thí nghiệm, nên điểm tìm kiếm tọa độ có thể cao hơn khi mô hình thực tế tìm dữ liệu chưa từng gặp (so sánh mang tính giải thích).
- Mọi thí nghiệm trong trang được tính trực tiếp trên trình duyệt bằng `build/vlab.js`, và cùng phép tính đó được `code/analysis.js` lưu vào `data/results.json` (bản gốc của các con số trong bài).
- Ở chương 4·5, **phần LLM viết câu chữ được bắt chước bằng câu trả lời soạn sẵn**. Việc tìm kiếm·chấm điểm·phán đoán đúng sai là tính toán thực.
- Ở chương 6, **attention là phần giải thích bắt chước bằng tọa độ giáo dục** (Q = K = V, biến đổi Q, quy tắc ba đầu và xác suất từ tiếp theo là giả định do con người đặt). Chương này nhấn mạnh rằng tìm kiếm vector DB (bên ngoài mô hình) và attention (bên trong mô hình) diễn ra ở những nơi khác nhau.
- Đồ thị tri thức (45 điểm·37 sự thật) và ontology (37 lớp) ở chương 7 được con người trích xuất từ tài liệu của Lapflix để giải thích (`code/make_graph.py`).
- Các 5.000 điểm ở chương 3 là đám mây điểm 2 chiều để giải thích, còn chỉ mục đồ thị là bản triển khai HNSW rút gọn còn hai tầng để giải thích.
- Các con số là ví dụ giáo dục, không phải khuyến nghị vận hành hay đầu tư cho dịch vụ thực tế.

## Thư mục

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Tạo lại

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Bản quyền

Bản quyền tên và thiết lập·hình vẽ của nhân vật (Tiến sĩ·Trợ lý Haru·Nhà nghiên cứu Ruồi giấm·AbaBot·Thực tập sinh Sia·Thực tập sinh Moa·X1~X3) thuộc về Ahn Sangsun và không được dùng khi chưa có sự cho phép. Phim·đánh giá·bài SNS·tài liệu Lapflix là dữ liệu giả do phòng thí nghiệm này tạo ra. Giấy phép của nội dung trang và mã nguồn do tác giả quyết định.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ベクトルDB研究室 — 表に収まらない言葉を保存する方法 (vector_db_lab)

> 映画の評価は表に入れればいいけど、レビューやSNSの投稿の「意味」はどこにどう保存すれば探せるだろう？

助手のハルが初めてインターン教育を任されました。ハルは緊張しながらインターンのシアとモアに質問を投げかけ、授業を進めます。詰まるとショウジョウバエ研究員とアバボットが実験で助け、各段階で博士がまとめます。観客席のX1〜X3は震えるハルを心配しながら見守っています。
リレーショナルDB（表・SQL）の限界と自然言語データの特徴から出発し、埋め込み → ベクトルDBの索引 → LLMとRAG → 現場の事例まで5つの章、特別講義2つ（アテンション・トランスフォーマーの3D、コサインの実戦・知識グラフ・オントロジー）、そして実戦演習場へ進みます。どの章にも自分で動かせる実験ツール（動的ダッシュボード、6・7章では3Dを含む）が4〜5個ずつあります。

- サイト：https://adminmrobo.github.io/vector_db_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/vector_db_lab
- 関連講座：[データベース設計](https://adminmrobo.github.io/data_base_design/) · [人工知能と自然言語データ分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 分野：人工知能（自然言語処理 · 埋め込み · ベクトル検索 · LLM · RAG）

著 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階と実験ツール | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行のご案内 · 登場人物と物語 · イラスト9点の対応表 · 先取り（文字 vs 意味） · 対決の戦績 · データ | — |
| 1 表に収まらない言葉 | `01_why_not_table.html` | 1-1 SQL実習室 · 1-2 LIKE検索機 · 1-3 SNSタグのルール設計機 · 1-4 自然言語の特徴カード9枚 | LIKE ひとつ vs 同義語辞書 → F ショウジョウバエの勝ち |
| 2 言葉を座標にする | `02_embedding.html` | 2-1 単語を数える vs 意味の座標 · 2-2 埋め込み解剖室＋単語の地図 · 2-3 矢印2本（3つの軸） · 2-4 意味検索機 | コサイン vs 長さのままの内積 → F ショウジョウバエの勝ち |
| 3 ベクトルの倉庫 | `03_vector_store.html` | 3-1 レコード・容量計算機 · 3-2 引き出し索引（IVF） · 3-3 道しるべグラフ（HNSW） · 3-4 メタデータフィルタ · 3-5 どこに保存するか | 全数比較 vs IVF → R アバボットの勝ち |
| 4 探して答えるAI | `04_llm_rag.html` | 4-1 小さな言語モデル・LLM一人で答える · 4-2 RAGシミュレーター · 4-3 かけらのサイズ実験室 · 4-4 ハイブリッド検索 · 4-5 古い文書のチェックリスト | ベクトルだけ vs 意味＋文字の混合 → F ショウジョウバエの勝ち |
| 5 現場の事例 | `05_cases.html` | 5-1 映画おすすめ機 · 5-2 SNS対策室（広告・新しい話題） · 5-3 チャットボットの記憶倉庫 · 5-4 導入判断ヘルパー | 文字の重なり vs 座標 → R アバボットの勝ち |
| 6 LLMは見つけた資料をどう読むか（特別講義） | `06_attention_3d.html` | 6-1 3D倉庫の地図・プロンプトの行 · 6-2 トークンと位置のらせん3D · 6-3 アテンション3D（Q・K・V、Q変換） · 6-4 トランスフォーマー3層の塔（頭3つ、因果マスク） · 6-5 次の言葉を選ぶ | 根拠2つ vs 5つ → F ショウジョウバエの勝ち |
| 7 座標と関係（特別講義） | `07_graph_ontology.html` | 7-1 コサインのスコア分布・基準 · 7-2 知識グラフ3D · 7-3 GraphRAG · 7-4 オントロジーで範囲を決める・ルールチェック · 7-5 質問ごとのツール選び | ベクトルだけ vs GraphRAG → R アバボットの勝ち |
| 最後の章 · 実戦演習場 | `practice/index.html` | ラップフリックス運営室：レビュー検索窓口 · カスタマーセンターRAG窓口 · SNS対策室 · 倉庫管理室（ミッション12個） | — |

## 核心の数字（code/analysis.js で再現）

| 何を | 値 |
|---|---|
| LIKE '%面白%' で「面白いというレビュー」を探す | 17件見つけ、適合率82.4%、再現率11.6%（正解121件） |
| 8通りの意味検索のF1平均：LIKE ひとつ / 同義語辞書 / 座標検索 / 長さのままの内積 | 0.442 / 0.831 / 0.842 / 0.719 |
| 点5,000件、引き出し索引 nprobe 1・4 | 再現率79.8%・99.8%、比較138・406回（全数は5,000回） |
| グラフ索引 ef 10・40 | 再現率97.2%・99.7%、比較111・204回 |
| RAGの正解率（k 3、α 0.5）：かけら 80・150・250字 | 81% · 94% · 94% |
| RAG k 1で正解した質問：ベクトルだけ / 混合（α 0.3） | 10 / 13（質問16件） |
| 24次元のレビュー座標483件、引き出し16個 nprobe 1・4・8（高次元の確認） | 再現率 62.9%・85.0%・92.5% |
| 正解のかけらに留まったアテンション（根拠1・2・5個、教育用） | 85.7% · 55.7% · 49.5% |
| 複数ステップの質問6件：ベクトルだけ（かけら2個）/ GraphRAG（2ステップ） | 5 / 6 |
| 2週目の広告除外のF1：文字の重なり / 座標 | 0.818 / 0.963（基準は最初の週に合わせた） |

## データと数字の表示の原則

- **すべてのデータは架空です。** 映画8本、レビュー483件、SNS投稿139件、架空のOTT「ラップフリックス」の案内文書12件と質問16件を `code/make_data.py` が作ります。レビューごとに「何を良い・悪いと言ったか」のラベルがあり、検索を採点します。
- **教育用埋め込み:** 人が意味を決めた289個の単語、24次元(各次元に「面白さ」「感動」などの名前) — `code/lexicon.py`。実際の埋め込みモデル(384〜1,536次元、名前なし)の原理を目で見えるようにした説明用です。否定語(「ない」「〜ず」)は、すぐ隣の単語の「良し悪し」をひっくり返します。この辞書はこの研究室のデータの言い回しを知ったうえで作ったので、座標検索のスコアは、実際のモデルが初めて見るデータを探すときより甘くなることがあります(説明用の比較)。
- ページ内のすべての実験は `build/vlab.js` でブラウザ上で直接計算し、同じ計算を `code/analysis.js` が `data/results.json` に残します（本文の数字の原本）。
- 4・5章で**LLMが文章を書く部分は、あらかじめ書いておいた答えでまねています**。探すこと・スコアリング・正解判定は実際の計算です。
- 6章の**アテンションは教育用の座標でまねた説明用**です（Q = K = V、Q変換・3つのヘッドの規則・次の言葉の事前確率は人が決めた仮定）。ベクトルDBの検索（モデルの外）とアテンション（モデルの中）は別の場所で起こることを示しています。
- 7章の知識グラフ（点45個・事実37個）とオントロジー（クラス37個）は、ラップフリックスの案内文書から人が抜き出した説明用です（`code/make_graph.py`）。
- 3章の点5,000個は説明用の2次元の点の雲で、グラフ索引はHNSWを2層に減らした説明用の実装です。
- 数字は教育用の例であり、実際のサービス運用や投資の助言ではありません。

## フォルダ

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 著作権

キャラクター(博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3)の名前・設定・イラストの著作権はAhn Sangsunにあり、無断で使うことはできません。映画・レビュー・SNSの投稿・ラップフリックスの文書は、この研究室が作った架空のデータです。ページ本文とコードのライセンスは著者が定めます。

---

<a id="en"></a>

# Vector DB Lab — how to store words a table can't hold (vector_db_lab)

> Movie ratings fit in a table, but how and where do you store the "meaning" of reviews and SNS posts so you can search for them?

Assistant Haru leads an intern training session for the first time. Haru guides the class by posing questions to interns Sia and Moa; when they get stuck, the Fruit Fly Researcher and AbaBot help with experiments, and the Doctor summarizes at each step. From the gallery, X1–X3 watch, worried about the nervous Haru.
Starting from the limits of relational DBs (tables and SQL) and the nature of natural-language data, the course moves through embeddings → vector DB indexes → LLM and RAG → field cases in five chapters, two special chapters (attention and Transformer in 3D; cosine in practice, knowledge graphs, ontologies), and a practice arena. Every chapter has 4–5 interactive experiment tools (dynamic dashboards; Chapters 6–7 include 3D).

- Site: https://adminmrobo.github.io/vector_db_lab/index.en.html
- Repository: https://github.com/adminmrobo/vector_db_lab
- Related courses: [Database Design](https://adminmrobo.github.io/data_base_design/) · [AI and Natural-Language Data Analysis](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Field: Artificial intelligence (natural language processing · embeddings · vector search · LLM · RAG)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Add `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Stages and experiment tools | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · cast and story · correspondence table for nine infographic images · preview (letters vs. meaning) · showdown record · data | — |
| 1 Words a table can't hold | `01_why_not_table.html` | 1-1 SQL lab · 1-2 LIKE search tool · 1-3 SNS tag rule design tool · 1-4 nine natural-language feature cards | LIKE only vs. synonym dictionary → F Fruit Fly wins |
| 2 Words as coordinates | `02_embedding.html` | 2-1 Counting words vs. meaning coordinates · 2-2 embedding dissection lab + word map · 2-3 two arrows (three axes) · 2-4 semantic search tool | Cosine vs. raw-length dot product → F Fruit Fly wins |
| 3 The vector storage room | `03_vector_store.html` | 3-1 record and capacity calculator · 3-2 bucket index (IVF) · 3-3 route-finding graph (HNSW) · 3-4 metadata filter · 3-5 where should it be stored? | Full comparison vs. IVF → R AbaBot wins |
| 4 AI that searches and then answers | `04_llm_rag.html` | 4-1 tiny language model · LLM answering alone · 4-2 RAG simulator · 4-3 chunk-size lab · 4-4 hybrid search · 4-5 outdated-document checklist | Vectors only vs. meaning + text mixed → F Fruit Fly wins |
| 5 Field cases | `05_cases.html` | 5-1 movie recommender · 5-2 SNS war room (ads and new stories) · 5-3 chatbot memory storage room · 5-4 adoption judgment helper | Text overlap vs. coordinates → R AbaBot wins |
| 6 How an LLM reads what it finds (special) | `06_attention_3d.html` | 6-1 3D storage map and prompt lines · 6-2 token and position spiral in 3D · 6-3 attention in 3D (Q·K·V, Q transform) · 6-4 three-floor Transformer tower (three heads, causal mask) · 6-5 choosing the next word | 2 evidence pieces vs. 5 → F Fruit Fly wins |
| 7 Coordinates and relations (special) | `07_graph_ontology.html` | 7-1 cosine score distribution and thresholds · 7-2 knowledge graph in 3D · 7-3 GraphRAG · 7-4 scoping and rule checks with an ontology · 7-5 choosing a tool per question | Vectors only vs. GraphRAG → R AbaBot wins |
| Final chapter · Practice arena | `practice/index.html` | LapFlix operations room: review search desk · customer-support RAG desk · SNS war room · storage room (12 missions) | — |

## Key numbers (reproduced by code/analysis.js)

| What | Value |
|---|---|
| Finding "reviews that say it's fun" with LIKE '%fun%' | 17 found, precision 82.4%, recall 11.6% (121 correct) |
| Average F1 across eight meaning-based searches: LIKE only / synonym dictionary / coordinate search / raw-length dot product | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000 dots, drawer index nprobe 1 and 4 | Recall 79.8% and 99.8%, 138 and 406 comparisons (5,000 for a full scan) |
| Graph index ef 10·40 | Recall 97.2%·99.7%, comparisons 111·204 |
| RAG correct rate (k 3, α 0.5): chunks 80·150·250 characters | 81% · 94% · 94% |
| RAG questions correct at k 1: vectors only / mixed (α 0.3) | 10 / 13 (16 questions) |
| 483 24-dimensional review coordinates, 16 buckets nprobe 1·4·8 (high-dimension check) | Recall 62.9%·85.0%·92.5% |
| Attention that stayed on the correct chunk (1, 2, 5 evidence pieces, teaching example) | 85.7% · 55.7% · 49.5% |
| 6 multi-step questions: vectors only (2 chunks) / GraphRAG (2 steps) | 5 / 6 |
| Second-week ad-filter F1: text overlap / coordinates | 0.818 / 0.963 (threshold set using the first week) |

## Data and number-display principles

- **All data is fictional.** 8 movies, 483 reviews, 139 SNS posts, 12 documents of FAQ for the fictional OTT service "LapFlix," and 16 questions are generated by `code/make_data.py`. Each review has a label tag saying what it praised or criticized, which is how searches are graded.
- **Teaching embedding:** 289 words with meanings assigned by people, 24 dimensions (each named, such as "fun" or "moving") — `code/lexicon.py`. This is an explanatory model that makes the principle of real embedding models (384–1,536 dimensions, unnamed) visible. Negation ("not", "isn't") flips the good/bad sense of the adjacent word. Because this dictionary was built knowing the tone of this lab's data, coordinate-search scores may be more generous than a real model's on data it has never seen (for comparison purposes only).
- Every experiment on the page is computed directly in the browser by `build/vlab.js`, and the same computation is saved to `data/results.json` by `code/analysis.js` (the source of the numbers in the text).
- In Chapters 4 and 5, **the part where the LLM writes sentences is imitated with pre-written answers.** Searching, scoring, and judging correct answers are real calculations.
- The **attention in Chapter 6 is an explanatory imitation using teaching coordinates** (Q = K = V, the Q transform, the three-head rule, and the prior probability of the next word are assumptions set by hand). It points out that vector DB search (outside the model) and attention (inside the model) happen in different places.
- The knowledge graph (45 points, 37 facts) and ontology (37 classes) in Chapter 7 are explanatory examples drawn by hand from the LapFlix FAQ documents (`code/make_graph.py`).
- The 5,000 dots in chapter 3 are a 2D point cloud for illustration, and the graph index is a simplified illustrative implementation of HNSW with two layers.
- The numbers are teaching examples, not operating or investment advice for any real service.

## Folder

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Regenerate

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, X1–X3) are copyrighted by Ahn Sangsun and may not be used without permission. The movies, reviews, SNS posts, and LapFlix documents are fictional data created by this lab. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 矢量数据库实验室 — 保存表格装不下的话语的方法 (vector_db_lab)

> 电影评分放进表格就行，但评论和 SNS 帖子的「意思」该存在哪里、怎样存才能找到？

助手夏鲁第一次负责实习生教学。夏鲁一边带着紧张的心情向实习生西娅、茉雅提问，一边主导课程；卡住的时候，果蝇研究员和算盘宝会用实验来帮忙；每个阶段博士都会进行总结。旁听席上的 X1~X3 担心着紧张的夏鲁，静静地看着。
从关系型数据库（表格·SQL）的局限和自然语言数据的特点出发，经过嵌入 → 向量数据库索引 → LLM 与 RAG → 现场案例共五章，加上特别讲座两章（注意力·Transformer 3D、余弦实战·知识图谱·本体），再到实战练习场。每一章都有 4~5 个可直接操作的实验工具（动态仪表盘，第 6、7 章含 3D）。

- 网站：https://adminmrobo.github.io/vector_db_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/vector_db_lab
- 相关课程：[数据库设计](https://adminmrobo.github.io/data_base_design/) · [人工智能与自然语言数据分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 领域：人工智能（自然语言处理 · 嵌入 · 向量搜索 · LLM · RAG）

作者 · 安尚善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会切换到该语言版本。若是直接通过译本网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 阶段与实验工具 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三行说明 · 角色与故事 · 信息图 9 幅图对照表 · 预览（文字 vs 意思） · 对决战绩 · 数据 | — |
| 1 表格装不下的话 | `01_why_not_table.html` | 1-1 SQL 实验室 · 1-2 LIKE 搜索器 · 1-3 SNS 标签规则设计器 · 1-4 自然语言特征卡 9 张 | 单纯 LIKE vs 同义词词典 → F 果蝇胜 |
| 2 把话语变成坐标 | `02_embedding.html` | 2-1 数词频 vs 意思坐标 · 2-2 嵌入解剖实验室 + 词地图 · 2-3 两根箭头（三种轴） · 2-4 语义搜索器 | 余弦 vs 保留长度的内积 → F 果蝇胜 |
| 3 向量仓库 | `03_vector_store.html` | 3-1 记录·容量计算器 · 3-2 抽屉索引（IVF） · 3-3 找路图（HNSW） · 3-4 元数据过滤 · 3-5 存在哪里？ | 全量比较 vs IVF → R 算盘宝胜 |
| 4 找来资料再回答的 AI | `04_llm_rag.html` | 4-1 小型语言模型·LLM 独自回答 · 4-2 RAG 模拟器 · 4-3 切片大小实验室 · 4-4 混合搜索 · 4-5 过时文档检查表 | 仅向量 vs 意思+字词混合 → F 果蝇胜 |
| 5 现场案例 | `05_cases.html` | 5-1 电影推荐器 · 5-2 SNS 监控室（广告·新话题） · 5-3 聊天机器人记忆仓库 · 5-4 引入判断助手 | 字词重叠 vs 坐标 → R 算盘宝胜 |
| 6 LLM 如何读取找到的资料（特别讲座） | `06_attention_3d.html` | 6-1 3D 仓库地图·提示行 · 6-2 词元·位置螺旋 3D · 6-3 注意力 3D（Q·K·V，Q 变换） · 6-4 Transformer 三层塔（三个头，因果掩码） · 6-5 选择下一个词 | 2 个依据 vs 5 个依据 → F 果蝇胜 |
| 7 坐标与关系（特别讲座） | `07_graph_ontology.html` | 7-1 余弦得分分布·阈值 · 7-2 知识图谱 3D · 7-3 GraphRAG · 7-4 用本体划定范围·规则检查 · 7-5 按问题选工具 | 仅向量 vs GraphRAG → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | Wrapflix 运营室：评论搜索窗口 · 客服 RAG 窗口 · SNS 监控室 · 仓库管理室（共 12 个任务） | — |

## 核心数字（由 code/analysis.js 复现）

| 内容 | 数值 |
|---|---|
| 用 LIKE '%好看%' 寻找「好看的评论」 | 找到 17 个，精确率 82.4%，召回率 11.6%（正确答案共 121 个） |
| 八种意思搜索的 F1 平均：单纯 LIKE / 同义词词典 / 坐标搜索 / 保留长度的内积 | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000个点，抽屉索引 nprobe 1·4 | 召回率 79.8%·99.8%，比较 138·406 次（全量 5,000 次） |
| 图索引 ef 10·40 | 召回率 97.2%·99.7%，比较 111·204 次 |
| RAG 正确率（k 3，α 0.5）：切片 80·150·250 字 | 81% · 94% · 94% |
| RAG k 1 答对的问题：仅向量 / 混合（α 0.3） | 10 / 13（共 16 个问题） |
| 24 维评论坐标 483 个，16 个抽屉 nprobe 1·4·8（高维确认） | 召回率 62.9%·85.0%·92.5% |
| 停留在正确切片上的注意力（1·2·5 个依据，教学用） | 85.7% · 55.7% · 49.5% |
| 6 个多步问题：仅向量（2 个切片） / GraphRAG（2 步） | 5 / 6 |
| 第二周广告过滤 F1：字词重叠 / 坐标 | 0.818 / 0.963（阈值按第一周校准） |

## 数据与数字的标注原则

- **所有数据均为虚构。** 8 部电影、483 条评论、139 条 SNS 帖子、虚构 OTT「Wrapflix」的 12 份说明文档和 16 个问题都由 `code/make_data.py` 生成。每条评论都带有「说了什么是好的/坏的」标签，用来为搜索打分。
- **教学用嵌入：** 人工定义了意思的289个词，24维（每一维都有“乐趣”“感动”等名字）—— `code/lexicon.py`。是为了让真实嵌入模型（384~1,536维，无名字）的原理可视化而做的说明用版本。“不”（“不”“没”）会反转相邻词的“好坏”。由于此词典是根据本实验室数据的用语制作的，坐标搜索得分可能比真实模型面对未见数据时偏高（仅作说明性比较）。
- 页面中的所有实验都通过 `build/vlab.js` 在浏览器中直接计算，同样的计算由 `code/analysis.js` 写入 `data/results.json`（正文数字的原始来源）。
- 在第 4、5 章中，**LLM 写句子的部分是以预先写好的答案模拟的**。检索、打分和正确判定是真实计算。
- 第 6 章的**注意力是用教学坐标模拟的说明用内容**（Q = K = V、Q 变换、三个头的规则以及下一个词的先验概率都是人为假设）。强调向量数据库搜索（模型之外）与注意力（模型之内）发生在不同的地方。
- 第 7 章的知识图谱（45 个点、37 条事实）和本体（37 个类）是从 Wrapflix 说明文档中人工提取的说明用内容（`code/make_graph.py`）。
- 第3章中的5,000个点是用于说明的二维点云，图索引是将 HNSW 简化为两层的说明用实现。
- 数字是教学示例，不构成实际服务运营或投资建议。

## 文件夹

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 版权

角色（博士、助手夏鲁、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安尚善所有，未经许可不得使用。电影、评论、SNS 帖子和 Wrapflix 文档是本实验室制作的虚构数据。页面正文和代码的许可条款由作者决定。

---

<a id="ja"></a>

# ベクトルDB研究室 — 表に収まらない言葉を保存する方法 (vector_db_lab)

> 映画の評価は表に入れればいいけど、レビューやSNSの投稿の「意味」はどこにどう保存すれば探せるだろう？

助手のハルが初めてインターン教育を任されました。ハルは緊張しながらインターンのシアとモアに質問を投げかけ、授業を進めます。詰まるとショウジョウバエ研究員とアバボットが実験で助け、各段階で博士がまとめます。観客席のX1〜X3は震えるハルを心配しながら見守っています。
リレーショナルDB（表・SQL）の限界と自然言語データの特徴から出発し、埋め込み → ベクトルDBの索引 → LLMとRAG → 現場の事例まで5つの章、特別講義2つ（アテンション・トランスフォーマーの3D、コサインの実戦・知識グラフ・オントロジー）、そして実戦演習場へ進みます。どの章にも自分で動かせる実験ツール（動的ダッシュボード、6・7章では3Dを含む）が4〜5個ずつあります。

- サイト：https://adminmrobo.github.io/vector_db_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/vector_db_lab
- 関連講座：[データベース設計](https://adminmrobo.github.io/data_base_design/) · [人工知能と自然言語データ分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 分野：人工知能（自然言語処理 · 埋め込み · ベクトル検索 · LLM · RAG）

著 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階と実験ツール | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行のご案内 · 登場人物と物語 · イラスト9点の対応表 · 先取り（文字 vs 意味） · 対決の戦績 · データ | — |
| 1 表に収まらない言葉 | `01_why_not_table.html` | 1-1 SQL実習室 · 1-2 LIKE検索機 · 1-3 SNSタグのルール設計機 · 1-4 自然言語の特徴カード9枚 | LIKE ひとつ vs 同義語辞書 → F ショウジョウバエの勝ち |
| 2 言葉を座標にする | `02_embedding.html` | 2-1 単語を数える vs 意味の座標 · 2-2 埋め込み解剖室＋単語の地図 · 2-3 矢印2本（3つの軸） · 2-4 意味検索機 | コサイン vs 長さのままの内積 → F ショウジョウバエの勝ち |
| 3 ベクトルの倉庫 | `03_vector_store.html` | 3-1 レコード・容量計算機 · 3-2 引き出し索引（IVF） · 3-3 道しるべグラフ（HNSW） · 3-4 メタデータフィルタ · 3-5 どこに保存するか | 全数比較 vs IVF → R アバボットの勝ち |
| 4 探して答えるAI | `04_llm_rag.html` | 4-1 小さな言語モデル・LLM一人で答える · 4-2 RAGシミュレーター · 4-3 かけらのサイズ実験室 · 4-4 ハイブリッド検索 · 4-5 古い文書のチェックリスト | ベクトルだけ vs 意味＋文字の混合 → F ショウジョウバエの勝ち |
| 5 現場の事例 | `05_cases.html` | 5-1 映画おすすめ機 · 5-2 SNS対策室（広告・新しい話題） · 5-3 チャットボットの記憶倉庫 · 5-4 導入判断ヘルパー | 文字の重なり vs 座標 → R アバボットの勝ち |
| 6 LLMは見つけた資料をどう読むか（特別講義） | `06_attention_3d.html` | 6-1 3D倉庫の地図・プロンプトの行 · 6-2 トークンと位置のらせん3D · 6-3 アテンション3D（Q・K・V、Q変換） · 6-4 トランスフォーマー3層の塔（頭3つ、因果マスク） · 6-5 次の言葉を選ぶ | 根拠2つ vs 5つ → F ショウジョウバエの勝ち |
| 7 座標と関係（特別講義） | `07_graph_ontology.html` | 7-1 コサインのスコア分布・基準 · 7-2 知識グラフ3D · 7-3 GraphRAG · 7-4 オントロジーで範囲を決める・ルールチェック · 7-5 質問ごとのツール選び | ベクトルだけ vs GraphRAG → R アバボットの勝ち |
| 最後の章 · 実戦演習場 | `practice/index.html` | ラップフリックス運営室：レビュー検索窓口 · カスタマーセンターRAG窓口 · SNS対策室 · 倉庫管理室（ミッション12個） | — |

## 核心の数字（code/analysis.js で再現）

| 何を | 値 |
|---|---|
| LIKE '%面白%' で「面白いというレビュー」を探す | 17件見つけ、適合率82.4%、再現率11.6%（正解121件） |
| 8通りの意味検索のF1平均：LIKE ひとつ / 同義語辞書 / 座標検索 / 長さのままの内積 | 0.442 / 0.831 / 0.842 / 0.719 |
| 点5,000件、引き出し索引 nprobe 1・4 | 再現率79.8%・99.8%、比較138・406回（全数は5,000回） |
| グラフ索引 ef 10・40 | 再現率97.2%・99.7%、比較111・204回 |
| RAGの正解率（k 3、α 0.5）：かけら 80・150・250字 | 81% · 94% · 94% |
| RAG k 1で正解した質問：ベクトルだけ / 混合（α 0.3） | 10 / 13（質問16件） |
| 24次元のレビュー座標483件、引き出し16個 nprobe 1・4・8（高次元の確認） | 再現率 62.9%・85.0%・92.5% |
| 正解のかけらに留まったアテンション（根拠1・2・5個、教育用） | 85.7% · 55.7% · 49.5% |
| 複数ステップの質問6件：ベクトルだけ（かけら2個）/ GraphRAG（2ステップ） | 5 / 6 |
| 2週目の広告除外のF1：文字の重なり / 座標 | 0.818 / 0.963（基準は最初の週に合わせた） |

## データと数字の表示の原則

- **すべてのデータは架空です。** 映画8本、レビュー483件、SNS投稿139件、架空のOTT「ラップフリックス」の案内文書12件と質問16件を `code/make_data.py` が作ります。レビューごとに「何を良い・悪いと言ったか」のラベルがあり、検索を採点します。
- **教育用埋め込み:** 人が意味を決めた289個の単語、24次元(各次元に「面白さ」「感動」などの名前) — `code/lexicon.py`。実際の埋め込みモデル(384〜1,536次元、名前なし)の原理を目で見えるようにした説明用です。否定語(「ない」「〜ず」)は、すぐ隣の単語の「良し悪し」をひっくり返します。この辞書はこの研究室のデータの言い回しを知ったうえで作ったので、座標検索のスコアは、実際のモデルが初めて見るデータを探すときより甘くなることがあります(説明用の比較)。
- ページ内のすべての実験は `build/vlab.js` でブラウザ上で直接計算し、同じ計算を `code/analysis.js` が `data/results.json` に残します（本文の数字の原本）。
- 4・5章で**LLMが文章を書く部分は、あらかじめ書いておいた答えでまねています**。探すこと・スコアリング・正解判定は実際の計算です。
- 6章の**アテンションは教育用の座標でまねた説明用**です（Q = K = V、Q変換・3つのヘッドの規則・次の言葉の事前確率は人が決めた仮定）。ベクトルDBの検索（モデルの外）とアテンション（モデルの中）は別の場所で起こることを示しています。
- 7章の知識グラフ（点45個・事実37個）とオントロジー（クラス37個）は、ラップフリックスの案内文書から人が抜き出した説明用です（`code/make_graph.py`）。
- 3章の点5,000個は説明用の2次元の点の雲で、グラフ索引はHNSWを2層に減らした説明用の実装です。
- 数字は教育用の例であり、実際のサービス運用や投資の助言ではありません。

## フォルダ

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 著作権

キャラクター(博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3)の名前・設定・イラストの著作権はAhn Sangsunにあり、無断で使うことはできません。映画・レビュー・SNSの投稿・ラップフリックスの文書は、この研究室が作った架空のデータです。ページ本文とコードのライセンスは著者が定めます。

---

<a id="uz"></a>

# Vektor MB laboratoriyasi — jadvalga sig'maydigan so'zni qanday saqlash (vector_db_lab)

> Film yulduzlarini jadvalga yozish oson, lekin sharh va SNS postlarining «ma'nosi»ni qayerda va qanday saqlab, topish mumkin?

Yordamchi Haru birinchi marta stajyorlarni o'qitishni o'z zimmasiga oldi. Haru hayajonda Sia va Moa stajyorlariga savol berib darsni olib boradi, qiynalganda Tadqiqotchi pashsha va AbaBot tajriba bilan yordam beradi, har bosqichda Doktor xulosa chiqaradi. Tomoshabinlar X1–X3 hayajonlangan Harudan xavotirda kuzatadilar.
Relyatsion DB (jadval, SQL) cheklovlaridan va tabiiy til ma'lumotlarining xususiyatlaridan boshlab: embedding → vektor MB indeksi → LLM va RAG → real holatlar, so'ng ikki maxsus bob (diqqat va transformer 3D; kosinus amaliyoti, bilim grafi va ontologiya) va amaliy mashqqa o'tiladi. Har bobda o'zingiz boshqaradigan 4–5 ta tajriba vositasi bor (dinamik panel; 6 va 7-boblarda 3D ham).

- Sayt: https://adminmrobo.github.io/vector_db_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/vector_db_lab
- Bog'liq kurslar: [Ma'lumotlar bazasini loyihalash](https://adminmrobo.github.io/data_base_design/) · [Sun'iy intellekt va tabiiy til ma'lumotlarini tahlil qilish](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Soha: sun'iy intellekt (tabiiy tilni qayta ishlash · embedding · vektor qidiruvi · LLM · RAG)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda o'qiladi.

- Tanlash: sahifa tepasidagi menyudagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqichlar va tajriba vositalari | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qatorli yo'riqnoma · qahramonlar va hikoya · infografika rasmlarining to'qqiz talik moslik jadvali · oldindan ko'rish (matn va ma'no) · bellashuv natijalari · ma'lumotlar | — |
| 1 Jadvalga sig'maydigan so'z | `01_why_not_table.html` | 1-1 SQL mashq xonasi · 1-2 LIKE qidiruvchi · 1-3 SNS teg qoidasi loyihalovchisi · 1-4 tabiiy til xususiyatlari kartasi (9 ta) | Faqat LIKE va lug'at → F Tadqiqotchi pashsha g'olib |
| 2 So'zni koordinataga | `02_embedding.html` | 2-1 so'zlarni sanash va ma'no koordinatasi · 2-2 embedding tahlil xonasi + so'z xaritasi · 2-3 ikki strelka (uch o'lcham) · 2-4 ma'noli qidiruvchi | Kosinus va uzunlikni saqlovchi ichki ko'paytma → F Tadqiqotchi pashsha g'olib |
| 3 Vektor ombori | `03_vector_store.html` | 3-1 yozuv va hajm hisoblagichi · 3-2 javon indeksi (IVF) · 3-3 yo'l topish grafi (HNSW) · 3-4 metama'lumot filtri · 3-5 qayerda saqlash | To'liq taqqoslash va IVF → R AbaBot g'olib |
| 4 Topib javob beradigan AI | `04_llm_rag.html` | 4-1 kichik til modeli · LLM yakka javob beradi · 4-2 RAG simulyatori · 4-3 bo'lak o'lchami tajribasi · 4-4 gibrid qidiruv · 4-5 eski hujjatlar tekshiruvi | Faqat vektor va ma'no+belgini aralashtirish → F Tadqiqotchi pashsha g'olib |
| 5 Real holatlar | `05_cases.html` | 5-1 film tavsiyachi · 5-2 SNS holat xonasi (reklama, yangi hikoya) · 5-3 chatbot xotira ombori · 5-4 joriy etish baholovchisi | Belgi o'xshashligi va koordinata → R AbaBot g'olib |
| 6 LLM topilgan ma'lumotni qanday o'qiydi (maxsus bob) | `06_attention_3d.html` | 6-1 3D ombor xaritasi va so'rov qatorlari · 6-2 token va pozitsiya spiral 3D · 6-3 diqqat 3D (Q·K·V, Q o'zgartirish) · 6-4 transformer 3 qavatli minora (uch bosh, sababiy maska) · 6-5 keyingi so'zni tanlash | 2 manba va 5 manba → F Tadqiqotchi pashsha g'olib |
| 7 Koordinatalar va munosabatlar (maxsus bob) | `07_graph_ontology.html` | 7-1 kosinus ball taqsimoti va chegara · 7-2 bilim grafi 3D · 7-3 GraphRAG · 7-4 ontologiya bilan doira va qoida tekshiruvi · 7-5 savolga qarab vosita tanlash | Faqat vektor va GraphRAG → R AbaBot g'olib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Lapflix boshqaruv xonasi: sharh qidiruv oynasi · mijozlar markazi RAG oynasi · SNS holat xonasi · ombor boshqaruv xonasi (12 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.js qayta hisoblaydi)

| Nima | Qiymat |
|---|---|
| LIKE '%qiziq%' bilan «qiziq deb yozilgan sharhlar» topish | 17 ta topildi, aniqlik 82,4%, eslab qolish 11,6% (to'g'ri 121 ta) |
| Sakkiz xil ma'no qidiruvi F1 o'rtachasi: faqat LIKE / lug'at / koordinata / uzunlikni saqlovchi ichki ko'paytma | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 nuqta, tortmalar indeksi nprobe 1·4 | qamrov 79.8%·99.8%, solishtirish 138·406 marta (to'liq 5 000 marta) |
| Graf indeksi ef 10 va 40 | Eslab qolish 97,2% va 99,7%, taqqoslash 111 va 204 |
| RAG to'g'ri javob (k 3, α 0,5): bo'lak 80, 150, 250 belgi | 81% · 94% · 94% |
| RAG k 1 to'g'ri savollar: faqat vektor / aralashtirish (α 0,3) | 10 / 13 (16 ta savol) |
| 24 o'lchovli 483 ta sharh koordinatasi, javon 16 ta, nprobe 1·4·8 (yuqori o'lchov tekshiruvi) | Eslab qolish 62,9%·85,0%·92,5% |
| To'g'ri bo'lakka qaragan diqqat (1, 2, 5 manba, o'quv uchun) | 85.7% · 55.7% · 49.5% |
| Ko'p qadamli 6 savol: faqat vektor (2 bo'lak) / GraphRAG (2 qadam) | 5 / 6 |
| Ikkinchi hafta reklama filtri F1: belgi o'xshashligi / koordinata | 0.818 / 0.963 (chegara birinchi hafta bo‘yicha sozlangan) |

## Ma'lumotlar va raqamlarni ko'rsatish tamoyili

- **Barcha ma'lumotlar virtual.** 8 ta film, 483 ta sharh, 139 ta SNS posti, virtual OTT «Lapflix» ko'rsatmalari 12 ta hujjat va 16 ta savol `code/make_data.py` yordamida yaratilgan. Har bir sharhda «nimani yaxshi/yomon dedi» belgisi bor, qidiruv shu bo'yicha baholanadi.
- **O'quv embeddinglari:** odam tomonidan ma'nosi belgilangan 289 ta so'z, 24 o'lchov (har bir o'lchovda "qiziqarli", "hissiy" kabi nom) — `code/lexicon.py`. Haqiqiy embedding modeli (384–1 536 o'lchov, nomsiz) mohiyatini ko'z bilan ko'rsatish uchun tushuntirish modeli. Inkor so'zlari ("emas", "-may") yonidagi so'zning "yaxshi-yomon" ma'nosini teskari qiladi. Bu lug'at laboratoriya ma'lumotlari uslubini hisobga olib tuzilgan, shuning uchun koordinata bo'yicha qidiruv ballari haqiqiy model yangi ma'lumotlarda qidirgandagidan yuqoriroq bo'lishi mumkin (tushuntirish uchun solishtirish).
- Sahifadagi barcha tajribalar `build/vlab.js` yordamida brauzerda hisoblanadi, xuddi shu hisob `code/analysis.js` tomonidan `data/results.json` ga yoziladi (matndagi raqamlarning asli).
- 4 va 5-boblarda **LLM matn yozadigan qismi oldindan yozilgan javoblar bilan taqlid qilinadi**. Topish, ball va to'g'ri javobni aniqlash esa haqiqiy hisob.
- 6-bobdagi **diqqat o'quv koordinatalari bilan taqlid qilingan tushuntirish**dir (Q = K = V, Q o'zgartirishi, uch bosh qoidasi va keyingi so'zning oldindan ehtimoli odamlar belgilagan taxmin). Vektor MB qidiruvi (model tashqarisida) va diqqat (model ichida) boshqa joyda ro'y berishi ta'kidlanadi.
- 7-bobdagi bilim grafi (45 nuqta, 37 fakt) va ontologiya (37 sinf) Lapflix ko'rsatma hujjatlaridan odamlar tomonidan ajratib olingan tushuntirish uchun (`code/make_graph.py`).
- 3-bobdagi 5 000 nuqta — tushuntirish uchun 2 o'lchovli nuqtalar bulutidir, grafik indeksi esa HNSW ning ikki qavatga soddalashtirilgan tushuntirish amalga oshirilishidir.
- Raqamlar o'quv misoli, haqiqiy xizmat boshqaruvi yoki investitsiya tavsiyasi emas.

## Papka

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Mualliflik huquqi

Qahramonlar (Doktor, yordamchi Haru, Tadqiqotchi pashsha, AbaBot, stajyor Sia, stajyor Moa, X1–X3) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Filmlar, sharhlar, SNS postlari va Lapflix hujjatlari shu laboratoriya yaratgan virtual ma'lumotlardir. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Лаборатория векторных БД — как хранить то, что не помещается в таблицу (vector_db_lab)

> Оценки фильмов легко поместить в таблицу, но где и как хранить «смысл» отзывов и постов в соцсетях, чтобы их можно было найти?

Ассистент Хару впервые проводит обучение стажёров. Хару, волнуясь, задаёт вопросы стажёрам Сие и Моа и ведёт занятие; если застревают, помогают Исследователь-дрозофила и АбаБот, а на каждом этапе Доктор подводит итог. X1–X3 в зрительном зале наблюдают и переживают за дрожащую Хару.
Начиная с ограничений реляционных БД (таблицы, SQL) и особенностей естественного языка, пять глав: эмбеддинги → индекс векторной БД → LLM и RAG → примеры из практики; два спецкурса (внимание и трансформер в 3D, косинусное сходство на практике, граф знаний и онтология); и практический полигон. В каждой главе 4–5 интерактивных инструментов (динамические панели, в главах 6 и 7 — 3D).

- Сайт: https://adminmrobo.github.io/vector_db_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/vector_db_lab
- Связанные курсы: [Проектирование баз данных](https://adminmrobo.github.io/data_base_design/) · [Искусственный интеллект и анализ естественных данных](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Область: искусственный интеллект (обработка естественного языка · эмбеддинги · векторный поиск · LLM · RAG)

Автор · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в меню в верхней части страницы или в баннере 🌐 в правом нижнем углу выберите язык. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | Этапы и инструменты | Поединок |
|---|---|---|---|
| Оглавление | `index.html` | Пояснение в 3 строках · персонажи и история · соответствие девяти инфографическим изображениям · предпросмотр (буквы против смысла) · счёт поединков · данные | — |
| 1 То, что не помещается в таблицу | `01_why_not_table.html` | 1-1 Практикум SQL · 1-2 Поиск LIKE · 1-3 Проектирование правил для тегов соцсетей · 1-4 Девять карточек признаков естественного языка | LIKE один против словаря синонимов → Ф Дрозофила побеждает |
| 2 Слова как координаты | `02_embedding.html` | 2-1 Подсчёт слов против координат смысла · 2-2 Разбор эмбеддингов + карта слов · 2-3 Две стрелки (три оси) · 2-4 Семантический поиск | Косинус против скалярного произведения без нормировки → Ф Дрозофила побеждает |
| 3 Векторный склад | `03_vector_store.html` | 3-1 Калькулятор записей и ёмкости · 3-2 Индекс-ящики (IVF) · 3-3 Граф поиска пути (HNSW) · 3-4 Фильтр по метаданным · 3-5 Где хранить | Полный перебор против IVF → Р АбаБот побеждает |
| 4 ИИ, который ищет и отвечает | `04_llm_rag.html` | 4-1 Маленькая языковая модель · LLM отвечает сам · 4-2 Симулятор RAG · 4-3 Лаборатория размера фрагментов · 4-4 Гибридный поиск · 4-5 Чек-лист устаревших документов | Только вектор против смеси смысла и букв → Ф Дрозофила побеждает |
| 5 Примеры из практики | `05_cases.html` | 5-1 Рекомендатель фильмов · 5-2 Пульт соцсетей (реклама, новые истории) · 5-3 Память чат-бота · 5-4 Помощник по решению о внедрении | Совпадение букв против координат → Р АбаБот побеждает |
| 6 Как LLM читает найденные материалы (спецкурс) | `06_attention_3d.html` | 6-1 3D-карта склада и строки промпта · 6-2 3D-спираль токенов и позиций · 6-3 3D-внимание (Q·K·V, преобразование Q) · 6-4 Трёхэтажная башня трансформера (три головы, каузальная маска) · 6-5 Выбор следующего слова | 2 источника против 5 → Ф Дрозофила побеждает |
| 7 Координаты и связи (спецкурс) | `07_graph_ontology.html` | 7-1 Распределение косинусных баллов и порог · 7-2 3D-граф знаний · 7-3 GraphRAG · 7-4 Онтология для границ и проверки правил · 7-5 Выбор инструмента под вопрос | Только вектор против GraphRAG → Р АбаБот побеждает |
| Последняя глава · Практический полигон | `practice/index.html` | Пульт Ляпфликс: поиск отзывов · RAG-окно службы поддержки · пульт соцсетей · кладовая (12 заданий) | — |

## Ключевые цифры (воспроизведение code/analysis.js)

| Что | Значение |
|---|---|
| Найти «интересные» отзывы через LIKE '%интересн%' | Найдено 17, точность 82,4%, полнота 11,6% (правильных 121) |
| Средний F1 по восьми смысловым поискам: один LIKE / словарь синонимов / поиск по координатам / скалярное произведение без нормировки | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 точек, индекс ящиков nprobe 1 и 4 | полнота 79,8% и 99,8%, сравнений 138 и 406 (полный перебор — 5 000) |
| Индекс-граф ef 10·40 | Полнота 97,2%·99,7%, сравнений 111·204 |
| Точность RAG (k 3, α 0,5): фрагменты 80·150·250 символов | 81% · 94% · 94% |
| Правильных при k 1: только вектор / смешивание (α 0,3) | 10 из 13 (16 вопросов) |
| 483 координаты отзывов в 24 измерениях, 16 ящиков, nprobe 1·4·8 (проверка многомерности) | Полнота 62,9%·85,0%·92,5% |
| Внимание, задержанное на правильном фрагменте (1·2·5 источников, учебный пример) | 85.7% · 55.7% · 49.5% |
| 6 вопросов с многошаговыми связями: только вектор (2 фрагмента) / GraphRAG (2 шага) | 5 / 6 |
| F1 фильтра рекламы на второй неделе: совпадение букв / координаты | 0.818 / 0.963 (порог подобран по первой неделе) |

## Данные и принципы показа цифр

- **Все данные вымышлены.** 8 фильмов, 483 отзыва, 139 постов в соцсетях, 12 документов поддержки вымышленного онлайн-кинотеатра «Ляпфликс» и 16 вопросов создаёт `code/make_data.py`. У каждого отзыва есть метка «что хвалили или ругали», по которой проверяется поиск.
- **Учебные эмбеддинги:** 289 слов, отобранных людьми, 24 измерения (у каждого есть название, например «развлечение» или «эмоции») — `code/lexicon.py`. Учебная модель, которая делает принцип эмбеддингов наглядным; настоящие модели (384–1 536 измерений) без названий осей. Отрицания («не», «~не») переворачивают «хорошо/плохо» соседнего слова. Словарь составлен под язык данных этой лаборатории, поэтому оценки поиска по координатам на незнакомых данных могут выглядеть мягче, чем у настоящей модели (учебное сравнение).
- Все эксперименты на странице считаются в браузере через `build/vlab.js`, и те же вычисления в `code/analysis.js` записывают результаты в `data/results.json` (источник цифр в тексте).
- В главах 4 и 5 **часть, где LLM пишет текст, имитируется заранее заготовленными ответами**. Поиск, баллы и определение правильности — настоящие вычисления.
- **Внимание в главе 6 — учебная имитация на координатах** (Q = K = V, преобразование Q, правило трёх голов и априорные вероятности следующего слова — допущения, заданные людьми). Поиск в векторной БД (вне модели) и внимание (внутри модели) происходят в разных местах; это подчёркнуто.
- Граф знаний главы 7 (45 узлов, 37 фактов) и онтология (37 классов) вручную извлечены из документов онлайн-кинотеатра «Ляпфликс» для объяснения (`code/make_graph.py`).
- Учебные 5 000 точек в главе 3 — двумерное облако, а граф — упрощённая двухслойная реализация HNSW.
- Цифры — учебные примеры и не являются рекомендацией по эксплуатации или инвестициям.

## Папка

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Пересоздать

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Авторские права

Права на имена и образы персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёр Сия, стажёр Моа, X1–X3) принадлежат Ан Сансуну, их нельзя использовать без разрешения. Фильмы, отзывы, посты в соцсетях и документы «Ляпфликс» — вымышленные данные этой лаборатории. Лицензию на текст страницы и код определяет автор.

---

<a id="vi"></a>

# Phòng thí nghiệm CSDL vector — cách lưu những gì không chứa được trong bảng (vector_db_lab)

> Điểm đánh giá phim thì đưa vào bảng được, nhưng «ý nghĩa» của đánh giá và bài SNS thì lưu ở đâu, thế nào để có thể tìm được?

Trợ lý Haru lần đầu phụ trách đào tạo thực tập sinh. Haru vừa hồi hộp vừa đặt câu hỏi cho thực tập sinh Sia và Moa để dẫn dắt buổi học; khi bị kẹt, Nhà nghiên cứu Ruồi giấm và AbaBot giúp bằng thí nghiệm, còn Tiến sĩ tổng kết từng bước. X1~X3 ở khán đài dõi theo và lo lắng cho Haru.
Bắt đầu từ giới hạn của CSDL quan hệ (bảng·SQL) và đặc điểm của dữ liệu ngôn ngữ tự nhiên, đi qua embedding → chỉ mục CSDL vector → LLM và RAG → ca thực tế trong năm chương, hai chương đặc biệt (attention·transformer 3D, cosine thực hành·đồ thị tri thức·ontology) và bài thực hành cuối. Mỗi chương có 4~5 công cụ thí nghiệm có thể thao tác trực tiếp (bảng động; chương 6·7 có cả 3D).

- Trang web: https://adminmrobo.github.io/vector_db_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/vector_db_lab
- Khóa học liên quan: [Thiết kế cơ sở dữ liệu](https://adminmrobo.github.io/data_base_design/) · [Phân tích dữ liệu AI và ngôn ngữ tự nhiên](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Lĩnh vực: Trí tuệ nhân tạo (xử lý ngôn ngữ tự nhiên · embedding · tìm kiếm vector · LLM · RAG)

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 chọn ngôn ngữ ở menu đầu trang hoặc trong biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bằng chữ (LIKE, từ đầu)

| ④ Quản lý kho | Tệp | Các bước và công cụ thí nghiệm | Đối đầu |
|---|---|---|---|
| Bằng chữ (LIKE, từ đầu) | `index.html` | Ba dòng hướng dẫn · nhân vật và câu chuyện · bảng đối chiếu chín hình minh họa · xem trước (chữ vs ý nghĩa) · thành tích đối đầu · dữ liệu | — |
| 1 Những gì bảng không chứa được | `01_why_not_table.html` | 1-1 Phòng thực hành SQL · 1-2 Máy tìm LIKE · 1-3 Thiết kế quy tắc thẻ SNS · 1-4 Chín thẻ đặc trưng ngôn ngữ tự nhiên | LIKE đơn thuần vs từ điển đồng nghĩa → F Ruồi giấm thắng |
| 2 Biến lời thành tọa độ | `02_embedding.html` | 2-1 Đếm từ vs tọa độ ý nghĩa · 2-2 Phòng mổ embedding + bản đồ từ · 2-3 Hai mũi tên (ba trục) · 2-4 Máy tìm kiếm ngữ nghĩa | Cosine vs tích vô hướng giữ nguyên độ dài → F Ruồi giấm thắng |
| 3 Kho vector | `03_vector_store.html` | 3-1 Máy tính bản ghi·dung lượng · 3-2 Chỉ mục ngăn kéo (IVF) · 3-3 Chỉ mục đường đi đồ thị (HNSW) · 3-4 Bộ lọc metadata · 3-5 Lưu ở đâu | So sánh toàn bộ vs IVF → R AbaBot thắng |
| 4 AI tìm rồi trả lời | `04_llm_rag.html` | 4-1 Mô hình ngôn ngữ nhỏ·LLM trả lời một mình · 4-2 Mô phỏng RAG · 4-3 Phòng thí nghiệm kích thước mảnh · 4-4 Tìm kiếm lai · 4-5 Danh sách kiểm tra tài liệu cũ | Chỉ vector vs trộn ý nghĩa+chữ → F Ruồi giấm thắng |
| 5 Ca thực tế | `05_cases.html` | 5-1 Máy gợi ý phim · 5-2 Phòng theo dõi SNS (quảng cáo·chuyện mới) · 5-3 Kho nhớ của chatbot · 5-4 Trợ lý quyết định áp dụng | Trùng chữ vs tọa độ → R AbaBot thắng |
| 6 LLM đọc tài liệu tìm được như thế nào (chương đặc biệt) | `06_attention_3d.html` | 6-1 Bản đồ kho 3D·dòng prompt · 6-2 Token·xoắn ốc vị trí 3D · 6-3 Attention 3D (Q·K·V, biến đổi Q) · 6-4 Tháp transformer 3 tầng (ba đầu, mặt nạ nhân quả) · 6-5 Chọn từ tiếp theo | 2 căn cứ vs 5 căn cứ → F Ruồi giấm thắng |
| 7 Tọa độ và quan hệ (chương đặc biệt) | `07_graph_ontology.html` | 7-1 Phân bố điểm cosine·ngưỡng · 7-2 Đồ thị tri thức 3D · 7-3 GraphRAG · 7-4 Dùng ontology để định phạm vi·kiểm tra quy tắc · 7-5 Chọn công cụ theo câu hỏi | Chỉ vector vs GraphRAG → R AbaBot thắng |
| Chương cuối · Bài thực hành | `practice/index.html` | Phòng điều hành Lapflix: quầy tìm kiếm đánh giá · quầy RAG trung tâm hỗ trợ · phòng theo dõi SNS · phòng quản lý kho (12 nhiệm vụ) | — |

## Các con số chính (tái hiện bằng code/analysis.js)

| Gì | Giá trị |
|---|---|
| Tìm «đánh giá nói là hay» bằng LIKE '%hay%' | Tìm được 17, độ chính xác 82,4%, recall 11,6% (121 đúng) |
| F1 trung bình tìm kiếm theo tám kiểu ý nghĩa: LIKE đơn thuần / từ điển đồng nghĩa / tìm kiếm tọa độ / tích vô hướng giữ độ dài | 0.442 / 0.831 / 0.842 / 0.719 |
| 5.000 điểm, chỉ mục ngăn kéo nprobe 1·4 | Recall 79,8%·99,8%, so sánh 138·406 lần (toàn bộ 5.000 lần) |
| Chỉ mục đồ thị ef 10·40 | Recall 97,2%·99,7%, so sánh 111·204 lần |
| Tỷ lệ đúng RAG (k 3, α 0,5): mảnh 80·150·250 ký tự | 81% · 94% · 94% |
| RAG k 1 câu đúng: chỉ vector / trộn (α 0,3) | 10 / 13 (16 câu hỏi) |
| 483 tọa độ đánh giá 24 chiều, ngăn kéo 16 cái nprobe 1·4·8 (kiểm tra chiều cao) | Recall 62,9%·85,0%·92,5% |
| Attention dừng ở mảnh đúng (1·2·5 căn cứ, giáo dục) | 85.7% · 55.7% · 49.5% |
| 6 câu hỏi nhiều bước: chỉ vector (2 mảnh) / GraphRAG (2 bước) | 5 / 6 |
| F1 lọc quảng cáo tuần hai: trùng chữ / tọa độ | 0.818 / 0.963 (ngưỡng chỉnh theo tuần đầu) |

## Nguyên tắc về dữ liệu và cách ghi số

- **Toàn bộ dữ liệu là giả.** 8 bộ phim, 483 đánh giá, 139 bài SNS, 12 tài liệu hướng dẫn của OTT ảo «Lapflix» và 16 câu hỏi được tạo bởi `code/make_data.py`. Mỗi đánh giá có nhãn «nó khen hay chê cái gì», dùng để chấm điểm tìm kiếm.
- **Embedding giáo dục:** 289 từ có ý nghĩa do con người xác định, 24 chiều (mỗi chiều có tên như «vui», «xúc động») — `code/lexicon.py`. Đây là phần giải thích được làm để thấy nguyên lý của embedding mô hình thực tế (384~1.536 chiều, không có tên). Từ phủ định («không», «chẳng») lật ngược «hay dở» của từ đứng ngay bên cạnh. Từ điển này được xây dựng dựa trên văn phong dữ liệu của phòng thí nghiệm, nên điểm tìm kiếm tọa độ có thể cao hơn khi mô hình thực tế tìm dữ liệu chưa từng gặp (so sánh mang tính giải thích).
- Mọi thí nghiệm trong trang được tính trực tiếp trên trình duyệt bằng `build/vlab.js`, và cùng phép tính đó được `code/analysis.js` lưu vào `data/results.json` (bản gốc của các con số trong bài).
- Ở chương 4·5, **phần LLM viết câu chữ được bắt chước bằng câu trả lời soạn sẵn**. Việc tìm kiếm·chấm điểm·phán đoán đúng sai là tính toán thực.
- Ở chương 6, **attention là phần giải thích bắt chước bằng tọa độ giáo dục** (Q = K = V, biến đổi Q, quy tắc ba đầu và xác suất từ tiếp theo là giả định do con người đặt). Chương này nhấn mạnh rằng tìm kiếm vector DB (bên ngoài mô hình) và attention (bên trong mô hình) diễn ra ở những nơi khác nhau.
- Đồ thị tri thức (45 điểm·37 sự thật) và ontology (37 lớp) ở chương 7 được con người trích xuất từ tài liệu của Lapflix để giải thích (`code/make_graph.py`).
- Các 5.000 điểm ở chương 3 là đám mây điểm 2 chiều để giải thích, còn chỉ mục đồ thị là bản triển khai HNSW rút gọn còn hai tầng để giải thích.
- Các con số là ví dụ giáo dục, không phải khuyến nghị vận hành hay đầu tư cho dịch vụ thực tế.

## Thư mục

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Tạo lại

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Bản quyền

Bản quyền tên và thiết lập·hình vẽ của nhân vật (Tiến sĩ·Trợ lý Haru·Nhà nghiên cứu Ruồi giấm·AbaBot·Thực tập sinh Sia·Thực tập sinh Moa·X1~X3) thuộc về Ahn Sangsun và không được dùng khi chưa có sự cho phép. Phim·đánh giá·bài SNS·tài liệu Lapflix là dữ liệu giả do phòng thí nghiệm này tạo ra. Giấy phép của nội dung trang và mã nguồn do tác giả quyết định.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vektor MB laboratoriyasi — jadvalga sig'maydigan so'zni qanday saqlash (vector_db_lab)

> Film yulduzlarini jadvalga yozish oson, lekin sharh va SNS postlarining «ma'nosi»ni qayerda va qanday saqlab, topish mumkin?

Yordamchi Haru birinchi marta stajyorlarni o'qitishni o'z zimmasiga oldi. Haru hayajonda Sia va Moa stajyorlariga savol berib darsni olib boradi, qiynalganda Tadqiqotchi pashsha va AbaBot tajriba bilan yordam beradi, har bosqichda Doktor xulosa chiqaradi. Tomoshabinlar X1–X3 hayajonlangan Harudan xavotirda kuzatadilar.
Relyatsion DB (jadval, SQL) cheklovlaridan va tabiiy til ma'lumotlarining xususiyatlaridan boshlab: embedding → vektor MB indeksi → LLM va RAG → real holatlar, so'ng ikki maxsus bob (diqqat va transformer 3D; kosinus amaliyoti, bilim grafi va ontologiya) va amaliy mashqqa o'tiladi. Har bobda o'zingiz boshqaradigan 4–5 ta tajriba vositasi bor (dinamik panel; 6 va 7-boblarda 3D ham).

- Sayt: https://adminmrobo.github.io/vector_db_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/vector_db_lab
- Bog'liq kurslar: [Ma'lumotlar bazasini loyihalash](https://adminmrobo.github.io/data_base_design/) · [Sun'iy intellekt va tabiiy til ma'lumotlarini tahlil qilish](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Soha: sun'iy intellekt (tabiiy tilni qayta ishlash · embedding · vektor qidiruvi · LLM · RAG)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda o'qiladi.

- Tanlash: sahifa tepasidagi menyudagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqichlar va tajriba vositalari | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qatorli yo'riqnoma · qahramonlar va hikoya · infografika rasmlarining to'qqiz talik moslik jadvali · oldindan ko'rish (matn va ma'no) · bellashuv natijalari · ma'lumotlar | — |
| 1 Jadvalga sig'maydigan so'z | `01_why_not_table.html` | 1-1 SQL mashq xonasi · 1-2 LIKE qidiruvchi · 1-3 SNS teg qoidasi loyihalovchisi · 1-4 tabiiy til xususiyatlari kartasi (9 ta) | Faqat LIKE va lug'at → F Tadqiqotchi pashsha g'olib |
| 2 So'zni koordinataga | `02_embedding.html` | 2-1 so'zlarni sanash va ma'no koordinatasi · 2-2 embedding tahlil xonasi + so'z xaritasi · 2-3 ikki strelka (uch o'lcham) · 2-4 ma'noli qidiruvchi | Kosinus va uzunlikni saqlovchi ichki ko'paytma → F Tadqiqotchi pashsha g'olib |
| 3 Vektor ombori | `03_vector_store.html` | 3-1 yozuv va hajm hisoblagichi · 3-2 javon indeksi (IVF) · 3-3 yo'l topish grafi (HNSW) · 3-4 metama'lumot filtri · 3-5 qayerda saqlash | To'liq taqqoslash va IVF → R AbaBot g'olib |
| 4 Topib javob beradigan AI | `04_llm_rag.html` | 4-1 kichik til modeli · LLM yakka javob beradi · 4-2 RAG simulyatori · 4-3 bo'lak o'lchami tajribasi · 4-4 gibrid qidiruv · 4-5 eski hujjatlar tekshiruvi | Faqat vektor va ma'no+belgini aralashtirish → F Tadqiqotchi pashsha g'olib |
| 5 Real holatlar | `05_cases.html` | 5-1 film tavsiyachi · 5-2 SNS holat xonasi (reklama, yangi hikoya) · 5-3 chatbot xotira ombori · 5-4 joriy etish baholovchisi | Belgi o'xshashligi va koordinata → R AbaBot g'olib |
| 6 LLM topilgan ma'lumotni qanday o'qiydi (maxsus bob) | `06_attention_3d.html` | 6-1 3D ombor xaritasi va so'rov qatorlari · 6-2 token va pozitsiya spiral 3D · 6-3 diqqat 3D (Q·K·V, Q o'zgartirish) · 6-4 transformer 3 qavatli minora (uch bosh, sababiy maska) · 6-5 keyingi so'zni tanlash | 2 manba va 5 manba → F Tadqiqotchi pashsha g'olib |
| 7 Koordinatalar va munosabatlar (maxsus bob) | `07_graph_ontology.html` | 7-1 kosinus ball taqsimoti va chegara · 7-2 bilim grafi 3D · 7-3 GraphRAG · 7-4 ontologiya bilan doira va qoida tekshiruvi · 7-5 savolga qarab vosita tanlash | Faqat vektor va GraphRAG → R AbaBot g'olib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Lapflix boshqaruv xonasi: sharh qidiruv oynasi · mijozlar markazi RAG oynasi · SNS holat xonasi · ombor boshqaruv xonasi (12 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.js qayta hisoblaydi)

| Nima | Qiymat |
|---|---|
| LIKE '%qiziq%' bilan «qiziq deb yozilgan sharhlar» topish | 17 ta topildi, aniqlik 82,4%, eslab qolish 11,6% (to'g'ri 121 ta) |
| Sakkiz xil ma'no qidiruvi F1 o'rtachasi: faqat LIKE / lug'at / koordinata / uzunlikni saqlovchi ichki ko'paytma | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 nuqta, tortmalar indeksi nprobe 1·4 | qamrov 79.8%·99.8%, solishtirish 138·406 marta (to'liq 5 000 marta) |
| Graf indeksi ef 10 va 40 | Eslab qolish 97,2% va 99,7%, taqqoslash 111 va 204 |
| RAG to'g'ri javob (k 3, α 0,5): bo'lak 80, 150, 250 belgi | 81% · 94% · 94% |
| RAG k 1 to'g'ri savollar: faqat vektor / aralashtirish (α 0,3) | 10 / 13 (16 ta savol) |
| 24 o'lchovli 483 ta sharh koordinatasi, javon 16 ta, nprobe 1·4·8 (yuqori o'lchov tekshiruvi) | Eslab qolish 62,9%·85,0%·92,5% |
| To'g'ri bo'lakka qaragan diqqat (1, 2, 5 manba, o'quv uchun) | 85.7% · 55.7% · 49.5% |
| Ko'p qadamli 6 savol: faqat vektor (2 bo'lak) / GraphRAG (2 qadam) | 5 / 6 |
| Ikkinchi hafta reklama filtri F1: belgi o'xshashligi / koordinata | 0.818 / 0.963 (chegara birinchi hafta bo‘yicha sozlangan) |

## Ma'lumotlar va raqamlarni ko'rsatish tamoyili

- **Barcha ma'lumotlar virtual.** 8 ta film, 483 ta sharh, 139 ta SNS posti, virtual OTT «Lapflix» ko'rsatmalari 12 ta hujjat va 16 ta savol `code/make_data.py` yordamida yaratilgan. Har bir sharhda «nimani yaxshi/yomon dedi» belgisi bor, qidiruv shu bo'yicha baholanadi.
- **O'quv embeddinglari:** odam tomonidan ma'nosi belgilangan 289 ta so'z, 24 o'lchov (har bir o'lchovda "qiziqarli", "hissiy" kabi nom) — `code/lexicon.py`. Haqiqiy embedding modeli (384–1 536 o'lchov, nomsiz) mohiyatini ko'z bilan ko'rsatish uchun tushuntirish modeli. Inkor so'zlari ("emas", "-may") yonidagi so'zning "yaxshi-yomon" ma'nosini teskari qiladi. Bu lug'at laboratoriya ma'lumotlari uslubini hisobga olib tuzilgan, shuning uchun koordinata bo'yicha qidiruv ballari haqiqiy model yangi ma'lumotlarda qidirgandagidan yuqoriroq bo'lishi mumkin (tushuntirish uchun solishtirish).
- Sahifadagi barcha tajribalar `build/vlab.js` yordamida brauzerda hisoblanadi, xuddi shu hisob `code/analysis.js` tomonidan `data/results.json` ga yoziladi (matndagi raqamlarning asli).
- 4 va 5-boblarda **LLM matn yozadigan qismi oldindan yozilgan javoblar bilan taqlid qilinadi**. Topish, ball va to'g'ri javobni aniqlash esa haqiqiy hisob.
- 6-bobdagi **diqqat o'quv koordinatalari bilan taqlid qilingan tushuntirish**dir (Q = K = V, Q o'zgartirishi, uch bosh qoidasi va keyingi so'zning oldindan ehtimoli odamlar belgilagan taxmin). Vektor MB qidiruvi (model tashqarisida) va diqqat (model ichida) boshqa joyda ro'y berishi ta'kidlanadi.
- 7-bobdagi bilim grafi (45 nuqta, 37 fakt) va ontologiya (37 sinf) Lapflix ko'rsatma hujjatlaridan odamlar tomonidan ajratib olingan tushuntirish uchun (`code/make_graph.py`).
- 3-bobdagi 5 000 nuqta — tushuntirish uchun 2 o'lchovli nuqtalar bulutidir, grafik indeksi esa HNSW ning ikki qavatga soddalashtirilgan tushuntirish amalga oshirilishidir.
- Raqamlar o'quv misoli, haqiqiy xizmat boshqaruvi yoki investitsiya tavsiyasi emas.

## Papka

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Mualliflik huquqi

Qahramonlar (Doktor, yordamchi Haru, Tadqiqotchi pashsha, AbaBot, stajyor Sia, stajyor Moa, X1–X3) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Filmlar, sharhlar, SNS postlari va Lapflix hujjatlari shu laboratoriya yaratgan virtual ma'lumotlardir. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="en"></a>

# Vector DB Lab — how to store words a table can't hold (vector_db_lab)

> Movie ratings fit in a table, but how and where do you store the "meaning" of reviews and SNS posts so you can search for them?

Assistant Haru leads an intern training session for the first time. Haru guides the class by posing questions to interns Sia and Moa; when they get stuck, the Fruit Fly Researcher and AbaBot help with experiments, and the Doctor summarizes at each step. From the gallery, X1–X3 watch, worried about the nervous Haru.
Starting from the limits of relational DBs (tables and SQL) and the nature of natural-language data, the course moves through embeddings → vector DB indexes → LLM and RAG → field cases in five chapters, two special chapters (attention and Transformer in 3D; cosine in practice, knowledge graphs, ontologies), and a practice arena. Every chapter has 4–5 interactive experiment tools (dynamic dashboards; Chapters 6–7 include 3D).

- Site: https://adminmrobo.github.io/vector_db_lab/index.en.html
- Repository: https://github.com/adminmrobo/vector_db_lab
- Related courses: [Database Design](https://adminmrobo.github.io/data_base_design/) · [AI and Natural-Language Data Analysis](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Field: Artificial intelligence (natural language processing · embeddings · vector search · LLM · RAG)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Add `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Stages and experiment tools | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · cast and story · correspondence table for nine infographic images · preview (letters vs. meaning) · showdown record · data | — |
| 1 Words a table can't hold | `01_why_not_table.html` | 1-1 SQL lab · 1-2 LIKE search tool · 1-3 SNS tag rule design tool · 1-4 nine natural-language feature cards | LIKE only vs. synonym dictionary → F Fruit Fly wins |
| 2 Words as coordinates | `02_embedding.html` | 2-1 Counting words vs. meaning coordinates · 2-2 embedding dissection lab + word map · 2-3 two arrows (three axes) · 2-4 semantic search tool | Cosine vs. raw-length dot product → F Fruit Fly wins |
| 3 The vector storage room | `03_vector_store.html` | 3-1 record and capacity calculator · 3-2 bucket index (IVF) · 3-3 route-finding graph (HNSW) · 3-4 metadata filter · 3-5 where should it be stored? | Full comparison vs. IVF → R AbaBot wins |
| 4 AI that searches and then answers | `04_llm_rag.html` | 4-1 tiny language model · LLM answering alone · 4-2 RAG simulator · 4-3 chunk-size lab · 4-4 hybrid search · 4-5 outdated-document checklist | Vectors only vs. meaning + text mixed → F Fruit Fly wins |
| 5 Field cases | `05_cases.html` | 5-1 movie recommender · 5-2 SNS war room (ads and new stories) · 5-3 chatbot memory storage room · 5-4 adoption judgment helper | Text overlap vs. coordinates → R AbaBot wins |
| 6 How an LLM reads what it finds (special) | `06_attention_3d.html` | 6-1 3D storage map and prompt lines · 6-2 token and position spiral in 3D · 6-3 attention in 3D (Q·K·V, Q transform) · 6-4 three-floor Transformer tower (three heads, causal mask) · 6-5 choosing the next word | 2 evidence pieces vs. 5 → F Fruit Fly wins |
| 7 Coordinates and relations (special) | `07_graph_ontology.html` | 7-1 cosine score distribution and thresholds · 7-2 knowledge graph in 3D · 7-3 GraphRAG · 7-4 scoping and rule checks with an ontology · 7-5 choosing a tool per question | Vectors only vs. GraphRAG → R AbaBot wins |
| Final chapter · Practice arena | `practice/index.html` | LapFlix operations room: review search desk · customer-support RAG desk · SNS war room · storage room (12 missions) | — |

## Key numbers (reproduced by code/analysis.js)

| What | Value |
|---|---|
| Finding "reviews that say it's fun" with LIKE '%fun%' | 17 found, precision 82.4%, recall 11.6% (121 correct) |
| Average F1 across eight meaning-based searches: LIKE only / synonym dictionary / coordinate search / raw-length dot product | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000 dots, drawer index nprobe 1 and 4 | Recall 79.8% and 99.8%, 138 and 406 comparisons (5,000 for a full scan) |
| Graph index ef 10·40 | Recall 97.2%·99.7%, comparisons 111·204 |
| RAG correct rate (k 3, α 0.5): chunks 80·150·250 characters | 81% · 94% · 94% |
| RAG questions correct at k 1: vectors only / mixed (α 0.3) | 10 / 13 (16 questions) |
| 483 24-dimensional review coordinates, 16 buckets nprobe 1·4·8 (high-dimension check) | Recall 62.9%·85.0%·92.5% |
| Attention that stayed on the correct chunk (1, 2, 5 evidence pieces, teaching example) | 85.7% · 55.7% · 49.5% |
| 6 multi-step questions: vectors only (2 chunks) / GraphRAG (2 steps) | 5 / 6 |
| Second-week ad-filter F1: text overlap / coordinates | 0.818 / 0.963 (threshold set using the first week) |

## Data and number-display principles

- **All data is fictional.** 8 movies, 483 reviews, 139 SNS posts, 12 documents of FAQ for the fictional OTT service "LapFlix," and 16 questions are generated by `code/make_data.py`. Each review has a label tag saying what it praised or criticized, which is how searches are graded.
- **Teaching embedding:** 289 words with meanings assigned by people, 24 dimensions (each named, such as "fun" or "moving") — `code/lexicon.py`. This is an explanatory model that makes the principle of real embedding models (384–1,536 dimensions, unnamed) visible. Negation ("not", "isn't") flips the good/bad sense of the adjacent word. Because this dictionary was built knowing the tone of this lab's data, coordinate-search scores may be more generous than a real model's on data it has never seen (for comparison purposes only).
- Every experiment on the page is computed directly in the browser by `build/vlab.js`, and the same computation is saved to `data/results.json` by `code/analysis.js` (the source of the numbers in the text).
- In Chapters 4 and 5, **the part where the LLM writes sentences is imitated with pre-written answers.** Searching, scoring, and judging correct answers are real calculations.
- The **attention in Chapter 6 is an explanatory imitation using teaching coordinates** (Q = K = V, the Q transform, the three-head rule, and the prior probability of the next word are assumptions set by hand). It points out that vector DB search (outside the model) and attention (inside the model) happen in different places.
- The knowledge graph (45 points, 37 facts) and ontology (37 classes) in Chapter 7 are explanatory examples drawn by hand from the LapFlix FAQ documents (`code/make_graph.py`).
- The 5,000 dots in chapter 3 are a 2D point cloud for illustration, and the graph index is a simplified illustrative implementation of HNSW with two layers.
- The numbers are teaching examples, not operating or investment advice for any real service.

## Folder

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Regenerate

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, X1–X3) are copyrighted by Ahn Sangsun and may not be used without permission. The movies, reviews, SNS posts, and LapFlix documents are fictional data created by this lab. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 矢量数据库实验室 — 保存表格装不下的话语的方法 (vector_db_lab)

> 电影评分放进表格就行，但评论和 SNS 帖子的「意思」该存在哪里、怎样存才能找到？

助手夏鲁第一次负责实习生教学。夏鲁一边带着紧张的心情向实习生西娅、茉雅提问，一边主导课程；卡住的时候，果蝇研究员和算盘宝会用实验来帮忙；每个阶段博士都会进行总结。旁听席上的 X1~X3 担心着紧张的夏鲁，静静地看着。
从关系型数据库（表格·SQL）的局限和自然语言数据的特点出发，经过嵌入 → 向量数据库索引 → LLM 与 RAG → 现场案例共五章，加上特别讲座两章（注意力·Transformer 3D、余弦实战·知识图谱·本体），再到实战练习场。每一章都有 4~5 个可直接操作的实验工具（动态仪表盘，第 6、7 章含 3D）。

- 网站：https://adminmrobo.github.io/vector_db_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/vector_db_lab
- 相关课程：[数据库设计](https://adminmrobo.github.io/data_base_design/) · [人工智能与自然语言数据分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 领域：人工智能（自然语言处理 · 嵌入 · 向量搜索 · LLM · RAG）

作者 · 安尚善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会切换到该语言版本。若是直接通过译本网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 阶段与实验工具 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三行说明 · 角色与故事 · 信息图 9 幅图对照表 · 预览（文字 vs 意思） · 对决战绩 · 数据 | — |
| 1 表格装不下的话 | `01_why_not_table.html` | 1-1 SQL 实验室 · 1-2 LIKE 搜索器 · 1-3 SNS 标签规则设计器 · 1-4 自然语言特征卡 9 张 | 单纯 LIKE vs 同义词词典 → F 果蝇胜 |
| 2 把话语变成坐标 | `02_embedding.html` | 2-1 数词频 vs 意思坐标 · 2-2 嵌入解剖实验室 + 词地图 · 2-3 两根箭头（三种轴） · 2-4 语义搜索器 | 余弦 vs 保留长度的内积 → F 果蝇胜 |
| 3 向量仓库 | `03_vector_store.html` | 3-1 记录·容量计算器 · 3-2 抽屉索引（IVF） · 3-3 找路图（HNSW） · 3-4 元数据过滤 · 3-5 存在哪里？ | 全量比较 vs IVF → R 算盘宝胜 |
| 4 找来资料再回答的 AI | `04_llm_rag.html` | 4-1 小型语言模型·LLM 独自回答 · 4-2 RAG 模拟器 · 4-3 切片大小实验室 · 4-4 混合搜索 · 4-5 过时文档检查表 | 仅向量 vs 意思+字词混合 → F 果蝇胜 |
| 5 现场案例 | `05_cases.html` | 5-1 电影推荐器 · 5-2 SNS 监控室（广告·新话题） · 5-3 聊天机器人记忆仓库 · 5-4 引入判断助手 | 字词重叠 vs 坐标 → R 算盘宝胜 |
| 6 LLM 如何读取找到的资料（特别讲座） | `06_attention_3d.html` | 6-1 3D 仓库地图·提示行 · 6-2 词元·位置螺旋 3D · 6-3 注意力 3D（Q·K·V，Q 变换） · 6-4 Transformer 三层塔（三个头，因果掩码） · 6-5 选择下一个词 | 2 个依据 vs 5 个依据 → F 果蝇胜 |
| 7 坐标与关系（特别讲座） | `07_graph_ontology.html` | 7-1 余弦得分分布·阈值 · 7-2 知识图谱 3D · 7-3 GraphRAG · 7-4 用本体划定范围·规则检查 · 7-5 按问题选工具 | 仅向量 vs GraphRAG → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | Wrapflix 运营室：评论搜索窗口 · 客服 RAG 窗口 · SNS 监控室 · 仓库管理室（共 12 个任务） | — |

## 核心数字（由 code/analysis.js 复现）

| 内容 | 数值 |
|---|---|
| 用 LIKE '%好看%' 寻找「好看的评论」 | 找到 17 个，精确率 82.4%，召回率 11.6%（正确答案共 121 个） |
| 八种意思搜索的 F1 平均：单纯 LIKE / 同义词词典 / 坐标搜索 / 保留长度的内积 | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000个点，抽屉索引 nprobe 1·4 | 召回率 79.8%·99.8%，比较 138·406 次（全量 5,000 次） |
| 图索引 ef 10·40 | 召回率 97.2%·99.7%，比较 111·204 次 |
| RAG 正确率（k 3，α 0.5）：切片 80·150·250 字 | 81% · 94% · 94% |
| RAG k 1 答对的问题：仅向量 / 混合（α 0.3） | 10 / 13（共 16 个问题） |
| 24 维评论坐标 483 个，16 个抽屉 nprobe 1·4·8（高维确认） | 召回率 62.9%·85.0%·92.5% |
| 停留在正确切片上的注意力（1·2·5 个依据，教学用） | 85.7% · 55.7% · 49.5% |
| 6 个多步问题：仅向量（2 个切片） / GraphRAG（2 步） | 5 / 6 |
| 第二周广告过滤 F1：字词重叠 / 坐标 | 0.818 / 0.963（阈值按第一周校准） |

## 数据与数字的标注原则

- **所有数据均为虚构。** 8 部电影、483 条评论、139 条 SNS 帖子、虚构 OTT「Wrapflix」的 12 份说明文档和 16 个问题都由 `code/make_data.py` 生成。每条评论都带有「说了什么是好的/坏的」标签，用来为搜索打分。
- **教学用嵌入：** 人工定义了意思的289个词，24维（每一维都有“乐趣”“感动”等名字）—— `code/lexicon.py`。是为了让真实嵌入模型（384~1,536维，无名字）的原理可视化而做的说明用版本。“不”（“不”“没”）会反转相邻词的“好坏”。由于此词典是根据本实验室数据的用语制作的，坐标搜索得分可能比真实模型面对未见数据时偏高（仅作说明性比较）。
- 页面中的所有实验都通过 `build/vlab.js` 在浏览器中直接计算，同样的计算由 `code/analysis.js` 写入 `data/results.json`（正文数字的原始来源）。
- 在第 4、5 章中，**LLM 写句子的部分是以预先写好的答案模拟的**。检索、打分和正确判定是真实计算。
- 第 6 章的**注意力是用教学坐标模拟的说明用内容**（Q = K = V、Q 变换、三个头的规则以及下一个词的先验概率都是人为假设）。强调向量数据库搜索（模型之外）与注意力（模型之内）发生在不同的地方。
- 第 7 章的知识图谱（45 个点、37 条事实）和本体（37 个类）是从 Wrapflix 说明文档中人工提取的说明用内容（`code/make_graph.py`）。
- 第3章中的5,000个点是用于说明的二维点云，图索引是将 HNSW 简化为两层的说明用实现。
- 数字是教学示例，不构成实际服务运营或投资建议。

## 文件夹

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 版权

角色（博士、助手夏鲁、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安尚善所有，未经许可不得使用。电影、评论、SNS 帖子和 Wrapflix 文档是本实验室制作的虚构数据。页面正文和代码的许可条款由作者决定。

---

<a id="ja"></a>

# ベクトルDB研究室 — 表に収まらない言葉を保存する方法 (vector_db_lab)

> 映画の評価は表に入れればいいけど、レビューやSNSの投稿の「意味」はどこにどう保存すれば探せるだろう？

助手のハルが初めてインターン教育を任されました。ハルは緊張しながらインターンのシアとモアに質問を投げかけ、授業を進めます。詰まるとショウジョウバエ研究員とアバボットが実験で助け、各段階で博士がまとめます。観客席のX1〜X3は震えるハルを心配しながら見守っています。
リレーショナルDB（表・SQL）の限界と自然言語データの特徴から出発し、埋め込み → ベクトルDBの索引 → LLMとRAG → 現場の事例まで5つの章、特別講義2つ（アテンション・トランスフォーマーの3D、コサインの実戦・知識グラフ・オントロジー）、そして実戦演習場へ進みます。どの章にも自分で動かせる実験ツール（動的ダッシュボード、6・7章では3Dを含む）が4〜5個ずつあります。

- サイト：https://adminmrobo.github.io/vector_db_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/vector_db_lab
- 関連講座：[データベース設計](https://adminmrobo.github.io/data_base_design/) · [人工知能と自然言語データ分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 分野：人工知能（自然言語処理 · 埋め込み · ベクトル検索 · LLM · RAG）

著 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階と実験ツール | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行のご案内 · 登場人物と物語 · イラスト9点の対応表 · 先取り（文字 vs 意味） · 対決の戦績 · データ | — |
| 1 表に収まらない言葉 | `01_why_not_table.html` | 1-1 SQL実習室 · 1-2 LIKE検索機 · 1-3 SNSタグのルール設計機 · 1-4 自然言語の特徴カード9枚 | LIKE ひとつ vs 同義語辞書 → F ショウジョウバエの勝ち |
| 2 言葉を座標にする | `02_embedding.html` | 2-1 単語を数える vs 意味の座標 · 2-2 埋め込み解剖室＋単語の地図 · 2-3 矢印2本（3つの軸） · 2-4 意味検索機 | コサイン vs 長さのままの内積 → F ショウジョウバエの勝ち |
| 3 ベクトルの倉庫 | `03_vector_store.html` | 3-1 レコード・容量計算機 · 3-2 引き出し索引（IVF） · 3-3 道しるべグラフ（HNSW） · 3-4 メタデータフィルタ · 3-5 どこに保存するか | 全数比較 vs IVF → R アバボットの勝ち |
| 4 探して答えるAI | `04_llm_rag.html` | 4-1 小さな言語モデル・LLM一人で答える · 4-2 RAGシミュレーター · 4-3 かけらのサイズ実験室 · 4-4 ハイブリッド検索 · 4-5 古い文書のチェックリスト | ベクトルだけ vs 意味＋文字の混合 → F ショウジョウバエの勝ち |
| 5 現場の事例 | `05_cases.html` | 5-1 映画おすすめ機 · 5-2 SNS対策室（広告・新しい話題） · 5-3 チャットボットの記憶倉庫 · 5-4 導入判断ヘルパー | 文字の重なり vs 座標 → R アバボットの勝ち |
| 6 LLMは見つけた資料をどう読むか（特別講義） | `06_attention_3d.html` | 6-1 3D倉庫の地図・プロンプトの行 · 6-2 トークンと位置のらせん3D · 6-3 アテンション3D（Q・K・V、Q変換） · 6-4 トランスフォーマー3層の塔（頭3つ、因果マスク） · 6-5 次の言葉を選ぶ | 根拠2つ vs 5つ → F ショウジョウバエの勝ち |
| 7 座標と関係（特別講義） | `07_graph_ontology.html` | 7-1 コサインのスコア分布・基準 · 7-2 知識グラフ3D · 7-3 GraphRAG · 7-4 オントロジーで範囲を決める・ルールチェック · 7-5 質問ごとのツール選び | ベクトルだけ vs GraphRAG → R アバボットの勝ち |
| 最後の章 · 実戦演習場 | `practice/index.html` | ラップフリックス運営室：レビュー検索窓口 · カスタマーセンターRAG窓口 · SNS対策室 · 倉庫管理室（ミッション12個） | — |

## 核心の数字（code/analysis.js で再現）

| 何を | 値 |
|---|---|
| LIKE '%面白%' で「面白いというレビュー」を探す | 17件見つけ、適合率82.4%、再現率11.6%（正解121件） |
| 8通りの意味検索のF1平均：LIKE ひとつ / 同義語辞書 / 座標検索 / 長さのままの内積 | 0.442 / 0.831 / 0.842 / 0.719 |
| 点5,000件、引き出し索引 nprobe 1・4 | 再現率79.8%・99.8%、比較138・406回（全数は5,000回） |
| グラフ索引 ef 10・40 | 再現率97.2%・99.7%、比較111・204回 |
| RAGの正解率（k 3、α 0.5）：かけら 80・150・250字 | 81% · 94% · 94% |
| RAG k 1で正解した質問：ベクトルだけ / 混合（α 0.3） | 10 / 13（質問16件） |
| 24次元のレビュー座標483件、引き出し16個 nprobe 1・4・8（高次元の確認） | 再現率 62.9%・85.0%・92.5% |
| 正解のかけらに留まったアテンション（根拠1・2・5個、教育用） | 85.7% · 55.7% · 49.5% |
| 複数ステップの質問6件：ベクトルだけ（かけら2個）/ GraphRAG（2ステップ） | 5 / 6 |
| 2週目の広告除外のF1：文字の重なり / 座標 | 0.818 / 0.963（基準は最初の週に合わせた） |

## データと数字の表示の原則

- **すべてのデータは架空です。** 映画8本、レビュー483件、SNS投稿139件、架空のOTT「ラップフリックス」の案内文書12件と質問16件を `code/make_data.py` が作ります。レビューごとに「何を良い・悪いと言ったか」のラベルがあり、検索を採点します。
- **教育用埋め込み:** 人が意味を決めた289個の単語、24次元(各次元に「面白さ」「感動」などの名前) — `code/lexicon.py`。実際の埋め込みモデル(384〜1,536次元、名前なし)の原理を目で見えるようにした説明用です。否定語(「ない」「〜ず」)は、すぐ隣の単語の「良し悪し」をひっくり返します。この辞書はこの研究室のデータの言い回しを知ったうえで作ったので、座標検索のスコアは、実際のモデルが初めて見るデータを探すときより甘くなることがあります(説明用の比較)。
- ページ内のすべての実験は `build/vlab.js` でブラウザ上で直接計算し、同じ計算を `code/analysis.js` が `data/results.json` に残します（本文の数字の原本）。
- 4・5章で**LLMが文章を書く部分は、あらかじめ書いておいた答えでまねています**。探すこと・スコアリング・正解判定は実際の計算です。
- 6章の**アテンションは教育用の座標でまねた説明用**です（Q = K = V、Q変換・3つのヘッドの規則・次の言葉の事前確率は人が決めた仮定）。ベクトルDBの検索（モデルの外）とアテンション（モデルの中）は別の場所で起こることを示しています。
- 7章の知識グラフ（点45個・事実37個）とオントロジー（クラス37個）は、ラップフリックスの案内文書から人が抜き出した説明用です（`code/make_graph.py`）。
- 3章の点5,000個は説明用の2次元の点の雲で、グラフ索引はHNSWを2層に減らした説明用の実装です。
- 数字は教育用の例であり、実際のサービス運用や投資の助言ではありません。

## フォルダ

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 著作権

キャラクター(博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3)の名前・設定・イラストの著作権はAhn Sangsunにあり、無断で使うことはできません。映画・レビュー・SNSの投稿・ラップフリックスの文書は、この研究室が作った架空のデータです。ページ本文とコードのライセンスは著者が定めます。

---

<a id="uz"></a>

# Vektor MB laboratoriyasi — jadvalga sig'maydigan so'zni qanday saqlash (vector_db_lab)

> Film yulduzlarini jadvalga yozish oson, lekin sharh va SNS postlarining «ma'nosi»ni qayerda va qanday saqlab, topish mumkin?

Yordamchi Haru birinchi marta stajyorlarni o'qitishni o'z zimmasiga oldi. Haru hayajonda Sia va Moa stajyorlariga savol berib darsni olib boradi, qiynalganda Tadqiqotchi pashsha va AbaBot tajriba bilan yordam beradi, har bosqichda Doktor xulosa chiqaradi. Tomoshabinlar X1–X3 hayajonlangan Harudan xavotirda kuzatadilar.
Relyatsion DB (jadval, SQL) cheklovlaridan va tabiiy til ma'lumotlarining xususiyatlaridan boshlab: embedding → vektor MB indeksi → LLM va RAG → real holatlar, so'ng ikki maxsus bob (diqqat va transformer 3D; kosinus amaliyoti, bilim grafi va ontologiya) va amaliy mashqqa o'tiladi. Har bobda o'zingiz boshqaradigan 4–5 ta tajriba vositasi bor (dinamik panel; 6 va 7-boblarda 3D ham).

- Sayt: https://adminmrobo.github.io/vector_db_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/vector_db_lab
- Bog'liq kurslar: [Ma'lumotlar bazasini loyihalash](https://adminmrobo.github.io/data_base_design/) · [Sun'iy intellekt va tabiiy til ma'lumotlarini tahlil qilish](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Soha: sun'iy intellekt (tabiiy tilni qayta ishlash · embedding · vektor qidiruvi · LLM · RAG)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda o'qiladi.

- Tanlash: sahifa tepasidagi menyudagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqichlar va tajriba vositalari | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qatorli yo'riqnoma · qahramonlar va hikoya · infografika rasmlarining to'qqiz talik moslik jadvali · oldindan ko'rish (matn va ma'no) · bellashuv natijalari · ma'lumotlar | — |
| 1 Jadvalga sig'maydigan so'z | `01_why_not_table.html` | 1-1 SQL mashq xonasi · 1-2 LIKE qidiruvchi · 1-3 SNS teg qoidasi loyihalovchisi · 1-4 tabiiy til xususiyatlari kartasi (9 ta) | Faqat LIKE va lug'at → F Tadqiqotchi pashsha g'olib |
| 2 So'zni koordinataga | `02_embedding.html` | 2-1 so'zlarni sanash va ma'no koordinatasi · 2-2 embedding tahlil xonasi + so'z xaritasi · 2-3 ikki strelka (uch o'lcham) · 2-4 ma'noli qidiruvchi | Kosinus va uzunlikni saqlovchi ichki ko'paytma → F Tadqiqotchi pashsha g'olib |
| 3 Vektor ombori | `03_vector_store.html` | 3-1 yozuv va hajm hisoblagichi · 3-2 javon indeksi (IVF) · 3-3 yo'l topish grafi (HNSW) · 3-4 metama'lumot filtri · 3-5 qayerda saqlash | To'liq taqqoslash va IVF → R AbaBot g'olib |
| 4 Topib javob beradigan AI | `04_llm_rag.html` | 4-1 kichik til modeli · LLM yakka javob beradi · 4-2 RAG simulyatori · 4-3 bo'lak o'lchami tajribasi · 4-4 gibrid qidiruv · 4-5 eski hujjatlar tekshiruvi | Faqat vektor va ma'no+belgini aralashtirish → F Tadqiqotchi pashsha g'olib |
| 5 Real holatlar | `05_cases.html` | 5-1 film tavsiyachi · 5-2 SNS holat xonasi (reklama, yangi hikoya) · 5-3 chatbot xotira ombori · 5-4 joriy etish baholovchisi | Belgi o'xshashligi va koordinata → R AbaBot g'olib |
| 6 LLM topilgan ma'lumotni qanday o'qiydi (maxsus bob) | `06_attention_3d.html` | 6-1 3D ombor xaritasi va so'rov qatorlari · 6-2 token va pozitsiya spiral 3D · 6-3 diqqat 3D (Q·K·V, Q o'zgartirish) · 6-4 transformer 3 qavatli minora (uch bosh, sababiy maska) · 6-5 keyingi so'zni tanlash | 2 manba va 5 manba → F Tadqiqotchi pashsha g'olib |
| 7 Koordinatalar va munosabatlar (maxsus bob) | `07_graph_ontology.html` | 7-1 kosinus ball taqsimoti va chegara · 7-2 bilim grafi 3D · 7-3 GraphRAG · 7-4 ontologiya bilan doira va qoida tekshiruvi · 7-5 savolga qarab vosita tanlash | Faqat vektor va GraphRAG → R AbaBot g'olib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Lapflix boshqaruv xonasi: sharh qidiruv oynasi · mijozlar markazi RAG oynasi · SNS holat xonasi · ombor boshqaruv xonasi (12 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.js qayta hisoblaydi)

| Nima | Qiymat |
|---|---|
| LIKE '%qiziq%' bilan «qiziq deb yozilgan sharhlar» topish | 17 ta topildi, aniqlik 82,4%, eslab qolish 11,6% (to'g'ri 121 ta) |
| Sakkiz xil ma'no qidiruvi F1 o'rtachasi: faqat LIKE / lug'at / koordinata / uzunlikni saqlovchi ichki ko'paytma | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 nuqta, tortmalar indeksi nprobe 1·4 | qamrov 79.8%·99.8%, solishtirish 138·406 marta (to'liq 5 000 marta) |
| Graf indeksi ef 10 va 40 | Eslab qolish 97,2% va 99,7%, taqqoslash 111 va 204 |
| RAG to'g'ri javob (k 3, α 0,5): bo'lak 80, 150, 250 belgi | 81% · 94% · 94% |
| RAG k 1 to'g'ri savollar: faqat vektor / aralashtirish (α 0,3) | 10 / 13 (16 ta savol) |
| 24 o'lchovli 483 ta sharh koordinatasi, javon 16 ta, nprobe 1·4·8 (yuqori o'lchov tekshiruvi) | Eslab qolish 62,9%·85,0%·92,5% |
| To'g'ri bo'lakka qaragan diqqat (1, 2, 5 manba, o'quv uchun) | 85.7% · 55.7% · 49.5% |
| Ko'p qadamli 6 savol: faqat vektor (2 bo'lak) / GraphRAG (2 qadam) | 5 / 6 |
| Ikkinchi hafta reklama filtri F1: belgi o'xshashligi / koordinata | 0.818 / 0.963 (chegara birinchi hafta bo‘yicha sozlangan) |

## Ma'lumotlar va raqamlarni ko'rsatish tamoyili

- **Barcha ma'lumotlar virtual.** 8 ta film, 483 ta sharh, 139 ta SNS posti, virtual OTT «Lapflix» ko'rsatmalari 12 ta hujjat va 16 ta savol `code/make_data.py` yordamida yaratilgan. Har bir sharhda «nimani yaxshi/yomon dedi» belgisi bor, qidiruv shu bo'yicha baholanadi.
- **O'quv embeddinglari:** odam tomonidan ma'nosi belgilangan 289 ta so'z, 24 o'lchov (har bir o'lchovda "qiziqarli", "hissiy" kabi nom) — `code/lexicon.py`. Haqiqiy embedding modeli (384–1 536 o'lchov, nomsiz) mohiyatini ko'z bilan ko'rsatish uchun tushuntirish modeli. Inkor so'zlari ("emas", "-may") yonidagi so'zning "yaxshi-yomon" ma'nosini teskari qiladi. Bu lug'at laboratoriya ma'lumotlari uslubini hisobga olib tuzilgan, shuning uchun koordinata bo'yicha qidiruv ballari haqiqiy model yangi ma'lumotlarda qidirgandagidan yuqoriroq bo'lishi mumkin (tushuntirish uchun solishtirish).
- Sahifadagi barcha tajribalar `build/vlab.js` yordamida brauzerda hisoblanadi, xuddi shu hisob `code/analysis.js` tomonidan `data/results.json` ga yoziladi (matndagi raqamlarning asli).
- 4 va 5-boblarda **LLM matn yozadigan qismi oldindan yozilgan javoblar bilan taqlid qilinadi**. Topish, ball va to'g'ri javobni aniqlash esa haqiqiy hisob.
- 6-bobdagi **diqqat o'quv koordinatalari bilan taqlid qilingan tushuntirish**dir (Q = K = V, Q o'zgartirishi, uch bosh qoidasi va keyingi so'zning oldindan ehtimoli odamlar belgilagan taxmin). Vektor MB qidiruvi (model tashqarisida) va diqqat (model ichida) boshqa joyda ro'y berishi ta'kidlanadi.
- 7-bobdagi bilim grafi (45 nuqta, 37 fakt) va ontologiya (37 sinf) Lapflix ko'rsatma hujjatlaridan odamlar tomonidan ajratib olingan tushuntirish uchun (`code/make_graph.py`).
- 3-bobdagi 5 000 nuqta — tushuntirish uchun 2 o'lchovli nuqtalar bulutidir, grafik indeksi esa HNSW ning ikki qavatga soddalashtirilgan tushuntirish amalga oshirilishidir.
- Raqamlar o'quv misoli, haqiqiy xizmat boshqaruvi yoki investitsiya tavsiyasi emas.

## Papka

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Mualliflik huquqi

Qahramonlar (Doktor, yordamchi Haru, Tadqiqotchi pashsha, AbaBot, stajyor Sia, stajyor Moa, X1–X3) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Filmlar, sharhlar, SNS postlari va Lapflix hujjatlari shu laboratoriya yaratgan virtual ma'lumotlardir. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Лаборатория векторных БД — как хранить то, что не помещается в таблицу (vector_db_lab)

> Оценки фильмов легко поместить в таблицу, но где и как хранить «смысл» отзывов и постов в соцсетях, чтобы их можно было найти?

Ассистент Хару впервые проводит обучение стажёров. Хару, волнуясь, задаёт вопросы стажёрам Сие и Моа и ведёт занятие; если застревают, помогают Исследователь-дрозофила и АбаБот, а на каждом этапе Доктор подводит итог. X1–X3 в зрительном зале наблюдают и переживают за дрожащую Хару.
Начиная с ограничений реляционных БД (таблицы, SQL) и особенностей естественного языка, пять глав: эмбеддинги → индекс векторной БД → LLM и RAG → примеры из практики; два спецкурса (внимание и трансформер в 3D, косинусное сходство на практике, граф знаний и онтология); и практический полигон. В каждой главе 4–5 интерактивных инструментов (динамические панели, в главах 6 и 7 — 3D).

- Сайт: https://adminmrobo.github.io/vector_db_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/vector_db_lab
- Связанные курсы: [Проектирование баз данных](https://adminmrobo.github.io/data_base_design/) · [Искусственный интеллект и анализ естественных данных](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Область: искусственный интеллект (обработка естественного языка · эмбеддинги · векторный поиск · LLM · RAG)

Автор · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в меню в верхней части страницы или в баннере 🌐 в правом нижнем углу выберите язык. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | Этапы и инструменты | Поединок |
|---|---|---|---|
| Оглавление | `index.html` | Пояснение в 3 строках · персонажи и история · соответствие девяти инфографическим изображениям · предпросмотр (буквы против смысла) · счёт поединков · данные | — |
| 1 То, что не помещается в таблицу | `01_why_not_table.html` | 1-1 Практикум SQL · 1-2 Поиск LIKE · 1-3 Проектирование правил для тегов соцсетей · 1-4 Девять карточек признаков естественного языка | LIKE один против словаря синонимов → Ф Дрозофила побеждает |
| 2 Слова как координаты | `02_embedding.html` | 2-1 Подсчёт слов против координат смысла · 2-2 Разбор эмбеддингов + карта слов · 2-3 Две стрелки (три оси) · 2-4 Семантический поиск | Косинус против скалярного произведения без нормировки → Ф Дрозофила побеждает |
| 3 Векторный склад | `03_vector_store.html` | 3-1 Калькулятор записей и ёмкости · 3-2 Индекс-ящики (IVF) · 3-3 Граф поиска пути (HNSW) · 3-4 Фильтр по метаданным · 3-5 Где хранить | Полный перебор против IVF → Р АбаБот побеждает |
| 4 ИИ, который ищет и отвечает | `04_llm_rag.html` | 4-1 Маленькая языковая модель · LLM отвечает сам · 4-2 Симулятор RAG · 4-3 Лаборатория размера фрагментов · 4-4 Гибридный поиск · 4-5 Чек-лист устаревших документов | Только вектор против смеси смысла и букв → Ф Дрозофила побеждает |
| 5 Примеры из практики | `05_cases.html` | 5-1 Рекомендатель фильмов · 5-2 Пульт соцсетей (реклама, новые истории) · 5-3 Память чат-бота · 5-4 Помощник по решению о внедрении | Совпадение букв против координат → Р АбаБот побеждает |
| 6 Как LLM читает найденные материалы (спецкурс) | `06_attention_3d.html` | 6-1 3D-карта склада и строки промпта · 6-2 3D-спираль токенов и позиций · 6-3 3D-внимание (Q·K·V, преобразование Q) · 6-4 Трёхэтажная башня трансформера (три головы, каузальная маска) · 6-5 Выбор следующего слова | 2 источника против 5 → Ф Дрозофила побеждает |
| 7 Координаты и связи (спецкурс) | `07_graph_ontology.html` | 7-1 Распределение косинусных баллов и порог · 7-2 3D-граф знаний · 7-3 GraphRAG · 7-4 Онтология для границ и проверки правил · 7-5 Выбор инструмента под вопрос | Только вектор против GraphRAG → Р АбаБот побеждает |
| Последняя глава · Практический полигон | `practice/index.html` | Пульт Ляпфликс: поиск отзывов · RAG-окно службы поддержки · пульт соцсетей · кладовая (12 заданий) | — |

## Ключевые цифры (воспроизведение code/analysis.js)

| Что | Значение |
|---|---|
| Найти «интересные» отзывы через LIKE '%интересн%' | Найдено 17, точность 82,4%, полнота 11,6% (правильных 121) |
| Средний F1 по восьми смысловым поискам: один LIKE / словарь синонимов / поиск по координатам / скалярное произведение без нормировки | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 точек, индекс ящиков nprobe 1 и 4 | полнота 79,8% и 99,8%, сравнений 138 и 406 (полный перебор — 5 000) |
| Индекс-граф ef 10·40 | Полнота 97,2%·99,7%, сравнений 111·204 |
| Точность RAG (k 3, α 0,5): фрагменты 80·150·250 символов | 81% · 94% · 94% |
| Правильных при k 1: только вектор / смешивание (α 0,3) | 10 из 13 (16 вопросов) |
| 483 координаты отзывов в 24 измерениях, 16 ящиков, nprobe 1·4·8 (проверка многомерности) | Полнота 62,9%·85,0%·92,5% |
| Внимание, задержанное на правильном фрагменте (1·2·5 источников, учебный пример) | 85.7% · 55.7% · 49.5% |
| 6 вопросов с многошаговыми связями: только вектор (2 фрагмента) / GraphRAG (2 шага) | 5 / 6 |
| F1 фильтра рекламы на второй неделе: совпадение букв / координаты | 0.818 / 0.963 (порог подобран по первой неделе) |

## Данные и принципы показа цифр

- **Все данные вымышлены.** 8 фильмов, 483 отзыва, 139 постов в соцсетях, 12 документов поддержки вымышленного онлайн-кинотеатра «Ляпфликс» и 16 вопросов создаёт `code/make_data.py`. У каждого отзыва есть метка «что хвалили или ругали», по которой проверяется поиск.
- **Учебные эмбеддинги:** 289 слов, отобранных людьми, 24 измерения (у каждого есть название, например «развлечение» или «эмоции») — `code/lexicon.py`. Учебная модель, которая делает принцип эмбеддингов наглядным; настоящие модели (384–1 536 измерений) без названий осей. Отрицания («не», «~не») переворачивают «хорошо/плохо» соседнего слова. Словарь составлен под язык данных этой лаборатории, поэтому оценки поиска по координатам на незнакомых данных могут выглядеть мягче, чем у настоящей модели (учебное сравнение).
- Все эксперименты на странице считаются в браузере через `build/vlab.js`, и те же вычисления в `code/analysis.js` записывают результаты в `data/results.json` (источник цифр в тексте).
- В главах 4 и 5 **часть, где LLM пишет текст, имитируется заранее заготовленными ответами**. Поиск, баллы и определение правильности — настоящие вычисления.
- **Внимание в главе 6 — учебная имитация на координатах** (Q = K = V, преобразование Q, правило трёх голов и априорные вероятности следующего слова — допущения, заданные людьми). Поиск в векторной БД (вне модели) и внимание (внутри модели) происходят в разных местах; это подчёркнуто.
- Граф знаний главы 7 (45 узлов, 37 фактов) и онтология (37 классов) вручную извлечены из документов онлайн-кинотеатра «Ляпфликс» для объяснения (`code/make_graph.py`).
- Учебные 5 000 точек в главе 3 — двумерное облако, а граф — упрощённая двухслойная реализация HNSW.
- Цифры — учебные примеры и не являются рекомендацией по эксплуатации или инвестициям.

## Папка

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Пересоздать

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Авторские права

Права на имена и образы персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёр Сия, стажёр Моа, X1–X3) принадлежат Ан Сансуну, их нельзя использовать без разрешения. Фильмы, отзывы, посты в соцсетях и документы «Ляпфликс» — вымышленные данные этой лаборатории. Лицензию на текст страницы и код определяет автор.

---

<a id="vi"></a>

# Phòng thí nghiệm CSDL vector — cách lưu những gì không chứa được trong bảng (vector_db_lab)

> Điểm đánh giá phim thì đưa vào bảng được, nhưng «ý nghĩa» của đánh giá và bài SNS thì lưu ở đâu, thế nào để có thể tìm được?

Trợ lý Haru lần đầu phụ trách đào tạo thực tập sinh. Haru vừa hồi hộp vừa đặt câu hỏi cho thực tập sinh Sia và Moa để dẫn dắt buổi học; khi bị kẹt, Nhà nghiên cứu Ruồi giấm và AbaBot giúp bằng thí nghiệm, còn Tiến sĩ tổng kết từng bước. X1~X3 ở khán đài dõi theo và lo lắng cho Haru.
Bắt đầu từ giới hạn của CSDL quan hệ (bảng·SQL) và đặc điểm của dữ liệu ngôn ngữ tự nhiên, đi qua embedding → chỉ mục CSDL vector → LLM và RAG → ca thực tế trong năm chương, hai chương đặc biệt (attention·transformer 3D, cosine thực hành·đồ thị tri thức·ontology) và bài thực hành cuối. Mỗi chương có 4~5 công cụ thí nghiệm có thể thao tác trực tiếp (bảng động; chương 6·7 có cả 3D).

- Trang web: https://adminmrobo.github.io/vector_db_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/vector_db_lab
- Khóa học liên quan: [Thiết kế cơ sở dữ liệu](https://adminmrobo.github.io/data_base_design/) · [Phân tích dữ liệu AI và ngôn ngữ tự nhiên](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Lĩnh vực: Trí tuệ nhân tạo (xử lý ngôn ngữ tự nhiên · embedding · tìm kiếm vector · LLM · RAG)

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 chọn ngôn ngữ ở menu đầu trang hoặc trong biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bằng chữ (LIKE, từ đầu)

| ④ Quản lý kho | Tệp | Các bước và công cụ thí nghiệm | Đối đầu |
|---|---|---|---|
| Bằng chữ (LIKE, từ đầu) | `index.html` | Ba dòng hướng dẫn · nhân vật và câu chuyện · bảng đối chiếu chín hình minh họa · xem trước (chữ vs ý nghĩa) · thành tích đối đầu · dữ liệu | — |
| 1 Những gì bảng không chứa được | `01_why_not_table.html` | 1-1 Phòng thực hành SQL · 1-2 Máy tìm LIKE · 1-3 Thiết kế quy tắc thẻ SNS · 1-4 Chín thẻ đặc trưng ngôn ngữ tự nhiên | LIKE đơn thuần vs từ điển đồng nghĩa → F Ruồi giấm thắng |
| 2 Biến lời thành tọa độ | `02_embedding.html` | 2-1 Đếm từ vs tọa độ ý nghĩa · 2-2 Phòng mổ embedding + bản đồ từ · 2-3 Hai mũi tên (ba trục) · 2-4 Máy tìm kiếm ngữ nghĩa | Cosine vs tích vô hướng giữ nguyên độ dài → F Ruồi giấm thắng |
| 3 Kho vector | `03_vector_store.html` | 3-1 Máy tính bản ghi·dung lượng · 3-2 Chỉ mục ngăn kéo (IVF) · 3-3 Chỉ mục đường đi đồ thị (HNSW) · 3-4 Bộ lọc metadata · 3-5 Lưu ở đâu | So sánh toàn bộ vs IVF → R AbaBot thắng |
| 4 AI tìm rồi trả lời | `04_llm_rag.html` | 4-1 Mô hình ngôn ngữ nhỏ·LLM trả lời một mình · 4-2 Mô phỏng RAG · 4-3 Phòng thí nghiệm kích thước mảnh · 4-4 Tìm kiếm lai · 4-5 Danh sách kiểm tra tài liệu cũ | Chỉ vector vs trộn ý nghĩa+chữ → F Ruồi giấm thắng |
| 5 Ca thực tế | `05_cases.html` | 5-1 Máy gợi ý phim · 5-2 Phòng theo dõi SNS (quảng cáo·chuyện mới) · 5-3 Kho nhớ của chatbot · 5-4 Trợ lý quyết định áp dụng | Trùng chữ vs tọa độ → R AbaBot thắng |
| 6 LLM đọc tài liệu tìm được như thế nào (chương đặc biệt) | `06_attention_3d.html` | 6-1 Bản đồ kho 3D·dòng prompt · 6-2 Token·xoắn ốc vị trí 3D · 6-3 Attention 3D (Q·K·V, biến đổi Q) · 6-4 Tháp transformer 3 tầng (ba đầu, mặt nạ nhân quả) · 6-5 Chọn từ tiếp theo | 2 căn cứ vs 5 căn cứ → F Ruồi giấm thắng |
| 7 Tọa độ và quan hệ (chương đặc biệt) | `07_graph_ontology.html` | 7-1 Phân bố điểm cosine·ngưỡng · 7-2 Đồ thị tri thức 3D · 7-3 GraphRAG · 7-4 Dùng ontology để định phạm vi·kiểm tra quy tắc · 7-5 Chọn công cụ theo câu hỏi | Chỉ vector vs GraphRAG → R AbaBot thắng |
| Chương cuối · Bài thực hành | `practice/index.html` | Phòng điều hành Lapflix: quầy tìm kiếm đánh giá · quầy RAG trung tâm hỗ trợ · phòng theo dõi SNS · phòng quản lý kho (12 nhiệm vụ) | — |

## Các con số chính (tái hiện bằng code/analysis.js)

| Gì | Giá trị |
|---|---|
| Tìm «đánh giá nói là hay» bằng LIKE '%hay%' | Tìm được 17, độ chính xác 82,4%, recall 11,6% (121 đúng) |
| F1 trung bình tìm kiếm theo tám kiểu ý nghĩa: LIKE đơn thuần / từ điển đồng nghĩa / tìm kiếm tọa độ / tích vô hướng giữ độ dài | 0.442 / 0.831 / 0.842 / 0.719 |
| 5.000 điểm, chỉ mục ngăn kéo nprobe 1·4 | Recall 79,8%·99,8%, so sánh 138·406 lần (toàn bộ 5.000 lần) |
| Chỉ mục đồ thị ef 10·40 | Recall 97,2%·99,7%, so sánh 111·204 lần |
| Tỷ lệ đúng RAG (k 3, α 0,5): mảnh 80·150·250 ký tự | 81% · 94% · 94% |
| RAG k 1 câu đúng: chỉ vector / trộn (α 0,3) | 10 / 13 (16 câu hỏi) |
| 483 tọa độ đánh giá 24 chiều, ngăn kéo 16 cái nprobe 1·4·8 (kiểm tra chiều cao) | Recall 62,9%·85,0%·92,5% |
| Attention dừng ở mảnh đúng (1·2·5 căn cứ, giáo dục) | 85.7% · 55.7% · 49.5% |
| 6 câu hỏi nhiều bước: chỉ vector (2 mảnh) / GraphRAG (2 bước) | 5 / 6 |
| F1 lọc quảng cáo tuần hai: trùng chữ / tọa độ | 0.818 / 0.963 (ngưỡng chỉnh theo tuần đầu) |

## Nguyên tắc về dữ liệu và cách ghi số

- **Toàn bộ dữ liệu là giả.** 8 bộ phim, 483 đánh giá, 139 bài SNS, 12 tài liệu hướng dẫn của OTT ảo «Lapflix» và 16 câu hỏi được tạo bởi `code/make_data.py`. Mỗi đánh giá có nhãn «nó khen hay chê cái gì», dùng để chấm điểm tìm kiếm.
- **Embedding giáo dục:** 289 từ có ý nghĩa do con người xác định, 24 chiều (mỗi chiều có tên như «vui», «xúc động») — `code/lexicon.py`. Đây là phần giải thích được làm để thấy nguyên lý của embedding mô hình thực tế (384~1.536 chiều, không có tên). Từ phủ định («không», «chẳng») lật ngược «hay dở» của từ đứng ngay bên cạnh. Từ điển này được xây dựng dựa trên văn phong dữ liệu của phòng thí nghiệm, nên điểm tìm kiếm tọa độ có thể cao hơn khi mô hình thực tế tìm dữ liệu chưa từng gặp (so sánh mang tính giải thích).
- Mọi thí nghiệm trong trang được tính trực tiếp trên trình duyệt bằng `build/vlab.js`, và cùng phép tính đó được `code/analysis.js` lưu vào `data/results.json` (bản gốc của các con số trong bài).
- Ở chương 4·5, **phần LLM viết câu chữ được bắt chước bằng câu trả lời soạn sẵn**. Việc tìm kiếm·chấm điểm·phán đoán đúng sai là tính toán thực.
- Ở chương 6, **attention là phần giải thích bắt chước bằng tọa độ giáo dục** (Q = K = V, biến đổi Q, quy tắc ba đầu và xác suất từ tiếp theo là giả định do con người đặt). Chương này nhấn mạnh rằng tìm kiếm vector DB (bên ngoài mô hình) và attention (bên trong mô hình) diễn ra ở những nơi khác nhau.
- Đồ thị tri thức (45 điểm·37 sự thật) và ontology (37 lớp) ở chương 7 được con người trích xuất từ tài liệu của Lapflix để giải thích (`code/make_graph.py`).
- Các 5.000 điểm ở chương 3 là đám mây điểm 2 chiều để giải thích, còn chỉ mục đồ thị là bản triển khai HNSW rút gọn còn hai tầng để giải thích.
- Các con số là ví dụ giáo dục, không phải khuyến nghị vận hành hay đầu tư cho dịch vụ thực tế.

## Thư mục

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Tạo lại

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Bản quyền

Bản quyền tên và thiết lập·hình vẽ của nhân vật (Tiến sĩ·Trợ lý Haru·Nhà nghiên cứu Ruồi giấm·AbaBot·Thực tập sinh Sia·Thực tập sinh Moa·X1~X3) thuộc về Ahn Sangsun và không được dùng khi chưa có sự cho phép. Phim·đánh giá·bài SNS·tài liệu Lapflix là dữ liệu giả do phòng thí nghiệm này tạo ra. Giấy phép của nội dung trang và mã nguồn do tác giả quyết định.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория векторных БД — как хранить то, что не помещается в таблицу (vector_db_lab)

> Оценки фильмов легко поместить в таблицу, но где и как хранить «смысл» отзывов и постов в соцсетях, чтобы их можно было найти?

Ассистент Хару впервые проводит обучение стажёров. Хару, волнуясь, задаёт вопросы стажёрам Сие и Моа и ведёт занятие; если застревают, помогают Исследователь-дрозофила и АбаБот, а на каждом этапе Доктор подводит итог. X1–X3 в зрительном зале наблюдают и переживают за дрожащую Хару.
Начиная с ограничений реляционных БД (таблицы, SQL) и особенностей естественного языка, пять глав: эмбеддинги → индекс векторной БД → LLM и RAG → примеры из практики; два спецкурса (внимание и трансформер в 3D, косинусное сходство на практике, граф знаний и онтология); и практический полигон. В каждой главе 4–5 интерактивных инструментов (динамические панели, в главах 6 и 7 — 3D).

- Сайт: https://adminmrobo.github.io/vector_db_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/vector_db_lab
- Связанные курсы: [Проектирование баз данных](https://adminmrobo.github.io/data_base_design/) · [Искусственный интеллект и анализ естественных данных](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Область: искусственный интеллект (обработка естественного языка · эмбеддинги · векторный поиск · LLM · RAG)

Автор · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в меню в верхней части страницы или в баннере 🌐 в правом нижнем углу выберите язык. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | Этапы и инструменты | Поединок |
|---|---|---|---|
| Оглавление | `index.html` | Пояснение в 3 строках · персонажи и история · соответствие девяти инфографическим изображениям · предпросмотр (буквы против смысла) · счёт поединков · данные | — |
| 1 То, что не помещается в таблицу | `01_why_not_table.html` | 1-1 Практикум SQL · 1-2 Поиск LIKE · 1-3 Проектирование правил для тегов соцсетей · 1-4 Девять карточек признаков естественного языка | LIKE один против словаря синонимов → Ф Дрозофила побеждает |
| 2 Слова как координаты | `02_embedding.html` | 2-1 Подсчёт слов против координат смысла · 2-2 Разбор эмбеддингов + карта слов · 2-3 Две стрелки (три оси) · 2-4 Семантический поиск | Косинус против скалярного произведения без нормировки → Ф Дрозофила побеждает |
| 3 Векторный склад | `03_vector_store.html` | 3-1 Калькулятор записей и ёмкости · 3-2 Индекс-ящики (IVF) · 3-3 Граф поиска пути (HNSW) · 3-4 Фильтр по метаданным · 3-5 Где хранить | Полный перебор против IVF → Р АбаБот побеждает |
| 4 ИИ, который ищет и отвечает | `04_llm_rag.html` | 4-1 Маленькая языковая модель · LLM отвечает сам · 4-2 Симулятор RAG · 4-3 Лаборатория размера фрагментов · 4-4 Гибридный поиск · 4-5 Чек-лист устаревших документов | Только вектор против смеси смысла и букв → Ф Дрозофила побеждает |
| 5 Примеры из практики | `05_cases.html` | 5-1 Рекомендатель фильмов · 5-2 Пульт соцсетей (реклама, новые истории) · 5-3 Память чат-бота · 5-4 Помощник по решению о внедрении | Совпадение букв против координат → Р АбаБот побеждает |
| 6 Как LLM читает найденные материалы (спецкурс) | `06_attention_3d.html` | 6-1 3D-карта склада и строки промпта · 6-2 3D-спираль токенов и позиций · 6-3 3D-внимание (Q·K·V, преобразование Q) · 6-4 Трёхэтажная башня трансформера (три головы, каузальная маска) · 6-5 Выбор следующего слова | 2 источника против 5 → Ф Дрозофила побеждает |
| 7 Координаты и связи (спецкурс) | `07_graph_ontology.html` | 7-1 Распределение косинусных баллов и порог · 7-2 3D-граф знаний · 7-3 GraphRAG · 7-4 Онтология для границ и проверки правил · 7-5 Выбор инструмента под вопрос | Только вектор против GraphRAG → Р АбаБот побеждает |
| Последняя глава · Практический полигон | `practice/index.html` | Пульт Ляпфликс: поиск отзывов · RAG-окно службы поддержки · пульт соцсетей · кладовая (12 заданий) | — |

## Ключевые цифры (воспроизведение code/analysis.js)

| Что | Значение |
|---|---|
| Найти «интересные» отзывы через LIKE '%интересн%' | Найдено 17, точность 82,4%, полнота 11,6% (правильных 121) |
| Средний F1 по восьми смысловым поискам: один LIKE / словарь синонимов / поиск по координатам / скалярное произведение без нормировки | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 точек, индекс ящиков nprobe 1 и 4 | полнота 79,8% и 99,8%, сравнений 138 и 406 (полный перебор — 5 000) |
| Индекс-граф ef 10·40 | Полнота 97,2%·99,7%, сравнений 111·204 |
| Точность RAG (k 3, α 0,5): фрагменты 80·150·250 символов | 81% · 94% · 94% |
| Правильных при k 1: только вектор / смешивание (α 0,3) | 10 из 13 (16 вопросов) |
| 483 координаты отзывов в 24 измерениях, 16 ящиков, nprobe 1·4·8 (проверка многомерности) | Полнота 62,9%·85,0%·92,5% |
| Внимание, задержанное на правильном фрагменте (1·2·5 источников, учебный пример) | 85.7% · 55.7% · 49.5% |
| 6 вопросов с многошаговыми связями: только вектор (2 фрагмента) / GraphRAG (2 шага) | 5 / 6 |
| F1 фильтра рекламы на второй неделе: совпадение букв / координаты | 0.818 / 0.963 (порог подобран по первой неделе) |

## Данные и принципы показа цифр

- **Все данные вымышлены.** 8 фильмов, 483 отзыва, 139 постов в соцсетях, 12 документов поддержки вымышленного онлайн-кинотеатра «Ляпфликс» и 16 вопросов создаёт `code/make_data.py`. У каждого отзыва есть метка «что хвалили или ругали», по которой проверяется поиск.
- **Учебные эмбеддинги:** 289 слов, отобранных людьми, 24 измерения (у каждого есть название, например «развлечение» или «эмоции») — `code/lexicon.py`. Учебная модель, которая делает принцип эмбеддингов наглядным; настоящие модели (384–1 536 измерений) без названий осей. Отрицания («не», «~не») переворачивают «хорошо/плохо» соседнего слова. Словарь составлен под язык данных этой лаборатории, поэтому оценки поиска по координатам на незнакомых данных могут выглядеть мягче, чем у настоящей модели (учебное сравнение).
- Все эксперименты на странице считаются в браузере через `build/vlab.js`, и те же вычисления в `code/analysis.js` записывают результаты в `data/results.json` (источник цифр в тексте).
- В главах 4 и 5 **часть, где LLM пишет текст, имитируется заранее заготовленными ответами**. Поиск, баллы и определение правильности — настоящие вычисления.
- **Внимание в главе 6 — учебная имитация на координатах** (Q = K = V, преобразование Q, правило трёх голов и априорные вероятности следующего слова — допущения, заданные людьми). Поиск в векторной БД (вне модели) и внимание (внутри модели) происходят в разных местах; это подчёркнуто.
- Граф знаний главы 7 (45 узлов, 37 фактов) и онтология (37 классов) вручную извлечены из документов онлайн-кинотеатра «Ляпфликс» для объяснения (`code/make_graph.py`).
- Учебные 5 000 точек в главе 3 — двумерное облако, а граф — упрощённая двухслойная реализация HNSW.
- Цифры — учебные примеры и не являются рекомендацией по эксплуатации или инвестициям.

## Папка

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Пересоздать

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Авторские права

Права на имена и образы персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёр Сия, стажёр Моа, X1–X3) принадлежат Ан Сансуну, их нельзя использовать без разрешения. Фильмы, отзывы, посты в соцсетях и документы «Ляпфликс» — вымышленные данные этой лаборатории. Лицензию на текст страницы и код определяет автор.

---

<a id="en"></a>

# Vector DB Lab — how to store words a table can't hold (vector_db_lab)

> Movie ratings fit in a table, but how and where do you store the "meaning" of reviews and SNS posts so you can search for them?

Assistant Haru leads an intern training session for the first time. Haru guides the class by posing questions to interns Sia and Moa; when they get stuck, the Fruit Fly Researcher and AbaBot help with experiments, and the Doctor summarizes at each step. From the gallery, X1–X3 watch, worried about the nervous Haru.
Starting from the limits of relational DBs (tables and SQL) and the nature of natural-language data, the course moves through embeddings → vector DB indexes → LLM and RAG → field cases in five chapters, two special chapters (attention and Transformer in 3D; cosine in practice, knowledge graphs, ontologies), and a practice arena. Every chapter has 4–5 interactive experiment tools (dynamic dashboards; Chapters 6–7 include 3D).

- Site: https://adminmrobo.github.io/vector_db_lab/index.en.html
- Repository: https://github.com/adminmrobo/vector_db_lab
- Related courses: [Database Design](https://adminmrobo.github.io/data_base_design/) · [AI and Natural-Language Data Analysis](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Field: Artificial intelligence (natural language processing · embeddings · vector search · LLM · RAG)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Add `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Stages and experiment tools | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · cast and story · correspondence table for nine infographic images · preview (letters vs. meaning) · showdown record · data | — |
| 1 Words a table can't hold | `01_why_not_table.html` | 1-1 SQL lab · 1-2 LIKE search tool · 1-3 SNS tag rule design tool · 1-4 nine natural-language feature cards | LIKE only vs. synonym dictionary → F Fruit Fly wins |
| 2 Words as coordinates | `02_embedding.html` | 2-1 Counting words vs. meaning coordinates · 2-2 embedding dissection lab + word map · 2-3 two arrows (three axes) · 2-4 semantic search tool | Cosine vs. raw-length dot product → F Fruit Fly wins |
| 3 The vector storage room | `03_vector_store.html` | 3-1 record and capacity calculator · 3-2 bucket index (IVF) · 3-3 route-finding graph (HNSW) · 3-4 metadata filter · 3-5 where should it be stored? | Full comparison vs. IVF → R AbaBot wins |
| 4 AI that searches and then answers | `04_llm_rag.html` | 4-1 tiny language model · LLM answering alone · 4-2 RAG simulator · 4-3 chunk-size lab · 4-4 hybrid search · 4-5 outdated-document checklist | Vectors only vs. meaning + text mixed → F Fruit Fly wins |
| 5 Field cases | `05_cases.html` | 5-1 movie recommender · 5-2 SNS war room (ads and new stories) · 5-3 chatbot memory storage room · 5-4 adoption judgment helper | Text overlap vs. coordinates → R AbaBot wins |
| 6 How an LLM reads what it finds (special) | `06_attention_3d.html` | 6-1 3D storage map and prompt lines · 6-2 token and position spiral in 3D · 6-3 attention in 3D (Q·K·V, Q transform) · 6-4 three-floor Transformer tower (three heads, causal mask) · 6-5 choosing the next word | 2 evidence pieces vs. 5 → F Fruit Fly wins |
| 7 Coordinates and relations (special) | `07_graph_ontology.html` | 7-1 cosine score distribution and thresholds · 7-2 knowledge graph in 3D · 7-3 GraphRAG · 7-4 scoping and rule checks with an ontology · 7-5 choosing a tool per question | Vectors only vs. GraphRAG → R AbaBot wins |
| Final chapter · Practice arena | `practice/index.html` | LapFlix operations room: review search desk · customer-support RAG desk · SNS war room · storage room (12 missions) | — |

## Key numbers (reproduced by code/analysis.js)

| What | Value |
|---|---|
| Finding "reviews that say it's fun" with LIKE '%fun%' | 17 found, precision 82.4%, recall 11.6% (121 correct) |
| Average F1 across eight meaning-based searches: LIKE only / synonym dictionary / coordinate search / raw-length dot product | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000 dots, drawer index nprobe 1 and 4 | Recall 79.8% and 99.8%, 138 and 406 comparisons (5,000 for a full scan) |
| Graph index ef 10·40 | Recall 97.2%·99.7%, comparisons 111·204 |
| RAG correct rate (k 3, α 0.5): chunks 80·150·250 characters | 81% · 94% · 94% |
| RAG questions correct at k 1: vectors only / mixed (α 0.3) | 10 / 13 (16 questions) |
| 483 24-dimensional review coordinates, 16 buckets nprobe 1·4·8 (high-dimension check) | Recall 62.9%·85.0%·92.5% |
| Attention that stayed on the correct chunk (1, 2, 5 evidence pieces, teaching example) | 85.7% · 55.7% · 49.5% |
| 6 multi-step questions: vectors only (2 chunks) / GraphRAG (2 steps) | 5 / 6 |
| Second-week ad-filter F1: text overlap / coordinates | 0.818 / 0.963 (threshold set using the first week) |

## Data and number-display principles

- **All data is fictional.** 8 movies, 483 reviews, 139 SNS posts, 12 documents of FAQ for the fictional OTT service "LapFlix," and 16 questions are generated by `code/make_data.py`. Each review has a label tag saying what it praised or criticized, which is how searches are graded.
- **Teaching embedding:** 289 words with meanings assigned by people, 24 dimensions (each named, such as "fun" or "moving") — `code/lexicon.py`. This is an explanatory model that makes the principle of real embedding models (384–1,536 dimensions, unnamed) visible. Negation ("not", "isn't") flips the good/bad sense of the adjacent word. Because this dictionary was built knowing the tone of this lab's data, coordinate-search scores may be more generous than a real model's on data it has never seen (for comparison purposes only).
- Every experiment on the page is computed directly in the browser by `build/vlab.js`, and the same computation is saved to `data/results.json` by `code/analysis.js` (the source of the numbers in the text).
- In Chapters 4 and 5, **the part where the LLM writes sentences is imitated with pre-written answers.** Searching, scoring, and judging correct answers are real calculations.
- The **attention in Chapter 6 is an explanatory imitation using teaching coordinates** (Q = K = V, the Q transform, the three-head rule, and the prior probability of the next word are assumptions set by hand). It points out that vector DB search (outside the model) and attention (inside the model) happen in different places.
- The knowledge graph (45 points, 37 facts) and ontology (37 classes) in Chapter 7 are explanatory examples drawn by hand from the LapFlix FAQ documents (`code/make_graph.py`).
- The 5,000 dots in chapter 3 are a 2D point cloud for illustration, and the graph index is a simplified illustrative implementation of HNSW with two layers.
- The numbers are teaching examples, not operating or investment advice for any real service.

## Folder

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Regenerate

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, X1–X3) are copyrighted by Ahn Sangsun and may not be used without permission. The movies, reviews, SNS posts, and LapFlix documents are fictional data created by this lab. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 矢量数据库实验室 — 保存表格装不下的话语的方法 (vector_db_lab)

> 电影评分放进表格就行，但评论和 SNS 帖子的「意思」该存在哪里、怎样存才能找到？

助手夏鲁第一次负责实习生教学。夏鲁一边带着紧张的心情向实习生西娅、茉雅提问，一边主导课程；卡住的时候，果蝇研究员和算盘宝会用实验来帮忙；每个阶段博士都会进行总结。旁听席上的 X1~X3 担心着紧张的夏鲁，静静地看着。
从关系型数据库（表格·SQL）的局限和自然语言数据的特点出发，经过嵌入 → 向量数据库索引 → LLM 与 RAG → 现场案例共五章，加上特别讲座两章（注意力·Transformer 3D、余弦实战·知识图谱·本体），再到实战练习场。每一章都有 4~5 个可直接操作的实验工具（动态仪表盘，第 6、7 章含 3D）。

- 网站：https://adminmrobo.github.io/vector_db_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/vector_db_lab
- 相关课程：[数据库设计](https://adminmrobo.github.io/data_base_design/) · [人工智能与自然语言数据分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 领域：人工智能（自然语言处理 · 嵌入 · 向量搜索 · LLM · RAG）

作者 · 安尚善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会切换到该语言版本。若是直接通过译本网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 阶段与实验工具 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三行说明 · 角色与故事 · 信息图 9 幅图对照表 · 预览（文字 vs 意思） · 对决战绩 · 数据 | — |
| 1 表格装不下的话 | `01_why_not_table.html` | 1-1 SQL 实验室 · 1-2 LIKE 搜索器 · 1-3 SNS 标签规则设计器 · 1-4 自然语言特征卡 9 张 | 单纯 LIKE vs 同义词词典 → F 果蝇胜 |
| 2 把话语变成坐标 | `02_embedding.html` | 2-1 数词频 vs 意思坐标 · 2-2 嵌入解剖实验室 + 词地图 · 2-3 两根箭头（三种轴） · 2-4 语义搜索器 | 余弦 vs 保留长度的内积 → F 果蝇胜 |
| 3 向量仓库 | `03_vector_store.html` | 3-1 记录·容量计算器 · 3-2 抽屉索引（IVF） · 3-3 找路图（HNSW） · 3-4 元数据过滤 · 3-5 存在哪里？ | 全量比较 vs IVF → R 算盘宝胜 |
| 4 找来资料再回答的 AI | `04_llm_rag.html` | 4-1 小型语言模型·LLM 独自回答 · 4-2 RAG 模拟器 · 4-3 切片大小实验室 · 4-4 混合搜索 · 4-5 过时文档检查表 | 仅向量 vs 意思+字词混合 → F 果蝇胜 |
| 5 现场案例 | `05_cases.html` | 5-1 电影推荐器 · 5-2 SNS 监控室（广告·新话题） · 5-3 聊天机器人记忆仓库 · 5-4 引入判断助手 | 字词重叠 vs 坐标 → R 算盘宝胜 |
| 6 LLM 如何读取找到的资料（特别讲座） | `06_attention_3d.html` | 6-1 3D 仓库地图·提示行 · 6-2 词元·位置螺旋 3D · 6-3 注意力 3D（Q·K·V，Q 变换） · 6-4 Transformer 三层塔（三个头，因果掩码） · 6-5 选择下一个词 | 2 个依据 vs 5 个依据 → F 果蝇胜 |
| 7 坐标与关系（特别讲座） | `07_graph_ontology.html` | 7-1 余弦得分分布·阈值 · 7-2 知识图谱 3D · 7-3 GraphRAG · 7-4 用本体划定范围·规则检查 · 7-5 按问题选工具 | 仅向量 vs GraphRAG → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | Wrapflix 运营室：评论搜索窗口 · 客服 RAG 窗口 · SNS 监控室 · 仓库管理室（共 12 个任务） | — |

## 核心数字（由 code/analysis.js 复现）

| 内容 | 数值 |
|---|---|
| 用 LIKE '%好看%' 寻找「好看的评论」 | 找到 17 个，精确率 82.4%，召回率 11.6%（正确答案共 121 个） |
| 八种意思搜索的 F1 平均：单纯 LIKE / 同义词词典 / 坐标搜索 / 保留长度的内积 | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000个点，抽屉索引 nprobe 1·4 | 召回率 79.8%·99.8%，比较 138·406 次（全量 5,000 次） |
| 图索引 ef 10·40 | 召回率 97.2%·99.7%，比较 111·204 次 |
| RAG 正确率（k 3，α 0.5）：切片 80·150·250 字 | 81% · 94% · 94% |
| RAG k 1 答对的问题：仅向量 / 混合（α 0.3） | 10 / 13（共 16 个问题） |
| 24 维评论坐标 483 个，16 个抽屉 nprobe 1·4·8（高维确认） | 召回率 62.9%·85.0%·92.5% |
| 停留在正确切片上的注意力（1·2·5 个依据，教学用） | 85.7% · 55.7% · 49.5% |
| 6 个多步问题：仅向量（2 个切片） / GraphRAG（2 步） | 5 / 6 |
| 第二周广告过滤 F1：字词重叠 / 坐标 | 0.818 / 0.963（阈值按第一周校准） |

## 数据与数字的标注原则

- **所有数据均为虚构。** 8 部电影、483 条评论、139 条 SNS 帖子、虚构 OTT「Wrapflix」的 12 份说明文档和 16 个问题都由 `code/make_data.py` 生成。每条评论都带有「说了什么是好的/坏的」标签，用来为搜索打分。
- **教学用嵌入：** 人工定义了意思的289个词，24维（每一维都有“乐趣”“感动”等名字）—— `code/lexicon.py`。是为了让真实嵌入模型（384~1,536维，无名字）的原理可视化而做的说明用版本。“不”（“不”“没”）会反转相邻词的“好坏”。由于此词典是根据本实验室数据的用语制作的，坐标搜索得分可能比真实模型面对未见数据时偏高（仅作说明性比较）。
- 页面中的所有实验都通过 `build/vlab.js` 在浏览器中直接计算，同样的计算由 `code/analysis.js` 写入 `data/results.json`（正文数字的原始来源）。
- 在第 4、5 章中，**LLM 写句子的部分是以预先写好的答案模拟的**。检索、打分和正确判定是真实计算。
- 第 6 章的**注意力是用教学坐标模拟的说明用内容**（Q = K = V、Q 变换、三个头的规则以及下一个词的先验概率都是人为假设）。强调向量数据库搜索（模型之外）与注意力（模型之内）发生在不同的地方。
- 第 7 章的知识图谱（45 个点、37 条事实）和本体（37 个类）是从 Wrapflix 说明文档中人工提取的说明用内容（`code/make_graph.py`）。
- 第3章中的5,000个点是用于说明的二维点云，图索引是将 HNSW 简化为两层的说明用实现。
- 数字是教学示例，不构成实际服务运营或投资建议。

## 文件夹

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 版权

角色（博士、助手夏鲁、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安尚善所有，未经许可不得使用。电影、评论、SNS 帖子和 Wrapflix 文档是本实验室制作的虚构数据。页面正文和代码的许可条款由作者决定。

---

<a id="ja"></a>

# ベクトルDB研究室 — 表に収まらない言葉を保存する方法 (vector_db_lab)

> 映画の評価は表に入れればいいけど、レビューやSNSの投稿の「意味」はどこにどう保存すれば探せるだろう？

助手のハルが初めてインターン教育を任されました。ハルは緊張しながらインターンのシアとモアに質問を投げかけ、授業を進めます。詰まるとショウジョウバエ研究員とアバボットが実験で助け、各段階で博士がまとめます。観客席のX1〜X3は震えるハルを心配しながら見守っています。
リレーショナルDB（表・SQL）の限界と自然言語データの特徴から出発し、埋め込み → ベクトルDBの索引 → LLMとRAG → 現場の事例まで5つの章、特別講義2つ（アテンション・トランスフォーマーの3D、コサインの実戦・知識グラフ・オントロジー）、そして実戦演習場へ進みます。どの章にも自分で動かせる実験ツール（動的ダッシュボード、6・7章では3Dを含む）が4〜5個ずつあります。

- サイト：https://adminmrobo.github.io/vector_db_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/vector_db_lab
- 関連講座：[データベース設計](https://adminmrobo.github.io/data_base_design/) · [人工知能と自然言語データ分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 分野：人工知能（自然言語処理 · 埋め込み · ベクトル検索 · LLM · RAG）

著 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階と実験ツール | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行のご案内 · 登場人物と物語 · イラスト9点の対応表 · 先取り（文字 vs 意味） · 対決の戦績 · データ | — |
| 1 表に収まらない言葉 | `01_why_not_table.html` | 1-1 SQL実習室 · 1-2 LIKE検索機 · 1-3 SNSタグのルール設計機 · 1-4 自然言語の特徴カード9枚 | LIKE ひとつ vs 同義語辞書 → F ショウジョウバエの勝ち |
| 2 言葉を座標にする | `02_embedding.html` | 2-1 単語を数える vs 意味の座標 · 2-2 埋め込み解剖室＋単語の地図 · 2-3 矢印2本（3つの軸） · 2-4 意味検索機 | コサイン vs 長さのままの内積 → F ショウジョウバエの勝ち |
| 3 ベクトルの倉庫 | `03_vector_store.html` | 3-1 レコード・容量計算機 · 3-2 引き出し索引（IVF） · 3-3 道しるべグラフ（HNSW） · 3-4 メタデータフィルタ · 3-5 どこに保存するか | 全数比較 vs IVF → R アバボットの勝ち |
| 4 探して答えるAI | `04_llm_rag.html` | 4-1 小さな言語モデル・LLM一人で答える · 4-2 RAGシミュレーター · 4-3 かけらのサイズ実験室 · 4-4 ハイブリッド検索 · 4-5 古い文書のチェックリスト | ベクトルだけ vs 意味＋文字の混合 → F ショウジョウバエの勝ち |
| 5 現場の事例 | `05_cases.html` | 5-1 映画おすすめ機 · 5-2 SNS対策室（広告・新しい話題） · 5-3 チャットボットの記憶倉庫 · 5-4 導入判断ヘルパー | 文字の重なり vs 座標 → R アバボットの勝ち |
| 6 LLMは見つけた資料をどう読むか（特別講義） | `06_attention_3d.html` | 6-1 3D倉庫の地図・プロンプトの行 · 6-2 トークンと位置のらせん3D · 6-3 アテンション3D（Q・K・V、Q変換） · 6-4 トランスフォーマー3層の塔（頭3つ、因果マスク） · 6-5 次の言葉を選ぶ | 根拠2つ vs 5つ → F ショウジョウバエの勝ち |
| 7 座標と関係（特別講義） | `07_graph_ontology.html` | 7-1 コサインのスコア分布・基準 · 7-2 知識グラフ3D · 7-3 GraphRAG · 7-4 オントロジーで範囲を決める・ルールチェック · 7-5 質問ごとのツール選び | ベクトルだけ vs GraphRAG → R アバボットの勝ち |
| 最後の章 · 実戦演習場 | `practice/index.html` | ラップフリックス運営室：レビュー検索窓口 · カスタマーセンターRAG窓口 · SNS対策室 · 倉庫管理室（ミッション12個） | — |

## 核心の数字（code/analysis.js で再現）

| 何を | 値 |
|---|---|
| LIKE '%面白%' で「面白いというレビュー」を探す | 17件見つけ、適合率82.4%、再現率11.6%（正解121件） |
| 8通りの意味検索のF1平均：LIKE ひとつ / 同義語辞書 / 座標検索 / 長さのままの内積 | 0.442 / 0.831 / 0.842 / 0.719 |
| 点5,000件、引き出し索引 nprobe 1・4 | 再現率79.8%・99.8%、比較138・406回（全数は5,000回） |
| グラフ索引 ef 10・40 | 再現率97.2%・99.7%、比較111・204回 |
| RAGの正解率（k 3、α 0.5）：かけら 80・150・250字 | 81% · 94% · 94% |
| RAG k 1で正解した質問：ベクトルだけ / 混合（α 0.3） | 10 / 13（質問16件） |
| 24次元のレビュー座標483件、引き出し16個 nprobe 1・4・8（高次元の確認） | 再現率 62.9%・85.0%・92.5% |
| 正解のかけらに留まったアテンション（根拠1・2・5個、教育用） | 85.7% · 55.7% · 49.5% |
| 複数ステップの質問6件：ベクトルだけ（かけら2個）/ GraphRAG（2ステップ） | 5 / 6 |
| 2週目の広告除外のF1：文字の重なり / 座標 | 0.818 / 0.963（基準は最初の週に合わせた） |

## データと数字の表示の原則

- **すべてのデータは架空です。** 映画8本、レビュー483件、SNS投稿139件、架空のOTT「ラップフリックス」の案内文書12件と質問16件を `code/make_data.py` が作ります。レビューごとに「何を良い・悪いと言ったか」のラベルがあり、検索を採点します。
- **教育用埋め込み:** 人が意味を決めた289個の単語、24次元(各次元に「面白さ」「感動」などの名前) — `code/lexicon.py`。実際の埋め込みモデル(384〜1,536次元、名前なし)の原理を目で見えるようにした説明用です。否定語(「ない」「〜ず」)は、すぐ隣の単語の「良し悪し」をひっくり返します。この辞書はこの研究室のデータの言い回しを知ったうえで作ったので、座標検索のスコアは、実際のモデルが初めて見るデータを探すときより甘くなることがあります(説明用の比較)。
- ページ内のすべての実験は `build/vlab.js` でブラウザ上で直接計算し、同じ計算を `code/analysis.js` が `data/results.json` に残します（本文の数字の原本）。
- 4・5章で**LLMが文章を書く部分は、あらかじめ書いておいた答えでまねています**。探すこと・スコアリング・正解判定は実際の計算です。
- 6章の**アテンションは教育用の座標でまねた説明用**です（Q = K = V、Q変換・3つのヘッドの規則・次の言葉の事前確率は人が決めた仮定）。ベクトルDBの検索（モデルの外）とアテンション（モデルの中）は別の場所で起こることを示しています。
- 7章の知識グラフ（点45個・事実37個）とオントロジー（クラス37個）は、ラップフリックスの案内文書から人が抜き出した説明用です（`code/make_graph.py`）。
- 3章の点5,000個は説明用の2次元の点の雲で、グラフ索引はHNSWを2層に減らした説明用の実装です。
- 数字は教育用の例であり、実際のサービス運用や投資の助言ではありません。

## フォルダ

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 著作権

キャラクター(博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3)の名前・設定・イラストの著作権はAhn Sangsunにあり、無断で使うことはできません。映画・レビュー・SNSの投稿・ラップフリックスの文書は、この研究室が作った架空のデータです。ページ本文とコードのライセンスは著者が定めます。

---

<a id="uz"></a>

# Vektor MB laboratoriyasi — jadvalga sig'maydigan so'zni qanday saqlash (vector_db_lab)

> Film yulduzlarini jadvalga yozish oson, lekin sharh va SNS postlarining «ma'nosi»ni qayerda va qanday saqlab, topish mumkin?

Yordamchi Haru birinchi marta stajyorlarni o'qitishni o'z zimmasiga oldi. Haru hayajonda Sia va Moa stajyorlariga savol berib darsni olib boradi, qiynalganda Tadqiqotchi pashsha va AbaBot tajriba bilan yordam beradi, har bosqichda Doktor xulosa chiqaradi. Tomoshabinlar X1–X3 hayajonlangan Harudan xavotirda kuzatadilar.
Relyatsion DB (jadval, SQL) cheklovlaridan va tabiiy til ma'lumotlarining xususiyatlaridan boshlab: embedding → vektor MB indeksi → LLM va RAG → real holatlar, so'ng ikki maxsus bob (diqqat va transformer 3D; kosinus amaliyoti, bilim grafi va ontologiya) va amaliy mashqqa o'tiladi. Har bobda o'zingiz boshqaradigan 4–5 ta tajriba vositasi bor (dinamik panel; 6 va 7-boblarda 3D ham).

- Sayt: https://adminmrobo.github.io/vector_db_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/vector_db_lab
- Bog'liq kurslar: [Ma'lumotlar bazasini loyihalash](https://adminmrobo.github.io/data_base_design/) · [Sun'iy intellekt va tabiiy til ma'lumotlarini tahlil qilish](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Soha: sun'iy intellekt (tabiiy tilni qayta ishlash · embedding · vektor qidiruvi · LLM · RAG)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda o'qiladi.

- Tanlash: sahifa tepasidagi menyudagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqichlar va tajriba vositalari | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qatorli yo'riqnoma · qahramonlar va hikoya · infografika rasmlarining to'qqiz talik moslik jadvali · oldindan ko'rish (matn va ma'no) · bellashuv natijalari · ma'lumotlar | — |
| 1 Jadvalga sig'maydigan so'z | `01_why_not_table.html` | 1-1 SQL mashq xonasi · 1-2 LIKE qidiruvchi · 1-3 SNS teg qoidasi loyihalovchisi · 1-4 tabiiy til xususiyatlari kartasi (9 ta) | Faqat LIKE va lug'at → F Tadqiqotchi pashsha g'olib |
| 2 So'zni koordinataga | `02_embedding.html` | 2-1 so'zlarni sanash va ma'no koordinatasi · 2-2 embedding tahlil xonasi + so'z xaritasi · 2-3 ikki strelka (uch o'lcham) · 2-4 ma'noli qidiruvchi | Kosinus va uzunlikni saqlovchi ichki ko'paytma → F Tadqiqotchi pashsha g'olib |
| 3 Vektor ombori | `03_vector_store.html` | 3-1 yozuv va hajm hisoblagichi · 3-2 javon indeksi (IVF) · 3-3 yo'l topish grafi (HNSW) · 3-4 metama'lumot filtri · 3-5 qayerda saqlash | To'liq taqqoslash va IVF → R AbaBot g'olib |
| 4 Topib javob beradigan AI | `04_llm_rag.html` | 4-1 kichik til modeli · LLM yakka javob beradi · 4-2 RAG simulyatori · 4-3 bo'lak o'lchami tajribasi · 4-4 gibrid qidiruv · 4-5 eski hujjatlar tekshiruvi | Faqat vektor va ma'no+belgini aralashtirish → F Tadqiqotchi pashsha g'olib |
| 5 Real holatlar | `05_cases.html` | 5-1 film tavsiyachi · 5-2 SNS holat xonasi (reklama, yangi hikoya) · 5-3 chatbot xotira ombori · 5-4 joriy etish baholovchisi | Belgi o'xshashligi va koordinata → R AbaBot g'olib |
| 6 LLM topilgan ma'lumotni qanday o'qiydi (maxsus bob) | `06_attention_3d.html` | 6-1 3D ombor xaritasi va so'rov qatorlari · 6-2 token va pozitsiya spiral 3D · 6-3 diqqat 3D (Q·K·V, Q o'zgartirish) · 6-4 transformer 3 qavatli minora (uch bosh, sababiy maska) · 6-5 keyingi so'zni tanlash | 2 manba va 5 manba → F Tadqiqotchi pashsha g'olib |
| 7 Koordinatalar va munosabatlar (maxsus bob) | `07_graph_ontology.html` | 7-1 kosinus ball taqsimoti va chegara · 7-2 bilim grafi 3D · 7-3 GraphRAG · 7-4 ontologiya bilan doira va qoida tekshiruvi · 7-5 savolga qarab vosita tanlash | Faqat vektor va GraphRAG → R AbaBot g'olib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Lapflix boshqaruv xonasi: sharh qidiruv oynasi · mijozlar markazi RAG oynasi · SNS holat xonasi · ombor boshqaruv xonasi (12 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.js qayta hisoblaydi)

| Nima | Qiymat |
|---|---|
| LIKE '%qiziq%' bilan «qiziq deb yozilgan sharhlar» topish | 17 ta topildi, aniqlik 82,4%, eslab qolish 11,6% (to'g'ri 121 ta) |
| Sakkiz xil ma'no qidiruvi F1 o'rtachasi: faqat LIKE / lug'at / koordinata / uzunlikni saqlovchi ichki ko'paytma | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 nuqta, tortmalar indeksi nprobe 1·4 | qamrov 79.8%·99.8%, solishtirish 138·406 marta (to'liq 5 000 marta) |
| Graf indeksi ef 10 va 40 | Eslab qolish 97,2% va 99,7%, taqqoslash 111 va 204 |
| RAG to'g'ri javob (k 3, α 0,5): bo'lak 80, 150, 250 belgi | 81% · 94% · 94% |
| RAG k 1 to'g'ri savollar: faqat vektor / aralashtirish (α 0,3) | 10 / 13 (16 ta savol) |
| 24 o'lchovli 483 ta sharh koordinatasi, javon 16 ta, nprobe 1·4·8 (yuqori o'lchov tekshiruvi) | Eslab qolish 62,9%·85,0%·92,5% |
| To'g'ri bo'lakka qaragan diqqat (1, 2, 5 manba, o'quv uchun) | 85.7% · 55.7% · 49.5% |
| Ko'p qadamli 6 savol: faqat vektor (2 bo'lak) / GraphRAG (2 qadam) | 5 / 6 |
| Ikkinchi hafta reklama filtri F1: belgi o'xshashligi / koordinata | 0.818 / 0.963 (chegara birinchi hafta bo‘yicha sozlangan) |

## Ma'lumotlar va raqamlarni ko'rsatish tamoyili

- **Barcha ma'lumotlar virtual.** 8 ta film, 483 ta sharh, 139 ta SNS posti, virtual OTT «Lapflix» ko'rsatmalari 12 ta hujjat va 16 ta savol `code/make_data.py` yordamida yaratilgan. Har bir sharhda «nimani yaxshi/yomon dedi» belgisi bor, qidiruv shu bo'yicha baholanadi.
- **O'quv embeddinglari:** odam tomonidan ma'nosi belgilangan 289 ta so'z, 24 o'lchov (har bir o'lchovda "qiziqarli", "hissiy" kabi nom) — `code/lexicon.py`. Haqiqiy embedding modeli (384–1 536 o'lchov, nomsiz) mohiyatini ko'z bilan ko'rsatish uchun tushuntirish modeli. Inkor so'zlari ("emas", "-may") yonidagi so'zning "yaxshi-yomon" ma'nosini teskari qiladi. Bu lug'at laboratoriya ma'lumotlari uslubini hisobga olib tuzilgan, shuning uchun koordinata bo'yicha qidiruv ballari haqiqiy model yangi ma'lumotlarda qidirgandagidan yuqoriroq bo'lishi mumkin (tushuntirish uchun solishtirish).
- Sahifadagi barcha tajribalar `build/vlab.js` yordamida brauzerda hisoblanadi, xuddi shu hisob `code/analysis.js` tomonidan `data/results.json` ga yoziladi (matndagi raqamlarning asli).
- 4 va 5-boblarda **LLM matn yozadigan qismi oldindan yozilgan javoblar bilan taqlid qilinadi**. Topish, ball va to'g'ri javobni aniqlash esa haqiqiy hisob.
- 6-bobdagi **diqqat o'quv koordinatalari bilan taqlid qilingan tushuntirish**dir (Q = K = V, Q o'zgartirishi, uch bosh qoidasi va keyingi so'zning oldindan ehtimoli odamlar belgilagan taxmin). Vektor MB qidiruvi (model tashqarisida) va diqqat (model ichida) boshqa joyda ro'y berishi ta'kidlanadi.
- 7-bobdagi bilim grafi (45 nuqta, 37 fakt) va ontologiya (37 sinf) Lapflix ko'rsatma hujjatlaridan odamlar tomonidan ajratib olingan tushuntirish uchun (`code/make_graph.py`).
- 3-bobdagi 5 000 nuqta — tushuntirish uchun 2 o'lchovli nuqtalar bulutidir, grafik indeksi esa HNSW ning ikki qavatga soddalashtirilgan tushuntirish amalga oshirilishidir.
- Raqamlar o'quv misoli, haqiqiy xizmat boshqaruvi yoki investitsiya tavsiyasi emas.

## Papka

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Mualliflik huquqi

Qahramonlar (Doktor, yordamchi Haru, Tadqiqotchi pashsha, AbaBot, stajyor Sia, stajyor Moa, X1–X3) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Filmlar, sharhlar, SNS postlari va Lapflix hujjatlari shu laboratoriya yaratgan virtual ma'lumotlardir. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Лаборатория векторных БД — как хранить то, что не помещается в таблицу (vector_db_lab)

> Оценки фильмов легко поместить в таблицу, но где и как хранить «смысл» отзывов и постов в соцсетях, чтобы их можно было найти?

Ассистент Хару впервые проводит обучение стажёров. Хару, волнуясь, задаёт вопросы стажёрам Сие и Моа и ведёт занятие; если застревают, помогают Исследователь-дрозофила и АбаБот, а на каждом этапе Доктор подводит итог. X1–X3 в зрительном зале наблюдают и переживают за дрожащую Хару.
Начиная с ограничений реляционных БД (таблицы, SQL) и особенностей естественного языка, пять глав: эмбеддинги → индекс векторной БД → LLM и RAG → примеры из практики; два спецкурса (внимание и трансформер в 3D, косинусное сходство на практике, граф знаний и онтология); и практический полигон. В каждой главе 4–5 интерактивных инструментов (динамические панели, в главах 6 и 7 — 3D).

- Сайт: https://adminmrobo.github.io/vector_db_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/vector_db_lab
- Связанные курсы: [Проектирование баз данных](https://adminmrobo.github.io/data_base_design/) · [Искусственный интеллект и анализ естественных данных](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Область: искусственный интеллект (обработка естественного языка · эмбеддинги · векторный поиск · LLM · RAG)

Автор · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в меню в верхней части страницы или в баннере 🌐 в правом нижнем углу выберите язык. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | Этапы и инструменты | Поединок |
|---|---|---|---|
| Оглавление | `index.html` | Пояснение в 3 строках · персонажи и история · соответствие девяти инфографическим изображениям · предпросмотр (буквы против смысла) · счёт поединков · данные | — |
| 1 То, что не помещается в таблицу | `01_why_not_table.html` | 1-1 Практикум SQL · 1-2 Поиск LIKE · 1-3 Проектирование правил для тегов соцсетей · 1-4 Девять карточек признаков естественного языка | LIKE один против словаря синонимов → Ф Дрозофила побеждает |
| 2 Слова как координаты | `02_embedding.html` | 2-1 Подсчёт слов против координат смысла · 2-2 Разбор эмбеддингов + карта слов · 2-3 Две стрелки (три оси) · 2-4 Семантический поиск | Косинус против скалярного произведения без нормировки → Ф Дрозофила побеждает |
| 3 Векторный склад | `03_vector_store.html` | 3-1 Калькулятор записей и ёмкости · 3-2 Индекс-ящики (IVF) · 3-3 Граф поиска пути (HNSW) · 3-4 Фильтр по метаданным · 3-5 Где хранить | Полный перебор против IVF → Р АбаБот побеждает |
| 4 ИИ, который ищет и отвечает | `04_llm_rag.html` | 4-1 Маленькая языковая модель · LLM отвечает сам · 4-2 Симулятор RAG · 4-3 Лаборатория размера фрагментов · 4-4 Гибридный поиск · 4-5 Чек-лист устаревших документов | Только вектор против смеси смысла и букв → Ф Дрозофила побеждает |
| 5 Примеры из практики | `05_cases.html` | 5-1 Рекомендатель фильмов · 5-2 Пульт соцсетей (реклама, новые истории) · 5-3 Память чат-бота · 5-4 Помощник по решению о внедрении | Совпадение букв против координат → Р АбаБот побеждает |
| 6 Как LLM читает найденные материалы (спецкурс) | `06_attention_3d.html` | 6-1 3D-карта склада и строки промпта · 6-2 3D-спираль токенов и позиций · 6-3 3D-внимание (Q·K·V, преобразование Q) · 6-4 Трёхэтажная башня трансформера (три головы, каузальная маска) · 6-5 Выбор следующего слова | 2 источника против 5 → Ф Дрозофила побеждает |
| 7 Координаты и связи (спецкурс) | `07_graph_ontology.html` | 7-1 Распределение косинусных баллов и порог · 7-2 3D-граф знаний · 7-3 GraphRAG · 7-4 Онтология для границ и проверки правил · 7-5 Выбор инструмента под вопрос | Только вектор против GraphRAG → Р АбаБот побеждает |
| Последняя глава · Практический полигон | `practice/index.html` | Пульт Ляпфликс: поиск отзывов · RAG-окно службы поддержки · пульт соцсетей · кладовая (12 заданий) | — |

## Ключевые цифры (воспроизведение code/analysis.js)

| Что | Значение |
|---|---|
| Найти «интересные» отзывы через LIKE '%интересн%' | Найдено 17, точность 82,4%, полнота 11,6% (правильных 121) |
| Средний F1 по восьми смысловым поискам: один LIKE / словарь синонимов / поиск по координатам / скалярное произведение без нормировки | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 точек, индекс ящиков nprobe 1 и 4 | полнота 79,8% и 99,8%, сравнений 138 и 406 (полный перебор — 5 000) |
| Индекс-граф ef 10·40 | Полнота 97,2%·99,7%, сравнений 111·204 |
| Точность RAG (k 3, α 0,5): фрагменты 80·150·250 символов | 81% · 94% · 94% |
| Правильных при k 1: только вектор / смешивание (α 0,3) | 10 из 13 (16 вопросов) |
| 483 координаты отзывов в 24 измерениях, 16 ящиков, nprobe 1·4·8 (проверка многомерности) | Полнота 62,9%·85,0%·92,5% |
| Внимание, задержанное на правильном фрагменте (1·2·5 источников, учебный пример) | 85.7% · 55.7% · 49.5% |
| 6 вопросов с многошаговыми связями: только вектор (2 фрагмента) / GraphRAG (2 шага) | 5 / 6 |
| F1 фильтра рекламы на второй неделе: совпадение букв / координаты | 0.818 / 0.963 (порог подобран по первой неделе) |

## Данные и принципы показа цифр

- **Все данные вымышлены.** 8 фильмов, 483 отзыва, 139 постов в соцсетях, 12 документов поддержки вымышленного онлайн-кинотеатра «Ляпфликс» и 16 вопросов создаёт `code/make_data.py`. У каждого отзыва есть метка «что хвалили или ругали», по которой проверяется поиск.
- **Учебные эмбеддинги:** 289 слов, отобранных людьми, 24 измерения (у каждого есть название, например «развлечение» или «эмоции») — `code/lexicon.py`. Учебная модель, которая делает принцип эмбеддингов наглядным; настоящие модели (384–1 536 измерений) без названий осей. Отрицания («не», «~не») переворачивают «хорошо/плохо» соседнего слова. Словарь составлен под язык данных этой лаборатории, поэтому оценки поиска по координатам на незнакомых данных могут выглядеть мягче, чем у настоящей модели (учебное сравнение).
- Все эксперименты на странице считаются в браузере через `build/vlab.js`, и те же вычисления в `code/analysis.js` записывают результаты в `data/results.json` (источник цифр в тексте).
- В главах 4 и 5 **часть, где LLM пишет текст, имитируется заранее заготовленными ответами**. Поиск, баллы и определение правильности — настоящие вычисления.
- **Внимание в главе 6 — учебная имитация на координатах** (Q = K = V, преобразование Q, правило трёх голов и априорные вероятности следующего слова — допущения, заданные людьми). Поиск в векторной БД (вне модели) и внимание (внутри модели) происходят в разных местах; это подчёркнуто.
- Граф знаний главы 7 (45 узлов, 37 фактов) и онтология (37 классов) вручную извлечены из документов онлайн-кинотеатра «Ляпфликс» для объяснения (`code/make_graph.py`).
- Учебные 5 000 точек в главе 3 — двумерное облако, а граф — упрощённая двухслойная реализация HNSW.
- Цифры — учебные примеры и не являются рекомендацией по эксплуатации или инвестициям.

## Папка

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Пересоздать

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Авторские права

Права на имена и образы персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёр Сия, стажёр Моа, X1–X3) принадлежат Ан Сансуну, их нельзя использовать без разрешения. Фильмы, отзывы, посты в соцсетях и документы «Ляпфликс» — вымышленные данные этой лаборатории. Лицензию на текст страницы и код определяет автор.

---

<a id="vi"></a>

# Phòng thí nghiệm CSDL vector — cách lưu những gì không chứa được trong bảng (vector_db_lab)

> Điểm đánh giá phim thì đưa vào bảng được, nhưng «ý nghĩa» của đánh giá và bài SNS thì lưu ở đâu, thế nào để có thể tìm được?

Trợ lý Haru lần đầu phụ trách đào tạo thực tập sinh. Haru vừa hồi hộp vừa đặt câu hỏi cho thực tập sinh Sia và Moa để dẫn dắt buổi học; khi bị kẹt, Nhà nghiên cứu Ruồi giấm và AbaBot giúp bằng thí nghiệm, còn Tiến sĩ tổng kết từng bước. X1~X3 ở khán đài dõi theo và lo lắng cho Haru.
Bắt đầu từ giới hạn của CSDL quan hệ (bảng·SQL) và đặc điểm của dữ liệu ngôn ngữ tự nhiên, đi qua embedding → chỉ mục CSDL vector → LLM và RAG → ca thực tế trong năm chương, hai chương đặc biệt (attention·transformer 3D, cosine thực hành·đồ thị tri thức·ontology) và bài thực hành cuối. Mỗi chương có 4~5 công cụ thí nghiệm có thể thao tác trực tiếp (bảng động; chương 6·7 có cả 3D).

- Trang web: https://adminmrobo.github.io/vector_db_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/vector_db_lab
- Khóa học liên quan: [Thiết kế cơ sở dữ liệu](https://adminmrobo.github.io/data_base_design/) · [Phân tích dữ liệu AI và ngôn ngữ tự nhiên](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Lĩnh vực: Trí tuệ nhân tạo (xử lý ngôn ngữ tự nhiên · embedding · tìm kiếm vector · LLM · RAG)

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 chọn ngôn ngữ ở menu đầu trang hoặc trong biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bằng chữ (LIKE, từ đầu)

| ④ Quản lý kho | Tệp | Các bước và công cụ thí nghiệm | Đối đầu |
|---|---|---|---|
| Bằng chữ (LIKE, từ đầu) | `index.html` | Ba dòng hướng dẫn · nhân vật và câu chuyện · bảng đối chiếu chín hình minh họa · xem trước (chữ vs ý nghĩa) · thành tích đối đầu · dữ liệu | — |
| 1 Những gì bảng không chứa được | `01_why_not_table.html` | 1-1 Phòng thực hành SQL · 1-2 Máy tìm LIKE · 1-3 Thiết kế quy tắc thẻ SNS · 1-4 Chín thẻ đặc trưng ngôn ngữ tự nhiên | LIKE đơn thuần vs từ điển đồng nghĩa → F Ruồi giấm thắng |
| 2 Biến lời thành tọa độ | `02_embedding.html` | 2-1 Đếm từ vs tọa độ ý nghĩa · 2-2 Phòng mổ embedding + bản đồ từ · 2-3 Hai mũi tên (ba trục) · 2-4 Máy tìm kiếm ngữ nghĩa | Cosine vs tích vô hướng giữ nguyên độ dài → F Ruồi giấm thắng |
| 3 Kho vector | `03_vector_store.html` | 3-1 Máy tính bản ghi·dung lượng · 3-2 Chỉ mục ngăn kéo (IVF) · 3-3 Chỉ mục đường đi đồ thị (HNSW) · 3-4 Bộ lọc metadata · 3-5 Lưu ở đâu | So sánh toàn bộ vs IVF → R AbaBot thắng |
| 4 AI tìm rồi trả lời | `04_llm_rag.html` | 4-1 Mô hình ngôn ngữ nhỏ·LLM trả lời một mình · 4-2 Mô phỏng RAG · 4-3 Phòng thí nghiệm kích thước mảnh · 4-4 Tìm kiếm lai · 4-5 Danh sách kiểm tra tài liệu cũ | Chỉ vector vs trộn ý nghĩa+chữ → F Ruồi giấm thắng |
| 5 Ca thực tế | `05_cases.html` | 5-1 Máy gợi ý phim · 5-2 Phòng theo dõi SNS (quảng cáo·chuyện mới) · 5-3 Kho nhớ của chatbot · 5-4 Trợ lý quyết định áp dụng | Trùng chữ vs tọa độ → R AbaBot thắng |
| 6 LLM đọc tài liệu tìm được như thế nào (chương đặc biệt) | `06_attention_3d.html` | 6-1 Bản đồ kho 3D·dòng prompt · 6-2 Token·xoắn ốc vị trí 3D · 6-3 Attention 3D (Q·K·V, biến đổi Q) · 6-4 Tháp transformer 3 tầng (ba đầu, mặt nạ nhân quả) · 6-5 Chọn từ tiếp theo | 2 căn cứ vs 5 căn cứ → F Ruồi giấm thắng |
| 7 Tọa độ và quan hệ (chương đặc biệt) | `07_graph_ontology.html` | 7-1 Phân bố điểm cosine·ngưỡng · 7-2 Đồ thị tri thức 3D · 7-3 GraphRAG · 7-4 Dùng ontology để định phạm vi·kiểm tra quy tắc · 7-5 Chọn công cụ theo câu hỏi | Chỉ vector vs GraphRAG → R AbaBot thắng |
| Chương cuối · Bài thực hành | `practice/index.html` | Phòng điều hành Lapflix: quầy tìm kiếm đánh giá · quầy RAG trung tâm hỗ trợ · phòng theo dõi SNS · phòng quản lý kho (12 nhiệm vụ) | — |

## Các con số chính (tái hiện bằng code/analysis.js)

| Gì | Giá trị |
|---|---|
| Tìm «đánh giá nói là hay» bằng LIKE '%hay%' | Tìm được 17, độ chính xác 82,4%, recall 11,6% (121 đúng) |
| F1 trung bình tìm kiếm theo tám kiểu ý nghĩa: LIKE đơn thuần / từ điển đồng nghĩa / tìm kiếm tọa độ / tích vô hướng giữ độ dài | 0.442 / 0.831 / 0.842 / 0.719 |
| 5.000 điểm, chỉ mục ngăn kéo nprobe 1·4 | Recall 79,8%·99,8%, so sánh 138·406 lần (toàn bộ 5.000 lần) |
| Chỉ mục đồ thị ef 10·40 | Recall 97,2%·99,7%, so sánh 111·204 lần |
| Tỷ lệ đúng RAG (k 3, α 0,5): mảnh 80·150·250 ký tự | 81% · 94% · 94% |
| RAG k 1 câu đúng: chỉ vector / trộn (α 0,3) | 10 / 13 (16 câu hỏi) |
| 483 tọa độ đánh giá 24 chiều, ngăn kéo 16 cái nprobe 1·4·8 (kiểm tra chiều cao) | Recall 62,9%·85,0%·92,5% |
| Attention dừng ở mảnh đúng (1·2·5 căn cứ, giáo dục) | 85.7% · 55.7% · 49.5% |
| 6 câu hỏi nhiều bước: chỉ vector (2 mảnh) / GraphRAG (2 bước) | 5 / 6 |
| F1 lọc quảng cáo tuần hai: trùng chữ / tọa độ | 0.818 / 0.963 (ngưỡng chỉnh theo tuần đầu) |

## Nguyên tắc về dữ liệu và cách ghi số

- **Toàn bộ dữ liệu là giả.** 8 bộ phim, 483 đánh giá, 139 bài SNS, 12 tài liệu hướng dẫn của OTT ảo «Lapflix» và 16 câu hỏi được tạo bởi `code/make_data.py`. Mỗi đánh giá có nhãn «nó khen hay chê cái gì», dùng để chấm điểm tìm kiếm.
- **Embedding giáo dục:** 289 từ có ý nghĩa do con người xác định, 24 chiều (mỗi chiều có tên như «vui», «xúc động») — `code/lexicon.py`. Đây là phần giải thích được làm để thấy nguyên lý của embedding mô hình thực tế (384~1.536 chiều, không có tên). Từ phủ định («không», «chẳng») lật ngược «hay dở» của từ đứng ngay bên cạnh. Từ điển này được xây dựng dựa trên văn phong dữ liệu của phòng thí nghiệm, nên điểm tìm kiếm tọa độ có thể cao hơn khi mô hình thực tế tìm dữ liệu chưa từng gặp (so sánh mang tính giải thích).
- Mọi thí nghiệm trong trang được tính trực tiếp trên trình duyệt bằng `build/vlab.js`, và cùng phép tính đó được `code/analysis.js` lưu vào `data/results.json` (bản gốc của các con số trong bài).
- Ở chương 4·5, **phần LLM viết câu chữ được bắt chước bằng câu trả lời soạn sẵn**. Việc tìm kiếm·chấm điểm·phán đoán đúng sai là tính toán thực.
- Ở chương 6, **attention là phần giải thích bắt chước bằng tọa độ giáo dục** (Q = K = V, biến đổi Q, quy tắc ba đầu và xác suất từ tiếp theo là giả định do con người đặt). Chương này nhấn mạnh rằng tìm kiếm vector DB (bên ngoài mô hình) và attention (bên trong mô hình) diễn ra ở những nơi khác nhau.
- Đồ thị tri thức (45 điểm·37 sự thật) và ontology (37 lớp) ở chương 7 được con người trích xuất từ tài liệu của Lapflix để giải thích (`code/make_graph.py`).
- Các 5.000 điểm ở chương 3 là đám mây điểm 2 chiều để giải thích, còn chỉ mục đồ thị là bản triển khai HNSW rút gọn còn hai tầng để giải thích.
- Các con số là ví dụ giáo dục, không phải khuyến nghị vận hành hay đầu tư cho dịch vụ thực tế.

## Thư mục

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Tạo lại

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Bản quyền

Bản quyền tên và thiết lập·hình vẽ của nhân vật (Tiến sĩ·Trợ lý Haru·Nhà nghiên cứu Ruồi giấm·AbaBot·Thực tập sinh Sia·Thực tập sinh Moa·X1~X3) thuộc về Ahn Sangsun và không được dùng khi chưa có sự cho phép. Phim·đánh giá·bài SNS·tài liệu Lapflix là dữ liệu giả do phòng thí nghiệm này tạo ra. Giấy phép của nội dung trang và mã nguồn do tác giả quyết định.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng thí nghiệm CSDL vector — cách lưu những gì không chứa được trong bảng (vector_db_lab)

> Điểm đánh giá phim thì đưa vào bảng được, nhưng «ý nghĩa» của đánh giá và bài SNS thì lưu ở đâu, thế nào để có thể tìm được?

Trợ lý Haru lần đầu phụ trách đào tạo thực tập sinh. Haru vừa hồi hộp vừa đặt câu hỏi cho thực tập sinh Sia và Moa để dẫn dắt buổi học; khi bị kẹt, Nhà nghiên cứu Ruồi giấm và AbaBot giúp bằng thí nghiệm, còn Tiến sĩ tổng kết từng bước. X1~X3 ở khán đài dõi theo và lo lắng cho Haru.
Bắt đầu từ giới hạn của CSDL quan hệ (bảng·SQL) và đặc điểm của dữ liệu ngôn ngữ tự nhiên, đi qua embedding → chỉ mục CSDL vector → LLM và RAG → ca thực tế trong năm chương, hai chương đặc biệt (attention·transformer 3D, cosine thực hành·đồ thị tri thức·ontology) và bài thực hành cuối. Mỗi chương có 4~5 công cụ thí nghiệm có thể thao tác trực tiếp (bảng động; chương 6·7 có cả 3D).

- Trang web: https://adminmrobo.github.io/vector_db_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/vector_db_lab
- Khóa học liên quan: [Thiết kế cơ sở dữ liệu](https://adminmrobo.github.io/data_base_design/) · [Phân tích dữ liệu AI và ngôn ngữ tự nhiên](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Lĩnh vực: Trí tuệ nhân tạo (xử lý ngôn ngữ tự nhiên · embedding · tìm kiếm vector · LLM · RAG)

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 chọn ngôn ngữ ở menu đầu trang hoặc trong biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bằng chữ (LIKE, từ đầu)

| ④ Quản lý kho | Tệp | Các bước và công cụ thí nghiệm | Đối đầu |
|---|---|---|---|
| Bằng chữ (LIKE, từ đầu) | `index.html` | Ba dòng hướng dẫn · nhân vật và câu chuyện · bảng đối chiếu chín hình minh họa · xem trước (chữ vs ý nghĩa) · thành tích đối đầu · dữ liệu | — |
| 1 Những gì bảng không chứa được | `01_why_not_table.html` | 1-1 Phòng thực hành SQL · 1-2 Máy tìm LIKE · 1-3 Thiết kế quy tắc thẻ SNS · 1-4 Chín thẻ đặc trưng ngôn ngữ tự nhiên | LIKE đơn thuần vs từ điển đồng nghĩa → F Ruồi giấm thắng |
| 2 Biến lời thành tọa độ | `02_embedding.html` | 2-1 Đếm từ vs tọa độ ý nghĩa · 2-2 Phòng mổ embedding + bản đồ từ · 2-3 Hai mũi tên (ba trục) · 2-4 Máy tìm kiếm ngữ nghĩa | Cosine vs tích vô hướng giữ nguyên độ dài → F Ruồi giấm thắng |
| 3 Kho vector | `03_vector_store.html` | 3-1 Máy tính bản ghi·dung lượng · 3-2 Chỉ mục ngăn kéo (IVF) · 3-3 Chỉ mục đường đi đồ thị (HNSW) · 3-4 Bộ lọc metadata · 3-5 Lưu ở đâu | So sánh toàn bộ vs IVF → R AbaBot thắng |
| 4 AI tìm rồi trả lời | `04_llm_rag.html` | 4-1 Mô hình ngôn ngữ nhỏ·LLM trả lời một mình · 4-2 Mô phỏng RAG · 4-3 Phòng thí nghiệm kích thước mảnh · 4-4 Tìm kiếm lai · 4-5 Danh sách kiểm tra tài liệu cũ | Chỉ vector vs trộn ý nghĩa+chữ → F Ruồi giấm thắng |
| 5 Ca thực tế | `05_cases.html` | 5-1 Máy gợi ý phim · 5-2 Phòng theo dõi SNS (quảng cáo·chuyện mới) · 5-3 Kho nhớ của chatbot · 5-4 Trợ lý quyết định áp dụng | Trùng chữ vs tọa độ → R AbaBot thắng |
| 6 LLM đọc tài liệu tìm được như thế nào (chương đặc biệt) | `06_attention_3d.html` | 6-1 Bản đồ kho 3D·dòng prompt · 6-2 Token·xoắn ốc vị trí 3D · 6-3 Attention 3D (Q·K·V, biến đổi Q) · 6-4 Tháp transformer 3 tầng (ba đầu, mặt nạ nhân quả) · 6-5 Chọn từ tiếp theo | 2 căn cứ vs 5 căn cứ → F Ruồi giấm thắng |
| 7 Tọa độ và quan hệ (chương đặc biệt) | `07_graph_ontology.html` | 7-1 Phân bố điểm cosine·ngưỡng · 7-2 Đồ thị tri thức 3D · 7-3 GraphRAG · 7-4 Dùng ontology để định phạm vi·kiểm tra quy tắc · 7-5 Chọn công cụ theo câu hỏi | Chỉ vector vs GraphRAG → R AbaBot thắng |
| Chương cuối · Bài thực hành | `practice/index.html` | Phòng điều hành Lapflix: quầy tìm kiếm đánh giá · quầy RAG trung tâm hỗ trợ · phòng theo dõi SNS · phòng quản lý kho (12 nhiệm vụ) | — |

## Các con số chính (tái hiện bằng code/analysis.js)

| Gì | Giá trị |
|---|---|
| Tìm «đánh giá nói là hay» bằng LIKE '%hay%' | Tìm được 17, độ chính xác 82,4%, recall 11,6% (121 đúng) |
| F1 trung bình tìm kiếm theo tám kiểu ý nghĩa: LIKE đơn thuần / từ điển đồng nghĩa / tìm kiếm tọa độ / tích vô hướng giữ độ dài | 0.442 / 0.831 / 0.842 / 0.719 |
| 5.000 điểm, chỉ mục ngăn kéo nprobe 1·4 | Recall 79,8%·99,8%, so sánh 138·406 lần (toàn bộ 5.000 lần) |
| Chỉ mục đồ thị ef 10·40 | Recall 97,2%·99,7%, so sánh 111·204 lần |
| Tỷ lệ đúng RAG (k 3, α 0,5): mảnh 80·150·250 ký tự | 81% · 94% · 94% |
| RAG k 1 câu đúng: chỉ vector / trộn (α 0,3) | 10 / 13 (16 câu hỏi) |
| 483 tọa độ đánh giá 24 chiều, ngăn kéo 16 cái nprobe 1·4·8 (kiểm tra chiều cao) | Recall 62,9%·85,0%·92,5% |
| Attention dừng ở mảnh đúng (1·2·5 căn cứ, giáo dục) | 85.7% · 55.7% · 49.5% |
| 6 câu hỏi nhiều bước: chỉ vector (2 mảnh) / GraphRAG (2 bước) | 5 / 6 |
| F1 lọc quảng cáo tuần hai: trùng chữ / tọa độ | 0.818 / 0.963 (ngưỡng chỉnh theo tuần đầu) |

## Nguyên tắc về dữ liệu và cách ghi số

- **Toàn bộ dữ liệu là giả.** 8 bộ phim, 483 đánh giá, 139 bài SNS, 12 tài liệu hướng dẫn của OTT ảo «Lapflix» và 16 câu hỏi được tạo bởi `code/make_data.py`. Mỗi đánh giá có nhãn «nó khen hay chê cái gì», dùng để chấm điểm tìm kiếm.
- **Embedding giáo dục:** 289 từ có ý nghĩa do con người xác định, 24 chiều (mỗi chiều có tên như «vui», «xúc động») — `code/lexicon.py`. Đây là phần giải thích được làm để thấy nguyên lý của embedding mô hình thực tế (384~1.536 chiều, không có tên). Từ phủ định («không», «chẳng») lật ngược «hay dở» của từ đứng ngay bên cạnh. Từ điển này được xây dựng dựa trên văn phong dữ liệu của phòng thí nghiệm, nên điểm tìm kiếm tọa độ có thể cao hơn khi mô hình thực tế tìm dữ liệu chưa từng gặp (so sánh mang tính giải thích).
- Mọi thí nghiệm trong trang được tính trực tiếp trên trình duyệt bằng `build/vlab.js`, và cùng phép tính đó được `code/analysis.js` lưu vào `data/results.json` (bản gốc của các con số trong bài).
- Ở chương 4·5, **phần LLM viết câu chữ được bắt chước bằng câu trả lời soạn sẵn**. Việc tìm kiếm·chấm điểm·phán đoán đúng sai là tính toán thực.
- Ở chương 6, **attention là phần giải thích bắt chước bằng tọa độ giáo dục** (Q = K = V, biến đổi Q, quy tắc ba đầu và xác suất từ tiếp theo là giả định do con người đặt). Chương này nhấn mạnh rằng tìm kiếm vector DB (bên ngoài mô hình) và attention (bên trong mô hình) diễn ra ở những nơi khác nhau.
- Đồ thị tri thức (45 điểm·37 sự thật) và ontology (37 lớp) ở chương 7 được con người trích xuất từ tài liệu của Lapflix để giải thích (`code/make_graph.py`).
- Các 5.000 điểm ở chương 3 là đám mây điểm 2 chiều để giải thích, còn chỉ mục đồ thị là bản triển khai HNSW rút gọn còn hai tầng để giải thích.
- Các con số là ví dụ giáo dục, không phải khuyến nghị vận hành hay đầu tư cho dịch vụ thực tế.

## Thư mục

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Tạo lại

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Bản quyền

Bản quyền tên và thiết lập·hình vẽ của nhân vật (Tiến sĩ·Trợ lý Haru·Nhà nghiên cứu Ruồi giấm·AbaBot·Thực tập sinh Sia·Thực tập sinh Moa·X1~X3) thuộc về Ahn Sangsun và không được dùng khi chưa có sự cho phép. Phim·đánh giá·bài SNS·tài liệu Lapflix là dữ liệu giả do phòng thí nghiệm này tạo ra. Giấy phép của nội dung trang và mã nguồn do tác giả quyết định.

---

<a id="en"></a>

# Vector DB Lab — how to store words a table can't hold (vector_db_lab)

> Movie ratings fit in a table, but how and where do you store the "meaning" of reviews and SNS posts so you can search for them?

Assistant Haru leads an intern training session for the first time. Haru guides the class by posing questions to interns Sia and Moa; when they get stuck, the Fruit Fly Researcher and AbaBot help with experiments, and the Doctor summarizes at each step. From the gallery, X1–X3 watch, worried about the nervous Haru.
Starting from the limits of relational DBs (tables and SQL) and the nature of natural-language data, the course moves through embeddings → vector DB indexes → LLM and RAG → field cases in five chapters, two special chapters (attention and Transformer in 3D; cosine in practice, knowledge graphs, ontologies), and a practice arena. Every chapter has 4–5 interactive experiment tools (dynamic dashboards; Chapters 6–7 include 3D).

- Site: https://adminmrobo.github.io/vector_db_lab/index.en.html
- Repository: https://github.com/adminmrobo/vector_db_lab
- Related courses: [Database Design](https://adminmrobo.github.io/data_base_design/) · [AI and Natural-Language Data Analysis](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Field: Artificial intelligence (natural language processing · embeddings · vector search · LLM · RAG)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and in six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as-is.
- Add `?lang=en` to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Stages and experiment tools | Showdown |
|---|---|---|---|
| Contents | `index.html` | Three-line guide · cast and story · correspondence table for nine infographic images · preview (letters vs. meaning) · showdown record · data | — |
| 1 Words a table can't hold | `01_why_not_table.html` | 1-1 SQL lab · 1-2 LIKE search tool · 1-3 SNS tag rule design tool · 1-4 nine natural-language feature cards | LIKE only vs. synonym dictionary → F Fruit Fly wins |
| 2 Words as coordinates | `02_embedding.html` | 2-1 Counting words vs. meaning coordinates · 2-2 embedding dissection lab + word map · 2-3 two arrows (three axes) · 2-4 semantic search tool | Cosine vs. raw-length dot product → F Fruit Fly wins |
| 3 The vector storage room | `03_vector_store.html` | 3-1 record and capacity calculator · 3-2 bucket index (IVF) · 3-3 route-finding graph (HNSW) · 3-4 metadata filter · 3-5 where should it be stored? | Full comparison vs. IVF → R AbaBot wins |
| 4 AI that searches and then answers | `04_llm_rag.html` | 4-1 tiny language model · LLM answering alone · 4-2 RAG simulator · 4-3 chunk-size lab · 4-4 hybrid search · 4-5 outdated-document checklist | Vectors only vs. meaning + text mixed → F Fruit Fly wins |
| 5 Field cases | `05_cases.html` | 5-1 movie recommender · 5-2 SNS war room (ads and new stories) · 5-3 chatbot memory storage room · 5-4 adoption judgment helper | Text overlap vs. coordinates → R AbaBot wins |
| 6 How an LLM reads what it finds (special) | `06_attention_3d.html` | 6-1 3D storage map and prompt lines · 6-2 token and position spiral in 3D · 6-3 attention in 3D (Q·K·V, Q transform) · 6-4 three-floor Transformer tower (three heads, causal mask) · 6-5 choosing the next word | 2 evidence pieces vs. 5 → F Fruit Fly wins |
| 7 Coordinates and relations (special) | `07_graph_ontology.html` | 7-1 cosine score distribution and thresholds · 7-2 knowledge graph in 3D · 7-3 GraphRAG · 7-4 scoping and rule checks with an ontology · 7-5 choosing a tool per question | Vectors only vs. GraphRAG → R AbaBot wins |
| Final chapter · Practice arena | `practice/index.html` | LapFlix operations room: review search desk · customer-support RAG desk · SNS war room · storage room (12 missions) | — |

## Key numbers (reproduced by code/analysis.js)

| What | Value |
|---|---|
| Finding "reviews that say it's fun" with LIKE '%fun%' | 17 found, precision 82.4%, recall 11.6% (121 correct) |
| Average F1 across eight meaning-based searches: LIKE only / synonym dictionary / coordinate search / raw-length dot product | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000 dots, drawer index nprobe 1 and 4 | Recall 79.8% and 99.8%, 138 and 406 comparisons (5,000 for a full scan) |
| Graph index ef 10·40 | Recall 97.2%·99.7%, comparisons 111·204 |
| RAG correct rate (k 3, α 0.5): chunks 80·150·250 characters | 81% · 94% · 94% |
| RAG questions correct at k 1: vectors only / mixed (α 0.3) | 10 / 13 (16 questions) |
| 483 24-dimensional review coordinates, 16 buckets nprobe 1·4·8 (high-dimension check) | Recall 62.9%·85.0%·92.5% |
| Attention that stayed on the correct chunk (1, 2, 5 evidence pieces, teaching example) | 85.7% · 55.7% · 49.5% |
| 6 multi-step questions: vectors only (2 chunks) / GraphRAG (2 steps) | 5 / 6 |
| Second-week ad-filter F1: text overlap / coordinates | 0.818 / 0.963 (threshold set using the first week) |

## Data and number-display principles

- **All data is fictional.** 8 movies, 483 reviews, 139 SNS posts, 12 documents of FAQ for the fictional OTT service "LapFlix," and 16 questions are generated by `code/make_data.py`. Each review has a label tag saying what it praised or criticized, which is how searches are graded.
- **Teaching embedding:** 289 words with meanings assigned by people, 24 dimensions (each named, such as "fun" or "moving") — `code/lexicon.py`. This is an explanatory model that makes the principle of real embedding models (384–1,536 dimensions, unnamed) visible. Negation ("not", "isn't") flips the good/bad sense of the adjacent word. Because this dictionary was built knowing the tone of this lab's data, coordinate-search scores may be more generous than a real model's on data it has never seen (for comparison purposes only).
- Every experiment on the page is computed directly in the browser by `build/vlab.js`, and the same computation is saved to `data/results.json` by `code/analysis.js` (the source of the numbers in the text).
- In Chapters 4 and 5, **the part where the LLM writes sentences is imitated with pre-written answers.** Searching, scoring, and judging correct answers are real calculations.
- The **attention in Chapter 6 is an explanatory imitation using teaching coordinates** (Q = K = V, the Q transform, the three-head rule, and the prior probability of the next word are assumptions set by hand). It points out that vector DB search (outside the model) and attention (inside the model) happen in different places.
- The knowledge graph (45 points, 37 facts) and ontology (37 classes) in Chapter 7 are explanatory examples drawn by hand from the LapFlix FAQ documents (`code/make_graph.py`).
- The 5,000 dots in chapter 3 are a 2D point cloud for illustration, and the graph index is a simplified illustrative implementation of HNSW with two layers.
- The numbers are teaching examples, not operating or investment advice for any real service.

## Folder

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Regenerate

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Copyright

The names, settings, and illustrations of the characters (Doctor, Assistant Haru, Fruit Fly Researcher, AbaBot, Intern Sia, Intern Moa, X1–X3) are copyrighted by Ahn Sangsun and may not be used without permission. The movies, reviews, SNS posts, and LapFlix documents are fictional data created by this lab. The license for the page text and code is set by the author.

---

<a id="zh"></a>

# 矢量数据库实验室 — 保存表格装不下的话语的方法 (vector_db_lab)

> 电影评分放进表格就行，但评论和 SNS 帖子的「意思」该存在哪里、怎样存才能找到？

助手夏鲁第一次负责实习生教学。夏鲁一边带着紧张的心情向实习生西娅、茉雅提问，一边主导课程；卡住的时候，果蝇研究员和算盘宝会用实验来帮忙；每个阶段博士都会进行总结。旁听席上的 X1~X3 担心着紧张的夏鲁，静静地看着。
从关系型数据库（表格·SQL）的局限和自然语言数据的特点出发，经过嵌入 → 向量数据库索引 → LLM 与 RAG → 现场案例共五章，加上特别讲座两章（注意力·Transformer 3D、余弦实战·知识图谱·本体），再到实战练习场。每一章都有 4~5 个可直接操作的实验工具（动态仪表盘，第 6、7 章含 3D）。

- 网站：https://adminmrobo.github.io/vector_db_lab/index.zh.html
- 仓库：https://github.com/adminmrobo/vector_db_lab
- 相关课程：[数据库设计](https://adminmrobo.github.io/data_base_design/) · [人工智能与自然语言数据分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 领域：人工智能（自然语言处理 · 嵌入 · 向量搜索 · LLM · RAG）

作者 · 安尚善 (www.ahnboat.xyz) · M-Robo 公司 CEO

## 语言

本系列提供韩语原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，会切换到该语言版本。若是直接通过译本网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 阶段与实验工具 | 对决 |
|---|---|---|---|
| 目录 | `index.html` | 三行说明 · 角色与故事 · 信息图 9 幅图对照表 · 预览（文字 vs 意思） · 对决战绩 · 数据 | — |
| 1 表格装不下的话 | `01_why_not_table.html` | 1-1 SQL 实验室 · 1-2 LIKE 搜索器 · 1-3 SNS 标签规则设计器 · 1-4 自然语言特征卡 9 张 | 单纯 LIKE vs 同义词词典 → F 果蝇胜 |
| 2 把话语变成坐标 | `02_embedding.html` | 2-1 数词频 vs 意思坐标 · 2-2 嵌入解剖实验室 + 词地图 · 2-3 两根箭头（三种轴） · 2-4 语义搜索器 | 余弦 vs 保留长度的内积 → F 果蝇胜 |
| 3 向量仓库 | `03_vector_store.html` | 3-1 记录·容量计算器 · 3-2 抽屉索引（IVF） · 3-3 找路图（HNSW） · 3-4 元数据过滤 · 3-5 存在哪里？ | 全量比较 vs IVF → R 算盘宝胜 |
| 4 找来资料再回答的 AI | `04_llm_rag.html` | 4-1 小型语言模型·LLM 独自回答 · 4-2 RAG 模拟器 · 4-3 切片大小实验室 · 4-4 混合搜索 · 4-5 过时文档检查表 | 仅向量 vs 意思+字词混合 → F 果蝇胜 |
| 5 现场案例 | `05_cases.html` | 5-1 电影推荐器 · 5-2 SNS 监控室（广告·新话题） · 5-3 聊天机器人记忆仓库 · 5-4 引入判断助手 | 字词重叠 vs 坐标 → R 算盘宝胜 |
| 6 LLM 如何读取找到的资料（特别讲座） | `06_attention_3d.html` | 6-1 3D 仓库地图·提示行 · 6-2 词元·位置螺旋 3D · 6-3 注意力 3D（Q·K·V，Q 变换） · 6-4 Transformer 三层塔（三个头，因果掩码） · 6-5 选择下一个词 | 2 个依据 vs 5 个依据 → F 果蝇胜 |
| 7 坐标与关系（特别讲座） | `07_graph_ontology.html` | 7-1 余弦得分分布·阈值 · 7-2 知识图谱 3D · 7-3 GraphRAG · 7-4 用本体划定范围·规则检查 · 7-5 按问题选工具 | 仅向量 vs GraphRAG → R 算盘宝胜 |
| 最后一章 · 实战练习场 | `practice/index.html` | Wrapflix 运营室：评论搜索窗口 · 客服 RAG 窗口 · SNS 监控室 · 仓库管理室（共 12 个任务） | — |

## 核心数字（由 code/analysis.js 复现）

| 内容 | 数值 |
|---|---|
| 用 LIKE '%好看%' 寻找「好看的评论」 | 找到 17 个，精确率 82.4%，召回率 11.6%（正确答案共 121 个） |
| 八种意思搜索的 F1 平均：单纯 LIKE / 同义词词典 / 坐标搜索 / 保留长度的内积 | 0.442 / 0.831 / 0.842 / 0.719 |
| 5,000个点，抽屉索引 nprobe 1·4 | 召回率 79.8%·99.8%，比较 138·406 次（全量 5,000 次） |
| 图索引 ef 10·40 | 召回率 97.2%·99.7%，比较 111·204 次 |
| RAG 正确率（k 3，α 0.5）：切片 80·150·250 字 | 81% · 94% · 94% |
| RAG k 1 答对的问题：仅向量 / 混合（α 0.3） | 10 / 13（共 16 个问题） |
| 24 维评论坐标 483 个，16 个抽屉 nprobe 1·4·8（高维确认） | 召回率 62.9%·85.0%·92.5% |
| 停留在正确切片上的注意力（1·2·5 个依据，教学用） | 85.7% · 55.7% · 49.5% |
| 6 个多步问题：仅向量（2 个切片） / GraphRAG（2 步） | 5 / 6 |
| 第二周广告过滤 F1：字词重叠 / 坐标 | 0.818 / 0.963（阈值按第一周校准） |

## 数据与数字的标注原则

- **所有数据均为虚构。** 8 部电影、483 条评论、139 条 SNS 帖子、虚构 OTT「Wrapflix」的 12 份说明文档和 16 个问题都由 `code/make_data.py` 生成。每条评论都带有「说了什么是好的/坏的」标签，用来为搜索打分。
- **教学用嵌入：** 人工定义了意思的289个词，24维（每一维都有“乐趣”“感动”等名字）—— `code/lexicon.py`。是为了让真实嵌入模型（384~1,536维，无名字）的原理可视化而做的说明用版本。“不”（“不”“没”）会反转相邻词的“好坏”。由于此词典是根据本实验室数据的用语制作的，坐标搜索得分可能比真实模型面对未见数据时偏高（仅作说明性比较）。
- 页面中的所有实验都通过 `build/vlab.js` 在浏览器中直接计算，同样的计算由 `code/analysis.js` 写入 `data/results.json`（正文数字的原始来源）。
- 在第 4、5 章中，**LLM 写句子的部分是以预先写好的答案模拟的**。检索、打分和正确判定是真实计算。
- 第 6 章的**注意力是用教学坐标模拟的说明用内容**（Q = K = V、Q 变换、三个头的规则以及下一个词的先验概率都是人为假设）。强调向量数据库搜索（模型之外）与注意力（模型之内）发生在不同的地方。
- 第 7 章的知识图谱（45 个点、37 条事实）和本体（37 个类）是从 Wrapflix 说明文档中人工提取的说明用内容（`code/make_graph.py`）。
- 第3章中的5,000个点是用于说明的二维点云，图索引是将 HNSW 简化为两层的说明用实现。
- 数字是教学示例，不构成实际服务运营或投资建议。

## 文件夹

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 重新生成

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 版权

角色（博士、助手夏鲁、果蝇研究员、算盘宝、实习生西娅、实习生茉雅、X1~X3）的名称、设定和插画版权归安尚善所有，未经许可不得使用。电影、评论、SNS 帖子和 Wrapflix 文档是本实验室制作的虚构数据。页面正文和代码的许可条款由作者决定。

---

<a id="ja"></a>

# ベクトルDB研究室 — 表に収まらない言葉を保存する方法 (vector_db_lab)

> 映画の評価は表に入れればいいけど、レビューやSNSの投稿の「意味」はどこにどう保存すれば探せるだろう？

助手のハルが初めてインターン教育を任されました。ハルは緊張しながらインターンのシアとモアに質問を投げかけ、授業を進めます。詰まるとショウジョウバエ研究員とアバボットが実験で助け、各段階で博士がまとめます。観客席のX1〜X3は震えるハルを心配しながら見守っています。
リレーショナルDB（表・SQL）の限界と自然言語データの特徴から出発し、埋め込み → ベクトルDBの索引 → LLMとRAG → 現場の事例まで5つの章、特別講義2つ（アテンション・トランスフォーマーの3D、コサインの実戦・知識グラフ・オントロジー）、そして実戦演習場へ進みます。どの章にも自分で動かせる実験ツール（動的ダッシュボード、6・7章では3Dを含む）が4〜5個ずつあります。

- サイト：https://adminmrobo.github.io/vector_db_lab/index.ja.html
- リポジトリ：https://github.com/adminmrobo/vector_db_lab
- 関連講座：[データベース設計](https://adminmrobo.github.io/data_base_design/) · [人工知能と自然言語データ分析](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- 分野：人工知能（自然言語処理 · 埋め込み · ベクトル検索 · LLM · RAG）

著 · 安相善（www.ahnboat.xyz）· (株)M-Robo 代表

## 言語

このシリーズは韓国語の原本と外国語版6言語で見られます。

- 選び方：画面上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語なら、その言語版へ移動します。翻訳版のアドレスから入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 段階と実験ツール | 対決 |
|---|---|---|---|
| 目次 | `index.html` | 3行のご案内 · 登場人物と物語 · イラスト9点の対応表 · 先取り（文字 vs 意味） · 対決の戦績 · データ | — |
| 1 表に収まらない言葉 | `01_why_not_table.html` | 1-1 SQL実習室 · 1-2 LIKE検索機 · 1-3 SNSタグのルール設計機 · 1-4 自然言語の特徴カード9枚 | LIKE ひとつ vs 同義語辞書 → F ショウジョウバエの勝ち |
| 2 言葉を座標にする | `02_embedding.html` | 2-1 単語を数える vs 意味の座標 · 2-2 埋め込み解剖室＋単語の地図 · 2-3 矢印2本（3つの軸） · 2-4 意味検索機 | コサイン vs 長さのままの内積 → F ショウジョウバエの勝ち |
| 3 ベクトルの倉庫 | `03_vector_store.html` | 3-1 レコード・容量計算機 · 3-2 引き出し索引（IVF） · 3-3 道しるべグラフ（HNSW） · 3-4 メタデータフィルタ · 3-5 どこに保存するか | 全数比較 vs IVF → R アバボットの勝ち |
| 4 探して答えるAI | `04_llm_rag.html` | 4-1 小さな言語モデル・LLM一人で答える · 4-2 RAGシミュレーター · 4-3 かけらのサイズ実験室 · 4-4 ハイブリッド検索 · 4-5 古い文書のチェックリスト | ベクトルだけ vs 意味＋文字の混合 → F ショウジョウバエの勝ち |
| 5 現場の事例 | `05_cases.html` | 5-1 映画おすすめ機 · 5-2 SNS対策室（広告・新しい話題） · 5-3 チャットボットの記憶倉庫 · 5-4 導入判断ヘルパー | 文字の重なり vs 座標 → R アバボットの勝ち |
| 6 LLMは見つけた資料をどう読むか（特別講義） | `06_attention_3d.html` | 6-1 3D倉庫の地図・プロンプトの行 · 6-2 トークンと位置のらせん3D · 6-3 アテンション3D（Q・K・V、Q変換） · 6-4 トランスフォーマー3層の塔（頭3つ、因果マスク） · 6-5 次の言葉を選ぶ | 根拠2つ vs 5つ → F ショウジョウバエの勝ち |
| 7 座標と関係（特別講義） | `07_graph_ontology.html` | 7-1 コサインのスコア分布・基準 · 7-2 知識グラフ3D · 7-3 GraphRAG · 7-4 オントロジーで範囲を決める・ルールチェック · 7-5 質問ごとのツール選び | ベクトルだけ vs GraphRAG → R アバボットの勝ち |
| 最後の章 · 実戦演習場 | `practice/index.html` | ラップフリックス運営室：レビュー検索窓口 · カスタマーセンターRAG窓口 · SNS対策室 · 倉庫管理室（ミッション12個） | — |

## 核心の数字（code/analysis.js で再現）

| 何を | 値 |
|---|---|
| LIKE '%面白%' で「面白いというレビュー」を探す | 17件見つけ、適合率82.4%、再現率11.6%（正解121件） |
| 8通りの意味検索のF1平均：LIKE ひとつ / 同義語辞書 / 座標検索 / 長さのままの内積 | 0.442 / 0.831 / 0.842 / 0.719 |
| 点5,000件、引き出し索引 nprobe 1・4 | 再現率79.8%・99.8%、比較138・406回（全数は5,000回） |
| グラフ索引 ef 10・40 | 再現率97.2%・99.7%、比較111・204回 |
| RAGの正解率（k 3、α 0.5）：かけら 80・150・250字 | 81% · 94% · 94% |
| RAG k 1で正解した質問：ベクトルだけ / 混合（α 0.3） | 10 / 13（質問16件） |
| 24次元のレビュー座標483件、引き出し16個 nprobe 1・4・8（高次元の確認） | 再現率 62.9%・85.0%・92.5% |
| 正解のかけらに留まったアテンション（根拠1・2・5個、教育用） | 85.7% · 55.7% · 49.5% |
| 複数ステップの質問6件：ベクトルだけ（かけら2個）/ GraphRAG（2ステップ） | 5 / 6 |
| 2週目の広告除外のF1：文字の重なり / 座標 | 0.818 / 0.963（基準は最初の週に合わせた） |

## データと数字の表示の原則

- **すべてのデータは架空です。** 映画8本、レビュー483件、SNS投稿139件、架空のOTT「ラップフリックス」の案内文書12件と質問16件を `code/make_data.py` が作ります。レビューごとに「何を良い・悪いと言ったか」のラベルがあり、検索を採点します。
- **教育用埋め込み:** 人が意味を決めた289個の単語、24次元(各次元に「面白さ」「感動」などの名前) — `code/lexicon.py`。実際の埋め込みモデル(384〜1,536次元、名前なし)の原理を目で見えるようにした説明用です。否定語(「ない」「〜ず」)は、すぐ隣の単語の「良し悪し」をひっくり返します。この辞書はこの研究室のデータの言い回しを知ったうえで作ったので、座標検索のスコアは、実際のモデルが初めて見るデータを探すときより甘くなることがあります(説明用の比較)。
- ページ内のすべての実験は `build/vlab.js` でブラウザ上で直接計算し、同じ計算を `code/analysis.js` が `data/results.json` に残します（本文の数字の原本）。
- 4・5章で**LLMが文章を書く部分は、あらかじめ書いておいた答えでまねています**。探すこと・スコアリング・正解判定は実際の計算です。
- 6章の**アテンションは教育用の座標でまねた説明用**です（Q = K = V、Q変換・3つのヘッドの規則・次の言葉の事前確率は人が決めた仮定）。ベクトルDBの検索（モデルの外）とアテンション（モデルの中）は別の場所で起こることを示しています。
- 7章の知識グラフ（点45個・事実37個）とオントロジー（クラス37個）は、ラップフリックスの案内文書から人が抜き出した説明用です（`code/make_graph.py`）。
- 3章の点5,000個は説明用の2次元の点の雲で、グラフ索引はHNSWを2層に減らした説明用の実装です。
- 数字は教育用の例であり、実際のサービス運用や投資の助言ではありません。

## フォルダ

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 作り直す

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## 著作権

キャラクター(博士・助手ハル・ショウジョウバエ研究員・アバボット・インターンのシア・インターンのモア・X1〜X3)の名前・設定・イラストの著作権はAhn Sangsunにあり、無断で使うことはできません。映画・レビュー・SNSの投稿・ラップフリックスの文書は、この研究室が作った架空のデータです。ページ本文とコードのライセンスは著者が定めます。

---

<a id="uz"></a>

# Vektor MB laboratoriyasi — jadvalga sig'maydigan so'zni qanday saqlash (vector_db_lab)

> Film yulduzlarini jadvalga yozish oson, lekin sharh va SNS postlarining «ma'nosi»ni qayerda va qanday saqlab, topish mumkin?

Yordamchi Haru birinchi marta stajyorlarni o'qitishni o'z zimmasiga oldi. Haru hayajonda Sia va Moa stajyorlariga savol berib darsni olib boradi, qiynalganda Tadqiqotchi pashsha va AbaBot tajriba bilan yordam beradi, har bosqichda Doktor xulosa chiqaradi. Tomoshabinlar X1–X3 hayajonlangan Harudan xavotirda kuzatadilar.
Relyatsion DB (jadval, SQL) cheklovlaridan va tabiiy til ma'lumotlarining xususiyatlaridan boshlab: embedding → vektor MB indeksi → LLM va RAG → real holatlar, so'ng ikki maxsus bob (diqqat va transformer 3D; kosinus amaliyoti, bilim grafi va ontologiya) va amaliy mashqqa o'tiladi. Har bobda o'zingiz boshqaradigan 4–5 ta tajriba vositasi bor (dinamik panel; 6 va 7-boblarda 3D ham).

- Sayt: https://adminmrobo.github.io/vector_db_lab/index.uz.html
- Repozitoriy: https://github.com/adminmrobo/vector_db_lab
- Bog'liq kurslar: [Ma'lumotlar bazasini loyihalash](https://adminmrobo.github.io/data_base_design/) · [Sun'iy intellekt va tabiiy til ma'lumotlarini tahlil qilish](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Soha: sun'iy intellekt (tabiiy tilni qayta ishlash · embedding · vektor qidiruvi · LLM · RAG)

Muallif · Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nashrda o'qiladi.

- Tanlash: sahifa tepasidagi menyudagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, o'sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| Bob | Fayllar | Bosqichlar va tajriba vositalari | Bellashuv |
|---|---|---|---|
| Mundarija | `index.html` | 3 qatorli yo'riqnoma · qahramonlar va hikoya · infografika rasmlarining to'qqiz talik moslik jadvali · oldindan ko'rish (matn va ma'no) · bellashuv natijalari · ma'lumotlar | — |
| 1 Jadvalga sig'maydigan so'z | `01_why_not_table.html` | 1-1 SQL mashq xonasi · 1-2 LIKE qidiruvchi · 1-3 SNS teg qoidasi loyihalovchisi · 1-4 tabiiy til xususiyatlari kartasi (9 ta) | Faqat LIKE va lug'at → F Tadqiqotchi pashsha g'olib |
| 2 So'zni koordinataga | `02_embedding.html` | 2-1 so'zlarni sanash va ma'no koordinatasi · 2-2 embedding tahlil xonasi + so'z xaritasi · 2-3 ikki strelka (uch o'lcham) · 2-4 ma'noli qidiruvchi | Kosinus va uzunlikni saqlovchi ichki ko'paytma → F Tadqiqotchi pashsha g'olib |
| 3 Vektor ombori | `03_vector_store.html` | 3-1 yozuv va hajm hisoblagichi · 3-2 javon indeksi (IVF) · 3-3 yo'l topish grafi (HNSW) · 3-4 metama'lumot filtri · 3-5 qayerda saqlash | To'liq taqqoslash va IVF → R AbaBot g'olib |
| 4 Topib javob beradigan AI | `04_llm_rag.html` | 4-1 kichik til modeli · LLM yakka javob beradi · 4-2 RAG simulyatori · 4-3 bo'lak o'lchami tajribasi · 4-4 gibrid qidiruv · 4-5 eski hujjatlar tekshiruvi | Faqat vektor va ma'no+belgini aralashtirish → F Tadqiqotchi pashsha g'olib |
| 5 Real holatlar | `05_cases.html` | 5-1 film tavsiyachi · 5-2 SNS holat xonasi (reklama, yangi hikoya) · 5-3 chatbot xotira ombori · 5-4 joriy etish baholovchisi | Belgi o'xshashligi va koordinata → R AbaBot g'olib |
| 6 LLM topilgan ma'lumotni qanday o'qiydi (maxsus bob) | `06_attention_3d.html` | 6-1 3D ombor xaritasi va so'rov qatorlari · 6-2 token va pozitsiya spiral 3D · 6-3 diqqat 3D (Q·K·V, Q o'zgartirish) · 6-4 transformer 3 qavatli minora (uch bosh, sababiy maska) · 6-5 keyingi so'zni tanlash | 2 manba va 5 manba → F Tadqiqotchi pashsha g'olib |
| 7 Koordinatalar va munosabatlar (maxsus bob) | `07_graph_ontology.html` | 7-1 kosinus ball taqsimoti va chegara · 7-2 bilim grafi 3D · 7-3 GraphRAG · 7-4 ontologiya bilan doira va qoida tekshiruvi · 7-5 savolga qarab vosita tanlash | Faqat vektor va GraphRAG → R AbaBot g'olib |
| Oxirgi bob · Amaliy mashq | `practice/index.html` | Lapflix boshqaruv xonasi: sharh qidiruv oynasi · mijozlar markazi RAG oynasi · SNS holat xonasi · ombor boshqaruv xonasi (12 ta vazifa) | — |

## Asosiy raqamlar (code/analysis.js qayta hisoblaydi)

| Nima | Qiymat |
|---|---|
| LIKE '%qiziq%' bilan «qiziq deb yozilgan sharhlar» topish | 17 ta topildi, aniqlik 82,4%, eslab qolish 11,6% (to'g'ri 121 ta) |
| Sakkiz xil ma'no qidiruvi F1 o'rtachasi: faqat LIKE / lug'at / koordinata / uzunlikni saqlovchi ichki ko'paytma | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 nuqta, tortmalar indeksi nprobe 1·4 | qamrov 79.8%·99.8%, solishtirish 138·406 marta (to'liq 5 000 marta) |
| Graf indeksi ef 10 va 40 | Eslab qolish 97,2% va 99,7%, taqqoslash 111 va 204 |
| RAG to'g'ri javob (k 3, α 0,5): bo'lak 80, 150, 250 belgi | 81% · 94% · 94% |
| RAG k 1 to'g'ri savollar: faqat vektor / aralashtirish (α 0,3) | 10 / 13 (16 ta savol) |
| 24 o'lchovli 483 ta sharh koordinatasi, javon 16 ta, nprobe 1·4·8 (yuqori o'lchov tekshiruvi) | Eslab qolish 62,9%·85,0%·92,5% |
| To'g'ri bo'lakka qaragan diqqat (1, 2, 5 manba, o'quv uchun) | 85.7% · 55.7% · 49.5% |
| Ko'p qadamli 6 savol: faqat vektor (2 bo'lak) / GraphRAG (2 qadam) | 5 / 6 |
| Ikkinchi hafta reklama filtri F1: belgi o'xshashligi / koordinata | 0.818 / 0.963 (chegara birinchi hafta bo‘yicha sozlangan) |

## Ma'lumotlar va raqamlarni ko'rsatish tamoyili

- **Barcha ma'lumotlar virtual.** 8 ta film, 483 ta sharh, 139 ta SNS posti, virtual OTT «Lapflix» ko'rsatmalari 12 ta hujjat va 16 ta savol `code/make_data.py` yordamida yaratilgan. Har bir sharhda «nimani yaxshi/yomon dedi» belgisi bor, qidiruv shu bo'yicha baholanadi.
- **O'quv embeddinglari:** odam tomonidan ma'nosi belgilangan 289 ta so'z, 24 o'lchov (har bir o'lchovda "qiziqarli", "hissiy" kabi nom) — `code/lexicon.py`. Haqiqiy embedding modeli (384–1 536 o'lchov, nomsiz) mohiyatini ko'z bilan ko'rsatish uchun tushuntirish modeli. Inkor so'zlari ("emas", "-may") yonidagi so'zning "yaxshi-yomon" ma'nosini teskari qiladi. Bu lug'at laboratoriya ma'lumotlari uslubini hisobga olib tuzilgan, shuning uchun koordinata bo'yicha qidiruv ballari haqiqiy model yangi ma'lumotlarda qidirgandagidan yuqoriroq bo'lishi mumkin (tushuntirish uchun solishtirish).
- Sahifadagi barcha tajribalar `build/vlab.js` yordamida brauzerda hisoblanadi, xuddi shu hisob `code/analysis.js` tomonidan `data/results.json` ga yoziladi (matndagi raqamlarning asli).
- 4 va 5-boblarda **LLM matn yozadigan qismi oldindan yozilgan javoblar bilan taqlid qilinadi**. Topish, ball va to'g'ri javobni aniqlash esa haqiqiy hisob.
- 6-bobdagi **diqqat o'quv koordinatalari bilan taqlid qilingan tushuntirish**dir (Q = K = V, Q o'zgartirishi, uch bosh qoidasi va keyingi so'zning oldindan ehtimoli odamlar belgilagan taxmin). Vektor MB qidiruvi (model tashqarisida) va diqqat (model ichida) boshqa joyda ro'y berishi ta'kidlanadi.
- 7-bobdagi bilim grafi (45 nuqta, 37 fakt) va ontologiya (37 sinf) Lapflix ko'rsatma hujjatlaridan odamlar tomonidan ajratib olingan tushuntirish uchun (`code/make_graph.py`).
- 3-bobdagi 5 000 nuqta — tushuntirish uchun 2 o'lchovli nuqtalar bulutidir, grafik indeksi esa HNSW ning ikki qavatga soddalashtirilgan tushuntirish amalga oshirilishidir.
- Raqamlar o'quv misoli, haqiqiy xizmat boshqaruvi yoki investitsiya tavsiyasi emas.

## Papka

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Qayta yaratish

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Mualliflik huquqi

Qahramonlar (Doktor, yordamchi Haru, Tadqiqotchi pashsha, AbaBot, stajyor Sia, stajyor Moa, X1–X3) nomi, sozlamasi va rasmlarining mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatilmaydi. Filmlar, sharhlar, SNS postlari va Lapflix hujjatlari shu laboratoriya yaratgan virtual ma'lumotlardir. Sahifa matni va koddagi litsenziyani muallif belgilaydi.

---

<a id="ru"></a>

# Лаборатория векторных БД — как хранить то, что не помещается в таблицу (vector_db_lab)

> Оценки фильмов легко поместить в таблицу, но где и как хранить «смысл» отзывов и постов в соцсетях, чтобы их можно было найти?

Ассистент Хару впервые проводит обучение стажёров. Хару, волнуясь, задаёт вопросы стажёрам Сие и Моа и ведёт занятие; если застревают, помогают Исследователь-дрозофила и АбаБот, а на каждом этапе Доктор подводит итог. X1–X3 в зрительном зале наблюдают и переживают за дрожащую Хару.
Начиная с ограничений реляционных БД (таблицы, SQL) и особенностей естественного языка, пять глав: эмбеддинги → индекс векторной БД → LLM и RAG → примеры из практики; два спецкурса (внимание и трансформер в 3D, косинусное сходство на практике, граф знаний и онтология); и практический полигон. В каждой главе 4–5 интерактивных инструментов (динамические панели, в главах 6 и 7 — 3D).

- Сайт: https://adminmrobo.github.io/vector_db_lab/index.ru.html
- Репозиторий: https://github.com/adminmrobo/vector_db_lab
- Связанные курсы: [Проектирование баз данных](https://adminmrobo.github.io/data_base_design/) · [Искусственный интеллект и анализ естественных данных](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Область: искусственный интеллект (обработка естественного языка · эмбеддинги · векторный поиск · LLM · RAG)

Автор · Ан Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эта серия доступна на корейском оригинале и на 6 переводах.

- Как выбрать: в меню в верхней части страницы или в баннере 🌐 в правом нижнем углу выберите язык. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы переводов имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| Глава | Файлы | Этапы и инструменты | Поединок |
|---|---|---|---|
| Оглавление | `index.html` | Пояснение в 3 строках · персонажи и история · соответствие девяти инфографическим изображениям · предпросмотр (буквы против смысла) · счёт поединков · данные | — |
| 1 То, что не помещается в таблицу | `01_why_not_table.html` | 1-1 Практикум SQL · 1-2 Поиск LIKE · 1-3 Проектирование правил для тегов соцсетей · 1-4 Девять карточек признаков естественного языка | LIKE один против словаря синонимов → Ф Дрозофила побеждает |
| 2 Слова как координаты | `02_embedding.html` | 2-1 Подсчёт слов против координат смысла · 2-2 Разбор эмбеддингов + карта слов · 2-3 Две стрелки (три оси) · 2-4 Семантический поиск | Косинус против скалярного произведения без нормировки → Ф Дрозофила побеждает |
| 3 Векторный склад | `03_vector_store.html` | 3-1 Калькулятор записей и ёмкости · 3-2 Индекс-ящики (IVF) · 3-3 Граф поиска пути (HNSW) · 3-4 Фильтр по метаданным · 3-5 Где хранить | Полный перебор против IVF → Р АбаБот побеждает |
| 4 ИИ, который ищет и отвечает | `04_llm_rag.html` | 4-1 Маленькая языковая модель · LLM отвечает сам · 4-2 Симулятор RAG · 4-3 Лаборатория размера фрагментов · 4-4 Гибридный поиск · 4-5 Чек-лист устаревших документов | Только вектор против смеси смысла и букв → Ф Дрозофила побеждает |
| 5 Примеры из практики | `05_cases.html` | 5-1 Рекомендатель фильмов · 5-2 Пульт соцсетей (реклама, новые истории) · 5-3 Память чат-бота · 5-4 Помощник по решению о внедрении | Совпадение букв против координат → Р АбаБот побеждает |
| 6 Как LLM читает найденные материалы (спецкурс) | `06_attention_3d.html` | 6-1 3D-карта склада и строки промпта · 6-2 3D-спираль токенов и позиций · 6-3 3D-внимание (Q·K·V, преобразование Q) · 6-4 Трёхэтажная башня трансформера (три головы, каузальная маска) · 6-5 Выбор следующего слова | 2 источника против 5 → Ф Дрозофила побеждает |
| 7 Координаты и связи (спецкурс) | `07_graph_ontology.html` | 7-1 Распределение косинусных баллов и порог · 7-2 3D-граф знаний · 7-3 GraphRAG · 7-4 Онтология для границ и проверки правил · 7-5 Выбор инструмента под вопрос | Только вектор против GraphRAG → Р АбаБот побеждает |
| Последняя глава · Практический полигон | `practice/index.html` | Пульт Ляпфликс: поиск отзывов · RAG-окно службы поддержки · пульт соцсетей · кладовая (12 заданий) | — |

## Ключевые цифры (воспроизведение code/analysis.js)

| Что | Значение |
|---|---|
| Найти «интересные» отзывы через LIKE '%интересн%' | Найдено 17, точность 82,4%, полнота 11,6% (правильных 121) |
| Средний F1 по восьми смысловым поискам: один LIKE / словарь синонимов / поиск по координатам / скалярное произведение без нормировки | 0.442 / 0.831 / 0.842 / 0.719 |
| 5 000 точек, индекс ящиков nprobe 1 и 4 | полнота 79,8% и 99,8%, сравнений 138 и 406 (полный перебор — 5 000) |
| Индекс-граф ef 10·40 | Полнота 97,2%·99,7%, сравнений 111·204 |
| Точность RAG (k 3, α 0,5): фрагменты 80·150·250 символов | 81% · 94% · 94% |
| Правильных при k 1: только вектор / смешивание (α 0,3) | 10 из 13 (16 вопросов) |
| 483 координаты отзывов в 24 измерениях, 16 ящиков, nprobe 1·4·8 (проверка многомерности) | Полнота 62,9%·85,0%·92,5% |
| Внимание, задержанное на правильном фрагменте (1·2·5 источников, учебный пример) | 85.7% · 55.7% · 49.5% |
| 6 вопросов с многошаговыми связями: только вектор (2 фрагмента) / GraphRAG (2 шага) | 5 / 6 |
| F1 фильтра рекламы на второй неделе: совпадение букв / координаты | 0.818 / 0.963 (порог подобран по первой неделе) |

## Данные и принципы показа цифр

- **Все данные вымышлены.** 8 фильмов, 483 отзыва, 139 постов в соцсетях, 12 документов поддержки вымышленного онлайн-кинотеатра «Ляпфликс» и 16 вопросов создаёт `code/make_data.py`. У каждого отзыва есть метка «что хвалили или ругали», по которой проверяется поиск.
- **Учебные эмбеддинги:** 289 слов, отобранных людьми, 24 измерения (у каждого есть название, например «развлечение» или «эмоции») — `code/lexicon.py`. Учебная модель, которая делает принцип эмбеддингов наглядным; настоящие модели (384–1 536 измерений) без названий осей. Отрицания («не», «~не») переворачивают «хорошо/плохо» соседнего слова. Словарь составлен под язык данных этой лаборатории, поэтому оценки поиска по координатам на незнакомых данных могут выглядеть мягче, чем у настоящей модели (учебное сравнение).
- Все эксперименты на странице считаются в браузере через `build/vlab.js`, и те же вычисления в `code/analysis.js` записывают результаты в `data/results.json` (источник цифр в тексте).
- В главах 4 и 5 **часть, где LLM пишет текст, имитируется заранее заготовленными ответами**. Поиск, баллы и определение правильности — настоящие вычисления.
- **Внимание в главе 6 — учебная имитация на координатах** (Q = K = V, преобразование Q, правило трёх голов и априорные вероятности следующего слова — допущения, заданные людьми). Поиск в векторной БД (вне модели) и внимание (внутри модели) происходят в разных местах; это подчёркнуто.
- Граф знаний главы 7 (45 узлов, 37 фактов) и онтология (37 классов) вручную извлечены из документов онлайн-кинотеатра «Ляпфликс» для объяснения (`code/make_graph.py`).
- Учебные 5 000 точек в главе 3 — двумерное облако, а граф — упрощённая двухслойная реализация HNSW.
- Цифры — учебные примеры и не являются рекомендацией по эксплуатации или инвестициям.

## Папка

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Пересоздать

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Авторские права

Права на имена и образы персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот, стажёр Сия, стажёр Моа, X1–X3) принадлежат Ан Сансуну, их нельзя использовать без разрешения. Фильмы, отзывы, посты в соцсетях и документы «Ляпфликс» — вымышленные данные этой лаборатории. Лицензию на текст страницы и код определяет автор.

---

<a id="vi"></a>

# Phòng thí nghiệm CSDL vector — cách lưu những gì không chứa được trong bảng (vector_db_lab)

> Điểm đánh giá phim thì đưa vào bảng được, nhưng «ý nghĩa» của đánh giá và bài SNS thì lưu ở đâu, thế nào để có thể tìm được?

Trợ lý Haru lần đầu phụ trách đào tạo thực tập sinh. Haru vừa hồi hộp vừa đặt câu hỏi cho thực tập sinh Sia và Moa để dẫn dắt buổi học; khi bị kẹt, Nhà nghiên cứu Ruồi giấm và AbaBot giúp bằng thí nghiệm, còn Tiến sĩ tổng kết từng bước. X1~X3 ở khán đài dõi theo và lo lắng cho Haru.
Bắt đầu từ giới hạn của CSDL quan hệ (bảng·SQL) và đặc điểm của dữ liệu ngôn ngữ tự nhiên, đi qua embedding → chỉ mục CSDL vector → LLM và RAG → ca thực tế trong năm chương, hai chương đặc biệt (attention·transformer 3D, cosine thực hành·đồ thị tri thức·ontology) và bài thực hành cuối. Mỗi chương có 4~5 công cụ thí nghiệm có thể thao tác trực tiếp (bảng động; chương 6·7 có cả 3D).

- Trang web: https://adminmrobo.github.io/vector_db_lab/index.vi.html
- Kho mã: https://github.com/adminmrobo/vector_db_lab
- Khóa học liên quan: [Thiết kế cơ sở dữ liệu](https://adminmrobo.github.io/data_base_design/) · [Phân tích dữ liệu AI và ngôn ngữ tự nhiên](https://adminmrobo.github.io/ai-nlp-data-analysis/)
- Lĩnh vực: Trí tuệ nhân tạo (xử lý ngôn ngữ tự nhiên · embedding · tìm kiếm vector · LLM · RAG)

Viết bởi Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 chọn ngôn ngữ ở menu đầu trang hoặc trong biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_db_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Bằng chữ (LIKE, từ đầu)

| ④ Quản lý kho | Tệp | Các bước và công cụ thí nghiệm | Đối đầu |
|---|---|---|---|
| Bằng chữ (LIKE, từ đầu) | `index.html` | Ba dòng hướng dẫn · nhân vật và câu chuyện · bảng đối chiếu chín hình minh họa · xem trước (chữ vs ý nghĩa) · thành tích đối đầu · dữ liệu | — |
| 1 Những gì bảng không chứa được | `01_why_not_table.html` | 1-1 Phòng thực hành SQL · 1-2 Máy tìm LIKE · 1-3 Thiết kế quy tắc thẻ SNS · 1-4 Chín thẻ đặc trưng ngôn ngữ tự nhiên | LIKE đơn thuần vs từ điển đồng nghĩa → F Ruồi giấm thắng |
| 2 Biến lời thành tọa độ | `02_embedding.html` | 2-1 Đếm từ vs tọa độ ý nghĩa · 2-2 Phòng mổ embedding + bản đồ từ · 2-3 Hai mũi tên (ba trục) · 2-4 Máy tìm kiếm ngữ nghĩa | Cosine vs tích vô hướng giữ nguyên độ dài → F Ruồi giấm thắng |
| 3 Kho vector | `03_vector_store.html` | 3-1 Máy tính bản ghi·dung lượng · 3-2 Chỉ mục ngăn kéo (IVF) · 3-3 Chỉ mục đường đi đồ thị (HNSW) · 3-4 Bộ lọc metadata · 3-5 Lưu ở đâu | So sánh toàn bộ vs IVF → R AbaBot thắng |
| 4 AI tìm rồi trả lời | `04_llm_rag.html` | 4-1 Mô hình ngôn ngữ nhỏ·LLM trả lời một mình · 4-2 Mô phỏng RAG · 4-3 Phòng thí nghiệm kích thước mảnh · 4-4 Tìm kiếm lai · 4-5 Danh sách kiểm tra tài liệu cũ | Chỉ vector vs trộn ý nghĩa+chữ → F Ruồi giấm thắng |
| 5 Ca thực tế | `05_cases.html` | 5-1 Máy gợi ý phim · 5-2 Phòng theo dõi SNS (quảng cáo·chuyện mới) · 5-3 Kho nhớ của chatbot · 5-4 Trợ lý quyết định áp dụng | Trùng chữ vs tọa độ → R AbaBot thắng |
| 6 LLM đọc tài liệu tìm được như thế nào (chương đặc biệt) | `06_attention_3d.html` | 6-1 Bản đồ kho 3D·dòng prompt · 6-2 Token·xoắn ốc vị trí 3D · 6-3 Attention 3D (Q·K·V, biến đổi Q) · 6-4 Tháp transformer 3 tầng (ba đầu, mặt nạ nhân quả) · 6-5 Chọn từ tiếp theo | 2 căn cứ vs 5 căn cứ → F Ruồi giấm thắng |
| 7 Tọa độ và quan hệ (chương đặc biệt) | `07_graph_ontology.html` | 7-1 Phân bố điểm cosine·ngưỡng · 7-2 Đồ thị tri thức 3D · 7-3 GraphRAG · 7-4 Dùng ontology để định phạm vi·kiểm tra quy tắc · 7-5 Chọn công cụ theo câu hỏi | Chỉ vector vs GraphRAG → R AbaBot thắng |
| Chương cuối · Bài thực hành | `practice/index.html` | Phòng điều hành Lapflix: quầy tìm kiếm đánh giá · quầy RAG trung tâm hỗ trợ · phòng theo dõi SNS · phòng quản lý kho (12 nhiệm vụ) | — |

## Các con số chính (tái hiện bằng code/analysis.js)

| Gì | Giá trị |
|---|---|
| Tìm «đánh giá nói là hay» bằng LIKE '%hay%' | Tìm được 17, độ chính xác 82,4%, recall 11,6% (121 đúng) |
| F1 trung bình tìm kiếm theo tám kiểu ý nghĩa: LIKE đơn thuần / từ điển đồng nghĩa / tìm kiếm tọa độ / tích vô hướng giữ độ dài | 0.442 / 0.831 / 0.842 / 0.719 |
| 5.000 điểm, chỉ mục ngăn kéo nprobe 1·4 | Recall 79,8%·99,8%, so sánh 138·406 lần (toàn bộ 5.000 lần) |
| Chỉ mục đồ thị ef 10·40 | Recall 97,2%·99,7%, so sánh 111·204 lần |
| Tỷ lệ đúng RAG (k 3, α 0,5): mảnh 80·150·250 ký tự | 81% · 94% · 94% |
| RAG k 1 câu đúng: chỉ vector / trộn (α 0,3) | 10 / 13 (16 câu hỏi) |
| 483 tọa độ đánh giá 24 chiều, ngăn kéo 16 cái nprobe 1·4·8 (kiểm tra chiều cao) | Recall 62,9%·85,0%·92,5% |
| Attention dừng ở mảnh đúng (1·2·5 căn cứ, giáo dục) | 85.7% · 55.7% · 49.5% |
| 6 câu hỏi nhiều bước: chỉ vector (2 mảnh) / GraphRAG (2 bước) | 5 / 6 |
| F1 lọc quảng cáo tuần hai: trùng chữ / tọa độ | 0.818 / 0.963 (ngưỡng chỉnh theo tuần đầu) |

## Nguyên tắc về dữ liệu và cách ghi số

- **Toàn bộ dữ liệu là giả.** 8 bộ phim, 483 đánh giá, 139 bài SNS, 12 tài liệu hướng dẫn của OTT ảo «Lapflix» và 16 câu hỏi được tạo bởi `code/make_data.py`. Mỗi đánh giá có nhãn «nó khen hay chê cái gì», dùng để chấm điểm tìm kiếm.
- **Embedding giáo dục:** 289 từ có ý nghĩa do con người xác định, 24 chiều (mỗi chiều có tên như «vui», «xúc động») — `code/lexicon.py`. Đây là phần giải thích được làm để thấy nguyên lý của embedding mô hình thực tế (384~1.536 chiều, không có tên). Từ phủ định («không», «chẳng») lật ngược «hay dở» của từ đứng ngay bên cạnh. Từ điển này được xây dựng dựa trên văn phong dữ liệu của phòng thí nghiệm, nên điểm tìm kiếm tọa độ có thể cao hơn khi mô hình thực tế tìm dữ liệu chưa từng gặp (so sánh mang tính giải thích).
- Mọi thí nghiệm trong trang được tính trực tiếp trên trình duyệt bằng `build/vlab.js`, và cùng phép tính đó được `code/analysis.js` lưu vào `data/results.json` (bản gốc của các con số trong bài).
- Ở chương 4·5, **phần LLM viết câu chữ được bắt chước bằng câu trả lời soạn sẵn**. Việc tìm kiếm·chấm điểm·phán đoán đúng sai là tính toán thực.
- Ở chương 6, **attention là phần giải thích bắt chước bằng tọa độ giáo dục** (Q = K = V, biến đổi Q, quy tắc ba đầu và xác suất từ tiếp theo là giả định do con người đặt). Chương này nhấn mạnh rằng tìm kiếm vector DB (bên ngoài mô hình) và attention (bên trong mô hình) diễn ra ở những nơi khác nhau.
- Đồ thị tri thức (45 điểm·37 sự thật) và ontology (37 lớp) ở chương 7 được con người trích xuất từ tài liệu của Lapflix để giải thích (`code/make_graph.py`).
- Các 5.000 điểm ở chương 3 là đám mây điểm 2 chiều để giải thích, còn chỉ mục đồ thị là bản triển khai HNSW rút gọn còn hai tầng để giải thích.
- Các con số là ví dụ giáo dục, không phải khuyến nghị vận hành hay đầu tư cho dịch vụ thực tế.

## Thư mục

```
index.html, 01~07 *.html     해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
practice/index.html          실전 연습장 (랩플릭스 운영실 시뮬레이터, 미션 12개)
data/corpus.json             가상 데이터 (리뷰·SNS·안내 문서·질문)
data/lexicon.json            교육용 24차원 임베딩 사전
data/graph.json              7장 지식 그래프·온톨로지·여러 걸음 질문
data/results.json            code/analysis.js 결과 (모든 본문 숫자의 원본)
code/                        make_data.py · lexicon.py · make_graph.py · analysis.js (재현)
build/                       페이지 생성 스크립트 (python3 build/build_all.py로 전체 다시 만들기, node 필요)
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json · check_report.md
docs/                        표지 지시문(16비트 RPG 픽셀아트, Genspark용) · 이미지 제작 명세서 · 페르소나 검수 보고서 · 강의자 가이드
img/                         표지 그림 자리 (cover_00~08.webp를 넣고 다시 빌드하면 대체 표지 대신 보임)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Tạo lại

```bash
python3 build/build_all.py        # 데이터 → 숫자 → 페이지 9개 → 지식 색인·꾸러미 → 표지 문서 → 강의자 가이드
python3 build/check_browser.py index.html,01_why_not_table.html   # 콘솔 오류·가로 넘침 점검 (playwright)
python3 build/check_missions.py   # 실전 연습장 미션 12개 판정 점검
```

## Bản quyền

Bản quyền tên và thiết lập·hình vẽ của nhân vật (Tiến sĩ·Trợ lý Haru·Nhà nghiên cứu Ruồi giấm·AbaBot·Thực tập sinh Sia·Thực tập sinh Moa·X1~X3) thuộc về Ahn Sangsun và không được dùng khi chưa có sự cho phép. Phim·đánh giá·bài SNS·tài liệu Lapflix là dữ liệu giả do phòng thí nghiệm này tạo ra. Giấy phép của nội dung trang và mã nguồn do tác giả quyết định.

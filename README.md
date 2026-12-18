# History Harness

History Harness는 역사가가 사료를 읽고 발췌하고 인용을 검토하는 절차를 작업 규칙과 검사 코드로 옮긴 연구 환경이다. 이 저장소는 서윤아의 논문 「역사학자는 역사 속으로 사라질까? — AI 전환 시대 지식 노동의 재편 —」에서 다룬 하네스의 **공개판**이다. 작업 규칙, 검사기, 양식과 예시 카드를 수록했으며 사료 파일과 미발표 원고는 포함하지 않았다.

논문 3.1 〈그림 2〉는 하네스의 네 층(자료층, 규칙층, 증거·기록층, 검사층)을, 3.2 〈그림 3〉은 연구자와 AI, 파일·스크립트 사이의 작업 흐름과 역할 분담을 보여 준다.

*History Harness accompanies Yuna Seo’s article “Will Historians Become History? The Reorganization of Knowledge Work in the Age of AI Transformation” (in Korean). This public release includes rules, a citation checker, templates, and two example cards. It excludes the source files and unpublished manuscripts. The researcher defined the procedures and checks, directed Anthropic’s Claude Fable 5.0 to write the checker (`tools/verify.py`), and reviewed the code.*

## 이 저장소가 보여 주는 것

| 역사학자의 연구 작업 | 하네스의 구현 방식 | 이 저장소의 파일 |
|---|---|---|
| 연구 질문을 설정하고 해석에 책임을 진다. | 연구자가 질문 설정, 해석, 집필, 최종 검토를 담당한다. | `RULES.md` §1 |
| 자료 목록을 작성하고 판본을 검토한다. | 등록부에 자료별 항목을 작성하고, 판본 및 원전, 영인본, 점교본, 번역본의 관계를 기록한다. | `RULES.md` §3-1·§7, `templates/registry_schema.md`, `templates/registry_sample.csv` |
| 연구 질문에 따라 통독과 표적 검토를 구분한다. | 논증의 단서가 흩어져 있으면 사료 전체를, 특정 사실을 확인할 때는 해당 대목이 속한 단위 전체를 발췌 전에 읽는다. | `RULES.md` §3-1 |
| 연구에 필요한 대목을 발췌한다. | 카드에 원문을 변경하지 않고 옮기며, 서지 정보와 면수, 해당 대목이 뒷받침하는 주장을 기록한다. | `templates/card_template.md`, `_workspace/example/passages/` |
| 인용문을 카드와 대조하고 원자료를 확인한다. | 검사기는 카드 키가 붙은 인용문을 카드 원문과 문자 단위로 대조한다. 카드 원문이 해당 판본의 해당 면과 일치하는지는 연구자가 확인한다. | `tools/verify.py`, `RULES.md` §5, `templates/whitelist_template.md` |
| 미확정 사항을 표시하고 판단 과정을 연구 노트에 남긴다. | GAP 표시, 미해결·기각 상태, 처리 이력, 사용 도구와 판본, 확인된 손실, 저자의 결정과 근거를 기록한다. | `GAP.md`, `templates/provenance_template.md`, 예시 카드 P-012의 미확정 사항 |

논문 4.1이 제안한 네 원칙은 다음 자리에 구현되어 있다.

| 원칙 | 이 저장소의 자리 |
|---|---|
| (1) 원문과 판본, 물질적 형태의 추적 가능성 | 카드의 위치·등록부 ID 칸, 등록부의 판본·관계 칸(`templates/registry_schema.md`) |
| (2) 불확실성과 결락의 보존 | `GAP.md`의 표기와 상태 세 가지, 카드의 미확정 사항 |
| (3) 처리 과정의 명시 | 처리 이력 양식, 카드의 상태 표시와 작성 주체 표시 |
| (4) 연구자의 질문과 해석 책임 | `RULES.md` §1, 카드의 저자 결정 칸 |

## 어디서부터 읽나

- 역사가라면 `RULES.md`부터. 역할 → 절대 원칙 → 자료 검토(수집·변환) → 집필 → 검증 → 기록 → 자료층 순서다.
- 공학자라면 `tools/verify.py`부터. 머리 주석에 무엇이 FAIL이고 무엇이 경고(GC)인지 적혀 있다. 그 조건이 왜 있는지는 `RULES.md` §2·§5에 있다.
- 양식(`templates/`)은 검사기가 읽는 파일의 꼴이다. 카드, 두 화이트리스트, 등록부, 처리 이력.
- `_workspace/example/`에는 발췌 카드 두 장과 화이트리스트 두 개가 있다. 같은 폴더에 초고(`.md`)를 두면 검사기가 카드 키가 붙은 인용문을 대조한다.

## 써 보기

```
python tools/verify.py                      # _workspace/ 아래 논문 폴더 전부
python tools/verify.py _workspace/example   # 하나만
```

표준 라이브러리만 쓴다. 파이썬 3.12 이상. FAIL이 있으면 종료 코드 1. 예시 폴더에 초고 파일(예: `draft.md`)을 만들어 카드의 원문을 `"…"(P-066)` 꼴로 인용해 보면 통과하고, 글자 하나(예: 牛駝 → 牛)를 바꾸거나 카드의 등록부 ID를 없는 값으로 바꾸면 FAIL이 나는 것을 볼 수 있다. 원문 인용 바로 뒤에 카드 키 `(P-###)`를 붙여야 인용문 대조가 작동한다(`RULES.md` §4).

자기 연구에 쓰려면 `_workspace/{논문}/`을 만들고 양식대로 `01_sources_whitelist.md`, `02_biblio_whitelist.md`, `passages/` 카드를 채운다. 자료의 구성 단위(권·편·면), 카드의 코딩 항목, 검사 조건은 사료의 성격에 따라 달라져야 한다. 이 저장소의 설정은 원대(元代) 한문 사료, 특히 일기와 행정 기록을 다룬 한 연구자의 것이다.

## 예시 카드에 관하여

- [P-012 · 『雲山日記』 五房](_workspace/example/passages/P-012_yunshan_wufang.md): 논문 2.2에서 다룬 장소 비정 사례다. 항주의 지명일 가능성을 확인했지만 외부 식별자는 미확정으로 남겼다. 4.1 〈표 1〉은 이 카드에서 작성 주체와 미확정 사항을 어떻게 구분했는지 보여 준다.
- [P-066 · 『永樂大典』 「站赤」](_workspace/example/passages/P-066_yongle_zhanchi.md): 논문 3.2의 인용문 대조 사례다. 원문의 ‘牛駝’를 ‘牛’로 바꾸면 검사기가 불일치를 표시한다.

카드의 각 항목에는 작성 주체와 확인 상태를 표시했다. `[저자]`는 연구자가 직접 쓰거나 판단한 내용, `[AI]`는 AI가 쓴 내용, `[AI 정리]`는 연구자의 말을 AI가 문장으로 정리한 내용, `[확인 필요]`는 연구자가 아직 확인하지 않은 내용이다.

## 만든 방식

- 연구 절차와 규칙, 검사 조건은 연구자가 정했다.
- **검사기 코드**: 연구자의 지시에 따라 Anthropic의 **Claude Fable 5.0**이 [`tools/verify.py`](tools/verify.py)를 작성했고, 연구자가 코드를 검토했다.
- **예시 카드 작성**: P-012는 2026년 11월 **Claude Fable 5.1**을 활용해 작성했다(논문 4.1 〈표 1〉 주).
- **보조 번역**: P-012에 언급된 “오방(五房)”은 2026년 3월 20일 **Claude Opus 4.6**이 출력한 번역이다(논문 2.2 및 3.2).

## 인용

> 서윤아(2026), 「역사학자는 역사 속으로 사라질까? — AI 전환 시대 지식 노동의 재편 —」, 『인공지능인문학연구』 제24권 투고 수정본.

## 라이선스

- 문서(규칙, GAP 규약, 양식, 예시 카드와 화이트리스트): CC BY 4.0. `LICENSE-DOCS` 참조.
- 검사기(`tools/verify.py`): MIT. `LICENSE` 참조.

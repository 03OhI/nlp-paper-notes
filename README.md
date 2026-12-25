# 대학원 준비 논문 스터디

딥러닝 / NLP 핵심 논문을 직접 읽고 정리하는 저장소입니다.
각 논문마다 폴더를 만들어 읽은 내용, 손으로 쓴 기록, 직접 구현한 코드를 함께 둡니다.

---

## 진행 현황

논문 전체를 한눈에 보는 표입니다. 한 줄이 논문 하나이고, 칸이 단계입니다. 끝낸 단계는 해당 파일로 가는 링크로 바꿉니다.

| # | 논문 | 키워드 | 분야 | 읽기 | 손글씨 | 설계 | 연습 | 재구현 | 한 줄로 |
|---|------|--------|------|------|--------|------|------|--------|---------|
| 1 | Attention Is All You Need | Transformer | Architecture | [진행 중](./attention-is-all-you-need/) | - | - | - | - | |
| 2 | Deep Residual Learning for Image Recognition | Residual connection | ML Technique | - | - | - | - | - | |
| 3 | Layer Normalization | LayerNorm | ML Technique | - | - | - | - | - | |
| 4 | Batch Normalization: Accelerating Deep Network Training... | Batch norm | ML Technique | - | - | - | - | - | |
| 5 | Dropout: A Simple Way to Prevent Neural Networks from Overfitting | Dropout | ML Technique | - | - | - | - | - | |
| 6 | Adam: A Method for Stochastic Optimization | Adam | Optimization | - | - | - | - | - | |
| 7 | Decoupled Weight Decay Regularization | AdamW | Optimization | - | - | - | - | - | |
| 8 | Improving Language Understanding by Generative Pre-Training | GPT-1 | Language Model | - | - | - | - | - | |
| 9 | BERT: Pre-training of Deep Bidirectional Transformers... | BERT | Language Model | - | - | - | - | - | |

> 칸 표기: `-` 예정 / `진행 중` / 끝나면 링크 (`[노트](./폴더/)`, `[사진 3장](./폴더/handwritten/)`, `[지도](./폴더/DESIGN.md)`, `[기록](./폴더/LOG.md)`, `[코드](./폴더/reimplement/)`)
> "한 줄로"에는 재구현까지 끝낸 뒤 그 논문을 내 말로 한 문장 적습니다.

논문을 가로질러 보는 표는 두 가지입니다.

- 이 표: 논문마다 어디까지 했는지
- [concepts.md](./concepts.md): 구현하며 익힌 PyTorch 구조 개념이 어느 논문에서 나왔고 어디서 다시 썼는지

### 논문을 추가할 때

1. 논문 폴더를 만든다 (영어 소문자와 하이픈).
2. 양식 세 개를 복사한다: `paper-note-template.md` → `README.md`, `design-template.md` → `DESIGN.md`, `log-template.md` → `LOG.md`
3. 위 표에 한 줄을 추가한다. 번호는 읽는 순서가 아니라 추가한 순서다.
4. 표가 20줄을 넘으면 분야별로 표를 나눈다 (Architecture, ML Technique, Optimization, Language Model ...). 폴더는 옮기지 않는다.

---

## 이렇게 공부합니다

논문을 읽고 정리하는 데서 끝내지 않고, 직접 PyTorch 코드로 옮겨 봅니다. 한 논문은 아래 순서로 진행합니다.

```mermaid
flowchart LR
    A["1. 읽기<br/>번역본"] --> B["2. 손으로 쓰기<br/>handwritten/"]
    B --> C["3. 구현 지도<br/>DESIGN.md"]
    C --> D["4. 부품 짜기<br/>practice/, LOG.md"]
    D -- "부품마다 반복" --> D
    D --> E["5. 재구현<br/>reimplement/"]
    E --> F["6. 내 말로<br/>다시 설명"]
```

### 1. 번역본으로 읽기

영어 논문을 요약 없이 한국어로 옮긴 휴대폰용 PDF로 읽습니다. 번역은 AI(Claude)에게 맡기고, 본문 뒤에 세 가지 부록을 붙입니다.

- **시각화 부록**: 논문의 표와 수식을 그림으로 다시 그린 것. 그림마다 "쉽게 말하면" 상자가 붙습니다.
- **용어 해설**: 본문에서 영문을 병기한 용어의 한 줄 정의와 쉬운 설명
- **과제**: 확인 문제, 직접 해 보기, 생각해 볼 문제. 풀이는 없습니다.

읽은 내용은 논문 폴더의 `README.md`에 제 말로 간략히 정리합니다.

![번역본 시각화 부록의 예](./assets/reading-preview.png)

*번역본 부록의 그림 예시. 왼쪽 둘은 Batch Normalization, 오른쪽 둘은 Attention Is All You Need. 논문에 없는 그림이고, 이해를 돕기 위해 다시 그린 것입니다.*

### 2. 손으로 쓰기

핵심 수식을 종이나 굿노트에 직접 유도하고, 텐서 모양을 그림으로 그리고, 작은 숫자로 손계산합니다. 사진을 `handwritten/`에 올립니다. 손계산한 숫자는 나중에 코드가 맞는지 확인할 때 씁니다.

### 3. 구현 지도 그리기

코드를 쓰기 전에 `DESIGN.md`를 채웁니다. 논문을 어떤 부품으로 나눌지, 부품마다 무엇이 들어오고 나가는지, 무엇이 학습되는 값인지, 맞게 짰는지 어떻게 확인할지를 직접 정합니다.

### 4. 부품 하나씩 짜기

설계와 코드는 제가 합니다. AI는 힌트만 줍니다. 부품 하나는 이렇게 진행합니다.

```mermaid
flowchart LR
    W["설계를 말로 설명하고<br/>직접 짜기"] --> Q{"막혔나?"}
    Q -- "예" --> P["막힌 곳을<br/>말로 적기"]
    P --> H["힌트를<br/>한 단계씩"]
    H --> X["응용 연습 3번<br/>LOG.md에 기록"]
    X --> V["직접 확인하고<br/>다음 부품으로"]
    Q -- "아니오" --> V
```

- 완성 코드나 클래스 뼈대를 받지 않습니다. 구조를 정하는 것이 배우는 내용이기 때문입니다.
- 감이 안 잡히면 힌트를 받기 전에 "어디까지는 알겠고 어디서부터 모르겠는지"를 먼저 말로 적습니다.
- 힌트는 약한 것부터 한 단계씩 받습니다.

| 단계 | 힌트 | 예 |
|------|------|----|
| 1 | 위치 | 다시 볼 논문의 절과 식 |
| 2 | 질문 | "이 값은 학습으로 바뀌어야 하나요?" |
| 3 | 개념 이름 | 찾아볼 PyTorch 개념의 이름만 |
| 4 | 다른 문제의 예시 | 같은 패턴을 쓰는 다른 작은 예 |
| 5 | 말로 된 순서 | 코드가 아닌 문장 두세 줄 |

- 그래도 안 풀려 답을 받은 부분은, 값을 바꿔 가며 돌려 볼 수 있는 활용 코드와 시각화 그림을 함께 받아 이해하고 넘어갑니다.
- 막혔던 부분은 한 번 풀렸다고 넘어가지 않습니다. 조건을 바꿔 세 번 이상 다시 풀고 `LOG.md`에 남깁니다. 숫자와 모양만 바꾼 문제에서 시작해 축이나 구조를 바꾼 문제, 다른 층에 같은 개념을 쓰는 문제로 넓혀 갑니다.
- 부품을 끝내면 더 좋은 구조가 있는지 한두 가지만 듣고, 반영할지는 제가 정합니다.
- 새로 익힌 PyTorch 구조 개념은 [concepts.md](./concepts.md)에 한 줄씩 모읍니다.

### 5. 재구현

부품을 모두 익힌 뒤, 연습 코드를 보지 않고 `reimplement/`에 빈 파일부터 다시 씁니다. 논문의 실험 중 제 컴퓨터에서 돌릴 수 있는 것을 골라 다시 만들고, 결과를 논문의 그림이나 표와 나란히 놓고 비교합니다. 논문이 밝히지 않은 값은 직접 정하고 적어 둡니다.

### 6. 내 말로 다시 설명하기

마지막으로 노트의 "내 언어로 다시 설명하기"를 다시 씁니다. 구현하기 전에 쓴 것과 달라진 점이 그 논문에서 배운 것입니다.

---

## 추천 읽는 순서

Transformer를 먼저 큰 그림으로 읽고, 그 안에서 쓰이는 "부품"들을 이어서 읽은 뒤,
Transformer 위에 세워진 언어 모델로 넘어가는 흐름입니다. (순서는 유연하게 조정해도 됩니다.)

1. **Attention Is All You Need** — 전체 큰 그림 잡기 (시작점)
2. **Deep Residual Learning** — residual connection
3. **Layer Normalization** — Transformer가 쓰는 정규화
4. **Batch Normalization** — LayerNorm과 비교하며 이해
5. **Dropout** — 정규화 기법
6. **Adam** — 최적화
7. **Decoupled Weight Decay (AdamW)** — Adam의 개선판
8. **GPT-1** — Transformer 디코더 기반 언어 모델
9. **BERT** — Transformer 인코더 기반 언어 모델

> Attention을 읽다가 이해 안 되는 부품(residual, layernorm, dropout, Adam)이 나오면
> 해당 논문으로 잠깐 빠졌다가 다시 돌아오는 방식이 효율적입니다.

---

## 폴더 구조

```
paper-study/
├── README.md                  # 이 파일 (전체 목록 + 진행 현황)
├── paper-note-template.md     # 논문 노트 양식
├── design-template.md         # 구현 지도 양식
├── log-template.md            # 연습 기록 양식
├── concepts.md                # 논문을 가로질러 보는 PyTorch 개념 색인
├── assets/                    # 이 README에 쓰는 그림
└── <논문-이름>/
    ├── README.md              # 논문 정리 노트 (간략 정리, 손글씨 기록, 구현 기록)
    ├── figures/               # 직접 그린 구조도, 캡처 이미지
    ├── handwritten/           # 종이·굿노트에 손으로 쓴 기록 (사진, 내보낸 이미지)
    ├── DESIGN.md              # 내가 그린 구현 지도 (부품, 입력과 출력 모양, 연결)
    ├── LOG.md                 # 막힌 곳, 받은 힌트, 응용 연습 기록
    ├── practice/              # 부품 연습과 응용 문제 풀이
    └── reimplement/           # 마지막 재구현
```

### 파일 이름 규칙

- 논문 폴더: 영어 소문자와 하이픈. 예: `batch-normalization`, `attention-is-all-you-need`
- 손글씨: `handwritten/<날짜>_<내용>.jpg`. 예: `2026-12-25_식1-유도.jpg`. 사진은 긴 변 2000px 이하로 줄여서 올린다.
- 부품 연습: `practice/<번호>_<부품>.py`. 번호는 `DESIGN.md`의 부품 순서. 예: `01_bn_forward.py`
- 응용 연습: 같은 번호에 `_ex1`, `_ex2`를 붙인다. 예: `01_bn_forward_ex2.py`. `LOG.md` 표의 파일 칸에 이 이름을 적는다.
- 재구현: `reimplement/` 안의 파일 구성은 `DESIGN.md`에 적은 대로 직접 정한다. 결과 그림은 `figures/`에 둔다.
- 데이터와 학습된 가중치는 올리지 않는다 (`data/`는 `.gitignore`에 있다).
- 커밋은 부품 하나, 연습 하나 단위로. 예: `bn: forward 부품 연습`, `bn: forward 응용 2`, `bn: 노트 3장 정리`

## 참고 자료

- The Illustrated Transformer (Jay Alammar) — 그림으로 직관 잡기
- The Annotated Transformer (Harvard NLP) — 코드로 구현한 논문
- Let's build GPT / nanoGPT (Andrej Karpathy) — 직접 만들어보기

## 라이선스

03OhI가 저작권을 보유한 기여분에는 [GNU Affero General Public License v3.0](LICENSE) (`AGPL-3.0-only`)가 적용됩니다. 인용한 논문과 외부 그림·코드에는 원저작자의 이용 조건이 적용됩니다.

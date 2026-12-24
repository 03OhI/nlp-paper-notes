# 대학원 준비 논문 스터디

딥러닝 / NLP 핵심 논문을 직접 읽고 정리하는 저장소입니다.
각 논문마다 폴더를 만들고, `paper-note-template.md` 양식에 맞춰 노트를 작성합니다.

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

## 공부하는 방법

읽고 정리하는 데서 끝내지 않고, 논문을 직접 PyTorch 코드로 옮깁니다.

- 설계와 코드는 내가 한다. 클래스를 어떻게 나눌지, `__init__`과 `forward`에 무엇을 둘지도 내가 정한다.
- 감이 안 잡히면 "어디까지는 알겠고 어디서부터 모르겠는지"를 먼저 말로 적는다.
- 막힌 부분은 비슷한 문제로 여러 번 바꿔 풀고 `LOG.md`에 남긴다.
- 다 익힌 뒤에는 연습 코드를 보지 않고 빈 파일에서 논문을 다시 구현한다.

한 논문의 진행 순서:

1. 읽고 간략 정리, 손으로 수식과 텐서 모양 써 보기 (`README.md`, `handwritten/`)
2. 구현 지도 그리기: 논문을 어떤 부품으로 나눌지 적기 (`DESIGN.md`)
3. 부품 하나씩 설계하고 짜기. 맞는지 확인할 방법도 직접 정하기 (`practice/`)
4. 막힌 곳은 응용 연습을 하고 기록하기 (`LOG.md`)
5. 재구현: 빈 파일부터 다시 쓰고 논문의 실험과 비교 (`reimplement/`)

---

## 폴더 구조

```
paper-study/
├── README.md                  # 이 파일 (전체 목록 + 진행 현황)
├── paper-note-template.md     # 논문 노트 양식
├── design-template.md         # 구현 지도 양식
├── log-template.md            # 연습 기록 양식
├── concepts.md                # 논문을 가로질러 보는 PyTorch 개념 색인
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

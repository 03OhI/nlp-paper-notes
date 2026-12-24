# 대학원 준비 논문 스터디

딥러닝 / NLP 핵심 논문을 직접 읽고 정리하는 저장소입니다.
각 논문마다 폴더를 만들고, `paper-note-template.md` 양식에 맞춰 노트를 작성합니다.

---

## 진행 현황

| # | 논문 | 키워드 | 분야 | 상태 | 노트 |
|---|------|--------|------|------|------|
| 1 | Attention Is All You Need | Transformer | Architecture | 진행 중 | [노트](./attention-is-all-you-need/) |
| 2 | Deep Residual Learning for Image Recognition | Residual connection | ML Technique | 예정 | - |
| 3 | Layer Normalization | LayerNorm | ML Technique | 예정 | - |
| 4 | Batch Normalization: Accelerating Deep Network Training... | Batch norm | ML Technique | 예정 | - |
| 5 | Dropout: A Simple Way to Prevent Neural Networks from Overfitting | Dropout | ML Technique | 예정 | - |
| 6 | Adam: A Method for Stochastic Optimization | Adam | Optimization | 예정 | - |
| 7 | Decoupled Weight Decay Regularization | AdamW | Optimization | 예정 | - |
| 8 | Improving Language Understanding by Generative Pre-Training | GPT-1 | Language Model | 예정 | - |
| 9 | BERT: Pre-training of Deep Bidirectional Transformers... | BERT | Language Model | 예정 | - |

> 상태 표기: `예정` / `진행 중` / `완료`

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
└── <논문-이름>/
    ├── README.md              # 논문 정리 노트 (템플릿 복사해서 작성)
    ├── figures/               # 직접 그린 구조도, 캡처 이미지
    └── handwritten/           # 종이·굿노트에 손으로 쓴 기록 (사진, 내보낸 이미지)
```

구현 코드는 [paper-implementations](https://github.com/03OhI/paper-implementations) 저장소에 따로 둡니다.
노트에는 읽은 내용을 간략히 정리하고, 손으로 쓴 기록과 구현 기록 링크를 붙입니다.

## 참고 자료

- The Illustrated Transformer (Jay Alammar) — 그림으로 직관 잡기
- The Annotated Transformer (Harvard NLP) — 코드로 구현한 논문
- Let's build GPT / nanoGPT (Andrej Karpathy) — 직접 만들어보기

## 라이선스

03OhI가 저작권을 보유한 기여분에는 [GNU Affero General Public License v3.0](LICENSE) (`AGPL-3.0-only`)가 적용됩니다. 인용한 논문과 외부 그림·코드에는 원저작자의 이용 조건이 적용됩니다.

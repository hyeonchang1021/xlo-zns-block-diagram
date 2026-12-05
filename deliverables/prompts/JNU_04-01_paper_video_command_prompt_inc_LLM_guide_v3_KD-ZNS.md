# LLM command prompt for Paper Video Generation — KD-ZNS 맞춤판
- Title : LLM command prompt for Paper Video Generation (KD-ZNS 맞춤판)
- Author : Lucas.Cheolmin Han
- Collaborator : WJ.ZEN
- Student : 이현창 (Hyeonchang Lee)
- Date Create : 20261203
- Date Fixed : 20261205
- 질문 ID : 20261205claudeKDZNSQ01 (이 파일 생성) → 영상 생성 요청 시 다음 번호 사용
- Status : Continue
---


# 논문 소개 영상 생성 LLM Command Prompt (표준 플랫폼 완성판) — KD-ZNS
## 학부 연구 홍보용 – 연속 Q&A 목적 반영

## 목적
KD-ZNS 논문·발표자료(02-01 맞춤판)·기술 카탈로그(03-01 맞춤판)를 입력으로, **표준 플랫폼에 바로 업로드 가능한** 홍보 영상 2종을 기획·생성한다.
- 15초 임팩트 숏폼 (9:16, 릴스·숏츠·틱톡)
- 75초 나레이션 설명 영상 (16:9, 유튜브·웹페이지·전시 사이트)

핵심 메시지:
**"테넌트 하나를 지우는 데 남의 데이터 8배를 옮기던 일을, 배치 규칙 하나로 0으로 만들었다."** — 학생이 암호화 ZNS 쓰기 경로를 시스템적으로 나누어 배치 계층을 개입 지점으로 정의했고, 효과가 없는 곳(꼬리 지연, 키 재적재)도 정직하게 측정했으며, 지금은 보드 검증으로 가는 성장 과정에 있다는 점.

## 입력 정보 확인 결과 (필수 확인 항목 — KD-ZNS 기준)
| # | 항목 | 상태 | 값 |
|---|---|---|---|
| 1 | 핵심 수치 | ✅ 충분 | 키 도메인 경계 112배↓ / 순수 구역 98.6% / 퇴역 시 재배치 8.16 → 0 B/B, 7.50 → 0.09 s / 1클록·480,000 결정 |
| 2 | 시스템 다이어그램 요소 | ✅ 확정 | Tenants → Dispatch → **Placement (KD-ZNS)** → AES-XTS engine → ZNS SSD, 아래 Reclaim (원고 그림 1) |
| 3 | 차별점 한 문장 | ✅ 확정 | "기존 ZNS 스케줄러는 *언제* 보낼지를 정하고, KD-ZNS는 *어떤 키 도메인이 한 구역에 함께 사는지*를 정한다." |
| 4 | 학생 주도성·성장 관점 | ✅ 확정 | 문제 정의·개입 지점은 원고에 명확. 성장 포인트 제안: ① Zynq 보드에서 PL AES-XTS 키 컨텍스트 적재 시간 실측 ② 트레이스 기반 테넌트 입퇴장 워크로드 — 학생 확정(20261205) |
| 5 | 영상 목적 | ✅ 둘 다 | 15초 숏폼 + 75초 설명 영상 |

### LLM이 영상 생성 전에 학생에게 물어볼 것
- ~~성장 경로 학습 포인트~~ → 확정: ①·②
- "나레이션은 본인 목소리로 녹음하시겠습니까, TTS를 쓰시겠습니까? (주도성을 보여주려면 본인 목소리 권장)"
- "클로징에 학번(230681)·교과목명(기초마이크로프로세서)·지도교수(한철민)를 넣을까요?"
- ~~LLM 협업 언급~~ → 확정: 장면 7에 한 문장("문헌 정리에 LLM을 활용했습니다") 포함 (교내 홍보물 기준)

입력 정보가 확정되면 아래 장면별 스크립트와 Visual Prompt를 최종본으로 고정한다.

## 입력
- KD-ZNS 논문 (원고 `XLO-ZNS_이현창.pdf`(옛 이름 XLO-ZNS 시절 파일) 또는 IEEE 변환본)
- 발표자료 핵심: 슬라이드 3(시스템 블록도), 4(섞임 vs 순수), 7(퇴역 결과), 8(1클록 RTL)
- 기술 카드 비주얼: 고정 8색 키 도메인 팔레트, "구역 = 세로 막대, 데이터 = 색 블록"
- 학생 정보: 이현창 / 학번 230681 / 전자통신공학과 / 기초마이크로프로세서 / 2026년 2학기 / 지도교수 한철민
- GitHub: https://github.com/hyeonchang1021/xlo-zns-block-diagram

## 출력 사양 (표준 플랫폼)
| 항목 | 15초 숏폼 | 75초 설명 영상 |
|------|-----------|-------------------|
| 화면비 | 9:16 (세로) | 16:9 (가로) |
| 해상도 | 1080×1920 | 1920×1080 |
| 프레임 | 30fps | 30fps |
| 길이 | 15초 | 75~90초 (목표 75초 + 클로징 여유) |
| 자막 | 필수 (하단 안전영역, 하단 20% 위) | 권장 (나레이션 자막) |
| 나레이션 | 선택 (없음, 텍스트 중심) | 필수 (1인칭) |
| 용도 | SNS·모바일 전시 | 웹페이지·유튜브·상세 소개 |

## 공통 비주얼 스타일 (모든 장면에 강제)
- Clean academic-tech aesthetic / university blue + light gray + white
- Minimal, high clarity, ample negative space
- Modern flat / light isometric / clean diagram style
- **KD-ZNS 시각 언어**: 구역 = 세로 막대, 데이터 = 작은 색 블록, 키 도메인 = 고정 8색(발표자료·카탈로그와 동일 HEX)
- Professional lighting, no clutter, no excessive effects
- 품질 키워드: "ultra sharp, high resolution, publication-quality, balanced composition, trustworthy academic tone"
- **정확성 규칙**: 숫자·블록 이름·그래프는 영상 생성 모델에 맡기지 않고 편집 단계에서 텍스트·원고 그림으로 얹는다. 모든 Visual Prompt에 "no text in the frame"을 넣는다. 결과 수치가 나오는 화면에는 작은 글씨로 "시뮬레이션 결과"를 표기한다.

---

## 영상 유형: 15초 숏폼 (9:16)

### 장면 1
- 시간: 0–3초 (Hook)
- 화면 내용: 세로 화면 가득 세로 막대(구역)들이 8색 블록으로 뒤섞여 차오른다. 한 색(퇴역 테넌트)이 깜빡이며 거의 모든 막대에 흩어져 있음을 보여준다.
- 나레이션: 없음
- Visual Prompt: "Vertical 9:16 motion graphic, many tall vertical storage zone columns filling up with small blocks in eight muted colors mixed randomly, one color pulsing softly to reveal it is scattered through almost every column, clean white background, university blue accents, modern flat style, smooth upward fill animation, no text in the frame, ultra sharp, high resolution, publication-quality, balanced composition, trustworthy academic tone"
- 화면 텍스트: "테넌트 1명 지우는데 / 남의 데이터 8배를 옮긴다?"

### 장면 2
- 시간: 3–7초 (System)
- 화면 내용: 블록 5개(테넌트 → 디스패치 → **배치** → 암호화 엔진 → ZNS SSD)가 위에서 아래로 쌓이고, '배치' 블록이 블루로 강조되며 확대된다.
- 나레이션: 없음
- Visual Prompt: "Vertical 9:16 clean technical block diagram animation, five rounded blocks stacked top to bottom connected by thin arrows, the middle block glowing in accent blue and gently zooming in, light gray background, modern flat design, generous empty space beside each block for labels added in editing, no text in the frame, ultra sharp, high resolution, publication-quality, balanced composition, trustworthy academic tone"
- 화면 텍스트: "문제는 '배치' — 누가 한 구역을 함께 쓰는가"

### 장면 3
- 시간: 7–12초 (Result)
- 화면 내용: 위 절반은 섞인 구역(241개 구역에 흩어진 한 색), 아래 절반은 각 막대가 한 색인 순수 구역 23개. 아래 쪽 해당 색 막대가 한 번에 사라진다.
- 나레이션: 없음
- Visual Prompt: "Vertical 9:16 split-screen motion graphic, top half shows a dense grid of storage zone columns with one muted color scattered through nearly all of them and small arrows dragging other colors' blocks away, bottom half shows orderly columns each holding a single color, where the few columns of one color fade out cleanly in one beat while all other columns stay still, white background, accent blue outline on the bottom half, no text in the frame, ultra sharp, high resolution, publication-quality, balanced composition, trustworthy academic tone"
- 화면 텍스트: "재배치 8.16배 → 0 · 7.50초 → 0.09초" (작게: 시뮬레이션 결과)

### 장면 4
- 시간: 12–15초 (Close)
- 화면 내용: 블루 그라데이션 위 KD-ZNS 로고형 타이틀, 작은 칩 아이콘(1클록 결정 경로), 하단 학생·대학 정보.
- 나레이션: 없음
- Visual Prompt: "Vertical 9:16 closing frame, soft university blue to light gray gradient, a small minimal chip icon with a single clean pulse line suggesting a one-cycle hardware decision, subtle vertical zone-column motif at the edges, large empty center for title text, calm and confident, no text in the frame, ultra sharp, high resolution, publication-quality, balanced composition, trustworthy academic tone"
- 화면 텍스트: "KD-ZNS · 전남대학교 전자통신공학과 · 이현창"

---

## 영상 유형: 75초 나레이션 설명 영상 (16:9)

### 장면 1
- 시간: 0–8초 (오프닝: 제목 + 산업 이슈)
- 화면 내용: 데이터센터 서버 랙 블러 배경에 자물쇠·키 라인 아이콘, 제목 등장.
- 나레이션: "클라우드 스토리지에서는 테넌트마다 자기 키로 데이터를 암호화합니다. 키를 파기하면 데이터는 즉시 지워진 것으로 봅니다."
- Visual Prompt: "16:9 cinematic slow dolly shot through a softly blurred modern data center aisle, server racks with NVMe drive trays glowing faintly in a few muted colors, a subtle line-art padlock and key motif fading in over the scene, university blue and light gray grading, ample negative space on the left for a title, no text in the frame, ultra sharp, high resolution, publication-quality, balanced composition, trustworthy academic tone"
- 화면 텍스트: "KD-ZNS: 암호화 ZNS SSD를 위한 키 도메인 인지 구역 배치"

### 장면 2
- 시간: 8–18초 (문제 정의)
- 화면 내용: 구역(세로 막대) 그리드에 8색 블록이 섞여 쌓이고, 한 색이 거의 모든 막대에서 깜빡인다. "리셋은 구역 통째로"를 보여주는 막대 하나가 비워지려면 다른 색 블록이 먼저 옮겨져야 하는 애니메이션.
- 나레이션: "하지만 ZNS SSD는 구역을 통째로만 비울 수 있습니다. 기존 스케줄러는 모든 테넌트를 모든 구역에 섞기 때문에, 한 테넌트를 지우려면 거의 모든 구역에서 남의 데이터를 먼저 옮겨야 합니다."
- Visual Prompt: "16:9 light isometric motion graphic of a wide grid of tall storage zone columns filled with a random mosaic of eight muted colors, one color blinking in almost every column, then a single column trying to empty while blocks of other colors are first carried out by small arrows into another column, white background, university blue accents, modern flat style, no text in the frame, ultra sharp, high resolution, publication-quality, balanced composition, trustworthy academic tone"
- 화면 텍스트: "구역 리셋 = 통째로만 / 섞인 구역 → 남의 데이터 먼저 이동"

### 장면 3
- 시간: 18–32초 (시스템 접근)
- 화면 내용: **원고 그림 1** 블록도를 애니메이션으로 재구성. Dispatch·Encryption·Reclaim 블록은 회색으로 남고 Placement 블록만 블루로 강조. 이어서 "B_k = 구역의 키 도메인이 바뀌는 횟수" 표시.
- 나레이션: "저는 암호화 쓰기 경로를 디스패치, 배치, 암호화 엔진, 회수로 나눠 보았습니다. 그리고 어떤 키 도메인이 한 구역을 함께 쓰는지를 정하는 배치 단계를 개입 지점으로 잡고, 키 도메인이 바뀌는 횟수를 B_k로 정의했습니다."
- Visual Prompt: "16:9 clean technical block diagram animation, five rounded blocks appearing left to right connected by thin arrows with a sixth block below, all blocks in neutral gray except the middle block which fills with accent blue and gains a soft glow, light gray background, modern flat design, generous label space around each block for text added in editing, no text in the frame, ultra sharp, high resolution, publication-quality, balanced composition, trustworthy academic tone"
- 화면 텍스트: "개입 지점: Placement (배치) · 지표 B_k"

### 장면 4
- 시간: 32–48초 (제안과 차별성)
- 화면 내용: 4단계 사다리 아이콘이 위에서부터 하나씩 켜짐 → 새 블록이 같은 색 막대로 들어가는 애니메이션 → 자기 막대에 자리가 없을 때 남의 막대로 가지 않고 막대를 닫고 새 막대를 여는 장면 → 칩 아이콘과 "1 cycle".
- 나레이션: "KD-ZNS는 열린 구역 하나를 키 도메인 하나에 묶습니다. 같은 키의 구역, 빈 구역, 같은 테넌트의 이전 키 구역 순으로 고르고, 자리가 모자라면 남의 구역에 끼어들지 않고 구역을 닫습니다. 기존 스케줄러가 언제 보낼지를 정한다면, 이 규칙은 누가 함께 살지를 정합니다. 판단은 Verilog로 한 클럭에 끝납니다."
- Visual Prompt: "16:9 light isometric explainer animation, a four-step vertical priority ladder icon lighting up from top to bottom on the left, on the right incoming small colored blocks dropping into storage zone columns that each hold only their own color, one column that is nearly full gets a clean closing cap while a fresh empty column slides in beside it, ending on a minimal chip icon with a single pulse line, white background, accent blue highlights, consistent eight-color palette, no text in the frame, ultra sharp, high resolution, publication-quality, balanced composition, trustworthy academic tone"
- 화면 텍스트: "① 같은 키 → ② 빈 구역 → ③ 같은 테넌트 이전 키 → ④ 가장 덜 찬 구역 / 자리 부족 시: 구역 닫기 / 결정 1클록"

### 장면 5
- 시간: 48–62초 (결과)
- 화면 내용: 지표 카드 3개가 차례로 등장(112×, 98.6%, 0 B/B·0.09 s) → **원고 그림 7**(퇴역 과정)을 화면 오른쪽에 배치 → 막대그래프 7.50 s vs 0.09 s.
- 나레이션: "시뮬레이션에서 키 도메인 경계는 백십이 분의 일로 줄었고, 구역의 98.6퍼센트가 한 테넌트의 데이터만 담았습니다. 테넌트 하나를 지울 때 기존 방식은 바이트당 8.16바이트를 옮기며 7.5초가 걸렸지만, KD-ZNS는 아무것도 옮기지 않고 0.09초 만에 끝냈습니다."
- Visual Prompt: "16:9 clean data visualization backdrop, white background with a faint light-blue grid, three empty rounded metric card frames sliding in from the left one after another, and on the right a minimal horizontal two-bar chart animating with a long gray bar and a very short blue bar, generous empty space inside the cards for numbers added in editing, modern data visualization style, no text in the frame, ultra sharp, high resolution, publication-quality, balanced composition, trustworthy academic tone"
- 화면 텍스트: "키 도메인 경계 112배↓ · 단일 테넌트 구역 98.6% · 재배치 8.16 → 0 B/B · 7.50 s → 0.09 s" (작게: 이산사건 시뮬레이션, 8 seeds)

### 장면 6
- 시간: 62–75초 (성장과 의미)
- 화면 내용: 좌측에 "측정했지만 효과가 없던 것" 체크리스트(P99, 키 재적재), 우측에 FPGA 보드 실루엣과 위로 오르는 디딤돌 경로.
- 나레이션: "효과가 없는 곳도 측정했습니다. 꼬리 지연은 리셋이 결정하고, 키 교체 비용 절감은 특정 엔진에서만 생깁니다. 지금은 과정입니다. 졸업까지 Zynq 보드의 암호화 코어로 이 결과를 직접 검증하겠습니다."
- Visual Prompt: "16:9 calm composition, on the left a short vertical checklist of three line-art items with neutral check and dash marks, on the right a softly lit top-down silhouette of an FPGA evaluation board with a gentle stepping-block pathway rising from it toward the upper right in university blue, light gray background, encouraging and confident tone, ample negative space, no text in the frame, ultra sharp, high resolution, publication-quality, balanced composition, trustworthy academic tone"
- 화면 텍스트: "P99: 리셋이 결정 · 재적재 절감: 엔진 의존 / 다음: Zynq 보드 실측"

### 장면 7
- 시간: 75–85초 (클로징)
- 화면 내용: 데이터센터·임베디드 게이트웨이·스마트폰 아이콘 3개 → 제목, GitHub QR, 전남대학교 로고 영역.
- 나레이션: "테넌트가 떠나는 암호화 스토리지에서, 배치는 삭제 비용을 결정합니다. 시뮬레이터와 RTL은 GitHub에 공개되어 있습니다. 전남대학교 이현창이었습니다."
- Visual Prompt: "16:9 closing frame, three small minimal line icons in a row — a cloud storage rack, an embedded gateway board and a smartphone — each beside a few single-color zone columns, above a soft university blue to light gray gradient, a square empty area on the lower right for a QR code and a space at the bottom for university branding, calm and credible, no text in the frame, ultra sharp, high resolution, publication-quality, balanced composition, trustworthy academic tone"
- 화면 텍스트: "KD-ZNS · github.com/hyeonchang1021/xlo-zns-block-diagram · 전남대학교 전자통신공학과 · 이현창(230681) · 기초마이크로프로세서 · 지도교수 한철민"

### 나레이션 가이드 (KD-ZNS)
- 1인칭("저는 …")으로 학생의 문제 정의와 개입 지점 선택을 드러낸다.
- 숫자 읽기: "112배"는 "백십이 배", "0.09초"는 "영 점 영구 초", "98.6퍼센트"는 "구십팔 점 육 퍼센트"로 또박또박.
- 전체 나레이션 약 85초 분량 — 녹음 후 장면 길이를 나레이션에 맞춰 조정(75~90초 범위 유지).
- LLM 협업 언급은 장면 7에 한 문장("문헌 정리에 LLM을 활용했습니다")으로 넣는다(확정).

---

## 동영상 생성 방법 (학생용 진행 가이드)
1. **에셋 준비**: 원고 그림 1·7·8·9를 고해상도 PNG/SVG로 추출, 8색 팔레트 HEX 확정, GitHub QR 생성.
2. **클립 생성**: 각 장면의 Visual Prompt를 사용하는 텍스트→영상(또는 이미지→영상) 도구에 넣어 4~8초 클립을 생성. 15초는 9:16, 75초는 16:9로 따로 생성(가로 영상을 잘라 쓰면 구도가 깨짐). 장면 3·5는 생성 클립 대신 발표자료 슬라이드를 애니메이션으로 녹화해도 된다.
3. **나레이션 녹음**: 위 원고를 본인 목소리로 녹음(권장) 또는 TTS. 장면별 파일로 저장.
4. **편집**: 편집 도구(CapCut, DaVinci Resolve, Premiere 등)에서 클립 + 원고 그림 + 텍스트 + 나레이션 + 자막 결합. 화면 텍스트는 모두 편집 단계에서 입력(생성 영상 속 글자는 쓰지 않음). 결과 화면에 "시뮬레이션 결과" 각주.
5. **내보내기**: 1080×1920 / 1920×1080, 30fps, H.264 MP4. 숏폼 자막은 하단 20% 안전영역 위에.
6. **검수**: 아래 최종 점검 리스트로 확인 후 LLM에게 "발표자료·카탈로그와 메시지가 일관되는지 검토해 줘"라고 요청.

## 최종 점검 리스트
- [ ] 산업 이슈 → 시스템 정의 → 제안 → 결과 → 파급효과 흐름이 명확한가?
- [ ] 학생의 시스템적 사고와 성장 과정이 위축되지 않고 긍정적으로 드러나는가?
- [ ] 15초(9:16)/75~90초(16:9) 규격을 준수하는가?
- [ ] 모든 Visual Prompt가 통일된 academic-tech 스타일과 8색 팔레트를 따르는가?
- [ ] 수치(112×, 98.6%, 8.16 → 0 B/B, 7.50 → 0.09 s, 1클록)가 논문·발표자료·카탈로그와 같은가?
- [ ] 결과 화면에 "시뮬레이션 결과" 표기가 있는가?
- [ ] 모바일·웹 모두에서 자막 가독성이 확보되는가?

## 사용 예시 프롬프트
```
질문_ID : 20261205claudeKDZNSQ0n
첨부한 KD-ZNS 논문·발표자료·카탈로그 요약과 이 맞춤 지시어를 바탕으로,
1) 15초 9:16 임팩트 숏폼
2) 75초 16:9 나레이션 설명 영상
두 버전의 장면별 스크립트와 Visual Prompt를 최종 확정하고,
내가 쓰는 도구로 영상을 만드는 순서를 단계별로 안내하라.
```

* LLM은 이 맞춤 프롬프트를 사용하여 KD-ZNS의 "논문 → 발표자료 → 카탈로그"에서 → **영상**까지 일관된 메시지와 품질로 대외 홍보 자료를 생산한다. LLM은 이현창 학생의 연속된 Q&A, 논문, 발표자료, 카탈로그 중 하나 이상을 검토하여 위 동영상 생성 command prompt를 완성하고, 품질 향상을 위해 개선이 필요하면 학생에게 추가 정보를 요청하는 연속된 Q&A를 가이드한다. 완료된 command prompt로 논문 동영상을 생성하는 방법을 위 "동영상 생성 방법" 순서로 연속된 Q&A를 통해 가이드한다.

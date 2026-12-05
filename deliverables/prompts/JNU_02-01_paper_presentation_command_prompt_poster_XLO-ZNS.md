# LLM command prompt for Presentation Generation — XLO-ZNS 맞춤판
- Title : LLM command prompt for Presentation Generation (XLO-ZNS 맞춤판)
- Author : Lucas.Cheolmin Han
- Collaborator : WJ.ZEN
- Student : 이현창 (Hyeonchang Lee)
- Date Create : 20261202
- Date Fixed : 20261205
- 질문 ID : 20261205claudeXLOZNSQ01 (이 파일 생성) → 발표자료 생성 요청 시 다음 번호 사용
- Status : Continue
---
# 발표자료 생성 LLM 명령 프롬프트 (학부 전공 프로젝트용) — XLO-ZNS

## 목적
이현창 학생의 논문 「XLO-ZNS: Key-Domain-Aware Zone Placement for Encrypted Zoned Namespace SSDs」를 입력으로, **포맷이 통일된** 발표자료(16:9, 11장)를 생성한다.
각 슬라이드마다 **이미지 생성용 [Image Prompt]**를 출력하며, 배경과 주요 이미지는 논문의 산업(데이터센터 멀티테넌트 암호화 스토리지·ZNS SSD)·이슈(테넌트 키 도메인이 구역에 섞임)·해결 수단(키 도메인 인지 배치)에 맞춘다.
온라인 웹페이지(PC/모바일)에서 학생 간 규격이 일정하게 보이도록 하는 것이 핵심이다.

## 입력
- 01-01/01-02 단계에서 완성된 XLO-ZNS 논문 (또는 원고 `XLO-ZNS_이현창.pdf`)
- 원고 그림: 그림 1(쓰기 경로 블록도), 그림 3(τ_sw 스윕), 그림 7(퇴역 과정), 그림 8(Zynq 시스템), 그림 9(결정 경로 RTL)
- GitHub 블록도·회로도·시뮬레이터: https://github.com/hyeonchang1021/xlo-zns-block-diagram

## 출력 형식 (강제)
- 슬라이드 번호 + 제목 + 핵심 내용
- **각 슬라이드 하단에 반드시 `[Image Prompt]` 블록**
- 레이아웃 패턴(제목 위치, 여백, 폰트 계층, 색상 톤) 전 슬라이드 통일
- 반응형 웹에 적합한 간결한 구조

## 공통 디자인 규칙 (포맷 통일)
- **레이아웃 패턴**: 상단 얇은 헤더 바(좌: XLO-ZNS, 우: 섹션명), 하단 푸터(「기초마이크로프로세서 · 2026년 2학기」). 본문은 좌측 정렬 또는 중앙 카드.
- **색상 톤**: 전남대 계열 블루·그레이 기본. 산업 분야 = 반도체/스토리지 → **포인트 컬러 블루**. 보조 규칙: **키 도메인(테넌트) 8개는 채도 낮은 8색 팔레트로 고정**(모든 슬라이드·카탈로그·영상에서 동일 순서) — "섞임 vs 순수"를 색으로 한눈에 보이게 하는 이 발표의 시각 언어.
- **타이포그래피**: 제목 크게, 본문 모바일 기준 16px 이상. 수치는 굵게, 단위는 작게.
- **이미지 스타일 통일**: 배경 = 깔끔한 그라데이션 또는 은은한 데이터센터 블러 / 주요 이미지 = 플랫 또는 라이트 아이소메트릭 일러스트, **구역(zone)은 세로 막대, 데이터는 색 블록**으로 일관 표현 / 과도한 사실주의 지양.
- **정확성 규칙**: 시스템 블록도(슬라이드 3)·결과 그래프(6·7)·RTL(8)은 **AI 이미지로 생성하지 않고 원고의 실제 그림을 사용**한다. AI 이미지 생성 모델은 블록 이름·숫자·축을 왜곡한다. [Image Prompt]는 해당 슬라이드의 **배경 또는 보조 일러스트**용이다.

## 슬라이드별 구성 + Image Prompt

### 슬라이드 1: 겉표지 (Cover)
- 좌측 상단: 2026 / 기초마이크로프로세서 / 2학기
- 우측 상단: 전남대학교
- 상단 중앙: XLO-ZNS: Key-Domain-Aware Zone Placement for Encrypted Zoned Namespace SSDs
  (부제: 암호화 ZNS SSD를 위한 키 도메인 인지 구역 배치)
- 하단 우측: 230681 / 이현창 / 지도교수 한철민 (3단)
- 하단 좌측: 페이지 번호 생략
- **[Image Prompt]**:
  "Academic conference poster style cover background for storage-systems research, clean modern gradient in university blue and light gray, a subtle abstract motif of tall vertical storage zone columns on the right third, each column filled with small blocks of a single muted color, with a faint padlock-and-key line pattern woven through the background. Plenty of negative space on the upper center and left for title and author overlay, soft lighting, minimal style, suitable for 16:9 presentation slide or A0 poster, clear visual hierarchy, high legibility from distance. Clean vector-like precision, crisp edges, academic aesthetic, trustworthy, credible scientific visualization, balanced composition, rule of thirds, consistent color grading across all slides, university-appropriate professional tone, no text in the image itself, ultra high resolution, sharp focus."

### 슬라이드 2: 전체 Outline 요약 표
- 10개 항목 요약 표:

| # | 항목 | 요약 |
|---|---|---|
| 1 | 산업 이슈 | 멀티테넌트 스토리지의 테넌트별 키 암호화 확산 (NVMe Key Per I/O, Linux inline encryption) |
| 2 | 문제 정의 | ZNS에서 호스트 배치가 "어떤 키 도메인이 한 구역을 공유하는가"를 정하지만, 이를 의도적으로 정하는 스케줄러가 없음 |
| 3 | 시스템 개입 지점 | 쓰기 경로 중 **배치(Placement) 계층** — dispatch·암호화 엔진·reclaim은 그대로 |
| 4 | 제안 방법 | 4단계 배치 규칙 + finish on misfit + 캡 규칙·idle-zone 계수 |
| 5 | 차별성 | 기존 ZNS 스케줄러는 "언제·얼마나 넓게" 보냄 → XLO-ZNS는 "어떤 키 도메인이 함께 사는가"를 결정 |
| 6 | 실험 조건 | 이산사건 시뮬레이터, 256 구역 × 64 MiB, MOR 14, 8 테넌트, 8 seeds |
| 7 | 핵심 결과 | 키 도메인 경계 112배↓, 순수 구역 98.6%, 퇴역 시 재배치 0·0.09 s |
| 8 | 하드웨어 구현 | Verilog 결정 경로 1클록, 480,000 결정 검증 |
| 9 | 검증·한계 | P99 미개선, 재적재 절감은 특정 엔진만, 시뮬레이션 전용 |
| 10 | 파급 효과 | 테넌트를 키 파기로 퇴역시키는 암호화 스토리지에서 삭제 비용 제거 |

- 하단 좌측: 페이지 번호 2
- **[Image Prompt]**:
  "Clean minimal professional research presentation slide background with a very subtle geometric grid, soft blue-gray tone, faint thin vertical lines evoking storage zones along the far right edge only, no distracting elements, large calm central area suitable for overlaying a ten-row structured table, ample negative space, consistent margins. Clean vector-like precision, crisp edges, academic aesthetic, trustworthy, balanced composition, excellent readability, no text in the image itself, consistent color grading across all slides, university-appropriate professional tone, ultra high resolution."

### 슬라이드 3: 시스템 다이어그램 + 이슈 강조
- **본 이미지 = 원고 그림 1** (Tenants → Dispatch → **Placement(XLO-ZNS)** → AES-XTS engine → ZNS SSD, 아래 Reclaim)
- 강조 블록: **Placement** (포인트 블루, 굵은 테두리)
- 말풍선(선행연구 현황): "eZNS·ZNSFQ·ZINC·WALTZ는 *언제·얼마나 넓게* 보낼지를 결정한다. *어떤 키 도메인이 한 구역을 공유할지*는 아무도 결정하지 않는다."
- 보조 말풍선(Reclaim 블록): "구역은 통째로만 리셋 → 섞인 구역은 남의 데이터를 먼저 옮겨야 비울 수 있다"
- 하단 좌측: 페이지 번호 3
- **[Image Prompt]** (배경용):
  "Professional research presentation slide background for a storage-systems block diagram, clean white to very light gray gradient, a faint blurred data-center server aisle in the bottom quarter at low opacity, large empty central band reserved for a left-to-right technical block diagram overlay, soft lighting. Precise technical illustration style background, high contrast for readability, clear labels space, ample negative space, never distracting from content. Clean vector-like precision, academic aesthetic, credible scientific visualization, balanced composition, no text in the image itself, consistent color grading across all slides, ultra high resolution, sharp focus."

### 슬라이드 4: 제안 및 차별성 (2단 비교, 좌우 배치)
- 이슈 블록 상세화: 8 테넌트(키 도메인)가 14개 열린 구역에 쓰는 상황
- **좌: 기존(SECURE-NAIVE, 가장 덜 찬 구역에 쓰기)**
  - 모든 구역에 8색이 섞임
  - 배치당 키 도메인 경계 **0.8259**, 순수 구역 **0.2%**
- **우: 제안(XLO-ZNS, 4단계 규칙)**
  - ① 같은 키 도메인 구역 → ② 미결합 구역 → ③ 같은 클래스·이전 키 epoch 구역 → ④ 가장 덜 찬 구역
  - 자기 구역에 자리가 부족하면 남의 구역으로 넘어가지 않고 **구역을 닫고 새 구역(finish on misfit)**
  - 배치당 경계 **0.0074 (112배↓)**, 순수 구역 **98.6%**
- 주석(차별적 특징): "테넌트 분리 자체는 새롭지 않다(구역 1개/테넌트 정적 할당과 동일). 새로운 것은 ① 암호화 장치에서 이 분리가 무엇을 사고 치르는지의 정량 분석, ② **테넌트 수 > 열린 구역 수**일 때도 동작하는 규칙(16 테넌트/14 구역에서 부수 재배치 16.45 → 1.80 B/B)."
- 하단 좌측: 페이지 번호 4
- **[Image Prompt]**:
  "Side-by-side comparison diagram in light isometric flat style, left panel: fourteen tall vertical storage zone columns each filled with a random mosaic of small blocks in eight different muted colors, visually chaotic and interleaved; right panel: the same fourteen columns where each column is filled with blocks of a single muted color only, orderly and calm. Thin divider line in the middle, accent blue outline on the right panel, consistent color coding with the same eight-color palette on both sides, clean white background, annotation callout space above each panel. Precise technical illustration, publication-quality figure, clean vector-like precision, crisp edges, academic aesthetic, trustworthy, balanced composition, no text in the image itself, consistent color grading across all slides, ultra high resolution."

### 슬라이드 5: 시뮬레이션 조건
- 시뮬레이터: Python 이산사건(681줄), 장치 = 단일 FIFO 서버, 리셋만 고정 시간 점유, ZNS Rev. 1.2 상태 기계
- 장치: 256 구역 × 64 MiB, MOR 14, append 3.0 GB/s, 리셋 2.4 ms
- 워크로드: 8 클래스(Zipf 1.1), 키 교체 24 MiB마다, 배치 32~512 KiB, 3,010 배치/s, 점유율 72%
- 암호화: AES-XTS 단위 4 KiB, 단위당 0.34 µs, 키 재적재 τ_sw = 8 µs(기본값, zone-bound 엔진 가정)
- 정책: BASE-ZNS(암호화 없음, 보정 기준) / SECURE-NAIVE / XLO-ZNS(strict fit, finish on misfit) / lifetime oracle — **모든 정책이 같은 open-set·reclaim 규율 공유**
- 통계: 동작점 8 seeds, 스윕 5 seeds, 95% 구간, 워밍업 60 s + 측정 24 s, 정상상태 검사
- 하단 좌측: 페이지 번호 5
- **[Image Prompt]**:
  "Professional analysis background for a simulation-setup slide, very light blue-gray gradient with a faint abstract pattern of a discrete-event timeline (small evenly spaced tick marks and thin horizontal lanes) along the bottom edge, calm and orderly, large left-aligned empty area for a parameter list and a small table. Subtle texture only, never distracting from content, ample negative space, consistent margins. Clean vector-like precision, crisp edges, academic aesthetic, trustworthy, credible scientific visualization, balanced composition, no text in the image itself, consistent color grading across all slides, ultra high resolution."

### 슬라이드 6: 결과 ① — 동작점 비교
- 비교 표 (8 seeds 평균):

| 지표 | SECURE-NAIVE | XLO strict | **XLO finish** |
|---|---|---|---|
| 배치당 B_k | 0.8259 | 0.0811 (÷10) | **0.0074 (÷112)** |
| 장치 이용률 | 0.742 | 0.694 | 0.732 |
| 쓰기 증폭 | 2.524 | 2.452 | 2.595 |
| P99 append | 3.13 ms | 3.31 ms | 3.37 ms |

- 그래프: **원고 그림 3**(τ_sw 0.25~128 µs 스윕) — "XLO-ZNS는 키 재적재 비용에 무관하게 평탄"
- 한 줄 메시지: "경계는 크게 줄었지만, 이용률 이득은 zone-bound 엔진·τ_sw = 8 µs 가정에서만 성립한다."
- 하단 좌측: 페이지 번호 6
- **[Image Prompt]** (결과 슬라이드 배경):
  "Clean scientific graph and comparison chart slide background, white background with a very faint light-blue grid in the lower half, empty space on the left for a four-column comparison table and on the right for a line chart, small blue accent stripe at the top-left reserved for the proposed results, modern data visualization aesthetic, high readability. Precise technical illustration, publication-quality figure background, high contrast lines, clean vector-like precision, crisp edges, academic aesthetic, trustworthy, balanced composition, no text in the image itself, consistent color grading across all slides, ultra high resolution."

### 슬라이드 7: 결과 ② — 테넌트 퇴역(키 파기) 사례 ★ 핵심 슬라이드
- 상황: 8 테넌트 중 1개(4순위 클래스, 1.09 GiB)의 키를 실행 중 파기
- **원고 그림 7** + 핵심 수치 3개 카드:

| | SECURE-NAIVE | **XLO-ZNS (finish)** |
|---|---|---|
| 암호문이 남은 구역 | 241 / 256 | **23** |
| 다른 테넌트 데이터 재배치 | 8.16 B/B | **0** |
| 마지막 구역 리셋까지 | 7.50 s | **0.09 s** |

- 대가: 퇴역 직후 10초 동안 P99.9 5.33 ms(퇴역 없을 때 3.83 ms) — 리셋이 몰리기 때문
- 하단 좌측: 페이지 번호 7
- **[Image Prompt]**:
  "Two-panel conceptual illustration in light isometric flat style about deleting one tenant from encrypted storage: left panel shows a wide grid of storage zone columns where one muted color is scattered through almost every column and small arrows carry other colors' blocks away to new columns, conveying heavy relocation work; right panel shows the same grid where that color occupies only a few whole columns that fade out cleanly while every other column stays untouched. Clean white background, accent blue highlight on the right panel, consistent eight-color palette, ample negative space for three metric cards above. Precise technical illustration, publication-quality figure, clean vector-like precision, crisp edges, academic aesthetic, trustworthy, credible scientific visualization, balanced composition, no text in the image itself, consistent color grading across all slides, ultra high resolution."

### 슬라이드 8: 하드웨어 구현 — 1클록 결정 경로 (기초마이크로프로세서 연계)
- **원고 그림 9**(IN → KEYEP → MATCH ×14 → SEL → ADMIT → ZUPD → RES, RECL) + **그림 8**(Zynq UltraScale+ XCZU7EV: PS Cortex-A53 = 에포크별 제어, PL = 배치별 결정 경로·AES-XTS·PCIe 루트 포트)
- 수치: Verilog-2005 263줄, **1클록 결정**, 480,000 결정 불일치 0 / iCE40 HX8K 3,619 셀(47%), 10.21 MHz(약 98 ns) / Zynq 매핑 2,556 LUT·757 FF
- 한계: 보드 미조립, 타이밍 클로저(Vivado) 미완, 캡 규칙 RTL 미구현
- 하단 좌측: 페이지 번호 8
- **[Image Prompt]** (배경용):
  "Professional research presentation slide background for an FPGA hardware implementation, very light gray gradient with a faint, blurred top-down view of an FPGA evaluation board and fine circuit-trace patterns at low opacity confined to the right edge, large clean area on the left two-thirds reserved for a register-level block diagram overlay. Precise technical illustration style, high contrast for readability, clear labels space, ample negative space, subtle texture only. Clean vector-like precision, crisp edges, academic aesthetic, trustworthy, balanced composition, no text in the image itself, consistent color grading across all slides, ultra high resolution, sharp focus."

### 슬라이드 9: 검증 — 정량·정성 평가와 한계
- **정량**: 동작점 8 seeds·95% 구간, 907회 실행 중 비정상상태 34회 표시·결론에서 제외, RTL 독립 참조 모델 검증(오류 주입 시 13,750/20,000 검출)
- **정성(정직한 음성 결과)**:
  - 키 재적재: 소프트웨어 0.08~0.14 µs → 키 색인형 엔진은 배치와 무관하게 같은 재적재 → **절감은 zone-bound·느린 재적재 엔진에서만**
  - 쓰기 증폭: −38.9% ~ +9.7%, 워크로드가 부호를 결정 / 열린 구역 과잉(MOR 28) +27.7% → 캡 규칙+idle 계수로 −3.8%
  - 꼬리 지연: 리셋 duty cycle 4.8% > 1% → P99는 리셋이 결정, XLO-ZNS는 +5.6~7.5% 악화 → **reset-aware hold 적용 시 SECURE-NAIVE 대비 P99 −0.06~−0.10 ms**
- **한계 및 개선 방향**: 시뮬레이션 전용·합성 워크로드·퇴역 1회·단일 저자 / Zynq 보드 측정, 트레이스 기반 테넌트 입퇴장, ConfZNS++ 재현
- 하단 좌측: 페이지 번호 9
- **[Image Prompt]**:
  "Professional analysis background, subtle checklist and verification icon elements (small check marks, a magnifying glass, a balance scale) drawn as faint line art in the lower right corner, calm blue-gray palette, clean and trustworthy atmosphere, large empty area for two columns of bullet text. Subtle texture or soft gradient only, never distracting from content, ample negative space. Clean vector-like precision, crisp edges, academic aesthetic, credible scientific visualization, balanced composition, no text in the image itself, consistent color grading across all slides, university-appropriate professional tone, ultra high resolution."

### 슬라이드 10: 산업 파급효과 (수요자 관점)
- **가장 필요한 곳**: 테넌트·볼륨마다 키를 두고 **키 파기로 퇴역**시키는 멀티테넌트 스토리지 노드 — 퇴역 테넌트의 구역을 재배치 없이 즉시 리셋, 암호문 물리 소거까지 남의 데이터를 건드리지 않음 (NIST SP 800-88은 cryptographic erase를 purge로 인정)
- 공유 임베디드 레코더·게이트웨이 (Zynq 같은 MPU + SSD)
- 휴대폰·태블릿의 Zoned UFS: 사용자·업무 프로필별 키 → 프로필 삭제 시 구역 즉시 반환 (빈도는 낮음)
- 필요 없는 곳: 단일 테넌트 장치, 키 색인형 엔진 + 퇴역 없음
- 제약: 순도는 "테넌트 수 ≤ 열린 구역 수"에서 최대 (ZN540급 14, PM1731a급 384)
- 하단 좌측: 페이지 번호 10
- **[Image Prompt]** (메인 이미지):
  "Academic conference poster style, futuristic yet realistic industrial application scene of a multi-tenant cloud storage data center, rows of server racks with NVMe SSD drive trays glowing softly in a few distinct muted colors, one tray group gently dimming as if a tenant has been cleanly removed while the others continue undisturbed, conveying instant and isolated data deletion. Professional lighting, modern technology aesthetic, inspiring but credible, photorealistic yet clean, no distortion, natural perspective, ample negative space on the left for text, high detail, suitable for research presentation. Ultra high resolution, 8k, sharp focus, professional photography lighting, balanced composition, academic aesthetic, trustworthy, publication-quality scientific visualization, no text in the image itself, consistent color grading across all slides."
- **[Image Prompt]** (별도 강조, 모바일 보조 이미지):
  "Clean light isometric illustration of a smartphone and a small embedded gateway board side by side, each connected to a compact storage module drawn as a few vertical zone columns of single muted colors, one column fading out to suggest a removed user profile, white background, accent blue highlights, ample negative space. Clean vector-like precision, crisp edges, academic aesthetic, trustworthy, balanced composition, no text in the image itself, consistent color grading across all slides, ultra high resolution."

### 슬라이드 11: 성장 경로 & 마무리
- "현재 결과는 과정이다" — 졸업까지 내재화할 학습 포인트 (학생 확정 20261205):
  1. Zynq 보드에서 PL AES-XTS 코어의 키 컨텍스트 적재 시간 실측 (슬롯 색인 vs 키 태그 색인)
  2. 큐잉 이론(M/G/1)과 꼬리 지연 해석을 실제 장치 측정과 연결
  3. 트레이스 기반 멀티테넌트 워크로드로 시뮬레이션 일반화
- GitHub QR: https://github.com/hyeonchang1021/xlo-zns-block-diagram
- 하단 좌측: 페이지 번호 11
- **[Image Prompt]**:
  "Subtle, calm closing-slide background with a soft geometric pathway motif rising gently from bottom left to upper right, made of small stepping blocks in university blue fading to light gray, very light and encouraging, large empty center area for three short learning points and a square space on the lower right for a QR code. Professional and encouraging tone, subtle texture only, ample negative space. Clean vector-like precision, crisp edges, academic aesthetic, trustworthy, balanced composition, no text in the image itself, consistent color grading across all slides, ultra high resolution."

## Image Prompt 작성 공통 규칙 (학회 포스터·발표자료 규격 적합)
1. 모든 프롬프트는 **영문**.
2. 규격 명시: "academic conference poster style" 또는 "professional research presentation slide background", "suitable for A0/A1 poster or 16:9 presentation slide", "clear visual hierarchy, high legibility from distance, ample negative space for title and text overlay", "consistent margins, balanced composition, no clutter".
3. 스타일 키워드 통일: "professional, clean, modern, presentation-ready, high-resolution, soft lighting, ample negative space, sharp details, high contrast for readability".
4. XLO-ZNS 고유 시각 언어 유지: **구역 = 세로 막대, 데이터 = 작은 색 블록, 키 도메인 = 고정 8색**, 섞임(혼색 모자이크) vs 순수(단색 막대).
5. 텍스트 공간(negative space)을 명시하고 중요 요소의 위치를 지정.
6. 과도하게 복잡한 장면 지양.
7. 각 [Image Prompt]는 2~4문장.

## 발표자료·이미지 품질 향상용 추가 Prompt 규칙
모든 [Image Prompt] 끝에 다음을 포함 (위 프롬프트에 반영됨):
- "ultra high resolution, 8k, sharp focus, professional photography lighting" (일러스트는 "clean vector-like precision, crisp edges")
- "academic aesthetic, trustworthy, credible scientific visualization"
- "balanced composition, rule of thirds or centered hierarchy, excellent readability"
- "no text in the image itself (text will be overlaid later), pure visual background or diagram"
- "consistent color grading across all slides, university-appropriate professional tone"

## 이미지 생성 및 슬라이드 조립 가이드 (학생용)
1. **배경·일러스트(슬라이드 1, 2, 4, 5, 7, 9, 10, 11)**: 사용하는 이미지 생성 도구에 [Image Prompt]를 그대로 넣고 16:9(1920×1080 이상)로 생성. 첫 장에서 마음에 드는 결과가 나오면 그 이미지를 스타일 참조로 다음 장에 지정해 톤을 맞춘다.
2. **정확성이 필요한 그림(슬라이드 3, 6, 7, 8)**: 원고 그림 1, 3, 7, 8, 9를 PDF에서 벡터(또는 300 dpi PNG)로 추출해 배경 위에 올린다. AI 생성 이미지에 숫자·블록 이름을 맡기지 않는다.
3. **텍스트**: 모든 제목·수치는 슬라이드 도구에서 직접 입력 (이미지 안 텍스트 금지 규칙).
4. **색 팔레트**: 8색 키 도메인 팔레트의 HEX 값을 하나로 정해 슬라이드·카탈로그·영상에 동일 적용.
5. 생성 후 LLM에게 "Image Prompt들이 서로 스타일이 통일되었는지, 산업 분야가 잘 반영되었는지 검토해 줘"라고 요청.

## LLM이 생성 전에 학생에게 먼저 물어볼 것
1. ~~교과목명, 학번, 지도교수~~ → 확정: 기초마이크로프로세서 / 230681 / 한철민 교수
2. 발표 시간 (11장 기준 약 12~15분; 5분 발표라면 1·3·4·7·10·11의 6장으로 축약)
3. 슬라이드 8(하드웨어 구현)을 넣을지 — 기초마이크로프로세서 과목이면 넣는 것을 권장
4. ~~성장 경로 3가지~~ → 확정
5. 발표 도구 (PowerPoint / Google Slides / Claude 슬라이드 등)

## LLM 실행 시 추가 지시
- 논문 내용을 충실히 반영하되, 슬라이드 포맷과 Image Prompt 규칙은 모든 학생에게 동일하게 적용.
- 수치는 01-01 맞춤판의 "핵심 수치 표"에서만 가져온다.
- 각 슬라이드를 명확히 구분하고 [Image Prompt]를 빠짐없이 포함.
- 마지막에 "전체 디자인 일관성 확인" 한 줄 추가.

## 사용 예시
```
질문_ID : 20261205claudeXLOZNSQ0n
첨부한 XLO-ZNS 논문을 입력으로 받아, 이 맞춤 지시어에 따라
포맷이 통일된 11장 발표자료를 생성하라.
각 슬라이드마다 [Image Prompt]를 반드시 포함하라.
```

전체 디자인 일관성 확인: 11장 모두 상단 헤더 바·하단 푸터·블루/그레이 톤·고정 8색 키 도메인 팔레트·"구역=세로 막대, 데이터=색 블록" 표현을 공유하며, 모든 [Image Prompt]는 "no text in the image itself"와 "consistent color grading across all slides"로 끝난다.

* LLM은 이 지시어를 따라, 연속된 Q&A와 XLO-ZNS 논문으로부터 발표자료와 페이지별 이미지 생성용 Command Prompt를 생성한다. 생성된 Command Prompt를 검토한 후 보완할 사항이 나타나면, 학생(이현창)에게 연속된 Q&A를 가이드하여 최종 발표자료 Command Prompt를 완성한다. 이미지 생성용 command prompt가 완료되면, LLM은 위 "이미지 생성 및 슬라이드 조립 가이드" 순서로 이미지 생성을 완료하도록 연속된 Q&A를 가이드한다.

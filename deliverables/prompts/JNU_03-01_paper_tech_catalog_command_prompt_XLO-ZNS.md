# LLM command prompt for Catalog Generation — XLO-ZNS 맞춤판
- Title : LLM command prompt for Catalog Generation (XLO-ZNS 맞춤판)
- Author : Lucas.Cheolmin Han
- Collaborator : WJ.ZEN
- Student : 이현창 (Hyeonchang Lee)
- Date Create : 20261202
- Date Fixed : 20261205
- 질문 ID : 20261205claudeXLOZNSQ01 (이 파일 생성) → 논문·발표자료 질문 ID를 입력으로 참조
- Status : Continue
---

# A3 원페이지 디지털 퍼스트 기술 카드 / 리서치 원페이저 — XLO-ZNS
## 이미지 생성 Text Prompt 가이드 (학부 연구 홍보용)

## 목적
이현창 학생의 논문 「XLO-ZNS: Key-Domain-Aware Zone Placement for Encrypted Zoned Namespace SSDs」와 발표자료(02-01 맞춤판)를 입력으로, **형식이 통일된 A3 원페이지 기술 카드**를 생성한다.
레이아웃·스타일·색상 체계는 모든 학생과 동일하게 유지하고, 내용(산업 이슈, 시스템 접근, 결과, 성장 경로)만 XLO-ZNS로 채운다.
핵심 메시지: **"암호화 스토리지에서 테넌트를 지울 때, 남의 데이터를 옮기지 않게 하는 배치"**.

## 공통 디자인 규격 (모든 카드에 강제 적용)
- **용지**: A3 세로 (297 × 420 mm)
- **스타일**: Clean academic-tech one-pager, minimal, high-end research showcase
- **색상**: 화이트/라이트 그레이 배경 + 전남대 블루·다크 그레이. 보조 포인트 = 발표자료와 같은 **키 도메인 고정 8색 팔레트**(채도 낮음)
- **타이포그래피**: 큰 제목 → 섹션 헤더 → 본문, 산세리프, 높은 가독성
- **여백**: 충분한 negative space, 섹션 구분 명확
- **시각 요소**: 시스템 블록도(원고 그림 1), "섞인 구역 vs 순수 구역" 비교 아이콘, 퇴역 결과 막대그래프, QR 코드 영역
- **전체 톤**: Professional, trustworthy, credible. 네온·복잡한 배경 금지
- **XLO-ZNS 시각 언어**: 구역 = 세로 막대, 데이터 = 작은 색 블록, 키 도메인 = 고정 8색

## 8개 섹션 내용 (XLO-ZNS 추출·요약 — 카드에 들어갈 문구)
| # | 섹션 | 카드 문구 (국문 / 영문) |
|---|---|---|
| 1 | **Header** | XLO-ZNS: Key-Domain-Aware Zone Placement for Encrypted ZNS SSDs / 암호화 ZNS SSD를 위한 키 도메인 인지 구역 배치 · 이현창 · 학번 230681 · 전자통신공학과 · 기초마이크로프로세서 · 2026년 2학기 · 지도교수 한철민 · 전남대학교 · Undergraduate Research Showcase |
| 2 | **산업 이슈 & 문제 정의** | 테넌트마다 자기 키로 암호화하는 스토리지가 늘고 있다. 키를 파기하면 데이터는 지워지지만, 공간과 암호문은 구역(zone)을 통째로 리셋해야 사라진다. 기존 스케줄러는 모든 테넌트를 모든 구역에 섞어, 한 테넌트를 지우려면 거의 모든 구역(241/256)에서 남의 데이터를 먼저 옮겨야 한다. / Per-tenant keys erase data instantly — but on a zoned SSD the space comes back only when whole zones are reset. |
| 3 | **시스템 관점의 접근** | 암호화 ZNS 쓰기 경로를 Dispatch → **Placement** → AES-XTS 엔진 → ZNS SSD, 그리고 Reclaim으로 나누고, "어떤 키 도메인이 한 구역을 공유하는가"를 정하는 **배치 계층**을 개입 지점으로 선정. 측정 지표 B_k(구역 내용이 키 도메인을 바꾸는 횟수) 정의. |
| 4 | **제안 수단·방법 & 차별성** | 4단계 배치 규칙: ① 같은 키 도메인 구역 → ② 빈(미결합) 구역 → ③ 같은 테넌트의 이전 키 구역 → ④ 가장 덜 찬 구역. 자리가 모자라면 남의 구역으로 넘어가지 않고 구역을 닫는다(finish on misfit). 차별점: 기존 ZNS 스케줄러(eZNS, ZNSFQ, ZINC)는 *언제* 보낼지를, XLO-ZNS는 *누구와 함께 살지*를 결정. 테넌트 수가 열린 구역 수보다 많아도 동작. |
| 5 | **주요 결과 & 검증** | 키 도메인 경계 **112배↓** · 단일 테넌트 구역 **98.6%** (기존 0.2%) · 테넌트 1개 퇴역: 재배치 **0 B/B**(기존 8.16), 마지막 리셋 **0.09 s**(기존 7.50 s) · Verilog 결정 경로 **1클록**, 480,000 결정 불일치 0. *이산사건 시뮬레이션 결과, 8 seeds.* |
| 6 | **성장 경로 & 향후 내재화 계획** | (학생 확정) ① Zynq 보드에서 PL AES-XTS 키 컨텍스트 적재 시간 실측 ② 큐잉 이론으로 꼬리 지연을 해석하고 실제 장치로 검증 ③ 트레이스 기반 테넌트 입퇴장 워크로드로 일반화. 정직하게 남긴 과제: P99는 개선되지 않음(리셋이 결정), 키 재적재 절감은 특정 엔진에서만. |
| 7 | **파급 효과 & 수요자 가치** | 키 파기로 테넌트를 퇴역시키는 클라우드 스토리지: 퇴역 즉시 공간 반환, 남은 테넌트 데이터 무접촉. 공유 임베디드 레코더·게이트웨이, Zoned UFS 휴대폰의 사용자 프로필 삭제에도 적용. |
| 8 | **Footer** | 이현창 · 전남대학교 · GitHub QR (https://github.com/hyeonchang1021/xlo-zns-block-diagram) · Student-led systems thinking with LLM assistance |

> **Footer Co-work 표기 (20261205 확정)**: 교내 홍보물은 템플릿 기본 문구 "Student-led systems thinking with LLM assistance"를 쓴다. 투고 원고에는 AI 언급을 넣지 않는다.

## 마스터 Image Prompt (전체 카드 생성용 — XLO-ZNS로 치환 완료)
```
A3 portrait one-page digital-first research technology card, clean academic showcase layout,
professional minimal design, white and light gray background with university blue accents,
high-resolution, sharp, ample white space, clear visual hierarchy, modern sans-serif typography.

Top header: bold title "XLO-ZNS", subtitle "Key-Domain-Aware Zone Placement for Encrypted ZNS SSDs",
small line with student name "Hyeonchang Lee (230681)", Department of Electronic Communication Engineering, course "Basic Microprocessor", "Fall 2026", advisor "Prof. Cheolmin Han",
Chonnam National University, "Undergraduate Research Showcase".

Section 1 – Industry Issue & Problem Definition:
a short statement area beside a small icon of a padlock and a key over a storage drive;
visual of a grid of tall storage zone columns where blocks of eight muted colors are mixed in every column,
one color highlighted to show it is scattered through almost all columns.

Section 2 – Systems Perspective:
clean left-to-right technical block diagram with five blocks — tenants, dispatch, placement, encryption engine, zoned SSD —
and a reclaim block below; the placement block highlighted in accent blue and labeled "Placement layer".

Section 3 – Proposed Method & Differentiation:
side-by-side comparison of a mixed zone grid (prior: least-full placement) versus an orderly grid where each column holds one color only
(proposed: key-domain-aware four-tier rule), with a small four-step priority ladder icon and one key differentiator callout.

Section 4 – Key Results & Verification:
three large metric tiles "112x fewer key-domain crossings", "98.6% single-tenant zones", "0 bytes relocated, 0.09 s vs 7.50 s",
and a minimal horizontal bar chart comparing tenant-retirement time of the prior scheduler and the proposed one,
with a small chip icon labeled "1-cycle decision path".

Section 5 – Growth Path:
dedicated calm section titled "Growth Path & Systems Thinking",
listing three focused learning points the student will internalize by graduation
(FPGA board measurement, queueing analysis of tail latency, trace-driven multi-tenant workloads),
emphasizing process over final output, on a subtle pathway motif.

Section 6 – Impact & Stakeholder Value:
short statements with three small icons — cloud storage rack, embedded gateway board, smartphone —
on instant, isolated tenant deletion in encrypted storage.

Footer: student info, "Student-led systems thinking with LLM assistance", QR code placeholder linking to GitHub,
subtle university branding.

Overall style: academic conference poster aesthetic mixed with modern tech one-pager,
trustworthy, high legibility even when scaled, no clutter, publication-quality,
consistent eight-color palette for key domains, ultra high resolution, balanced composition,
professional lighting, no text distortion.
ultra high resolution, 8k, sharp focus, academic aesthetic, clear visual hierarchy, ample negative space,
consistent color grading, no text errors, publication-ready research showcase
```

## 섹션별 보조 Image Prompt (개별 시각 요소 생성 후 합성)
### 시스템 다이어그램 (섹션 3)
"Clean technical block diagram, modern flat style, five rounded blocks in a left-to-right row representing tenants, dispatch, placement, encryption engine and zoned SSD, with a reclaim block below connected by thin arrows, the placement module highlighted in accent blue with a soft glow, white background, blue accent, high clarity, suitable for A3 research card, ample label space, no text in the image itself, clean vector-like precision, crisp edges, ultra high resolution"
> 블록 이름 정확성이 필요하면 이 보조 이미지 대신 **원고 그림 1**을 벡터로 넣는다.

### 섞임 vs 순수 비교 (섹션 2·4)
"Two small side-by-side grids of fourteen tall vertical storage zone columns, left grid filled with a random mosaic of eight muted colors, right grid where every column holds blocks of a single muted color, clean white background, thin accent blue outline around the right grid, minimal flat illustration, academic figure style, no text in the image itself, crisp edges, ultra high resolution"

### 결과 비교 그래프 (섹션 5)
"Minimal scientific horizontal bar chart comparing two bars, a long gray bar for the baseline and a very short blue bar for the proposed method, clean white background, high readability, academic figure style, generous space for axis labels and values to be added later, no text in the image itself, crisp edges"
> 실제 값(7.50 s vs 0.09 s, 8.16 vs 0 B/B)은 디자인 도구에서 직접 그려 정확도를 보장한다.

### 성장 경로 배경 (섹션 6)
"Subtle, calm background element for growth section, soft geometric stepping-block pathway rising from lower left to upper right in very light university blue, does not distract from text, professional and encouraging tone, no text in the image itself"

## LLM 사용 방법 (XLO-ZNS)
1. 위 8개 섹션 표가 논문·발표자료와 일치하는지 학생과 확인한다(섹션 1의 학생 정보는 확정, 섹션 6 성장 경로·섹션 8 Co-work 표기도 확정).
2. 마스터 Image Prompt로 **레이아웃 시안(배경·구획·아이콘)**을 생성한다.
3. 이미지 생성 모델은 긴 문장·숫자를 정확히 그리지 못하므로, **모든 제목·문구·수치는 디자인 도구(Canva, Figma, PowerPoint 등)에서 텍스트 레이어로 올린다.** 마스터 프롬프트의 따옴표 문구는 배치 위치를 지정하는 용도다.
4. 시스템 블록도는 원고 그림 1, 결과 그래프는 실제 값으로 직접 그린 차트를 합성한다.
5. QR 코드는 GitHub URL로 생성해 Footer 지정 영역에 넣는다.
6. 완성본을 A3 PDF(인쇄) + PNG(웹·모바일)로 내보낸다.

## 품질 강제 키워드 (모든 프롬프트 끝에 추가)
"ultra high resolution, 8k, sharp focus, academic aesthetic, clear visual hierarchy, ample negative space, consistent color grading, no text errors, publication-ready research showcase"

## 최종 점검 리스트
- [ ] 8개 섹션이 모두 채워졌는가 (특히 성장 경로를 학생이 직접 확인했는가)
- [ ] 수치가 논문 표와 일치하는가 (112×, 98.6%, 0 vs 8.16 B/B, 0.09 s vs 7.50 s, 1클록·480,000)
- [ ] "시뮬레이션 결과" 표기가 결과 섹션에 있는가
- [ ] 키 도메인 8색 팔레트가 발표자료·영상과 같은가
- [ ] QR이 정상 동작하는가

* LLM은 이 지시어를 이용하여, 이현창 학생의 연속된 Q&A, 논문, 발표자료 중 하나 이상을 검토하여 XLO-ZNS의 제안(키 도메인 순도와 퇴역 비용 제거)이 강조되는 기술 카탈로그 command prompt를 완성한다. 생성된 프롬프트 세트로 **레이아웃·스타일·톤이 통일된** A3 기술 카드를 생성하며, 품질을 높이기 위해 추가 정보가 필요하면 학생에게 연속된 Q&A를 가이드하여 완성한다.

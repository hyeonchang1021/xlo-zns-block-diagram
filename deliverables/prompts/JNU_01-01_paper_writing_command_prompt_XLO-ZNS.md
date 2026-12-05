# LLM 논문 생성 Command Prompt — XLO-ZNS 맞춤판
- Title : LLM 논문 생성 Command Prompt (XLO-ZNS 맞춤판)
- Author : Lucas.Cheolmin Han
- Collaborator : WJ.ZEN
- Student : 이현창 (Hyeonchang Lee)
- Date Create : 20261202
- Date Fixed : 20261205
- 질문 ID : 20261205claudeXLOZNSQ01 (이 파일 생성) → 논문 생성 요청 시 20261205claudeXLOZNSQ02부터 사용
- Status : Continue
---
# LLM 논문 작성 지시어 (학부 전공 프로젝트용 IEEE 스타일) — XLO-ZNS

## 목적
학생(이현창)의 연구 「XLO-ZNS: Key-Domain-Aware Zone Placement for Encrypted Zoned Namespace SSDs」(현재본: 단일 컬럼 31쪽, 2026년 11월판 PDF `XLO-ZNS_이현창.pdf`)를 **IEEE Transactions 2단 컬럼 형식**의 규격화된 논문으로 재구성한다.
첨부 IEEE 샘플(AxBMs, 2021)의 목차 구조·레이아웃 규격을 준수하되, 섹션 이름과 비교 지표는 아래에 정한 XLO-ZNS용 매핑을 따른다.
모든 레이아웃 규칙은 반드시 준수하며, 위배 시 자동 수정 또는 [레이아웃 수정 필요] 표시를 한다.

> **주의 (원고와 템플릿의 차이)**
> 1. 현재 원고는 ACM 형식(1~9절 + 부록 A~D)이다. IEEE 구조(I~VI + 부록)로 옮기면서 **수치·주장은 한 글자도 새로 만들지 않는다.** 모든 수치는 현재 원고의 표 2~17 값을 그대로 쓴다.
> 2. 템플릿의 "B. Partial Product 설계"는 곱셈기 샘플용 항목이므로, XLO-ZNS에서는 아래 III-B(미스핏 규칙·캡 규칙)로 대체한다.
> 3. 비교 지표 Area/Delay/Power/MRED는 XLO-ZNS 지표(B_k, 쓰기 증폭, 장치 이용률, P99, 순도, 부수 재배치량, 퇴역 시간, LUT/클록)로 대체한다.
> 4. 31쪽 단일 컬럼 원고는 IEEE 2단으로 약 14~16쪽 분량이 된다. 학회(conference) 모드를 택하면 대폭 압축이 필요하므로 기본값은 **journal 모드**로 하고, 학생에게 목표 투고처를 먼저 확인한다.

## 공통 입력 필드 (XLO-ZNS 값으로 채움)
| 필드 | 값 | 상태 |
|---|---|---|
| title_en | XLO-ZNS: Key-Domain-Aware Zone Placement for Encrypted Zoned Namespace SSDs | 확정 |
| title_ko | XLO-ZNS: 암호화 ZNS SSD를 위한 키 도메인 인지 구역 배치 | 확정 (국문판 원고 제목과 동일) |
| student_info | 이현창 / 학번 230681 / 교과목 기초마이크로프로세서 / 2026년 2학기 / 전남대학교 전자통신공학과 / 지도교수 한철민 교수 | 확정 |
| abstract_en | 아래 "초록 초안" 참조 (원고 초록 약 270단어 → 150~200단어로 압축 필요) | 초안 |
| abstract_ko | 아래 "초록 초안" 참조 (400~500자) | 초안 |
| keywords | Zoned namespace SSD; NVMe; data-at-rest encryption; AES-XTS; zone placement; cryptographic erase (6개) | 확정 (원고의 "tail latency"는 6개 제한으로 제외) |
| industry_issue | 멀티테넌트 스토리지에서 저장 데이터 암호화는 필수가 되었고, 테넌트별 키가 늘고 있다(NVMe Key Per I/O, Linux inline encryption). ZNS SSD에서는 어떤 키 도메인이 한 구역을 공유할지를 호스트가 정하지만, 이를 의도적으로 결정하는 ZNS 스케줄러는 보고된 바 없다. | 원고 1절 |
| problem_statement | 가장 덜 찬 구역에 쓰는(oblivious) 스케줄러는 모든 테넌트를 모든 구역에 섞는다(배치당 키 도메인 경계 0.8259, 단일 클래스 구역 0.2%). 테넌트 키를 파기(cryptographic erase)해도 암호문과 공간은 구역 리셋 시에만 회수되므로, 8개 중 1개 테넌트 퇴역 시 241/256 구역을 비워야 하고 퇴역 1바이트당 다른 테넌트 데이터 8.16바이트를 재배치하며 7.50 s가 걸린다. | 원고 1, 5.9절 |
| solution_process | ① 키 도메인 경계 B_k 정의 ② 4단계(tier) 배치 규칙 ③ 미스핏 처리 2가지 해석(strict fit / finish on misfit) ④ 모든 정책 공통 open-set·reclaim 규율 ⑤ 캡 규칙(클래스당 열린 구역 1개) + idle-zone 계수 ⑥ reset-aware hold ⑦ 1클록 Verilog 결정 경로(Zynq PS/PL 분할) | 원고 3, 5.6, 5.10, 6절 |
| key_results | 아래 "핵심 수치 표" 참조 | 원고 표 2·3·7·8·9·13 |
| limitations_future | 시뮬레이션 전용, 엔진 구조 가정, 합성 워크로드, 퇴역 실험 1회, 단일 저자·단일 시뮬레이터, RTL 보드 미구동, 캡 규칙 RTL 미구현 / 향후: Zynq PL AES-XTS 컨텍스트 적재 측정, 테넌트 연속 입퇴장 트레이스, ConfZNS++ 재현, 캡 규칙 RTL화 | 원고 8, 9절 |
| github_dashboard_url | https://github.com/hyeonchang1021/xlo-zns-block-diagram | 확정 |
| references | 현재 원고 [1]~[53] (저자명 알파벳순) → IEEE 규칙에 따라 **본문 첫 인용 순서로 재번호** 필요 | 변환 필요 |
| media_assets | 그림 1~9, 표 1~17, 식 (1)~(11) — 아래 "미디어 자산 배치표" 참조 | 확정 |

### 핵심 수치 표 (본문·초록·비교표에 쓸 값 — 이 값 이외의 수치 생성 금지)
| 항목 | SECURE-NAIVE | XLO-ZNS strict fit | XLO-ZNS finish on misfit | 출처 |
|---|---|---|---|---|
| 배치당 B_k | 0.8259 | 0.0811 (÷10) | 0.0074 (÷112) | 표 2·3 |
| 장치 이용률 | 0.742 | 0.694 (−6.5%) | 0.732 (−1.5%) | 표 2·3 |
| 쓰기 증폭(WA) | 2.524 | 2.452 (−2.9%) | 2.595 (+2.8%) | 표 2·3 |
| P99 append 지연 | 3.13 ms | 3.31 ms (+5.6%) | 3.37 ms (+7.5%) | 표 2·3 |
| 단일 클래스(순수) 구역 | 0.2% | 15.2% | 98.6% | 표 7 |
| 부수 재배치량(collateral, B/B) | 7.46 | 1.96 | 0.01 | 표 7 |
| 테넌트 퇴역: 암호문 보유 구역 | 241 | 80 | 23 | 표 8 |
| 테넌트 퇴역: 실제 재배치(B/B) | 8.16 | 2.39 | 0.00 | 표 8 |
| 테넌트 퇴역: 마지막 리셋까지 | 7.50 s | 2.18 s | 0.09 s | 표 8 |

추가 수치: 소프트웨어 AES-256-XTS 키 설정 0.076 µs(AES-NI)~0.137 µs(표 4) / τ_sw 0.25~128 µs 스윕에서 XLO-ZNS 장치 이용률 0.731~0.737로 평탄(그림 3) / WA 변화 −38.9%(ω=0.25)~+9.7%(κ=0) / MOR=28에서 +27.7% → 캡 규칙+idle-zone 계수로 −3.8%(표 9) / 기본 구성에서 캡+idle 계수 WA −4.0±0.7% / reset-aware hold 적용 시 SECURE-NAIVE(hold 없음) 대비 P99 −0.10±0.02 ms(strict)·−0.06±0.02 ms(finish), 캡+idle 계수+hold 조합에서는 같은 hold의 SECURE-NAIVE 대비 −0.09±0.04 ms / RTL: 1클록, 480,000 결정 불일치 0, iCE40 HX8K 3,619 셀·10.21 MHz(약 98 ns), Zynq UltraScale+ 매핑 2,556 LUT·757 FF(표 13).

> **수치 인용 규칙**: B_k 감소 배수는 반드시 미스핏 규칙과 함께 쓴다("finish on misfit에서 112배"). 이용률·append 절감은 반드시 "zone-bound 엔진, τ_sw = 8 µs 가정"을 붙인다. 모든 성능 수치는 "시뮬레이션 결과"임을 밝힌다.

### 초록 초안
**abstract_en (약 190단어, 단일 문단, 수식·인용 없음)**
Zoned Namespace (ZNS) SSDs move data placement and reclamation to the host. When the device encrypts data at rest under per-tenant keys, host placement decides which key domains share a zone, and therefore what it costs to retire a tenant: destroying its key erases the data cryptographically, but its ciphertext and space are released only when every zone holding them is reset. We present XLO-ZNS, a four-tier placement rule that binds each open zone to one key domain. In a discrete-event simulator in which all policies share one open-zone and reclaim discipline, XLO-ZNS reduces key-domain crossings by a factor of 10 or 112, depending on how a batch that does not fit its zone is handled, and leaves 98.6% of zones holding a single tenant's data. When one of eight tenants is retired, an oblivious scheduler relocates 8.16 bytes of other tenants' data per retired byte over 7.50 s; under XLO-ZNS nothing is relocated and the last zone is reset after 0.09 s. Key-reload savings appear only for zone-bound engines with slow reloads, the effect on write amplification ranges from −38.9% to +9.7% with the workload, and P99 latency remains bounded by zone resets. A one-cycle Verilog decision path is verified over 480,000 decisions.

**abstract_ko (약 480자)**
ZNS SSD는 데이터 배치와 회수를 호스트로 옮긴다. 장치가 테넌트별 키로 데이터를 암호화하면, 호스트의 배치가 어떤 키 도메인들이 한 구역을 공유할지를 정하고, 그에 따라 테넌트 퇴역 비용이 정해진다. 키를 파기하면 데이터는 암호학적으로 소거되지만, 암호문과 공간은 그 데이터를 담은 구역이 리셋되어야 회수된다. 본 논문은 열린 구역 하나를 키 도메인 하나에 묶는 4단계 배치 규칙 XLO-ZNS를 제안한다. 모든 정책이 같은 회수 규율을 쓰는 시뮬레이션에서 XLO-ZNS는 키 도메인 경계를 10배 또는 112배 줄이고, 구역의 98.6%가 한 테넌트의 데이터만 담게 한다. 테넌트 8개 중 1개를 퇴역시킬 때 기존 스케줄러는 퇴역 1바이트당 다른 테넌트 데이터 8.16바이트를 7.50초 동안 재배치하지만, XLO-ZNS는 재배치 없이 0.09초 만에 마지막 구역을 리셋한다. 결정 경로는 Verilog로 1클록에 동작한다.

## 고정 섹션 구조 (IEEE 샘플 목차 준수 — XLO-ZNS 매핑)
1. 제목 (Title)
2. 저자 정보 (Authors) – Hyeonchang Lee (학번 230681), Department of Electronic Communication Engineering, Chonnam National University; 지도교수 Cheolmin Han (각주)
3. 초록 (Abstract) – 150~200단어(국문 400~500자), 단일 문단, 수식·그림·참고문헌 금지
4. 색인어 (Index Terms) – 위 6개
5. **I. 서론 (Introduction)**
6. **II. 문제 정식화 (Problem Formulation)**
7. **III. 제안 설계 (Proposed Designs)**
   - A. 시스템 구성 및 핵심 배치 규칙 (System Configuration and Four-Tier Placement Rule)
   - B. 미스핏 처리와 캡 규칙 (Misfit Handling and the Capped Rule) ← 템플릿의 "Partial Product 설계" 대체
   - C. 회수 통합: Reset-Aware Hold (Reclaim Integration)
   - D. 1클록 하드웨어 결정 경로 (One-Cycle Hardware Decision Path on Zynq UltraScale+)
8. **IV. 평가 및 비교 (Evaluation and Comparison)**
9. **V. 사례 연구 (Case Study): 키 도메인 퇴역(Retiring a Key Domain)과 적용 범위**
10. **VI. 결론 (Conclusion)**
11. 참고문헌 (References)
12. 부록 A~H (아래 "부록" 항목)

### 섹션별 내용 매핑 가이드 (원고 절 → IEEE 섹션)
| IEEE 섹션 | 가져올 원고 내용 | 핵심 요소 |
|---|---|---|
| I. Introduction | 1절 전체 | 산업 이슈 → 배치가 퇴역 비용을 정한다는 관찰 → purity의 4가지 소비처(퇴역·키 재적재·압축·꼬리 지연) → Positioning(그림 1) → 기여 목록 |
| II. Problem Formulation | 2.1~2.5절 + 3절 앞부분 | A. ZNS와 MOR/MAR, 상용 장치 기하(ZN540: 14 active, PM1731a: 384 active) B. 키 도메인·키 전환·세 엔진 구조(zone-bound / single-context / key-indexed) C. 구역 단위 리셋과 cryptographic erase(NIST SP 800-88) D. 정의: B_k, 순수 구역, 서비스 모델 식 (1) E. 선행연구와의 위치(표 1) |
| III-A | 3.2절(4단계 규칙), 3절 open-set 규율, 그림 1·2 | 정확한 키 도메인 구역 → 미결합 구역 → 같은 클래스 이전 epoch 구역 → 가장 덜 찬 구역 |
| III-B | 3.2절 미스핏 두 해석, 5.10절 캡 규칙·idle-zone 계수 | strict fit vs finish on misfit, 클래스당 열린 구역 1개 캡, 미기록 열린 구역을 free로 계수 |
| III-C | 5.6절 remedy | 다음 희생 구역의 재배치를 진행 중 리셋 완료까지 보류 |
| III-D | 6.1~6.4절, 그림 8·9, 표 12·13 | PS/PL 분할, FOM/LEGACY 파라미터, 1클록 결정, 480,000 결정 검증, 합성 결과 |
| IV. Evaluation | 4절(방법론) + 5.1~5.7, 5.10~5.12절 | 설정, 동작점(표 2·3), 크로싱 비용(표 4, 그림 3), 엔진별(표 5), 압축(그림 4, 표 6), 꼬리 지연(식 (2), 그림 5·6), 정적 할당 비교(표 9), 첫 구현과의 비교(표 11) |
| V. Case Study | 5.8·5.9절 + 7절 | 순도 스냅샷(표 7), 퇴역 실험(표 8, 그림 7), 적용 범위(표 14) |
| VI. Conclusion | 8·9절 + Artifact | 요약, 한계, 향후 4개 과제, GitHub 링크 |

## 레이아웃 준수 지시어 (필수 – 2단 컬럼 완전 자동 레이아웃)
- **용지 및 형식**: US Letter 또는 A4, IEEE 2단 컬럼 형식 강제. 컬럼 폭 = 3.5인치(88.9 mm), 컬럼 간 간격 ≈ 0.24인치.
- **여백**: 상단 0.75인치, 하단 1인치, 좌우 0.625~0.75인치. 모든 요소가 여백을 침범하지 않도록 할 것.
- **폰트**: 제목 24 pt 중앙 / 저자 11 pt 중앙 / 본문 10 pt Times 계열, 양쪽 정렬, 첫 줄 들여쓰기 / 초록·색인어 9~10 pt / 캡션·참고문헌 8 pt
- **그림 위치 및 삽입**: 컬럼 상단 또는 하단 배치(중간 삽입 금지). 단일 컬럼 그림 폭 ≤ \columnwidth, 전체 폭 그림은 figure*(폭 ≤ 7.16인치). 캡션은 그림 아래 "Fig. 1. 설명" 문장형. 본문에서 "Fig. 1 shows …"로 반드시 인용.
- **표 위치 및 삽입**: 캡션은 표 위 "TABLE I. 설명"(로마 숫자). 폭 ≤ 컬럼 폭, 셀 폰트 8~9 pt, 넓은 표는 table*.
- **수식**: 컬럼 중앙 정렬, 우측 (1), (2) 번호, 컬럼 초과 시 줄바꿈(split/multline). 변수 이탤릭, 함수명 로만(예: T_sec의 "sec"는 로만). 본문 인용 "as shown in (1)".
- **마지막 페이지**: 두 컬럼 길이 균형.
- **한국어판**: 동일 크기·여백·컬럼 규칙, 명조계 폰트(Noto Serif CJK KR 등). 용어는 국문판 원고와 동일하게 zone=구역, retire=퇴역, purity=순도, reclaim=회수를 쓴다.

### 미디어 자산 배치표 (원고 → IEEE 번호, 배치 환경)
| 원고 | IEEE 번호(제안) | 내용 | 환경 | 위치 |
|---|---|---|---|---|
| 그림 1 | Fig. 1 | 암호화 ZNS 쓰기 경로에서 XLO-ZNS의 위치 | figure* | I 또는 II |
| 그림 2 | Fig. 2 | 원 설계(보조 메커니즘 점선) | figure (축소) 또는 부록 E로 이동 | III-A |
| 그림 9 | Fig. 3 | 결정 경로 논리 블록도 | figure* | III-D |
| 그림 8 | Fig. 4 | Zynq 대상 시스템(PS/PL) | figure* | III-D |
| 그림 3 | Fig. 5 | τ_sw 스윕 | figure | IV |
| 그림 4 | Fig. 6 | ω·κ에 따른 WA·이용률 | figure* | IV |
| 그림 5 | Fig. 7 | 꼬리 지연 결정 요인 / hold | figure* | IV |
| 그림 6 | Fig. 8 | 부하 스윕 | figure* | IV |
| 그림 7 | Fig. 9 | 키 도메인 퇴역 과정 | figure* | V |
| (신규 제안) | Fig. 10 | 순도–WA 트레이드오프(Pareto형) 산점도: x=collateral(B/B, log), y=WA 변화(%), 정책별 점(N, S, F, capped+idle, static, lifetime oracle) | figure | IV 끝 또는 V. **데이터는 표 7·9에 이미 있음, 새 수치 생성 금지** |
| 표 1 | TABLE I | 선행 시스템 헤드라인 비교 | table* | II-E |
| 표 2·3 | TABLE II·III | 동작점 결과·변화율 | table / table | IV |
| 표 4 | TABLE IV | 소프트웨어 키 전환 비용 | table | IV |
| 표 5 | TABLE V | 엔진별 키 컨텍스트 이벤트 | table | IV |
| 표 6 | TABLE VI | 기하·워크로드 민감도 | table* | IV |
| 표 9 | TABLE VII | 정적 할당·캡 규칙·idle 계수 | table* | IV |
| 표 10 | TABLE VIII | 무엇을, 어떤 조건에서 주는가 | table* | IV 끝 |
| 표 11 | TABLE IX | 첫 구현과의 비교 | table* 또는 부록 | IV |
| 표 7·8 | TABLE X·XI | 순도 스냅샷, 퇴역 실험 | table* | V |
| 표 14 | TABLE XII | 적용 범위 | table* | V |
| 표 12·13 | TABLE XIII·XIV | PS/PL 분할, RTL 결과 | table / table | III-D |
| 표 15~17 | 부록 표 | SMT 비용, 결함 주입, 절제 실험 | table | 부록 G·H |
| 식 (1) | (1) | 암호화 쓰기 서비스 시간 T_sec | split 필요 가능 | II-D |
| 식 (2) | (2) | 리셋 duty cycle δ = n_r τ_r / T, 기준 δ < 1−p | equation | IV |
| 식 (3)~(11) | (3)~(11) | 원 설계 보조 메커니즘 | 부록 E~G | 부록 |

## LLM 생성 참조 규칙 (강제)
1. 입력 필드를 위 섹션에 정확히 매핑하라. Proposed Designs는 반드시 A/B/C/D로 분할하라.
2. **그림/표/수식 자동 처리**: 위 배치표에 따라 번호를 다시 매기고, 모든 요소의 폭을 컬럼 폭 이하로 강제(초과 시 축소 또는 * 환경). 위치는 컬럼 상·하단.
3. 레이아웃 위배 요소는 스스로 수정하거나, 불가 시 [레이아웃 수정 필요: 항목명] 표시.
4. 최종 출력은 IEEE 2단 컬럼 형식의 완성 논문.
5. 문체는 원고의 객관적 문체를 유지한다. "산업 이슈 → 문제 정의 → 제안 설계 → 평가 → 사례 연구 → 결론" 흐름 유지.
6. 생성 후 레이아웃 준수 여부를 점검하고 위배 목록을 출력하라.
7. **영문판을 먼저 완성**하고, 확정 후 국문판을 생성하도록 순차 가이드한다(국문판은 기존 국문 원고 용어를 따른다).
8. **원고에 없는 수치·실험·인용을 만들지 말 것.** 원고의 "부정적 결과"(P99 미개선, 재적재 절감의 엔진 의존성, WA 부호의 워크로드 의존성)를 삭제하거나 약화하지 말 것 — 이 논문의 신뢰성 근거다.

## 선행 연구 대비 차별성 강조 및 시각화 기법 (XLO-ZNS용)
- **비교 표 1 — 동작점 (TABLE III 형태)**: 열 = BASE-ZNS / SECURE-NAIVE / XLO-ZNS strict / **XLO-ZNS finish(음영)**. 행 = B_k per batch, 장치 이용률, append 이용률, WA, P99, P99.9, 리셋 수. 8 seeds 평균 ± 95% 반폭.
- **비교 표 2 — 순도와 퇴역 비용 (TABLE X·XI 형태)**: 행 = SECURE-NAIVE / strict / **finish(음영)** / static allocation, 열 = 순수 구역(%), collateral(B/B), 암호문 보유 구역 수, 재배치(B/B), 마지막 리셋까지(s).
- **비교 표 3 — 선행 시스템 위치 (TABLE I)**: eZNS, ZNSFQ, ZINC, WALTZ, CAZA, SepBIT, AutoStream과 "무엇을 결정하는가" 열로 비교. **순위 비교가 아님**을 캡션에 명시(기준선·플랫폼·통계가 다름).
- **그림**: (a) 퇴역 과정 그림(Fig. 9)에서 "XLO-ZNS는 재배치 0, 0.09 s"를 캡션에 명시 (b) τ_sw 스윕(Fig. 5)에서 "XLO-ZNS는 0.25~128 µs 전 구간에서 평탄" (c) 신규 Pareto형 산점도(Fig. 10)에서 "순도를 얻으면서 WA 손해를 캡 규칙으로 상쇄" 표시.
- **본문 인용 문장 템플릿**:
  - "Table III shows that, under finish on misfit, XLO-ZNS reduces key-domain crossings from 0.8259 to 0.0074 per batch, a 112-fold reduction over SECURE-NAIVE."
  - "Table XI shows that retiring one of eight tenants requires relocating 8.16 bytes of other tenants' data per retired byte under SECURE-NAIVE, and none under XLO-ZNS, whose last affected zone is reset after 0.09 s instead of 7.50 s."
  - "Fig. 5 illustrates that XLO-ZNS is insensitive to the per-crossing cost over a 512-fold range, whereas SECURE-NAIVE overtakes it in device utilisation only below 4–8 µs."
- **차별성 서술의 한계선**: "테넌트를 다른 erase 단위에 분리하는 것"은 새로운 것이 아니다(multi-stream, FDP, 구역 1개/테넌트 정적 할당). 차별성은 ① 암호화 장치에서 그 분리가 무엇을 사고 무엇을 치르는지의 정량 분석, ② 테넌트 수 > 열린 구역 수일 때도 동작하는 규칙(16 도메인/14 구역에서 collateral 16.45 → 1.80 B/B)으로 서술한다.

## 참고문헌 작성 및 본문 인용 규정
- IEEE 스타일, 본문 **첫 인용 순서**로 [1], [2]… 재번호(현재 원고는 알파벳순이므로 반드시 재정렬).
- 형식 예시 (원고의 실제 문헌으로):
  - 학회: [x] M. Bjørling *et al.*, "ZNS: Avoiding the block interface tax for flash-based SSDs," in *Proc. USENIX ATC*, 2021, pp. 689–703.
  - 저널: [x] P. Desnoyers, "Analytic models of SSD write performance," *ACM Trans. Storage*, vol. 10, no. 2, pp. 8:1–8:25, 2014.
  - 표준/웹: [x] NVM Express, Inc., "NVM Express Zoned Namespace Command Set Specification, Revision 1.2," 2024.
  - 웹: [x] The Linux Kernel Documentation, "Inline encryption," [Online]. Available: https://docs.kernel.org/block/inline-encryption.html
- 저자 3인 이상은 et al. 가능. 실제 인용된 문헌만 포함. arXiv 프리프린트(CertiFlash)는 "arXiv preprint" 표기.
- 본문 인용: "eZNS [x], ZNSFQ [y], and ZINC [z] decide when and how widely to dispatch." 연속 번호는 [1]–[3]으로 축약.

## 추가 주의 및 강조 사항 (논문 완성도 향상)
- **기여 명시**: 서론 말미에 "The main contributions of this work are:" 번호 목록. 원고의 7개 기여를 5개 내외로 압축하되 수치는 유지:
  1) B_k 정의와 4단계 배치 규칙 (크로싱 10×/112× 감소)
  2) 키 재적재 절감의 범위 확정 (소프트웨어 0.08–0.14 µs, 엔진 구조 의존)
  3) 압축(WA)에 도움이 되는 조건과 캡 규칙+idle 계수 (MOR=28에서 +27.7% → −3.8%)
  4) 꼬리 지연 기준(δ < 1−p)과 reset-aware hold
  5) 키 도메인 퇴역 비용 측정 (8.16 B/B·7.50 s → 0·0.09 s)과 정적 할당 대비 규칙의 기여
  6) 1클록 Verilog 결정 경로 (480,000 결정 검증, 합성)
- **객관성**: "우수한/획기적인" 금지. 원고처럼 "어디서는 효과가 없다"를 그대로 기술.
- **재현 가능성**: 시뮬레이터(Python 681줄 이산사건), 시드 수(동작점 8, 스윕 5), 907회 실행 중 제외·플래그 기준, Verilator 5.48 / Yosys 0.70 / nextpnr 0.11, OpenSSL 3.0 측정 환경, GitHub 링크를 명시.
- **한계 솔직성**: 원고 8절의 7개 한계를 VI에 요약 유지. 학부 연구로서의 한계(단일 저자, 독립 재현 없음)를 명시.
- **일관성**: 정책명 BASE-ZNS / SECURE-NAIVE / XLO-ZNS(strict fit, finish on misfit) / lifetime oracle / static allocation, 기호 B_k, τ_sw, τ_r, MOR, MAR, ω, κ, δ. 단위 µs, ms, s, MiB, GiB, bytes per byte. 약어(ZNS, MOR, MAR, WA, XTS, RTL, PS, PL) 첫 사용 시 정의.
- **초록 품질**: 문제–방법–결과–기여를 한 문단으로. 위 초안 사용.
- **그림/표 자기설명성**: 캡션에 정책 약어(N/S/F), 시드 수, 구간(95%), 가정(τ_sw=8 µs, zone-bound) 명시.
- **최종 점검 리스트**: ① 모든 그림/표 본문 인용 ② 참고문헌 첫 인용 순 번호 일치 ③ 컬럼 폭 준수 ④ 기여 명확성 ⑤ 수치가 원고 표와 일치 ⑥ B_k 배수 옆에 미스핏 규칙 표기.

## 부록 (투고 전 신뢰성 검증용)
부록은 부록 A, B, C… 로 표기한다. **원고의 기존 부록 A~D는 E~H로 재표기**한다.
- **부록 A – Tools 및 실험 환경**: Python 이산사건 시뮬레이터(681줄), 907회 실행 구성, OpenSSL 3.0 / Intel Xeon 2.3 GHz VM(키 전환 측정), Verilog-2005 263줄, Verilator 5.48, Icarus Verilog 12.0, Yosys 0.70/0.33, nextpnr-ice40 0.11/0.6, 대상 보드 ZCU106(XCZU7EV) + FPGA Drive FMC Gen4, Raw Data·스크립트 위치, GitHub 링크.
- **부록 B – 사용자(학생)와 LLM의 역할 및 협업 단계**: 학생 = 문제 정의(키 도메인이 구역을 공유한다는 관찰), 시스템 개입 지점(배치 계층) 선정, 시뮬레이터 작성·실행, Verilog 구현, 결과 해석, 교수 피드백 반영 결정. LLM = 문헌 구조화, 원고 검수·교정, 형식 변환 보조. Co-work / Cooperation / Resonance / Co-evolution 4단계 중 현재 위치를 학생이 직접 기술.
  > ✅ 확정(20261205): 부록 B는 **교내 검증본에만** 넣고 **투고본에서는 제거**한다(투고 원고의 AI 언급 삭제 결정 유지).
- **부록 C – 논문 완성도 Class(1~10) 및 SWOT**: LLM이 근거와 함께 현재 Class를 제시(학생 확인).
  - SWOT 초안(학생 검토용): S = 모든 수치 재생성 가능한 시뮬레이터·RTL 공개, 부정적 결과까지 정량화, 퇴역 비용이라는 새 측정 축 / W = 시뮬레이션 전용, 합성 워크로드, 단일 저자, 보드 미구동 / O = NVMe Key Per I/O·Zoned UFS 확산, NIST SP 800-88r2의 cryptographic erase 인정 / T = 정적 할당(구역 1개/테넌트)으로 같은 순도를 얻는 반론, 키 색인형 엔진이 재적재 절감을 무상 제공.
  - 개선 방향: Zynq PL AES-XTS 컨텍스트 적재 측정, 트레이스 기반 테넌트 입퇴장, ConfZNS++ 재현, 캡 규칙 RTL화.
- **부록 D – 핵심 용어 정의**: Zone, ZNS, MOR/MAR, Zone Append, Reset, Finish, 키 도메인(클래스+키 epoch), B_k, 순수 구역, collateral, cryptographic erase, AES-XTS, key schedule/context, zone-bound / single-context / key-indexed 엔진, write amplification, reclaim, misfit(strict fit/finish on misfit), capped rule, idle-zone accounting, reset duty cycle δ, ω(working-set fraction), κ(class–lifetime coupling).
- **부록 E~H – 원 설계의 보조 메커니즘** (원고 부록 A~D): 구역 상태 예측(DTMC), B_k 안정성 상한(P–K 공식), SMT 승인 검사, 절제 실험. "첫 구현 측정값을 인용"했음을 유지.

## LLM이 논문 생성 전에 학생에게 먼저 물어볼 것
1. ~~학번, 학과, 교과목명, 지도교수~~ → 확정: 230681 / 전자통신공학과 / 기초마이크로프로세서 / 한철민 교수
2. 목표 형식: IEEE journal(Transactions) 모드 / conference 모드(대폭 압축) 중 무엇인가?
3. ~~부록 B 처리~~ → 확정: 교내 검증본에만 포함, 투고본에서 제거
4. 그림 원본 파일(PNG/PDF/TikZ) 위치 — GitHub 저장소의 블록도·회로도를 그대로 쓸 것인가?
5. 신규 Pareto형 산점도(Fig. 10)를 추가할 것인가? (추가 시 표 7·9 값만 사용)
6. 영문판 확정 후 국문판을 만들 때 기존 국문 원고(2026-12-01판)의 문장을 재사용할 것인가?

<br>

* LLM은 이 지시어를 따라, 이현창 학생의 XLO-ZNS 원고와 이전 연속된 Q&A를 정리하여, IEEE 논문 양식 기준과 본 문서의 구조·레이아웃으로 일관되게 생성하고, 선행 연구 대비 차별성(키 도메인 순도와 퇴역 비용)을 시각적으로 강조하여 논문 생성을 완료한다. 논문 생성 완료 및 품질을 높이기 위해 요구되는 정보가 있다면, LLM은 위 질문 목록부터 학생에게 연속된 Q&A로 가이드한다.

# LLM LaTeX 논문 생성 지시어 — KD-ZNS 맞춤판
- Title : LLM LaTeX 논문 생성 지시어 (KD-ZNS 맞춤판)
- Author : Lucas.Cheolmin Han
- Collaborator : WJ.ZEN
- Student : 이현창 (Hyeonchang Lee)
- Date Create : 20261202
- Date Fixed : 20261205
- 질문 ID : 20261205claudeKDZNSQ01 (이 파일 생성) → 01-01 단계에서 확정된 논문 초안의 질문 ID를 입력 자료로 참조
- Status : Continue
---

# LLM LaTeX 논문 생성 지시어 (최종 파이널 단계용) — KD-ZNS

## 목적
`JNU_01-01_paper_writing_command_prompt_KD-ZNS.md`로 확정한 KD-ZNS 논문 초안을 IEEE 표준(IEEEtran) LaTeX 파일로 변환한다.
01-01 맞춤판의 섹션 매핑·미디어 배치표·핵심 수치 표를 그대로 따르고, IEEE 샘플(AxBMs, 2021) 구조를 준수한다.

## 입력 자료 (KD-ZNS)
- 01-01 단계에서 확정된 IEEE 구조 논문 초안 (영문판 우선)
- 현재 원고 `XLO-ZNS_이현창.pdf`(옛 이름 XLO-ZNS 시절 파일) (2026년 11월판, 31쪽) — 수치 대조 기준
- 프로젝트의 기존 LaTeX 소스: 영문 `xlo-zns-newsim-2026-11-16.tex`, 국문 `xlo-zns-ko-2026-12-01.tex` — 매크로(`\Bk`, `\tsw`, `\sys`, `\naive`, `\base`)와 TikZ 그림 재사용 가능
- media_assets: 그림 1~9(+신규 Fig. 10 선택), 표 1~17, 식 (1)~(11)
- 참고문헌 53편 (첫 인용 순으로 재번호)
- GitHub: https://github.com/hyeonchang1021/xlo-zns-block-diagram

## 출력 요구사항
- 완전한 `.tex` 파일 — **IEEEtran journal 모드 기본** (31쪽 단일 컬럼 원고 ≈ 2단 14~16쪽; conference 모드는 01-01에서 학생이 선택한 경우에만)
- Overleaf에서 컴파일 가능한 상태 (필요 패키지 포함, 그림 파일명 목록 제공)
- 2단 컬럼 자동 레이아웃, 그림/표/수식 폭 강제
- 영문판 우선 생성 → 확정 후 국문판 별도 `.tex` (XeLaTeX + kotex)

## 고정 섹션 구조 (KD-ZNS용 IEEEtran 골격)
```latex
\documentclass[journal]{IEEEtran}   % conference 모드: \documentclass[conference]{IEEEtran}
\usepackage{graphicx}
\usepackage{amsmath,amssymb}
\usepackage{cite}
\usepackage{booktabs}
\usepackage[table]{xcolor}          % 제안 열/행 음영
\usepackage{url}
\usepackage{balance}                % 마지막 페이지 컬럼 균형

% --- 원고와 동일한 매크로 (용어 일관성) ---
\newcommand{\Bk}{B_k}
\newcommand{\tsw}{\tau_{\mathrm{sw}}}
\newcommand{\sys}{KD-ZNS}
\newcommand{\naive}{\textsc{Secure-Naive}}
\newcommand{\base}{\textsc{Base-ZNS}}

\begin{document}
\title{KD-ZNS: Key-Domain-Aware Zone Placement\\ for Encrypted Zoned Namespace SSDs}
\author{Hyeonchang~Lee% 학번 230681
\thanks{H. Lee (student ID 230681) is with the Department of Electronic Communication Engineering, Chonnam National University, Gwangju, Republic of Korea. This work was conducted in the course Basic Microprocessor under the supervision of Prof. Cheolmin Han.}% TODO: 영문 과목명 공식 표기 확인
}
\maketitle

\begin{abstract}
% 01-01 맞춤판의 abstract_en (약 190단어) 그대로
\end{abstract}

\begin{IEEEkeywords}
Zoned namespace SSD, NVMe, data-at-rest encryption, AES-XTS, zone placement, cryptographic erase.
\end{IEEEkeywords}

\section{Introduction}               % 원고 1절 + 기여 목록(enumerate)
\section{Problem Formulation}        % 원고 2절 + 3절 정의
\subsection{Zoned Namespaces and Open-Zone Limits}
\subsection{Key Domains, Key Switches, and Engine Arrangements}
\subsection{Cryptographic Erase on Zoned Devices}
\subsection{Definitions and Service Model}      % B_k, 순수 구역, 식 (1)
\subsection{Related Work}                        % TABLE I
\section{Proposed Designs}
\subsection{System Configuration and Four-Tier Placement Rule}
\subsection{Misfit Handling and the Capped Rule}
\subsection{Reclaim Integration: Reset-Aware Hold}
\subsection{One-Cycle Hardware Decision Path}
\section{Evaluation and Comparison}
\subsection{Methodology and Setup}
\subsection{Key-Domain Crossings at the Operating Point}
\subsection{What a Crossing Costs and Which Engines Pay}
\subsection{Placement and Compaction}
\subsection{What Sets the Tail}
\subsection{A Static Baseline and Two Remedies}
\subsection{Comparison with the First Implementation}
\section{Case Study: Retiring a Key Domain}
\subsection{Zone Purity Snapshot}
\subsection{Retirement as a Process}
\subsection{Applicability}
\section{Conclusion}

\balance
\begin{thebibliography}{99}
% 본문 첫 인용 순서로 \bibitem{key} — 53편
\end{thebibliography}

% 부록 (투고 전 검증용, 부록 B는 투고본에서 제거)
\appendices                           % IEEEtran에서 복수 부록은 \appendices 사용
\section{Tools and Experimental Environment}
\section{Human--LLM Collaboration Process}   % 교내 검증본 전용
\section{Current Maturity Class and SWOT}
\section{Glossary of Key Terms}
\section{Zone-State Prediction}               % 원고 부록 A
\section{Key-Boundary Stability Bound}        % 원고 부록 B
\section{Formal Admission Checking}           % 원고 부록 C
\section{Ablation of the Supporting Mechanisms} % 원고 부록 D
\end{document}
```
> **원 템플릿 대비 수정점**: 원 템플릿의 `\appendix` + `\section{Appendix A: ...}`는 IEEEtran에서 "Appendix A — Appendix A: ..."처럼 이름이 중복된다. 복수 부록은 `\appendices`를 쓰고 섹션 제목에는 "Appendix A:"를 쓰지 않는다.

## 상세 생성 규칙

### 1. 구조 및 내용 매핑
- 01-01 맞춤판의 "섹션별 내용 매핑 가이드"를 그대로 따른다.
- **III. Proposed Designs**는 반드시 A/B/C/D `\subsection`으로 분할 (A 4단계 규칙, B 미스핏·캡 규칙, C reset-aware hold, D RTL).
- 4단계 규칙은 `enumerate`로 우선순위를 명시: (1) exact key domain → (2) unbound zone → (3) same class, older epoch → (4) least-full zone.
- 서론 말미에 기여 목록(`enumerate`, 6개 이내).
- 흐름: 산업 이슈 → 문제 정의 → 제안 설계 → 평가 → 사례 연구 → 결론.

### 2. 레이아웃 및 시각 자료 (강제)
- 모든 그림: `\begin{figure}[!t]` + `\includegraphics[width=\columnwidth]{...}` 또는 `figure*` + `width=\textwidth`
- 표: `\begin{table}[!t]`, 캡션 위, `booktabs`, 셀 `\footnotesize`; 6열 이상은 `table*`
- 본문 인용: `Fig.~\ref{fig:xxx}`, `Table~\ref{tab:xxx}`, `(\ref{eq:xxx})`

**그림 파일 목록 (Overleaf 업로드용, 학생이 GitHub/원고에서 추출)**
| 라벨 | 파일명(제안) | 환경 | 원고 그림 |
|---|---|---|---|
| fig:datapath | fig01_datapath.pdf | figure* | 그림 1 |
| fig:original | fig02_original_design.pdf | figure (또는 부록) | 그림 2 |
| fig:rtl | fig03_decision_path_rtl.pdf | figure* | 그림 9 |
| fig:zynq | fig04_zynq_system.pdf | figure* | 그림 8 |
| fig:tsw | fig05_tsw_sweep.pdf | figure | 그림 3 |
| fig:aging | fig06_aging_family.pdf | figure* | 그림 4 |
| fig:tail | fig07_tail.pdf | figure* | 그림 5 |
| fig:load | fig08_load_sweep.pdf | figure* | 그림 6 |
| fig:retire | fig09_retirement.pdf | figure* | 그림 7 |
| fig:pareto | fig10_purity_wa.pdf | figure | 신규(선택) — 표 7·9 값만 사용 |

### 3. 수식 (원고 식 그대로, 폭 대응)
```latex
\begin{equation}
\begin{split}
T_{\mathrm{sec}}(\ell,n) &= \underbrace{t_0+\ell/\mu_z}_{T_0(\ell)} + a_0 \\
 &\quad + c_{\mathrm{enc}}\lceil \ell/u\rceil + \tsw\, n
\end{split}
\label{eq:svc}
\end{equation}

\begin{equation}
\delta = \frac{n_r\,\tau_r}{T}, \qquad \text{placement can reach the $p$-quantile only if } \delta < 1-p
\label{eq:duty}
\end{equation}
```
- 식 (9)(B_k^tail)는 한 컬럼을 넘으므로 `multline` 또는 분수 분리. `% TODO: 컬럼 폭 확인`.

### 4. 차별성 강조 (비교 표 필수, 제안 열 음영)
```latex
\begin{table}[!t]
\caption{Operating Point: Means over Eight Seeds (Zone-Bound Engine, $\tsw=8\,\mu$s)}
\label{tab:operating}
\centering\footnotesize
\begin{tabular}{@{}l c c >{\columncolor{gray!15}}c@{}}
\toprule
Metric & \naive & \sys{} strict & \textbf{\sys{} finish} \\
\midrule
$\Bk$ per batch        & 0.8259 & 0.0811 & \textbf{0.0074} \\
Device utilisation     & 0.742  & 0.694  & 0.732 \\
Write amplification    & 2.524  & 2.452  & 2.595 \\
P99 append (ms)        & 3.13   & 3.31   & 3.37 \\
Pure zones (\%)        & 0.2    & 15.2   & \textbf{98.6} \\
\bottomrule
\end{tabular}
\end{table}

\begin{table*}[!t]
\caption{Retiring One of Eight Key Domains from a Running System (Class of Rank 4, Five Seeds)}
\label{tab:retire}
\centering\footnotesize
\begin{tabular}{@{}l c c c c c@{}}
\toprule
Policy & Zones holding ciphertext & Pure (\%) & Collateral (B/B) & Relocated (B/B) & Time to last reset (s) \\
\midrule
\naive                         & 241 & 0   & 9.57 & 8.16 & 7.50 \\
\sys{}, strict fit             & 80  & 4   & 2.50 & 2.39 & 2.18 \\
\rowcolor{gray!15}
\textbf{\sys{}, finish on misfit} & \textbf{23} & \textbf{100} & \textbf{0.00} & \textbf{0.00} & \textbf{0.09} \\
Static allocation              & 22  & 100 & 0.00 & 0.00 & 0.09 \\
\bottomrule
\end{tabular}
\end{table*}
```
- 차별성 문장 템플릿 (원 템플릿의 "previous best FPGA design" 문장 대체):
  - "Compared to the encryption-oblivious scheduler, KD-ZNS under finish on misfit reduces key-domain crossings by a factor of 112 and leaves 98.6\% of zones single-class (Table~\ref{tab:operating})."
  - "When one tenant is retired, nothing is relocated under KD-ZNS and the last affected zone is reset after 0.09\,s, against 8.16 bytes per byte and 7.50\,s for \naive{} (Table~\ref{tab:retire})."
  - "With as many open zones as tenants, the capped rule and a static allocation place every batch identically; the rule's own contribution is the case of more tenants than open zones, where with 16 domains in 14 zones it cuts collateral from 16.45 to 1.80 bytes per byte."
- 최소 1개의 결과 비교 그림: Fig. 9(퇴역 과정) 필수, Fig. 5(τ_sw 스윕) 필수, Fig. 10(순도–WA)은 선택.

### 5. 참고문헌
- IEEE 스타일, 본문 첫 인용 순 `\bibitem`, `\cite{}` 사용, et al. 규칙.
- `\bibitem` 키는 원고 저자-연도 기반으로 통일 (예: `bjorling2021zns`, `min2023ezns`, `doekemeijer2024confzns`).
- `% TODO:` 각 항목의 DOI/페이지 확인 (원고에 DOI만 있는 항목: EuroSys'25, SYSTOR'24, SYSTOR'17).

### 6. 부록 (투고 전 검증용, 최종 투고 시 B 제거)
- Appendix A: 시뮬레이터(Python 681줄, 이산사건), 907회 실행, OpenSSL 3.0(Intel Xeon 2.3 GHz VM), Verilog-2005 263줄, Verilator 5.48, Yosys 0.70, nextpnr-ice40 0.11, ZCU106/XCZU7EV + FPGA Drive FMC Gen4(설계만, 미조립), GitHub 링크
- Appendix B: 학생/LLM 역할 분담, Co-work → Cooperation → Resonance → Co-evolution 단계 (**교내 검증본 전용** — 학생은 11월 원고에서 AI 언급 삭제를 결정함)
- Appendix C: 완성도 Class(1~10) + SWOT + 개선 방향 (01-01 맞춤판 초안 사용)
- Appendix D: 핵심 용어 정의 (01-01 맞춤판 목록)
- Appendix E~H: 원고 부록 A~D (식 (3)~(11), 표 15~17), "첫 구현 측정값 인용" 문구 유지

### 7. LLM 생성 시 추가 강제 규칙
1. 입력 초안을 빠짐없이 반영하되 IEEE 문체로 정제.
2. 레이아웃 위배 가능 요소는 코드 레벨에서 방지 (`width=\columnwidth`, `table*`).
3. 생성 후 자가 점검 결과를 별도 텍스트로 출력: 그림/표 인용 여부, 참고문헌 번호 일치, 기여 목록, 컬럼 폭, **표의 모든 수치가 원고 표 2~17과 일치하는지**.
4. 영문판 기본. 국문판은 별도 `.tex`로 안내: `\documentclass[journal]{IEEEtran}` + `\usepackage{kotex}`, Overleaf 컴파일러 **XeLaTeX**, 한글 폰트 `\setmainhangulfont{Noto Serif CJK KR}`. 용어는 기존 국문 원고(구역, 퇴역, 순도, 회수) 사용.
5. 컴파일 오류 예상 부분은 `% TODO:` 주석.
6. 원고에 없는 수치·문헌을 만들지 않는다.

## 사용 예시 프롬프트 (학생 → LLM)
```
질문_ID : 20261205claudeKDZNSQ0n
첨부한 KD-ZNS IEEE 구조 초안(질문 ID 20261205claudeKDZNSQ0m에서 확정)과
원고 PDF를 바탕으로, IEEEtran journal 모드의 완전한 LaTeX 파일을 생성하라.

[확정 초안]
[media_assets: 그림 파일 목록 표]
[참고문헌 53편]

이 MD 파일의 모든 규칙을 준수하고, Proposed Designs를 A/B/C/D로 분할하며,
동작점 비교 표와 퇴역 비교 표(제안 열 음영)를 포함하고,
부록 A~D(Tools, Human-LLM 협업, Class/SWOT, 용어)와 E~H(원 설계 보조 메커니즘)를 작성하라.
```

## Overleaf 진행 가이드 (학생용)
1. Overleaf → New Project → Blank → 생성된 `.tex`를 `main.tex`에 붙여넣기
2. 위 그림 파일 목록대로 `figs/` 폴더에 그림 업로드 (`\graphicspath{{figs/}}` 추가)
3. 영문판 컴파일러 pdfLaTeX, 국문판 XeLaTeX
4. 오류가 나면 로그의 첫 오류 메시지를 그대로 LLM에게 보여주고 수정 요청
5. 결과 PDF에서 표 수치를 원고 표와 한 번 더 대조

## 최종 점검 리스트 (LLM이 생성 후 확인)
- [ ] IEEEtran 클래스 사용 (journal 기본)
- [ ] 2단 컬럼 자동 적용
- [ ] 그림/표 폭 `\columnwidth` 준수, 넓은 표는 `table*`
- [ ] 기여 리스트 존재
- [ ] 동작점 비교 표 + 퇴역 비교 표 + 차별성 문장 포함
- [ ] B_k 감소 배수마다 미스핏 규칙 표기, 이용률 절감마다 "zone-bound, τ_sw=8 µs" 표기
- [ ] 참고문헌 IEEE 스타일, 첫 인용 순 번호 일치
- [ ] `\appendices` 사용, 부록 A~D + E~H, 용어 정리, 완성도 Class(1~10), SWOT
- [ ] 컴파일 가능 상태

* LLM은 이 지시어를 따라, 연속된 Q&A와 KD-ZNS 논문 초안으로부터 IEEE 규격을 준수하는 최종 LaTeX 논문을 생성한다. LLM은 생성된 논문을 검토한 후 보완할 사항이 나타나면, 학생(이현창)에게 연속된 Q&A를 가이드하여 오류 없이 최종 논문을 완성할 수 있도록 한다.

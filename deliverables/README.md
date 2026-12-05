# KD-ZNS 결과물 모음

웹에서 보기: https://hyeonchang1021.github.io/xlo-zns-block-diagram/deliverables/

| 구분 | 파일 | 내용 | 크기 |
|---|---|---|---|
| 발표 | [`presentation/`](presentation/) | 웹 발표 (11장) — benchmark 페이지와 같은 구조. 스크롤·방향키·스페이스로 넘김 | 429 KB |
| 논문 | [`paper/KD-ZNS_IEEE_en_submission.pdf`](paper/KD-ZNS_IEEE_en_submission.pdf) | IEEE 영문 투고본 — 26쪽 | 1.3 MB |
| 논문 | [`paper/KD-ZNS_IEEE_en_internal.pdf`](paper/KD-ZNS_IEEE_en_internal.pdf) | IEEE 영문 교내 검증본 — 27쪽 · 부록 B(역할 분담) 포함 | 1.3 MB |
| 논문 | [`paper/KD-ZNS_IEEE_en_tex.zip`](paper/KD-ZNS_IEEE_en_tex.zip) | 영문 LaTeX 소스 — IEEEtran · 그림 포함 | 898 KB |
| 논문 | [`paper/KD-ZNS_IEEE_ko_submission.pdf`](paper/KD-ZNS_IEEE_ko_submission.pdf) | IEEE 국문 투고본 — 24쪽 | 1.3 MB |
| 논문 | [`paper/KD-ZNS_IEEE_ko_internal.pdf`](paper/KD-ZNS_IEEE_ko_internal.pdf) | IEEE 국문 교내 검증본 — 25쪽 · 부록 B 포함 | 1.3 MB |
| 논문 | [`paper/KD-ZNS_IEEE_ko_tex.zip`](paper/KD-ZNS_IEEE_ko_tex.zip) | 국문 LaTeX 소스 — XeLaTeX + xetexko | 903 KB |
| 카탈로그 | [`catalog/KD-ZNS_catalog_A3.pdf`](catalog/KD-ZNS_catalog_A3.pdf) | A3 기술 카드 (인쇄용) — 297 × 420 mm | 393 KB |
| 카탈로그 | [`catalog/KD-ZNS_catalog_A3.png`](catalog/KD-ZNS_catalog_A3.png) | A3 기술 카드 (웹용) — 2246 × 3174 px | 759 KB |
| 영상 | [`video/KD-ZNS_explainer_16x9.mp4`](video/KD-ZNS_explainer_16x9.mp4) | 설명 영상 — 87.1초 · 1920×1080 · 나레이션·자막 | 5.2 MB |
| 영상 | [`video/KD-ZNS_short_9x16.mp4`](video/KD-ZNS_short_9x16.mp4) | 숏폼 — 15초 · 1080×1920 · 나레이션 | 1.9 MB |
| 지시어 | [`prompts/JNU_01-01_paper_writing_command_prompt_KD-ZNS.md`](prompts/JNU_01-01_paper_writing_command_prompt_KD-ZNS.md) | 01-01 논문 작성 맞춤판 | 26 KB |
| 지시어 | [`prompts/JNU_01-02_paper_latex_conversion_command_prompt_KD-ZNS.md`](prompts/JNU_01-02_paper_latex_conversion_command_prompt_KD-ZNS.md) | 01-02 LaTeX 변환 맞춤판 | 14 KB |
| 지시어 | [`prompts/JNU_02-01_paper_presentation_command_prompt_poster_KD-ZNS.md`](prompts/JNU_02-01_paper_presentation_command_prompt_poster_KD-ZNS.md) | 02-01 발표자료 맞춤판 | 25 KB |
| 지시어 | [`prompts/JNU_03-01_paper_tech_catalog_command_prompt_KD-ZNS.md`](prompts/JNU_03-01_paper_tech_catalog_command_prompt_KD-ZNS.md) | 03-01 기술 카탈로그 맞춤판 | 12 KB |
| 지시어 | [`prompts/JNU_04-01_paper_video_command_prompt_inc_LLM_guide_v3_KD-ZNS.md`](prompts/JNU_04-01_paper_video_command_prompt_inc_LLM_guide_v3_KD-ZNS.md) | 04-01 영상 맞춤판 | 20 KB |

알아 둘 점

- 시스템 이름을 XLO-ZNS에서 KD-ZNS(Key-Domain-aware ZNS placement)로 바꿨습니다(2026-12-06). 저장소 주소는 링크가 끊기지 않도록 그대로 둡니다.
- 성능 수치는 모두 이산 사건 시뮬레이션 결과입니다(실측 아님). 키 재적재 비용 8 µs는 가정값입니다.
- Verilog 결정 경로는 시뮬레이션과 합성까지 했고, 보드 조립과 타이밍 클로저는 하지 않았습니다.
- internal PDF에는 부록 B(역할 분담)가 들어 있는 교내 검증본입니다. 투고에는 submission PDF를 씁니다.
- 편집용 슬라이드 원본은 Claude 아티팩트에 있고, 여기에는 같은 내용의 웹 발표(`presentation/`)를 올렸습니다.

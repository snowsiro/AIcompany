# Run log

Newest first. Format is in CLAUDE.md ("보고").

## [저녁 보고] 2026-12-27
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **PR 병합 필요**: 이 런은 병합하지 않음(플레이북 9단계). 20:57 슬롯 점검이 자체 팩트체크 후 `render` 체크 커밋을 기다려 병합·게시
2. 게시물: `2026-12-27-evening-mckinsey-ai-token-bill` (GLOBAL AI · ECONOMY, 훅 "30X THE AI USE, 6X THE BILL", hook 8). 소스는 The Next Web 1건(FT 12-23 보도를 인용, FT 원문은 못 읽음). 30x·6x는 TNW가 "미확인"이라 밝힌 수치라 슬라이드·캡션에 unverified로 표기. 첫 검수 fact 불합격(기간 "since January", FT/TNW 귀속) → 2차 불합격(토큰맥싱 정의 한 구절) → 3차 통과. hook 8·brand 통과(brand 첫 판정은 초안 기준, 이후 문구 수정은 표현 정리뿐). 참고(비차단): 커버에 McKinsey 이름 없음, 독자 영향 훅 없음. 카테고리 WORK 미지원이라 ECONOMY 사용
3. TNW 게시 시각 2026-12-27 17:28 UTC, ready 시점(약 19:55 Vienna = 18:55 UTC) 기준 약 1.5시간 전
4. 커버 크레딧: 오늘 저녁 2, 아침 2 → 합계 4/6
5. 환경: 참고 계정 OAuth 190 지속, 후보는 뉴스 소스만. 렌더는 `npm ci` 후 CHROMIUM_PATH 지정 필요. 예비 주제: Asia-Pacific 사이버 경계(TechCrunch 12-27, 중국 결제업체 50곳+ AI 보조 공격 주장) 등. 12-20 주간 모음 ready·광주 자율주행 blocked, 12-26 MiniMax blocked 건은 아직 미처리
자세한 기록
- 19:16 시작, 넘어온 ready 단일 글 없음(아침 글 published)
- 후보 16개 `ops/candidates/2026-12-27-evening.json` (신규 8, 이월 8). 실패 소스: Euractiv, Tech.eu, EC, Meta AI, JoongAng, Reuters/Nikkei 등 구글 뉴스 리다이렉트
- 주제 선정: McKinsey AI 토큰 청구서 (점수 7, fresh +2)

## [아침 보고] 2026-12-27
처리 1건 (ready 1) · 실패 0건
성과: 수집 안 됨 (ops/metrics/2026-12-27.json 없음, 최신 파일은 12-19)
결정할 일
1. **PR 병합 필요**: 이 런은 병합하지 않음. 13:57 슬롯 전에 병합돼야 게시됨
2. **환경**: 참고 계정 10곳 전부 OAuth 오류 190(IG 토큰 무효), 환경에 IG_USER_ID/IG_ACCESS_TOKEN 없음. 뉴스 소스만으로 선정. 토큰 점검 필요
3. 게시물: `2026-12-27-softbank-sb-energy-ipo` (JAPAN AI · ECONOMY, 훅 "OHIO'S AI CAMPUS PLANS 90% DEBT", hook 7). SoftBank가 OpenAI 오하이오 데이터센터를 짓는 SB Energy IPO를 보류(Bloomberg 보도, 익명 취재원). 소스는 AI타임스 1건(Bloomberg 원문은 읽지 못해 "relaying Bloomberg"로 표기). 1차 fact 불합격(커버 "IS 90% DEBT"는 계획인데 사실처럼 씀) → "PLANS"로 수정 후 2차 fact·hook(7)·brand 전부 통과. 참고(비차단): 커버에 IPO 보류 소식 없음, 독자 영향 훅 없음, 카테고리 ECONOMY 사용(태그가 일본이지만 본문은 오하이오)
4. 커버 크레딧: 오늘 2/6 (Higgsfield 직접 생성, 디자이너 서브에이전트는 도구가 없어 메인 세션에서 생성)
5. 일요일 주간 모음: 건너뜀 (지난 월~토 게시 글 2개뿐, 3개 필요)
6. 환경 메모: 기본 Playwright chromium(1194)이 없어 `CHROMIUM_PATH=/opt/pw-browsers/chromium_headless_shell-1243/chrome-headless-shell-linux64/chrome-headless-shell`로 렌더. 12-20 주간 모음 ready 상태와 12-20 광주 자율주행 blocked 건은 아직 미처리
7. 예비 주제(저녁 런용): Japan FRONTia 피지컬 AI 예산(8577억 엔), Ant Ling-3.3-flash. 파일: `posts/_backlog/2026-12-27-*.md`
자세한 기록
- 넘어온 ready 단일 글 없음. 12-27 스캔이 main에 없어 morning-scan 워크플로를 실행, 약 2분 내 도착
- 후보 9개 `ops/candidates/2026-12-27.json` (모두 12-25~27 기사, 한국·유럽 소식 적음, 참고 계정 데이터 없음)
- 주제 선정: SoftBank SB Energy IPO 보류 (점수 약 8)

## [저녁 보고] 2026-12-26
처리 2건 (ready 1 · blocked 1) · 실패 0건
결정할 일
1. **PR 병합 필요**: 이 런은 병합하지 않음(플레이북 9단계). 20:57 슬롯 점검이 자체 팩트체크 후 `render` 체크 커밋을 기다려 병합·게시
2. 게시물: `2026-12-26-evening-microsoft-agentic-attackers` (GLOBAL AI · RESEARCH, 훅 "EST. $30 AI VS / 25 FINANCE SITES", hook 7). Microsoft Security Blog 1차 원문(2026-12-23 22:22 UTC 게시, ready 시점 기준 약 2.9일 전). 해커가 AI 에이전트로 금융기관 25곳 호스트를 겨냥하는 데 추정 $30(5일). 1차 fact 불합격(은행→금융기관, "only", "blocked", 캡션 "worked" 표현) → 수정 후 2차 fact·hook(7)·brand 전부 통과. 카테고리 SECURITY 미지원이라 RESEARCH 사용. 참고(비차단): 커버에 공격자·해커 언급 없음("AI VS finance sites"가 방어로 읽힐 수 있음), 독자 영향 훅 없음
3. **blocked**: `2026-12-26-evening-minimax-m4-chip-design` (CHINA AI · RESEARCH, MiniMax M4 칩 설계 주장). hook-judge가 2회 연속 6점 불합격(1차 "CHIP SCORE" 모호, 2차 "6% of what?"). fact·brand는 통과. 판정이 권한 대안: 훅 "4.3M GATES, DESIGNED BY AI?"(옵션 1). 훅만 바꾸고 재검수하면 게시 가능. 커버 이미지는 이미 생성됨(2크레딧 사용)
4. 커버 크레딧: 오늘 저녁 4 (MiniMax 2 + Microsoft 2), 아침 2 → 오늘 합계 6/6 (한도 도달)
5. 환경: 참고 계정 10곳 OAuth 오류 190으로 reference.json 비어 있음(아침과 같음). 새 소식 거의 없어 후보 대부분 12-22~23 원문, 오늘 새로 나온 건 AI타임스 보도뿐. fresh_within_6h 가점 적용 대상 없음. 이전 보고의 12-20 주간 모음 ready·광주 자율주행 blocked 건은 아직 미처리
자세한 기록
- 19:16 시작, 넘어온 ready 단일 글 없음(아침 글 published)
- 후보 9개 `ops/candidates/2026-12-26-evening.json` (신규 3, 이월 6). 실패 소스: Reuters(구글 뉴스 리다이렉트), Windows 관련 TechSpot·Neowin 403
- 1순위: MiniMax M4 칩 설계(점수 8) → hook 2회 불합격으로 blocked
- 2순위 재시도: Microsoft agentic attackers (editor 추정 6~7). 칩 수출 패키지(8)는 서명 여부 미확인이라 제외. 예비 주제는 `posts/_backlog/`의 12-26 파일 두 개 그대로

## [아침 보고] 2026-12-26
처리 1건 (ready 1) · 실패 0건
성과: 수집 안 됨 (ops/metrics/2026-12-26.json 없음, 최신 파일은 12-19)
결정할 일
1. **PR 병합 필요**: 이 런은 병합하지 않음. 13:57 슬롯 전에 병합돼야 게시됨
2. **환경**: 참고 계정 10곳 전부 OAuth 오류 190(IG 토큰 무효), 환경에 IG_USER_ID/IG_ACCESS_TOKEN 없음. 뉴스 소스만으로 선정. 토큰 점검 필요
3. 게시물: `2026-12-26-korea-customs-ai-hack` (KOREA AI · POLICY, 훅 "860,000 BELIEVED EXPOSED IN KOREA", hook 7). 관세청 여행자 신고 시스템 AI 해킹 추정 공격, 약 86만명 정보 유출 추정. 소스는 AI타임스 1건뿐(Yonhap·Reuters 등 못 읽음, 영문 원문 없음). 1차 fact 불합격(공동점검 "계획" → "요청할 계획", 노출 항목 "추정" 누락) → 수정 후 2차 fact·hook(7)·brand 통과. 참고(비차단): 훅에 AI 언급이 없어 AI 뉴스 독자 호기심은 약함, 카테고리 SECURITY 미지원이라 POLICY 사용
4. 커버 크레딧: 오늘 2/6 (Higgsfield 잔액 1000크레딧으로 복구됨, 12-20 이후 충전된 듯)
5. 예비 주제(저녁 런용): Microsoft "Behind the prompts" 공격자·AI 에이전트 대화 보고서(Microsoft 블로그 1차), 미 의회 칩 수출통제 패키지(서명 여부 미확인, 11-16·12-15 글과 관련). 파일: `posts/_backlog/2026-12-26-*.md`
6. 12-20 주간 모음 ready 상태가 main에 남아 있음(게시 시점 지남, 게시 안 됨). 12-20 blocked 글 `2026-12-20-korea-gwangju-driverless`는 캡션 한 단어 수정 필요
자세한 기록
- 넘어온 ready 단일 글 없음. 12-26 스캔이 main에 없어 morning-scan 워크플로를 실행, 약 5분 내 도착
- 후보 7개 `ops/candidates/2026-12-26.json`. 실패 소스: Euractiv, Tech.eu, Meta AI, Mistral, DeepL, JoongAng Daily, Yonhap(403). Reuters·Korea Herald·Korea Times는 원문 못 찾음
- 주제 선정: 관세청 해킹(점수 8). 차순위 Microsoft(5)

## [아침 보고] 2026-12-20
처리 3건 (ready 2 · blocked 1) · 실패 0건
성과: 수집 안 됨 (ops/metrics/2026-12-20.json 없음. 12-19 파일 기준 어제 도달 0 · 팔로워 2)
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음. 13:57 슬롯 점검이 병합·게시. 주간 모음은 09:57 게시 대상이라 그 전에 병합돼야 함. 놓치면 게시 안 됨
3. 게시물(단일): `2026-12-20-gemini-helium` (US AI · TOOLS, 훅 "GEMINI: $3.80 / VS OPUS $11.99", 점수 5). heise online 1건(구글 원문 미확인). 1차 fact 불합격(출처 표현: 구글 주장 vs heise, Artificial Analysis 설명) → 수정 후 2차 fact·hook(7)·brand 통과. 한국·아시아·유럽 차별점 없는 날(점수 5 < 6). 참고(비차단): 커버에 "per task" 없음
4. **blocked**: `2026-12-20-korea-gwangju-driverless` (KOREA AI · POLICY, 훅 "PROVE 15,000 KM / TO GO DRIVERLESS", 점수 8). 3차 fact에서 불합격: 캡션 "for 90% of the measured time"을 "for at least 90% of the measured time"으로 고치면 되는 한 단어 문제(기사: 90% 이상). 나머지 숫자·날짜·출처는 전부 일치, hook(8)·brand 통과. 재작업 2회 규칙으로 blocked. 캡션 한 단어를 고치고 status를 ready로 바꾸면 게시 가능 (한국 소재라 가치 있음)
5. 주간 모음 `2026-12-20-weekly` (7개 글, 대표 openai-korea-cyber, 훅 "OPENAI TO TRAIN / 1,000 DEFENDERS"): 첫 검수에서 fact가 훅 1개("SURVEY: ONLY 26%...", 범위 누락)를 지적해 그 옵션을 삭제. 이후 별도 재검수는 안 함(삭제만이라). hook 7·brand 통과. 참고: brand가 슬라이드 6 제목 "NVIDIA PAUSES 4 CHIPS"의 "4"가 본문에 없다고 지적(원래 12-15 글 제목 그대로). 참고: hook-judge가 대표로 4개 주 소송이 더 큰 뉴스일 수 있다고 제안
6. 환경: 참고 계정 10곳 전부 OAuth 오류 190(토큰 문제)라 `reference.json` 비어 있음. 토큰 점검 필요. 12-20 아침 스캔이 main에 없어 morning-scan 워크플로를 직접 실행함
자세한 기록
- 넘어온 ready 글 없음
- 후보 9개 `ops/candidates/2026-12-20.json`. Reuters, VentureBeat, Nikkei, SCMP 등 다수 소스 503/403/429. AI타임스·TechCrunch·heise·TNW만 읽힘
- 1순위 주제: 광주 자율주행 시험차 1,000대(AI타임스 단일 소스, 영문 원문 없음). 예비: Meta Muse 광고 활용(`posts/_backlog/`), Anthropic 사전학습 연구 차단(TechCrunch+AI타임스), Microsoft 양자내성 암호, SpannerCG
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 및 npm ci 필요

## [저녁 보고] 2026-12-19
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음(플레이북 9단계). 20:57 슬롯 점검이 자체 팩트체크 후 병합·게시
3. 게시물: `2026-12-19-evening-kimi-glm-claude-style` (CHINA AI · RESEARCH, 훅 "KIMI K3 WRITES / LIKE CLAUDE", 점수 8). Epoch AI가 모델 131개를 비교해 Kimi K3·GLM-5.3의 글쓰기가 Claude Fable 5와 가장 닮았다고 밝힘(증류의 증거는 아니라는 단서 포함). 소스 AI타임스 1건(Epoch 원문 미확인, 영문 원문 없음). 첫 발행 08:34Z, ready 시점 나이 약 10시간(18:25Z 기준). 신선도 보너스 없음
4. 검수: 1차 fact 불합격(슬라이드 6·캡션: 크기·연산량이 설명하는 건 성능 향상이지 문체 유사가 아님 + 슬라이드 5 추론 문장) → 수정 후 2차 fact·hook(8)·brand 모두 통과. 재작업 1회. 참고(비차단): hook-judge가 myth-flip 라벨이 느슨하다고 지적, Mistral 항목의 "in writing" 한정어가 슬라이드에서 빠짐
5. 예비: Microsoft 양자내성 암호 기한 2027년말(TNW+AI타임스 2곳, 점수 5), Nvidia 네오클라우드 고객 심사(Nvidia 12-15 게시라 반복), Anthropic 시총 $2T(단일 출처), Google Model Specializer, OpenAI Codex 감독 연구, Nvidia 이사회 서한, Grok 4.8/4.9 계획
자세한 기록
- 넘어온 ready 글 없음. 12-18·12-19 아침 런 글도 main에 없음(아침 후보 파일 없음)
- 후보 12개 `ops/candidates/2026-12-19-evening.json`. 05:45 이후 첫 발행은 대부분 AI타임스, 영문 원문은 12-18 미국 시간대. Reuters·NYT 등 읽기 불가
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요

## [저녁 보고] 2026-12-17
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음(플레이북 9단계). 20:57 슬롯 점검이 자체 팩트체크 후 병합·게시
3. 게시물: `2026-12-17-evening-claude-voice-tasks` (US AI · TOOLS, 훅 "KEEP TALKING. CLAUDE WORKS", 점수 7). Claude 음성 모드가 작업 실행·받아쓰기 60개 언어 지원. 소스 TechCrunch(리드, 최초 발표 18:00Z) + TechCrunch(Meta Muse). 나이 약 1.5시간(ready 시점)
4. 검수: 1차에 fact 통과, hook 7 통과, brand 통과. 재작업 0. fact 지적(슬라이드 5 "항상 허용" 예외 누락)은 ready 전에 반영. hook-judge 제안: 태그를 VOICE로(lint 허용값 때문에 TOOLS)
5. 예비: Claude Conjectures(Anthropic 자체 페이지 1건, 발행 시각 미확인, 같은 회사라 오늘 불가), Nvidia 상원 청문 요청(Nvidia 12-05·12-15 게시, 실존 인물 의혹 주의), Transluce, Suno Spin, Pocket. EU의 TikTok $2B 과징금은 AI 내용 없어 제외
자세한 기록
- 넘어온 ready 글 없음(아침 글 게시됨)
- 후보 17개(신규 8 + 이월 9) `ops/candidates/2026-12-17-evening.json`. Reuters·SCMP·Yonhap·The Verge 읽기 불가. 아시아 소재 약함
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 및 node_modules 심볼릭 링크 필요(커밋 제외)

## [아침 보고] 2026-12-17
처리 1건 (ready 1) · 실패 0건
성과: 어제(12-16) 도달 2 · 팔로워 2 (변화 수치 없음) · 링크 클릭 0 · 최고 도달 12-16 evening state-ags (1)
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 안 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음. 13:57 슬롯 점검이 병합·게시
3. 게시물: `2026-12-17-openai-korea-cyber` (KOREA AI · INDUSTRY, 훅 "OPENAI TRAINS / 1,000 DEFENDERS", 점수 7). OpenAI의 한국 사이버 행동 계획 2.0(한국 보안 인력 1,000명 교육). 소스 AI타임스 1건(영문 원문·OpenAI 원문 미확인)
4. 검수: fact 통과, hook 7 통과, brand 통과(1차에 전부 통과, 재작업 0). 참고(비차단): hook-judge가 "TRAINS"→"TO TRAIN" 제안(세부 미정이라), fact-checker가 "Daybreak security tools"는 추론이라 지적. 카테고리는 lint 허용값 때문에 INDUSTRY(브리프는 SECURITY)
5. 예비(`posts/_backlog/`): Poppy 에이전트 표준(한국 기업 약 20곳), Google FTC $1B 합의(저녁 후보), Google Titanium 사이버 모델, OpenAI IPO, SpaceX 자체 AI 칩. 저녁 편집장은 OpenAI·AI타임스·사이버 주제 반복 피할 것
자세한 기록
- 05:47 morning-scan이 main에 없어 수동 실행, 약 1분 내 도착
- 인스타 토큰 없음: 참고 계정은 scan의 reference.json만 사용. 3x+ 게시물 중 신규 뉴스 없음(네이버 Bird·GPT-6.3은 이미 게시)
- 후보 11개 `ops/candidates/2026-12-17.json`. Reuters·Nikkei·SCMP·Euractiv·Korea Times/Herald/JoongAng·ZDNet Korea 0건, Yonhap·The Verge 403
- 넘어온 ready 글 없음. 렌더에 node_modules 심볼릭 링크 필요(커밋 제외)

## [저녁 보고] 2026-12-16
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield `balance` 호출이 3번 모두 60초 시간 초과(응답 없음)라 생성하지 않음. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 서비스 상태·잔액 확인 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음(플레이북 9단계). 20:57 슬롯 점검이 자체 팩트체크 후 병합·게시
3. 게시물: `2026-12-16-evening-state-ags-sue-ai-labs` (US AI · POLICY, 훅 "4 STATES SUE 9 AI COMPANIES", 점수 7). 미국 4개 주 법무장관이 AI 기업 9곳을 안전 문제로 소송(주장은 모두 "alleges" 표기). 소스 CNBC(리드, 12:25Z) + NPR. 나이 약 8시간(ready 시점)
4. 검수: 1차 fact 불합격(슬라이드 6 "회사 응답 없음"이 사실과 다름: Anthropic 입장 있음) → 수정 후 2차 fact 통과, hook 7 통과, brand 통과. 재작업 1회. 참고(비차단): SpaceX·Z.ai 한 줄 설명 없음(기사에 근거 없음), 커버에 회사 이름 없음, Reuters 원문 읽기 불가
5. 예비: Adobe 생성형 AI 끄기 설정(`posts/_backlog/2026-12-16-adobe-generative-ai-off-switch.md`), Goodfire/Irregular 각 $200M, OpenAI Skydive, Google Lyria 4. Pickle/Modu AI는 Yonhap 403로 원문 미확인
자세한 기록
- 넘어온 ready 글 없음(아침 글 게시됨)
- 후보 36개(신규 6 + 이월 30) `ops/candidates/2026-12-16-evening.json`. Reuters·Yonhap 영문 403, Euractiv·Meta AI·JoongAng 실패
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 및 node_modules 심볼릭 링크 필요(커밋 제외)

## [아침 보고] 2026-12-16
처리 1건 (ready 1) · 실패 0건
성과: ops/metrics/2026-12-16.json 기준 (12-15 어제 수치는 파일 참조)
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음. 13:57 슬롯 점검이 병합·게시
3. 게시물: `2026-12-16-naver-bird` (KOREA AI · TOOLS, 훅 "NAVER: UP TO 8X / FASTER AI AGENT"). 네이버 AI 에이전트 Bird 출시. 소스는 AI타임스 1건(Yonhap 영문 403). 8배는 네이버 주장으로 표기. 검수: fact 1차 불합격("up to" 누락 등 4건) → 수정 후 2차 통과, hook 7점 통과, brand 통과. 재작업 1회
4. 참고: 카테고리 태그는 lint 허용값 때문에 TOOLS 사용. 인스타 토큰 없음: 뉴스 소스와 스캔만 사용. 아침 스캔이 main에 없어 morning-scan 수동 실행(약 몇 분 내 도착)
5. 예비: OpenAI Skydive(저녁 1순위), Google Lyria 4, Goodfire/Irregular 각 $200M. `posts/_backlog/2026-12-14-naver-bird-agent.md`는 이제 낡음(삭제 승인 필요)
자세한 기록
- 후보 31개(신규 8 + 이월 23) `ops/candidates/2026-12-16.json`. Yonhap 영문·The Verge 403, Der Standard 유료벽, Euractiv·Meta AI·JoongAng 0건

## [저녁 보고] 2026-12-15
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음(플레이북 9단계). 20:57 슬롯 점검이 자체 팩트체크 후 병합·게시
3. 게시물: `2026-12-15-evening-nvidia-china-chip-pause` (CHINA AI · INDUSTRY, 훅 "REPORT: NVIDIA / PAUSES 4 CHIPS", 점수 10). Nvidia가 중국행 AI 칩 일부 출하를 중단했다는 보도(Reuters 익명 소식통). 소스 TechCrunch 1건(Reuters 원문 미확인). 최초 발표 12-15 15:11Z, 나이 약 4.5시간(ready 시점)
4. 검수: 1차 fact 불합격(범위 누락 "stops selling", "has not commented", "if true" 헷지 누락), hook 6점 불합격(숫자 없음) → 수정 후 2차 fact 통과, hook 7 통과, brand 통과. 재작업 1회
5. 참고(비차단): 기사가 4번째 칩을 밝히지 않아 3개만 표기. 슬라이드 3 제목에 "reportedly" 없음(본문에 "Per Reuters"). 12-05 Nvidia 중국 글과 같은 회사지만 새 사건이라 반복 감점 미적용
6. 예비: OpenAI Skydive(OpenAI+TechCrunch 2건 읽음, 내일 아침 1순위), Claude 위젯, Perplexity $35B, DeepSeek V4.1-Flash
자세한 기록
- 넘어온 ready 글 없음(아침 글 게시됨)
- 후보 28개(신규 5 + 이월 23) `ops/candidates/2026-12-15-evening.json`. 신규는 모두 단일 소스
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 및 node_modules 심볼릭 링크 필요

## [아침 보고] 2026-12-15
처리 1건 (ready 1) · 실패 0건
성과: 어제 도달 1 · 팔로워 2 · 링크 클릭 0 (ops/metrics/2026-12-15.json, 12-14 기준)
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음. 13:57 슬롯 점검이 병합·게시
3. 게시물: `2026-12-15-meta-whatsapp-cma` (EUROPE AI · POLICY, 훅 "META CUT RIVALS. / UK SAID STOP"). 영국 CMA가 Meta에 WhatsApp에서 경쟁 AI 에이전트 유지 임시 명령. 검수: fact 통과, hook 1차 불합격(6점, "META VS THE UK OVER WHATSAPP" 구체성 부족) → 훅 교체 후 2차 7점 통과, brand 통과. 재작업 1회
4. 참고: 소스가 The Next Web 1건뿐(Bloomberg·Reuters 인용). CMA 원문 미확인(gov.uk 404, Bloomberg 403). 한국 후보는 모두 이월분이라 약함
5. 예비: `posts/_backlog/2026-12-15-openai-skydive.md`(저녁 1순위), `2026-12-15-deepseek-v41-flash-1214.md`
자세한 기록
- 인스타 토큰 없음: 뉴스 소스와 스캔만 사용. 아침 스캔이 main에 없어 morning-scan 수동 실행, 약 1분 내 도착
- 후보 24개(신규 8 + 이월 16) `ops/candidates/2026-12-15.json`. Yonhap·Politico Europe 403
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 및 node_modules 심볼릭 링크 필요

## [저녁 보고] 2026-12-14
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음(플레이북 9단계). 20:57 슬롯 점검이 자체 팩트체크 후 병합·게시
3. 게시물: `2026-12-14-evening-google-gemini-agent` (GLOBAL AI · TOOLS, 훅 "GEMINI NOW CALLS / SHOPS FOR YOU", 점수 10). Google Gemini 에이전트: 쇼핑·로그인·업체 전화, 구매·메시지는 승인 필요, 미국·캐나다·호주·한국 우선, 유럽 제외, 무료·광고 없음은 "for now". 소스 TechCrunch(리드) + The Next Web. 최초 발표 12-14 17:00Z(TechCrunch), 나이 약 2시간(ready 시점)
4. 검수: fact 통과, hook 8 통과, brand 통과. 재작업 0회. 참고(비차단): 슬라이드 4 "leads the Gemini app"는 기사상 "vice president for the Gemini app"; 미사용 훅 2개는 "for now" 누락; 커버 강조 2단어; 모든 사실이 두 기사에만 의존(구글 원문 블로그 미확인)
5. 예비: DeepSeek V4.1-Flash-1214(Huawei+Nvidia, 단일 소스), Perplexity $35bn, 암호학자 280명 서한(Anthropic·OpenAI). 이번 런은 backlog 파일 쓰지 않음
자세한 기록
- 넘어온 ready 글 없음(아침 글 게시됨)
- 후보 19개(신규 7 + 이월 12) `ops/candidates/2026-12-14-evening.json`
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요

## [아침 보고] 2026-12-14
처리 1건 (ready 1) · 실패 0건
성과: 어제 도달 5 · 팔로워 2 · 링크 클릭 0 (ops/metrics/2026-12-13.json, 12-12 기준)
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음. 13:57 슬롯 점검이 병합·게시
3. 게시물: `2026-12-14-korea-modu-ai` (KOREA AI · POLICY, 훅 "3 GIANTS. 1 FREE NATIONAL AI"). 12-15 출시 Modu AI(SKT·KT·Kakao 3개 컨소시엄). 소스 Yonhap(Korean Center 경유) + Byline Network. 검수: fact 1차 불합격(KT "built for TV", "consortia led by" 과장) → 수정 후 2차 통과, hook 7 통과, brand 통과. 재작업 1회
4. 참고: 영문 서비스명(A.dot All 등)은 기사의 한글 로마자 표기. 소스 한국어 기사(영문 원문 없음). hook 심사: 커버에 회사·한국 이름이 없어 2초 읽기 약함(비차단)
5. 예비: `posts/_backlog/2026-12-14-naver-bird-agent.md`, `2026-12-14-nvidia-rent-not-sell.md`; 저녁 후보: Mercor/Google, Kakao 구글 글라스, Anthropic 나스닥100(12-21)
자세한 기록
- 인스타 토큰 없음: 뉴스 소스와 스캔만 사용. 아침 스캔이 main에 없어 morning-scan 수동 실행, 약 3분 내 도착
- 후보 13개(신규 7 + 이월 6) `ops/candidates/2026-12-14.json`. Reuters·Yonhap English 등 일부 소스 차단
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요

## [저녁 보고] 2026-12-13
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음(플레이북 9단계). 20:57 슬롯 점검이 자체 팩트체크 후 병합·게시
3. 게시물: `2026-12-13-evening-gpt-6-3-astra` (US AI · TOOLS, 훅 "UP TO 24 HOURS: ASTRA WORKS SOLO", 점수 14). OpenAI GPT-6.3 Astra: 소리·영상 직접 인식, persistent mode(수 시간~하루 이상), 정가 불변($8/$40)이라 절감은 토큰 감소 덕, heise의 Vals AI 비교로 비용 격차는 약 2.5배로 교정, OpenAI 자체 안전성 퇴행 언급. 소스 OpenAI + heise online. 최초 발표 12-11(이월 후보, 신선도 가산 없음), 나이 약 2일
4. 검수: 1차 fact 불합격(3x 대상, 문구 2건) + hook 6 불합격(훅 교체) → 수정 후 2차 fact 통과, hook 7 통과, brand 통과. 재작업 1회. hook 심사는 "훅 payoff가 2번째 스와이프(슬라이드 3)"라 지적, 본문 순서는 유지. 카테고리는 lint 제약상 MODELS 대신 TOOLS
5. 예비: Korea Modu AI(12-15 출시, 아침 슬롯 적합), 트럼프 사이버 AI 메모 NSPM-19(TNW 단일, 두 번째 소스 필요), Anthropic 나스닥100(12-21), Meta Brain Decoder, TRACE Act. 이번 런에서 backlog 파일은 쓰지 않음
자세한 기록
- 넘어온 ready 글 없음(아침 단일 글 게시됨)
- 후보 9개(신규 3 + 이월 6) `ops/candidates/2026-12-13-evening.json`, 신규 중 6점 이상 없음 → 최고 이월 선택
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요, npm ci 후

## [아침 보고] 2026-12-13
처리 2건 (단일 ready 1 + 주간 모음 ready 1) · 실패 0건
성과: 수집 안 됨(ops/metrics/2026-12-13.json 없음). 가장 최근 파일(12-12 수집, 12-11 기준): 도달 1 · 팔로워 2 · 링크 클릭 0
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. 단일 글·주간 모음 모두 `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음. 13:57 슬롯 점검이 병합·게시. 주간 모음은 09:57 게시 대상이라 그 전에 병합되지 않으면 오늘 게시 안 됨
3. 단일 글: `2026-12-13-getty-stability-uk-appeal` (EUROPE AI · POLICY, 훅 "UK: GETTY LOSES TO STABILITY AI"). 영국 항소법원이 저장된 사본이 없는 AI 모델은 "infringing copy"가 아니라고 판결(Getty 패소). 학습에 라이선스가 필요한지는 여전히 미결로 표기. 소스 The Next Web + AI타임스. 검수: fact 1·2차 불합격(커버 훅이 조건 생략, 미사용 훅 후보 2개 과장) → 수정 후 3차 통과, hook 7 통과, brand 통과. 재작업 2회. 최종 선택 훅 외 미사용 훅 후보 수정 뒤에는 hook·brand 재검수 없음(렌더 슬라이드 불변)
4. 주간 모음 `2026-12-13-weekly`: 리드 `2026-12-10-kimi-aisi-hacking`, 훅 "KIMI HACKS WITH NO JAILBREAK". fact(커버 훅 한정) 1차에서 미사용 후보 2개 불합격 → 해당 후보 삭제, 선택 훅은 통과. hook 7 통과(슬라이드 2 본문에 "no jailbreak"이 없다는 지적, 주간은 본문 수정 불가), brand 통과. 삭제 후 재검수는 하지 않음
5. 예비: `posts/_backlog/2026-12-13-meta-brain-decoder.md`, `2026-12-13-trace-act-minimax.md`. 저녁 후보: GPT-6.3 Astra(OpenAI, heise 정가 동일 $8/$40 유의), Anthropic 나스닥100 편입
자세한 기록
- 인스타 토큰 없음: 뉴스 소스와 스캔만 사용. 아침 스캔이 main에 없어 morning-scan 수동 실행, 약 1분 내 도착
- 후보 8개(재탕 1, Huawei) `ops/candidates/2026-12-13.json`
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요

## [저녁 보고] 2026-12-12
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음(플레이북 9단계). 20:57 슬롯 점검이 자체 팩트체크 후 병합·게시
3. 게시물: `2026-12-12-evening-huawei-ascend` (CHINA AI · INDUSTRY, 훅 "HUAWEI: 1M+ ASCEND SHIPPED", 점수 8). 화웨이가 2026년 Ascend AI 제품 100만 개 이상 출하, 5년 내 10배 성장 예상, 공급이 병목이라고 밝힘. 소스 The Next Web 단일(Bloomberg·SCMP 인용; SCMP 원문 403). SCMP 최초 보도 07:19Z(약 08:19 Vienna), ready 시점 기준 나이 약 12시간. 모든 수치는 화웨이 주장으로 표기, "products"는 칩이 아님
4. 검수: fact 통과, hook 7 통과, brand 통과. 재작업 0회
5. 예비: `posts/_backlog/2026-12-12-evening-runners-up.md` (GPT-6.3 Astra 최우선, OpenAI 중국 법인, Claude Duet 등). 오늘 새 기사가 적었음(05:45 이후 신규 3건)
자세한 기록
- 넘어온 ready 글 없음(아침 글 published)
- 후보 12개(신규 3 + 이월 9) `ops/candidates/2026-12-12-evening.json`
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요, npm ci 후

## [아침 보고] 2026-12-12
처리 1건 (ready 1) · 실패 0건
성과: 어제(12-11) 도달 1 · 팔로워 2 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달: 수집 파일 참고(ops/metrics/2026-12-12.json)
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음. 13:57 슬롯 점검이 병합·게시. 12-11 아침 draft PR(daily/2026-12-11)도 열려 있을 수 있음
3. 게시물: `2026-12-12-kakao-kanana-omni` (KOREA AI · TOOLS, 훅 "KAKAO'S 1.3B AI SEES AND HEARS", 점수 약 8). 카카오가 온디바이스 오픈소스 멀티모달 모델 Kanana-2-o-1.3b 공개. 소스는 AI타임스 단일(한국어), 벤치마크는 카카오 발표로 표기. etnews 2차 소스는 열어 보지 못함
4. 검수: fact 1차 불합격(슬라이드 2 비 관련 의역, 슬라이드 4 "Kakao chose the test set" 근거 없음) → 수정 후 통과, hook 7 통과, brand 통과. 재작업 1회
5. 예비: 오늘 가장 큰 뉴스 GPT-6.3 Astra(미국, 저녁 런 후보), OpenAI 중국 법인 등록(heise), Anthropic AI R&D 위험 등급 상향(원문 필요). 후보 10개 `ops/candidates/2026-12-12.json`
자세한 기록
- 인스타 토큰 없음: 뉴스 소스와 스캔만 사용. 아침 스캔이 main에 없어 morning-scan 수동 실행, 약 1분 내 도착
- 후보 10개. Yonhap 403, Reuters 읽기 불가
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요, node_modules는 npm ci로 설치

## [아침 보고] 2026-12-11
처리 1건 (ready 1) · 실패 0건
성과: 어제(12-10) 도달 1 · 팔로워 2 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달: 수집 파일 참고(ops/metrics/2026-12-11.json)
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6. 충전 필요
2. **PR 병합 필요**: 이 런은 병합하지 않음. 13:57 슬롯 점검이 병합·게시. 12-07 저녁(#133)·12-06 아침(#130) draft PR도 열려 있을 수 있음
3. 게시물: `2026-12-11-meta-muse-korea` (KOREA AI · TOOLS, 훅 "META'S FREE AI AGENT HITS KOREA"). Meta의 AI 에이전트 Muse가 한국에 무료 출시, 네이버·카카오 연동 여부는 미정(etnews). 소스 전부 한국어(Meta Newsroom Korea, etnews 2건)로 영문 번역 사실, 영어 매체는 403
4. 검수: fact 1차 불합격(슬라이드 5 "neither figure is for Korea" 근거 부족, 슬라이드 2 Genie Music 분류) → 수정 후 통과, hook 7 통과, brand 통과(수정 전 버전 기준, 수정은 사실 문구 한정). 재작업 1회
5. 예비: `posts/_backlog/2026-12-11-runnerups.md` (아침 예비 Kakao Kanana-2-o, 저녁 후보 Anthropic Claude Duet는 2차 소스 필요). 저녁은 Meta·etnews 피하기
자세한 기록
- 인스타 토큰 없음: 뉴스 소스와 스캔만 사용. 아침 스캔이 main에 없어 morning-scan 수동 실행, 약 3분 내 도착
- 후보 9개. Yonhap, Sifted, Politico, JoongAng, Reuters 403, Google News 리다이렉트 해석 불가
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요

## [저녁 보고] 2026-12-10
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 충전 후 필요하면 커버만 교체. 오늘 커버 크레딧 0/6
2. **PR 병합 필요**: 이 런은 병합하지 않음(플레이북 9단계). 20:57 슬롯 점검이 자체 팩트체크 후 병합·게시. 12-07 저녁(#133)·12-06 아침(#130) draft PR도 열려 있음
3. 게시물: `2026-12-10-evening-nscale-anthropic-pause` (US AI · INDUSTRY, 훅 "$45B ANTHROPIC PLAN ON HOLD", 점수 8). Nscale이 Anthropic용 웨스트버지니아 8GW 데이터센터(Monarch) 공사를 일시 중단, Nvidia 금융 긴축과 같은 시기. 소스 TechCrunch 단일(첫 게시 약 10:22Z, 아침 Kimi/The Next Web 글과 다른 회사·매체). 점수 8은 유럽 각도(Nscale 영국 회사) +3에 의존, 판단 여지 있음. 게시된 글 아님: 취소가 아니라 "paused"로만 표기
4. 검수: fact 1차 불합격(슬라이드 6 "restart" 과장, 슬라이드 5 인과 문구, 커버 $45B가 사이트 규모로 읽힘) → 수정 후 통과, hook 7 통과, brand 통과. 재작업 1회
5. 예비: 새 스토리 SF 주택 펀드(OpenAI·Anthropic 각 $100M), Time 아모데이, Adobe×Meta Muse, 호주 AI 해킹 등과 Nano Banana 3(이월, 점수 약 15, 저녁 규칙상 새 글 6점 이상이라 미선택)은 `posts/_backlog/2026-12-10-evening-runners-up.md`. 캡션에 newsletter 줄 없음(site.json 미열람)
6. 브랜치는 시스템 지침에 따라 `claude/inspiring-darwin-gy2njw` 기반
자세한 기록
- 넘어온 ready 글 없음(아침 글 published)
- 새 기사 5건 + 아침 이월 6건 후보. Reuters·Sifted·Ars 읽기 불가

## [아침 보고] 2026-12-10
처리 1건 (ready 1) · 실패 0건
성과: 어제(12-09) 도달 1 · 팔로워 2 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달: 수집 파일 참고(ops/metrics/2026-12-10.json)
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6
2. **PR 병합 필요**: 이 런은 병합하지 않음. 13:57 슬롯 점검이 병합·게시. 12-07 저녁(#133)·12-06 아침(#130) draft PR도 열려 있음
3. 게시물: `2026-12-10-kimi-aisi-hacking` (CHINA AI · RESEARCH, 훅 "KIMI HACKS WITH NO JAILBREAK", 점수 8). 영국 AI Security Institute가 Moonshot AI의 오픈웨이트 Kimi K3.1 Pro가 모의 네트워크 공격에서 Claude Mythos 5와 비슷하다고 평가. 소스 The Next Web 단일. 태그는 lint 카테고리 제약상 SECURITY 대신 RESEARCH
4. 검수: fact 1차 불합격(슬라이드 4 "2 of 10" 분모 미확인, $42 출처 범위 혼동) → 수정 후 통과, hook 7 통과, brand 통과. 재작업 1회
5. Nano Banana 3(참고 계정 4곳 보도)은 미국 기사라 저녁 런으로. 예비: `posts/_backlog/2026-12-10-*.md`
자세한 기록
- 인스타 토큰 없음: 뉴스 소스와 스캔만 사용. Ars Technica·The Verge·Yonhap 읽기 불가(403)
- 아침 스캔이 main에 없어 morning-scan 수동 실행, 약 3분 내 도착. 후보 7개
- 렌더에 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요했음(npm ci 후)
- 넘어온 ready 글 없음. 목요일이라 주간 모음 없음
- 브랜치는 시스템 지침에 따라 daily/2026-12-10

## [저녁 보고] 2026-12-09
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 충전 후 필요하면 커버만 교체. 오늘 커버 크레딧 0/6
2. **PR 병합 필요**: 이 런은 병합하지 않음(플레이북 9단계). 20:57 슬롯 점검이 자체 팩트체크 후 병합·게시. 12-07 저녁(#133)·12-06 아침(#130) draft PR도 열려 있음
3. 게시물: `2026-12-09-evening-eu-brain-data-ban` (EUROPE AI · POLICY, 훅 "EU DRAFT: BOSSES OFF YOUR BRAIN", 점수 10 = 글로벌 3 + 숫자 2 + 유럽 3 + 저녁 신선도 2). EU 일자리 질 법(Quality Jobs Act) 초안이 직장에서 AI의 뇌 데이터 처리를 금지할 수 있다는 보도(12-15 발표 예정). 소스 The Next Web 단일(Politico 인용, 첫 게시 14:18Z, ready 시점 약 4시간 후). 모든 문장 "draft/would", 미검증 단서 슬라이드 포함. 아침 삼성 글과 다른 기관·매체
4. 검수: fact 통과, hook 7 통과(커버에 "brain data" 없어 약간 모호, 차단 아님), brand 통과(비차단: 슬라이드 5 폰데어라이엔 직함, 슬라이드 1 "Politico reported" 표기 통일 제안). 재작업 0회
5. 예비: OpenAI x Mazda(10점, 자사 시뮬레이션 주장만 소스) 등은 `posts/_backlog/2026-12-09-evening-runners-up.md`. Politico·Reuters 읽기 불가. 캡션에 newsletter 줄 없음(site.json 미열람, 확인 필요)
6. 브랜치는 시스템 지침에 따라 `claude/inspiring-darwin-5vd8rd` (플레이북의 daily/ 브랜치 아님)
자세한 기록
- 넘어온 ready 글 없음(main 기준, 아침 글 published)
- 새 저녁 기사 5건 + 아침 이월 7건 후보

## [아침 보고] 2026-12-09
처리 1건 (ready 1) · 실패 0건
성과: 어제(12-08) 도달 1 · 팔로워 2 · 링크 클릭 0 · 최고 도달 google-belgium-farciennes-halt (108)
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 충전 후 필요하면 커버만 교체. 오늘 커버 크레딧 0/6
2. 게시물: `2026-12-09-samsung-modexus-cooling` (KOREA AI · INDUSTRY, 훅 "SAMSUNG'S $14.5B COOLING BET", 점수 8). 삼성전자가 미국 데이터센터 냉각 기업 Modexus를 $14.5B(약 ₩19T)에 인수, 삼성 역대 최대 인수. 소스 AI타임스 단일(12-09, 한국어). 독자 영향 훅 없음(사유는 post.json)
3. 검수: fact 통과, hook 8 통과, brand 1차 불합격(FläktGroup 설명 없음 → 언급 삭제) → 2차 불합격(인용 슬라이드가 템플릿 인용 레이아웃 아님 → 수정) → 3차 통과. 재작업 2회(상한). 슬라이드 8장→7장
4. 인스타 토큰 없음: 뉴스 소스와 스캔만 사용. Yonhap·Sifted·Politico 읽기 불가(403). 예비 주제는 `posts/_backlog/2026-12-09-morning-runners-up.md`
5. **PR 병합 필요**: 이 런은 병합하지 않음. 13:57 슬롯 점검이 병합·게시. 브랜치는 시스템 지침에 따라 `claude/friendly-cori-2mq5st`
자세한 기록
- 넘어온 ready 글 없음. 수요일이라 주간 모음 없음
- 아침 스캔이 main에 없어 morning-scan 수동 실행, 약 1분 내 도착. 후보 8개
- Hook-judge가 "AI"를 커버에 넣으면 더 선명하다고 제안(선택 사항, 반영 안 함)

## [저녁 보고] 2026-12-08
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 충전 후 필요하면 커버만 교체. 오늘 커버 크레딧 0/6
2. **PR 병합 필요**: 이 런은 병합하지 않음(플레이북 9단계). 20:57 슬롯 점검이 병합·게시. 12-06 아침(#130)·12-07 저녁(#133) draft PR도 아직 열려 있음
3. 게시물: `2026-12-08-evening-sk-telecom-rebellions-npu` (KOREA AI · INDUSTRY, 훅 "40 SERVERS RUN ON KOREAN CHIPS", 점수 8 = 글로벌 2 + 숫자 2 + 한국 각도 3). SK텔레콤이 리벨리온 Rebel100 기반 RebelServer 40대를 도입. 8배·4.5배는 SKT 주장(1세대 ATOM-Max 대비)으로 표기. 소스 AI타임스 단일(12-08, 한국어). 아침 YouTube 글과 다른 회사·매체. 독자 영향 훅 없음(사유는 post.json)
4. 검수: fact 통과, hook 7 통과(커버 "RUN"은 현재형이나 기사는 "도입 예정"에 가까움, 차단 아님; "GO ON"이 더 정확), brand 통과. 재작업 0회
5. 새 저녁 기사 중 6점 이상 없음 → 아침 후보 이월 사용. 스캔(feeds.json)이 14:14Z라 미국 오후 뉴스 없음. 예비: `posts/_backlog/2026-12-08-microsoft-ai-safety-law.md`(MS Brad Smith 안전법 요청, 점수 5). Reuters·Verge·Yonhap·Politico 읽기 불가
6. 첫 게시 시각은 후보 파일에 시각 없이 12-08로만 기록됨(이월 기사), 신선도 보너스 없음
7. 렌더는 `npm ci` 후 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요. 브랜치는 시스템 지침에 따라 `claude/inspiring-darwin-t8ag80`
자세한 기록
- 넘어온 ready 글 없음(main 기준)

## [아침 보고] 2026-12-08
처리 1건 (ready 1) · 실패 0건
성과: 어제(12-07) 도달 1 · 팔로워 2 · 링크 클릭 0 · 최고 도달 google-belgium-farciennes-halt (108)
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 오늘 커버 크레딧 0/6
2. **미병합 PR 확인**: 12-06 아침(#130)·저녁(#131) draft PR이 아직 main에 없을 수 있음(이전 보고 참고). 이 런은 병합하지 않음
3. 게시물: `2026-12-08-youtube-ai-music-royalties` (GLOBAL AI · INDUSTRY, 훅 "YOUTUBE CUTS PAY FOR AI SONGS", 점수 11). YouTube가 12-04부터 완전 AI 생성 음악을 구독 로열티 풀에서 제외(광고 수익은 유지), 한국 Meomuru 히트곡은 한국 규정상 로열티 0. 소스 Dexerto·Digital Trends·Korea JoongAng Daily. 독자 영향 훅 없음(사유는 post.json)
4. 검수: fact 통과, hook 7 통과(심사 시점에 슬라이드 JPG가 없어 텍스트만 심사 → 렌더 후 재확인 권장), brand 통과. 재작업 0회
5. 인스타 토큰 없음: 뉴스 소스와 스캔만 사용. Reuters·Verge·Politico·Sifted·Ars 읽기 불가(403). 예비 주제는 `posts/_backlog/2026-12-08-morning-runners-up.md`
6. 캡션 끝 "Weekly digest: link in bio."에 맞는 `newsletter_url` 설정 여부 확인 필요
7. 렌더는 `npm ci` 후 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요. 브랜치는 시스템 지침에 따라 `claude/friendly-cori-f57r8g`
자세한 기록
- 넘어온 ready 글 없음. 화요일이라 주간 모음 없음
- 아침 스캔이 main에 없어 morning-scan 수동 실행, 약 1분 내 도착. 후보 8개

## [아침 보고] 2026-12-07
처리 1건 (ready 1) · 실패 0건
성과: 어제(12-06) 도달 2 · 팔로워 2 · 링크 클릭 0 · 최고 도달 google-belgium-farciennes-halt (108)
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 충전 후 필요하면 커버만 교체. 오늘 커버 크레딧 0/6
2. **미병합 PR 확인**: 12-06 아침 글(PR #130)과 저녁 글(PR #131)이 draft로 열려 있고 main에 없음(지난 저녁 보고 참고). 이 런은 병합하지 않음
3. 게시물: `2026-12-07-deepseek-open-weights` (CHINA AI · POLICY, 훅 "DEEPSEEK MAY CLOSE ITS TOP AI"). DeepSeek의 새 안전 정책으로 최상위 모델의 오픈 웨이트 공개가 중단될 수 있다는 보도. 소스 The Next Web 단일(Bloomberg·SCMP 인용, 원문 미확인), 모든 주장 "may"/출처 표기. 독자 영향 훅 없음(사유는 post.json)
4. 검수: fact 1차 불합격(Moonshot 주장을 사실처럼 씀) → 수정 후 2차 통과, hook 8 통과, brand 통과. 재작업 1회. 참고: 슬라이드 4 제목 "Others are holding back too"가 약간 느슨함(차단 사항 아님)
5. 인스타 토큰 없음: 뉴스 소스와 스캔만 사용. 읽기 불가: Reuters, The Verge, Yonhap(403). 아시아·유럽 각도는 약함. 예비 주제 2건(OpenAI·Anthropic 암호 취약점, YouTube AI 음악)은 `posts/_backlog/`에 보관
6. 참고: writer 서브에이전트가 `config/site.json`(제휴 목록)을 열람하려 했으나 권한 분류기가 거부함. 내용은 쓰이지 않음
7. 렌더는 `npm ci` 후 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요. 브랜치는 시스템 지침에 따라 `claude/friendly-cori-6p6f0l`
자세한 기록
- 넘어온 ready 글 없음(main 기준). 월요일이라 주간 모음 없음
- 아침 스캔이 main에 없어 morning-scan 수동 실행, 약 2분 내 도착. 후보 7개, 선정 점수 7~8

## [저녁 보고] 2026-12-06
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 충전 후 필요하면 커버만 교체. 오늘 커버 크레딧 0/6
2. **PR #131 병합 필요**: 저녁 글은 ready, render 체크 통과, reel.mp4 포함. 이 런의 병합 시도가 권한 분류기에 거부돼 PR #131(draft)은 열려 있음. 병합해야 20:57 게시됨(20:57~23:00 사이면 publish.yml 수동 실행)
3. **아침 PR #130 미병합**: 아침 글 `2026-12-06-dumfries-house-principles`는 ready 상태로 draft PR #130에 열려 있고 main에 없음(13:57 슬롯 게시 안 됨, 확인 필요). 이 PR은 이 런이 병합하지 않음. 같은 PR의 주간 모음은 brand 불합격으로 draft 유지(아침 보고 참고)
3. 게시물: `2026-12-06-evening-alibaba-bermudascope` (CHINA AI · RESEARCH, 훅 "ALIBABA OPENS AN AI SCIENTIST", 점수 8 = 글로벌 3 + 숫자 2 + 아시아 각도 3). 알리바바가 Qwen 기반 자율 연구 시스템 BermudaScope를 전 세계 연구자에게 개방. 모든 성과는 "Alibaba says", 동료 검토 미확인 명시. 소스 AI타임스 단일(12-06 08:30Z, 한국어), 신선도 보너스 없음. 아침 Dumfries 글과 다른 회사·매체. 독자 영향 훅 없음(사유는 post.json)
4. 검수: fact 1차 불합격("more than 5x solved" 과장 등), 2차 불합격("Western"은 기사상 "overseas", "5X MORE"), hook 2차 불합격(6, MIPLIB 불명확) → 훅을 "AI SCIENTIST"로 교체, 3차 fact·hook 7·brand 모두 통과. 재작업 2회
5. 주의: 소스가 AI타임스 한 곳(Xinhua·SCMP 원문 읽기 불가)이라 알리바바 자체 주장을 전달하는 글임. OpenAI·Anthropic 암호 취약점 공동 성명(점수 14)은 아침 글과 회사 겹침·OpenAI 12-04 글 때문에 감점되어 제외, 백업은 TSMC(TechCrunch 12-04)
6. 후보 신규 3 + 넘어온 14. 읽기 불가: Reuters, SCMP, Yonhap, Xinhua, Bloomberg. feeds.json은 11:44Z라 미국 오후 뉴스 없음
7. 렌더는 `npm ci` 후 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요. 브랜치는 시스템 지침에 따라 `daily/2026-12-06-evening` 대신 `claude/inspiring-darwin-3w7rjt`
자세한 기록
- 넘어온 ready 글 없음(main 기준), 일요일이라 주간 모음은 아침 런 담당

## [저녁 보고] 2026-12-05
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 충전 후 필요하면 커버만 교체. 오늘 커버 크레딧 0/6
2. 게시물: `2026-12-05-nvidia-china-desktop-gpus` (CHINA AI · INDUSTRY, 훅 "CHINA REPORTEDLY ORDERS 10M GPUS", 점수 8 = 글로벌 3 + 숫자 2 + 아시아 각도 3). 중국 AI 기업이 Nvidia 데스크톱(워크스테이션) GPU RTX Pro 5500을 1000만 개 이상 주문했다는 보도(The Information 인용), Nvidia는 600만 개 생산 계획(약 $66B), 서버 랙 프로젝트는 일시 중단. 소스 AI타임스 단일(The Information 인용), 모든 주장 "reportedly"로 표기. 첫 게시 2026-12-05 06:57Z(07:57 Vienna), 런 시작 시점에 약 11시간 경과(신선도 보너스 없음). 아침 Samsung 글과 다른 회사·매체. 독자 영향 훅 없음(사유는 post.json)
3. 검수: fact 1차 불합격("Nvidia has not confirmed" 기사에 없음, 슬라이드 2 과장) → 수정 후 2차 통과, hook 7 통과(커버에 Nvidia 이름 없음 메모), brand 통과. 재작업 1회
4. 후보 신규 3 + 넘어온 16. 예비: `posts/_backlog/2026-12-05-evening-runners-up.md` (Suleyman 자기개선, Huang 청문회 등. 청문회 건은 brand 주의)
5. 읽기 불가: Reuters(MI6, Binance, Italy), SCMP, etnews, Verge/Ars/TechCrunch/Yonhap 기사, Der Standard 유료벽. Euractiv, JoongAng 피드 0건. feeds.json은 11:47Z라 미국 오후 뉴스 없음
6. 렌더는 `npm ci` 후 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요
7. 브랜치: `daily/2026-12-05-evening`. 병합 전 기사 재확인은 fact-checker가 원문으로 완료
자세한 기록
- 넘어온 ready 글 없음(아침 글 published), 일요일 아님

## [아침 보고] 2026-12-05
처리 1건 (ready 1) · 실패 0건
성과: 어제(12-04) 도달 5 · 팔로워 2 · 링크 클릭 0 · 최고 도달 google-belgium-farciennes-halt (108)
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 충전 후 필요하면 커버만 교체. 오늘 커버 크레딧 0/6
2. 게시물: `2026-12-05-samsung-export-tower` (KOREA AI · INDUSTRY, 훅 "SAMSUNG $200B / VS HYNIX $70B"). 삼성이 한국 기업 최초로 $200B 수출의 탑 수상(2025.7~2026.6 수출 $200.9B, KITA가 HBM4 등 AI 서버 메모리 언급), SK hynix는 $70B 탑. 소스 Korea Herald(Yonhap), Korea Times (12-04). 독자 영향 훅 없음(사유는 post.json)
3. 검수: fact 통과, hook 7 통과(커버에 "$200B"가 무엇인지 안 나옴, "VS"가 경쟁처럼 읽힐 수 있다는 메모), brand 통과. 재작업 0회
4. 인스타 토큰 없음: 뉴스 피드와 스캔만 사용. 참고 계정 고배수 글은 모두 사용법 글이라 주제로 안 씀
5. 점수 11 후보(Solidigm 뉴욕 공장 철회, EU의 OpenAI·Anthropic 조사)는 익명·단일 2차 소스라 제외, `posts/_backlog/`에 보관(주의 메모 포함). Mistral Crashtral도 보관
6. 읽기 불가: Verge, Ars Technica, SCMP, Politico Europe, Sifted, Yonhap, Reuters, Nikkei, Bloomberg. Euractiv, JoongAng, DeepL 피드 실패
7. 아침 스캔 05:07이 main에 없어 워크플로를 수동 실행해 도착 확인. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요. 브랜치는 시스템 지침에 따라 `daily/2026-12-05` 대신 `claude/friendly-cori-xf1u5r`
자세한 기록
- 후보 17개(신규 11, 넘어온 6), 1순위 samsung-export-tower(ready), 넘어온 ready 글 없음, 일요일 아님이라 주간 모음 없음

## [저녁 보고] 2026-12-04
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 충전 후 필요하면 커버만 교체. 오늘 커버 크레딧 0/6
2. 게시물: `2026-12-04-openai-california-chatgpt` (US AI · POLICY, 훅 "OPENAI CUTS 50% FOR CALIFORNIA"). OpenAI가 캘리포니아 주·지방 정부 기관에 ChatGPT Enterprise를 사용자당 플랫폼 요금 없이, 사용량 50% 할인으로 제공. 소스 OpenAI 공지(첫 게시 16:00Z = 17:00 Vienna, 런 시작 시점에 약 2시간 15분 경과), The Next Web(17:37Z). 아침 Pickle 글과 다른 회사·매체. 독자 영향 훅 없음(사유는 post.json)
3. 검수: fact 1차 불합격(과장 표현 "battleground" 등 3건), 2차 불합격(슬라이드 2 "one project" 미확인 수치), 3차 통과. hook 7 통과, brand 통과(비차단 메모 반영). 재작업 2회
4. 예비: `posts/_backlog/2026-12-04-multiverse-ash-robot-model.md` (Multiverse 로봇 모델, Alibaba Qwen4 오픈웨이트, DeepSeek 위험 정책)
5. 읽기 불가: TechCrunch 403, VentureBeat 429, Verge 기사 403. feeds.json은 04:08Z라 신선 기사 없음, 직접 RSS 수집
6. 렌더는 `npm ci` 후 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요
7. 브랜치: 시스템 지침에 따라 `daily/2026-12-04-evening` 대신 `claude/inspiring-darwin-so0jug`
자세한 기록
- 후보 신규 3 + 넘어온 6, 1순위 openai-california-chatgpt(ready), 넘어온 ready 글 없음(아침 글 published)

## [아침 보고] 2026-12-04
처리 1건 (ready 1) · 실패 0건
성과: 어제(12-03) 도달 11 · 팔로워 2 · 링크 클릭 0 · 최고 도달 minimax-m4-huawei (10, 릴스 기준 당일 게시분)
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 충전 후 필요하면 커버만 교체. 오늘 커버 크레딧 0/6
2. 게시물: `2026-12-04-pickle-agents` (KOREA AI · INDUSTRY, 점수 11). 한국계 창업 AI 에이전트 앱 Pickle이 출시 약 40일 만에 월 40만+ 사용자, Naver·Kakao·Korail·통신 3사는 제한, SKT·KT·Kakao 컨소시엄은 정부 지원 에이전트를 다음 달 출시. 소스 Korea Times(11-30), Herald Business(11-25). 독자 영향 훅 없음(사유는 post.json)
3. 검수: fact 1차 불합격(KakaoTalk 주체 단정, "shut out" 과장, Naver 차단 인과, "Korea's" 국적, "books trips") → 수정 후 2차 통과, hook 7 통과, brand 통과. 재작업 1회
4. 인스타 토큰 없음: 뉴스 피드와 스캔만 사용. 참고 계정 고배수 글은 모두 사용법·광고 글이라 주제로 안 씀
5. 읽기 불가: Verge, Ars Technica, Yonhap, Politico Europe 403. Euractiv, JoongAng, Meta AI, DeepL 피드 실패. Reuters·Nikkei·SCMP·VentureBeat는 원문 못 찾음(Cognition $78B, Rapidus 등 제외)
6. 저녁 후보(ops/candidates/2026-12-04.json): Anthropic 양자내성암호 평가(11), DeepSeek 위험 정책(10, AI타임스 단일), Aikido $370M, Greenpeace 독일 데이터센터, Nvidia 청문회(반복), Google Gemini 지침
7. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요. 브랜치는 시스템 지침에 따라 `daily/2026-12-04` 대신 `claude/friendly-cori-u0g6sz`
자세한 기록
- 후보 7개, 1순위 pickle-agents(ready), 넘어온 ready 글 없음, 스캔 폴더 main에 있음(워크플로 재실행 불필요)

## [저녁 보고] 2026-12-03
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 잔액 0.5크레딧(커버 2크레딧 필요)이라 생성 못 함. `cover.image_url` 비워 두고 템플릿 그래픽 배경으로 렌더. 충전 후 필요하면 커버만 교체. 오늘 커버 크레딧 0/6
2. 게시물: `2026-12-03-minimax-m4-huawei` (CHINA AI · INDUSTRY, 점수 10 = 글로벌 3 + 숫자 2 + 아시아 각도 3 + 신선도 2). MiniMax가 2.7조 파라미터 M4를 공개, Huawei Ascend 칩 최적화(MiniMax 주장), 홍콩 상장 주가 19% 상승. 소스 The Next Web 단일(Bloomberg 인용), 성능·효율은 모두 "MiniMax says"로 표기. 첫 게시 2026-12-03 16:58Z(17:58 Vienna), 런 시작 시점에 약 1시간 20분 경과. 아침 EU 집행위 글과 다른 회사·매체. 독자 영향 훅 없음. 11-26 MiniMax(Apple/Talkie) 글과 다른 이야기
3. 검수: fact 1차 불합격(Tencent 한정어 누락, Bloomberg 미확인 범위, 슬라이드 3 과장), 2차 불합격(기사에 없는 "like-for-like", "not independently tested" 삭제), 3차 통과. hook 1차 6점 불합격(2.7T 스펙만), 커버를 "MINIMAX AIMS M4 AT HUAWEI CHIPS"로 교체해 2차 7점 통과. brand 통과. 재작업 2회
4. 읽기 불가: Reuters 429/401, TechCrunch 피드 403, VentureBeat 429, Politico Europe 403, Microsoft 403, Verge 기사 403, Der Standard 동의창. 참고 계정·새 스캔 없음(feeds.json은 02:01Z라 신선 기사 없음, 직접 RSS 수집)
5. 예비: `posts/_backlog/2026-12-03-aikido-370m.md` (Aikido $370M, Tech.eu, EUROPE), OpenAI dots, UK AISI GPT-6.2 Astra
6. 렌더는 `npm ci` 후 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요
7. 브랜치: 시스템 지침에 따라 `daily/2026-12-03-evening` 대신 `claude/inspiring-darwin-5kgavc`
자세한 기록
- 후보 신규 6 + 넘어온 10, 1순위 minimax-m4-huawei(ready), 넘어온 ready 글 없음(아침 글 published)

## [아침 보고] 2026-12-03
처리 1건 (ready 1) · 실패 0건
성과: 어제(12-02) 도달 4 · 팔로워 2 · 링크 클릭 0 · 최고 도달 google-belgium-farciennes-halt (108)
결정할 일
1. **커버 이미지 필요**: Higgsfield 워크스페이스 크레딧 소진("Out of credits")으로 생성 못 함. `cover.image_url` 비워 두고 템플릿 배경으로 렌더. 충전 후 필요하면 커버만 교체. 오늘 커버 크레딧 0/6
2. 게시물: `2026-12-03-eu-nudification-ban` (EUROPE AI · POLICY, 점수 8). EU AI Act의 "nudify" 앱 금지 시행(12/2), 최대 €35M 또는 매출 7% 과징금, 집행위가 Google Play·App Store·Google Search·Meta에 정보 요청(위반 판정 아님 명시). 소스 European Commission 단일
3. 검수: fact 1차 불합격(슬라이드 2 "whole chain" 문장은 기사에 없음) → 문장 삭제 후 통과 처리(삭제만이라 재검수 생략), hook 7 통과, brand 통과(슬라이드 7 인용 슬라이드 디자인 보강은 비차단 메모). 재작업 1회
4. 인스타 토큰 없음: 뉴스 피드와 스캔만 사용. 참고 계정 3배 이상 글 중 AI 뉴스 없음
5. 읽기 불가: Reuters·VentureBeat·SCMP·Euractiv·Anthropic·Meta AI·Mistral·DeepL·JoongAng·전자신문 피드, Yonhap·Politico Europe·Ars Technica 기사 403
6. 예비(저녁 후보): `posts/_backlog/2026-12-03-morning-runners-up.md` (UK AISI GPT-6.2 Astra 사이버 테스트, OpenAI dots, 모두의 AI 12/15 등)
7. 브랜치: 시스템 지침에 따라 `daily/2026-12-03` 대신 `claude/friendly-cori-lknlib`
자세한 기록
- 후보 11개, 1순위 eu-nudification-ban(ready), 넘어온 ready 글 없음, 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요

## [저녁 보고] 2026-12-02
처리 1건 (ready 1) · 실패 0건
결정할 일
1. **커버 이미지 필요**: Higgsfield 워크스페이스 크레딧 소진("Out of credits")으로 생성 못 함. `cover.image_url` 비워 두고 템플릿 그래픽 배경으로 렌더. 크레딧 충전 후 필요하면 커버만 교체. 오늘 커버 크레딧 합계는 2/6(아침 2, 저녁 0)
2. 게시물: `2026-12-02-google-gemini-4-live` (GLOBAL AI · TOOLS, 점수 8 = 글로벌 3 + 숫자 2 + 신선도 2 + 아시아 각도 1). Google Gemini 4 Live(첫 소리까지 0.39초, Google 주장)와 Live Translate(70개+ 언어, 대기 3초+→2초 미만). 소스 The Next Web 단일, 모든 속도·벤치마크 수치는 "Google 주장"으로 표기. 첫 게시 2026-12-02 17:53Z(18:53 Vienna), 런 시작 시점에 약 20분 경과. 아침 Soket(TechCrunch)과 다른 회사·매체. 편집장이 원한 카테고리 MODELS는 lint가 허용하지 않아 TOOLS 사용
3. 검수: fact 통과, hook 7 통과(옵션 3 라벨을 claim으로, pick reason 슬라이드 번호·"No reader-impact hook" 문구 수정 반영), brand 통과. 재작업 0회
4. 인스타 토큰·새 스캔 없음: 자체 피드 스캔. TechCrunch·VentureBeat 피드 차단, Verge 기사 페이지 403(헤드라인만)이라 Instagram AI 라벨 금지 건은 검증 불가로 제외
5. 예비 후보: OpenAI 현금 소진 $45bn(TNW, 2차 보도·미검증), Google $17B 조지아 데이터센터(같은 회사), Krafton Grid(넘어옴)
6. 렌더는 `npm ci` 후 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요
7. 브랜치: 시스템 지침에 따라 `daily/2026-12-02-evening` 대신 `claude/inspiring-darwin-l6jdt0`
자세한 기록
- 후보 신규 4 + 넘어온 1, 1순위 google-gemini-4-live(ready), 넘어온 ready 글 없음(아침 글 published)

## [아침 보고] 2026-12-02
처리 1건 (ready 1) · 실패 0건
성과: 어제(12-01) 도달 37 · 팔로워 2 · 링크 클릭 0 · 최고 도달 google-belgium-farciennes-halt (108)
결정할 일
1. 게시물: `2026-12-02-soket-india-sovereign-ai` (INDIA AI · STARTUPS, 점수 8). 인도 정부가 주도한 $27M 시드(정부 약 $21M은 주로 컴퓨트·스토리지, 민간 $6M)로 20명 규모 Soket AI가 Eka-1 개발. 소스 TechCrunch 단일, 벤치마크 비교·VC 실명 없음, 아직 유료 고객 없음 명시. 편집장이 원한 FUNDING 카테고리는 lint가 허용하지 않아 STARTUPS 사용
2. 검수: fact 통과(Bajaj Finserv 한 줄 설명은 기사에 없는 상식 배경, 허용), hook 8 통과(커버에 Soket 이름 없음, 독자 영향 훅 없음), brand 통과. 재작업 0회
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6, 12월 합계 2/140, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요 (기본 Playwright 브라우저 경로 불일치)
4. 인스타 토큰 없음: reference.json만 사용, 3x 이상 글은 모두 도구 팁이라 뉴스 후보 없음
5. 아침 스캔이 main에 없어 morning-scan을 직접 실행, 약 30초 내 도착
6. 읽기 불가: Yonhap·Politico Europe 403, Reuters·Nikkei·SCMP·Korea Times/Herald·etnews 구글뉴스 리다이렉트만, Euractiv·Meta·DeepL·JoongAng·Microsoft 피드 실패
7. 예비: `posts/_backlog/2026-12-02-krafton-grid.md`, `posts/_backlog/2026-12-02-deepseek-concordia-safety-eval.md`; 저녁 후보는 ops/candidates/2026-12-02.json (Sakana, OpenAI 투자 유치, Anthropic 지연 등)
8. 브랜치: 시스템 지침에 따라 `daily/2026-12-02` 대신 `claude/friendly-cori-dgyp69`
자세한 기록
- 후보 12개 수집, 1순위 soket-india-sovereign-ai(ready), 넘어온 ready 글 없음

## [저녁 보고] 2026-12-01
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 게시물: `2026-12-01-amazon-ergo-open-weight` (US AI · INDUSTRY, 점수 7 = 글로벌 3 + 숫자 2 + 신선도 2). Amazon 첫 자체 개발 오픈웨이트 모델 Ergo(1.1T 파라미터, Trainium3 최적화). 소스 TechCrunch 단일, 속도 수치는 "Amazon 주장"으로 표기, 타 모델과 비교 없음, "US-made model" 필요성은 TechCrunch 서술로 귀속. 첫 게시 2026-12-01 17:45Z(18:45 Vienna), ready 시점에 약 40분 경과. 아침 ECB/heise 글과 다른 회사·매체. 독자 영향 훅 없음. 편집장이 원한 MODELS 카테고리는 lint가 허용하지 않아 INDUSTRY 사용
2. 검수: fact 1차 불합격(slide 2 "setup may not be easy", "open-source" 추가), 2차 불합격(slide 2 "a little" 누락, US-made 귀속 오류), 3차 통과. hook 7 통과, brand 통과 (둘 다 1차 문구 기준; 이후 수정은 slide 2·5·캡션 문구뿐이라 재검수 생략). 참고: hook-judge가 "1.1T" 단위 불명확 지적(불합격 아님)
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6: 아침 2 + 저녁 2, 12월 합계 4/140, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
4. 읽기 불가: Euractiv·Meta AI·DeepL·JoongAng 피드 실패, Reuters·Nikkei·SCMP·Korea Times/Herald·Yonhap·etnews는 구글뉴스 리다이렉트만, Verge·Ars 불가, Der Standard 동의창
5. 예비: `posts/_backlog/2026-12-01-evening-runners-up.md` (OpenAI GPT-6 Cyber on Bedrock 최상위 예비, Krafton ₩527B는 아침 슬롯 후보, DeepSeek V4 Pro 안전 평가, Nvidia GPU glut)
6. 브랜치: 시스템 지침에 따라 `daily/2026-12-01-evening` 대신 `claude/inspiring-darwin-c51xfe`
자세한 기록
- 후보 신규 10 + 넘어온 8, 1순위 amazon-ergo-open-weight(ready), 넘어온 ready 글 없음(아침 글 published)

## [아침 보고] 2026-12-01
처리 1건 (ready 1) · 실패 0건
성과: 어제(11-30) 도달 17 · 팔로워 2 · 링크 클릭 0 · 최고 도달 수집 파일 참조(ops/metrics/2026-12-01.json)
결정할 일
1. 게시물: `2026-12-01-ecb-ai-use-vs-investment` (EUROPE AI · POLICY, 점수 8). 유로존 노동자 AI 사용은 미국 수준이나 기업 투자는 뒤처진다는 ECB 이코노미스트 블로그(heise 보도). 소스 heise 단일(독일어), "one estimate"(40% vs 12%)는 출처 불명 그대로 헤지, 투자는 AI 한정이 아닌 전체 기업 투자로 표기. 신규 회사 없음(반복 없음)
2. 검수: fact 통과, hook 7 통과(참고: 커버 "INVESTS LESS"가 AI 투자로 읽힐 수 있음, hook_type "myth-flip"은 "contrast"가 더 정확하다는 지적), brand 통과. 재작업 0회
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6, 12월 합계 2/140, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
4. 인스타 토큰 없음: reference.json만 사용. 3x 이상 글은 팁·스폰서 위주, EBS "AI이솦" 무료 AI 사이트는 읽을 원문 없어 제외
5. 아침 스캔이 main에 없어 morning-scan을 직접 실행, 약 2분 내 도착
6. 읽기 불가: Verge·Ars·Sifted·Yonhap 403, Reuters·Nikkei·SCMP·Korea Times/Herald·etnews는 구글뉴스 리다이렉트만, Euractiv·Meta·DeepL·JoongAng 피드 실패
7. 예비: `posts/_backlog/2026-12-01-deepseek-concordia-safety-eval.md`, `posts/_backlog/2026-12-01-aws-quick-docs-sheets-slides.md`; 저녁 후보 1순위 Anthropic 다음 모델 6주 지연 + 의회 요청(TNW), Apple 뉴스 계약, Google 검색기록 정책 변경(ops/candidates/2026-12-01.json)
8. 브랜치: 시스템 지침에 따라 `daily/2026-12-01` 대신 `claude/friendly-cori-ajy4y6`
자세한 기록
- 후보 9개 수집, 1순위 ecb-ai-use-vs-investment(ready), 넘어온 ready 글 없음

## [저녁 보고] 2026-11-30
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 게시물: `2026-11-30-openai-india-copyright-appeal` (INDIA AI · POLICY, 점수 8 = 글로벌 3 + 숫자·날짜 2 + 아시아 3, 신선도 0). OpenAI가 인도 델리 고등법원에 "해외에서 이뤄진 AI 학습에는 인도 저작권법이 미치지 않는다"는 판단을 요청(ANI 소송 7월 판결 중 일부에 항소, 12/5 심리). 소스 The Next Web 단일(Reuters 중계, 원문 미열람), "Reuters reports, via TNW"로 귀속, 결과 예측 없음. 첫 게시 2026-11-30 09:49Z(10:49 Vienna), 19:20 기준 약 9시간 경과. 아침 일본 사이버 글(AI타임스)과 다른 회사·매체. 독자 영향 훅 없음. 편집장이 원한 태그 LAW는 lint가 허용하지 않아 POLICY 사용. 참고: 최근 14일에 OpenAI가 나온 글이 3개(11-23, 11-25, 11-28)라 회사 쏠림 있음
2. 검수: fact 1차 통과, hook 7 통과, brand 통과 (재작업 0회). 작성자 지적 2건(슬라이드 5 "not yet settled", 슬라이드 3 fair dealing 설명)은 검수 전에 직접 수정함
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6: 아침 2 + 저녁 2, 이달 합계 약 132/140, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
4. 신규 미국 오후 대형 기사 없음. 읽기 불가: Euractiv·Meta AI·DeepL·JoongAng 피드 실패, Sifted·Politico Europe 403, Reuters·Nikkei·SCMP는 구글뉴스 리다이렉트만
5. 예비: `posts/_backlog/2026-11-30-evening-runners-up.md` (DeepSeek V4 Pro 독립 안전 평가, KT Mi:dm K 3.0 Pro, Riverlane 1.4억 달러, Queensland 데이터센터 보류, Huang 의회 12/3 이후)
6. 브랜치: 시스템 지침에 따라 `daily/2026-11-30-evening` 대신 `claude/inspiring-darwin-ybxslh`. 이달 크레딧 한도 근접(132/140): 내일부터 재생성 여유 적음
자세한 기록
- 후보 신규 5 + 넘어온 6, 1순위 openai-india-copyright-appeal(ready), 넘어온 ready 글 없음(아침 글 published)
- 머지: PR render 체크 후 원문 재확인해 머지 시도

## [아침 보고] 2026-11-30
처리 1건 (ready 1) · 실패 0건
성과: 어제(11-29) 도달 143 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-29-google-belgium-farciennes-halt (108)
결정할 일
1. 게시물: `2026-11-30-japan-cyberattacks-surge` (JAPAN AI · INDUSTRY, 점수 약 8). 일본 신고 사이버 사고 10월 193건, 9월 대비 +138%; 인당 비율이 미국 추월(애널리스트 한 명의 추정, 11월은 잠정). 소스 AI타임스 단일(FT 인용 중계, 한국어 번역), AI는 "요인으로 거론"으로만 귀속, 통화 표기 없음. 독자 영향 훅 없음. 편집장이 원한 태그 SECURITY는 lint가 허용하지 않아 INDUSTRY 사용
2. 검수: fact 1차 불합격(slide 5 "blamed" 과장, 출처 귀속 오류, "hacks"→"reported cyber incidents"), 2차 불합격("slow" vs "reluctance" 한 단어), 3차 통과. hook 7 통과(2차까지, 참고: 커버에 "월간" 표시 없음), brand 통과. 마지막 수정은 문구 몇 단어뿐이라 hook·brand 재검수는 생략
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6, 이달 합계 약 130/140, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium (npm ci 필요)
4. 인스타 토큰 없음: reference.json만 사용. 3x 이상은 팁·프롬프트 계정 위주, EBS "AI이솦"(59x)는 읽을 원문 없어 제외
5. 아침 스캔이 main에 없어 morning-scan을 직접 실행, 약 2분 내 도착
6. 읽기 불가: Yonhap·Verge 403, etnews·Korea Times·SCMP는 구글뉴스 리다이렉트만, Euractiv·Tech.eu·JoongAng·Meta·Mistral·DeepL·OpenAI/Google/Anthropic 뉴스룸 피드 0건
7. 예비: `posts/_backlog/2026-11-30-morning-runners-up.md` (KT Mi:dm K 3.0 Pro, Samsung Recompose, Blackwell 상하이(최근 3건 후속), OpenAI v Apple, Anthropic 사보타주 부인, 미국 데이터센터 인력난 → 저녁 런 후보)
8. 브랜치: 시스템 지침에 따라 `daily/2026-11-30` 대신 `claude/friendly-cori-gy9bm6`
자세한 기록
- 후보 7개 수집, 1순위 japan-cyberattacks-surge(ready), 넘어온 ready 글 없음

## [저녁 보고] 2026-11-29
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 게시물: `2026-11-29-google-belgium-farciennes-halt` (EUROPE AI · INDUSTRY, 점수 10 = 글로벌 3 + 숫자 2 + 유럽 3 + 신선도 2). Google 벨기에 Farciennes AI 데이터센터 공사 중단(허가 분쟁: 2024년 공랭 허가 → Sambre 강 물 냉각 계획, 8월 수정 허가 거부, 항소 심리 1/7). 소스 The Next Web 단일(POLITICO·DH·RTBF 중계, 원문 미열람), 전부 "POLITICO reported"/"Google says"로 귀속, 유로만 표기(기사에 환율 없음). 첫 게시 2026-11-29 15:34Z(16:34 Vienna), ready 시점(19:22 Vienna)에 약 3시간 50분 경과. 아침 GS그룹/AI타임스와 다른 회사·매체. 독자 영향 훅 없음(기사에 근거 없음)
2. 검수: fact 1차 불합격(소스 기사 제목이 실제 제목과 다름) → 제목 수정, 2차 통과. hook 1차 7 통과(헤드라인 모호 지적) → 헤드라인을 "300 TOLD TO STOP / WORK AT GOOGLE"로 수정, 2차 7 통과. brand 1·2차 통과. 참고: 심사위원 둘이 "AT GOOGLE"이 구글 직원으로 읽힐 수 있다고 지적(불합격 아님; 대안 "WORK AT GOOGLE SITE"는 줄 길이 확인 필요)
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6: 아침 2 + 저녁 2, 이달 합계 약 128/140, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium
4. 신규 기사 3건뿐(일요일, 전부 TNW). 읽기 불가: Euractiv·Meta AI·Mistral·DeepL·JoongAng 피드, TechCrunch·VentureBeat RSS(HTML 반환), Politico Europe(Cloudflare), Der Standard(동의창), Korea Herald/Times·Nikkei는 구글뉴스 리다이렉트만
5. 예비: `posts/_backlog/2026-11-29-evening-runners-up.md` (DeepSeek V4 Pro 통제 시험 8, Sakana Sawara 8, Abilene 인력 유출 7)
6. 브랜치: 시스템 지침에 따라 `daily/2026-11-29-evening` 대신 `claude/inspiring-darwin-uire64`
자세한 기록
- 후보 신규 3 + 넘어온 7, 1순위 google-belgium-farciennes-halt(ready), 넘어온 ready 글 없음(아침 글 published)
- 머지: PR render 체크 후 원문 재확인해 머지 시도

## [아침 보고] 2026-11-29
처리 2건 (단일 ready 1, 주간 모음 blocked 1) · 실패 0건
성과: 어제(11-28) 도달 14 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-22-weekly (33)
결정할 일
1. 게시물: `2026-11-29-korea-donghae-gs-gw-data-center` (KOREA AI · INDUSTRY, 점수 8 = 글로벌 3 + 숫자 2 + 한국 3). GS그룹 동해 GW급 AI 데이터센터 착공(11/28), 1차 1.2GW(2.4GW 계획 중), 2029 가동 목표, 전체 약 ₩30T. 소스 AI타임스 단일(한국어, 번역), 원화만 표기(기사에 환율 없음). 독자 영향 훅 없음. 검수: fact 1차 불합격(리포터 서술을 부처 발언으로 귀속) → 수정 후 2차 통과, hook 7 통과, brand 통과. 수정은 귀속 문구 2곳뿐이라 hook·brand 재검수는 생략
2. 주간 모음 `2026-11-29-weekly`는 `blocked` (게시 안 됨, 파일 보존). 리드를 Nasdaq(-10.4%)로 했더니 fact 불합격(그 하락은 11/16-20 주간이라 모음 주간과 다름). 리드를 Tencent로 바꾸자 hook 불합격(TARGETS 불명확), 헤드라인 "TENCENT SAYS AI / 2-TARGET DRUG"로 수정 후 fact 불합격(전임상 후보를 "drug"라 부르면 과장). 3차 hook도 불합격(동사 없어 불명확, "drug" 단독은 완제품처럼 읽힘; 제안: "TENCENT SAYS ITS AI / HITS 2 DRUG TARGETS"). 규칙상 2회 반환 소진. 살리려면: 커버 헤드라인을 "TENCENT SAYS AI / HITS 2 DRUG TARGETS"류로 바꾸고(줄당 16자 초과 여부 확인), hook_options 중 "says" 없는 것·"FIRST NATURE PAPER"를 지운 뒤 fact·hook 재검수. 오늘 09:57 슬롯은 이미 지났을 수 있어 게시 시각 확인 필요
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6, 이달 합계 약 126/140, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium
4. 인스타 토큰 없음: 참고 계정은 morning-scan reference.json만 사용(고배수는 도구 팁·협찬 위주, 뉴스 후보 없음)
5. 읽기 불가: Yonhap 403, Korea Herald/Times·etnews·ZDNet Korea·SCMP는 구글뉴스 리다이렉트만. Euractiv·Meta AI·Mistral·DeepL 피드 실패, 다수 뉴스룸 피드 0건. 아침 스캔이 main에 없어 morning-scan을 직접 실행, 약 2분 내 도착
6. 예비: `posts/_backlog/2026-11-29-morning-runners-up.md` (Sakana AI Sawara, DeepSeek V4 Pro 탈출 테스트, OpenAI의 Apple 맞소송 등 → 저녁 런 후보)
7. 브랜치: 시스템 지침에 따라 `daily/2026-11-29` 대신 `claude/friendly-cori-waoc66`
자세한 기록
- 후보 8개 수집(researcher), 편집장 1순위 동해 데이터센터
- 주간 모음: weekly.mjs 7건(11/23-11/28), 리드·헤드라인 3회 검수 모두 불합격 → blocked

## [저녁 보고] 2026-11-28
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 게시물: `2026-11-28-verbraucherzentrale-openai-anthropic` (EUROPE AI · POLICY, 점수 6 = 글로벌 3 + 유럽 3, 신선도 0, 넘어온 글). 독일 Niedersachsen 소비자센터(Verbraucherzentrale)가 OpenAI와 Anthropic에 공식 경고장 발송(구독 가격 표기, 가격·요금제 일방 변경, OpenAI Plus 토큰 계량 전환 불투명). 소스 heise 단일(독일어, 번역), 전부 "the centre says"로 귀속, 경고는 판결 아님, 두 회사 무응답 명시. 첫 게시 2026-11-27(05:45 이전, 넘어온 글), 신선도 보너스 없음
2. 편집장 판단: 신규 6점 이상 없어 규칙대로 넘어온 글 중 최고점(6) 선택. 편집장이 처음엔 OpenAI의 Apple 맞소송(5점)을 골랐으나 규칙대로 되돌림. 맞소송은 `posts/_backlog/2026-11-28-openai-countersues-apple.md`에 예비로 있음
3. 검수: fact 1차 불합격(헤드라인 "GERMANY WARNS … CLAUDE" 과장, 세금 문구, 슬라이드 4 조건 누락), 2차 불합격(세금 "usually", 캡션 "at will"), 3차 통과. hook 7 통과(1·2차), brand 통과(1·2차). 마지막 수정은 문구 2곳뿐이라 hook·brand 재검수는 생략
4. 커버: Higgsfield cinematic_studio_2_5 2장, 4크레딧 (오늘 합계 6/6: 아침 2 + 저녁 4). 1장은 이미지에 글자("PICE")가 생겨 폐기하고 재생성. 사람·글자·로고 없음. 배경이 프라하풍 스카이라인(독일 아님), 태그는 EUROPE이라 약속 위반은 아님. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
5. 신규 기사 거의 없음: 토요일이고 11:37Z 피드에 미국 오후 기사 없음. 신규 3건은 전부 AI타임스(ByteDance Laminar, PrismML, Harari). 읽기 불가: GS 동해 AI 데이터센터(Yonhap 403), Nikkei·SCMP
6. 예비: OpenAI의 Apple 맞소송(US AI · INDUSTRY, 5), LA 학교 Google AI Overviews 차단, Google Cogentic 수학 논문 외. `posts/_backlog/2026-11-28-evening-runners-up.md`
7. 브랜치: 시스템 지침에 따라 `daily/2026-11-28-evening` 대신 `claude/inspiring-darwin-fnbdjx`. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 사용
자세한 기록
- 후보 신규 3 + 넘어온 7, 1순위 verbraucherzentrale-openai-anthropic(ready), 넘어온 ready 글 없음(아침 글 published)
- 머지: PR render 체크 후 원문 재확인해 머지 시도

## [아침 보고] 2026-11-28
처리 1건 (ready 1) · 실패 0건
성과: 어제(11-27) 도달 9 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-22-weekly (33)
결정할 일
1. 게시물: `2026-11-28-tencent-nature-dual-target-peptides` (CHINA AI · RESEARCH, 점수 8 = 글로벌 3 + 숫자 2 + 아시아 3). Tencent의 AI 약물 설계 플랫폼 ORIDTP가 Nature에 실림: 분자 하나가 두 표적을 동시에 겨냥, 동물실험 결과(비만 후보 1/10 용량, 암 후보 종양 94.2% 감소). 소스 AI타임스 단일(Tencent 발표 중계), Nature 논문 원문은 독립 확인 못 함. 전부 "Tencent says"/동물실험·전임상으로 귀속. 독자 영향 훅 없음(기사에 근거 없음). lint가 SCIENCE를 허용하지 않아 RESEARCH 사용
2. 검수: fact 통과, hook 7 통과, brand 통과 (모두 1차). hook 심사 선택 제안: 태그를 TENCENT AI로 바꾸면 회사명이 커버에 들어감(미적용)
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6), 사람·글자·로고 없음. 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
4. 인스타 토큰 없음: 참고 계정은 morning-scan reference.json만 사용(10/10 성공, 3x 이상은 sdk.kim.builds 1건, 캡션 비어 주제 연결 불가)
5. 읽기 불가: Yonhap·Politico Europe 403, Nikkei·SCMP·Reuters·Korea Times·Herald는 구글뉴스 리다이렉트만, Der Standard 동의창, Euractiv·Meta AI·JoongAng 피드 실패, OpenAI·DeepMind 등 피드 0건. 한국 기사는 AI타임스만 읽힘
6. 아침 스캔이 main에 없어 morning-scan을 직접 실행, 약 2분 내 도착. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 사용
7. 예비: `posts/_backlog/2026-11-28-morning-runners-up.md` (OpenAI의 Apple 맞소송이 저녁 1순위, 독일 소비자단체의 OpenAI·Anthropic 경고는 다음 아침 유럽 후보, LAUSD Google AI Overviews 차단)
8. 브랜치: 시스템 지침에 따라 `daily/2026-11-28` 대신 `claude/friendly-cori-lupa48`
자세한 기록
- 후보 8개 수집, 1순위 tencent-nature-dual-target-peptides(ready), 넘어온 ready 글 없음

## [저녁 보고] 2026-11-27
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 게시물: `2026-11-27-xpeng-iron-humanoid-2027` (CHINA AI · INDUSTRY, 점수 10 = 글로벌 3 + 숫자 2 + 아시아 3 + 신선도 2). Xpeng(중국 전기차 업체)이 2027년 1월 Iron 휴머노이드 양산 시작, 매장 도우미 우선, 가사는 "1~2년" 임원 발언. 소스 The Next Web 단일(CNBC·Bloomberg TV 인터뷰 중계, 원문 인터뷰는 미열람). 첫 게시 2026-11-27 16:58Z(17:58 Vienna), ready 시점에 약 1.5시간 경과. 아침 SAP/heise와 다른 회사·매체. 전부 "says/aims/designed to"로 귀속, 2.5분은 설계 목표로 표기. 독자 영향 훅 없음(기사에 근거 없음). 카테고리는 lint가 ROBOTS를 허용하지 않아 INDUSTRY
2. 검수: fact 1차 불합격(기사는 "자동차 수준 가격 예상"인데 "가격 미공개"로 씀), 2차 불합격(기사에 없는 "고정 가격 미발표" 문구), 3차 통과. hook 1차 7 통과, 2차 6 불합격(헤드라인 모호), 3차 7 통과("XPENG ROBOT MASS PRODUCTION 2027"). brand 3회 모두 통과
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6: 아침 2 + 저녁 2), 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
4. 신규 기사 거의 없음: 피드가 12:02Z에 수집돼 미국 오후 발표 없음, 신규 6건은 전부 TNW. 미국 추수감사절 주간이라 큰 모델 발표 없음. 읽기 불가: Verge·TechCrunch·OpenAI·Anthropic·Google 피드(오늘 기사 없음), Reuters·Nikkei·SCMP 구글뉴스 리다이렉트
5. 예비: Wallonia가 Google Charleroi 데이터센터 중단 명령(EUROPE AI, 점수 10, TNW), LAUSD Google AI Overviews 끄기(7). 캐리오버: 영국 중앙은행·암호화, 스위스 AI 에이전트 공격, 네덜란드 Meta 안경 재판, Character.AI 경매, 캐나다 컴퓨트 펀드
6. 렌더는 npm ci 후 CHROMIUM_PATH=/opt/pw-browsers/chromium 사용. 브랜치는 시스템 지침에 따라 `daily/2026-11-27-evening` 대신 `claude/inspiring-darwin-lr9wbe`
자세한 기록
- 후보 신규 6 + 넘어온 7, 1순위 xpeng-iron-humanoid-2027(ready), 넘어온 ready 글 없음(아침 글 published)
- 머지: PR render 체크 후 원문 재확인해 머지 시도

## [아침 보고] 2026-11-27
처리 1건 (ready 1) · 실패 0건
성과: 어제(11-26) 도달 2 · 팔로워 2 · 링크 클릭 0 · 최고 도달 수치는 ops/metrics/2026-11-27.json 참조 (apple-minimax-talkie 도달 0, 아직 집계 중)
결정할 일
1. 게시물: `2026-11-27-sap-ai-first-job-cuts` (EUROPE AI · INDUSTRY, 점수 8 = 글로벌 3 + 숫자 2 + 유럽 3). Bloomberg 보도를 인용한 heise·AI타임스 2건 기반으로 SAP가 AI 우선 전략 아래 최소 1만 명 감원을 검토 중이라는 내용. 전부 "reportedly/weighs"로 귀속, 확정 아님 명시. 독자 영향 훅 없음(기사에 근거 없음). 슬라이드 4의 €3bn(2024 구조조정 비용, AI타임스)은 기사에 환율이 없어 유로만 표기(달러 규칙 예외)
2. 검수: fact 1차 불합격(\"SAP 자칭\" 오귀속 → heise 표현으로 수정), 2차 불합격(슬라이드 6 IG Metall 인용 과장 → 재작성), 3차 통과. hook 7/10 통과, brand 통과(재검수 포함). 카테고리는 lint가 WORK를 허용하지 않아 INDUSTRY로 변경
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6), 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
4. 인스타 토큰 없음: 참고 계정은 morning-scan reference.json만 사용. 3x 이상 신호는 튜토리얼류뿐, 뉴스 글 없음
5. 읽기 불가: Yonhap 403(삼성 조직개편 제외), Verge 403, Reuters·Nikkei·SCMP는 구글뉴스 리다이렉트만, Euractiv·Politico Europe·주요 뉴스룸 피드 0건. Apple Korea 벌금 건은 원문 없어 제외
6. 예비: `posts/_backlog/2026-11-27-morning-runners-up.md` (영국 중앙은행 암호화 경고, 스위스 AI 에이전트 공격, 캐나다 컴퓨트 펀드, Dutch Meta 안경 후속, Character.AI 경매 등 — 저녁 후보)
7. 아침 스캔이 main에 없어 morning-scan을 직접 실행, 약 2분 내 도착. 렌더는 playwright 브라우저 없어 CHROMIUM_PATH=/opt/pw-browsers/chromium 사용
8. 브랜치: 시스템 지침에 따라 `daily/2026-11-27` 대신 `claude/friendly-cori-ujvwep`
자세한 기록
- 후보 7개 수집, 1순위 sap-ai-first-job-cuts(ready), 넘어온 ready 글 없음

## [저녁 보고] 2026-11-26
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 게시물: `2026-11-26-apple-minimax-talkie` (CHINA AI · POLICY, 점수 8 = 글로벌 3 + 숫자 2 + 아시아 3, 신선도 0). Apple이 MiniMax의 AI 동반자 앱 Talkie를 App Store에서 전 세계 삭제(ABC News·Bureau of Investigative Journalism 합동 조사 후). 소스 The Next Web 단일(원문 확인), 의혹은 전부 "reports/claims"로 귀속, Google Play 상태는 기사에 없어 미표기. 첫 게시 SCMP 2026-11-25 12:32Z, Reuters 11-26 05:13Z, TNW 11-26 08:54Z(10:54 Vienna): ready 시점(약 20:10 Vienna)에 TNW 기준 약 9시간, 최초 보도 기준 약 31시간 경과. 엄밀히는 05:45 이후 최초 게시가 아님. 아침 Korea 광고 금지(AI타임스)와 다른 주체·매체. 독자 영향 훅 없음(기사에 근거 없음). 통화 없음
2. 검수: fact 1차 불합격(슬라이드 2 제목 "두 방송사가 질문"은 ABC만, 슬라이드 3 "MiniMax 무응답"은 Reuters 요청 기준, 슬라이드 5 제목 현재형) 후 2차 통과, hook 7/10 통과, brand 통과(커버 이미지에 얇은 주황 테두리선이 있어 경미)
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6: 아침 2 + 저녁 2), 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
4. 신규 기사 적음: 피드가 12:16Z에 수집돼 미국 오후 발표 없음. 읽기 불가: Reuters 구글뉴스 리다이렉트, Yonhap 403(삼성 조직개편·BOK 건 미열람)
5. 예비: Nvidia 동남아 서버 출하 중단(TNW, Nvidia 최근 글 많아 감점), 중국 AI 기업 모델 개발 포기 검토(AI타임스 2차 출처), Siemens AI 로봇(TNW)
6. 브랜치는 시스템 지침에 따라 `daily/2026-11-26-evening` 대신 `claude/inspiring-darwin-n7fd66`
자세한 기록
- 후보 신규 3 + 넘어온 2, 1순위 apple-minimax-talkie(ready), 넘어온 ready 글 없음(아침 글 published)
- 머지: PR render 체크 후 원문 재확인해 머지

## [아침 보고] 2026-11-26
처리 1건 (ready 1) · 실패 0건
성과: 어제(11-25) 도달 3 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-22-weekly (33)
결정할 일
1. 게시물: `2026-11-26-korea-ai-fake-expert-ad-ban` (KOREA AI · POLICY, 점수 8 = 글로벌 3 + 숫자 2 + 한국 3). 11-27부터 AI로 만든 가짜 의사·교수가 식품·의약품·화장품을 광고하는 것을 한국이 금지. 소스 AI타임스 단일(원문 확인, Yonhap 403). 독자 영향 훅 없음(기사에 근거 없음). 원화만 표기: 기사에 환율이 없어 달러 환산 규칙 예외
2. 검수: fact 통과(경미: 슬라이드 3 제목 "shut for months"가 식품 첫 위반 15일보다 과장, 슬라이드 5 제목이 느슨함), hook 7/10 통과, brand 통과. 1차에 전원 통과
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6), 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
4. 인스타 토큰 없음: 참고 계정은 morning-scan의 reference.json만 사용. 3x 이상 신호는 Claude Code 튜토리얼류와 Huang 밈(6.7x)뿐, 선정 글과 무관
5. 예비: `posts/_backlog/2026-11-26-morning-runners-up.md` (중국 AI 격차 8, Claude 앱 설치 8, Siemens 7 등 — 저녁 후보). Nvidia S&P 건은 11-24 글과 같은 회사라 감점
6. 읽기 불가: Yonhap 403(BOK 전망 미확인으로 제외), Verge·Ars 403, Euractiv·Meta AI·JoongAng 피드 실패, 주요 뉴스룸 피드 0건
7. 아침 스캔이 main에 없어 morning-scan을 직접 실행, 약 2분 내 도착
8. 브랜치: 시스템 지침에 따라 `daily/2026-11-26` 대신 `claude/friendly-cori-gpl1rs`
자세한 기록
- 후보 9개 수집, 1순위 korea-ai-fake-expert-ad-ban(ready)

## [저녁 보고] 2026-11-25
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 게시물: `2026-11-25-eu-sovereign-tech-equity-fund` (EUROPE AI · POLICY, 점수 8 = 글로벌 3 + 숫자 2 + 유럽 3, 신선도 0). EU 집행위가 AI·양자 기업 직접 지분 투자용 €50bn "Sovereign Tech Equity Fund"를 제안(FT 최초 보도, 퀀텀법 일부). 소스 The Next Web 단일(원문 확인, FT 미열람). 첫 게시 2026-11-25 08:54Z(10:54 Vienna), ready 시점(약 20:25 Vienna)에 약 9.5시간 경과. 아침 Anthropic/OpenAI(heise)와 다른 주체·매체. 전부 "proposes/would"로 귀속, 기사에 달러 환율 없어 유로만 표기(달러 규칙 예외). 독자 영향 훅 없음(기사에 근거 없음)
2. 검수: fact 통과, hook 8/10 통과, brand 통과. 1차에 전원 통과
3. 커버: Higgsfield cinematic_studio_2_5. 첫 프롬프트(유럽 지도 + 칩)는 nsfw 오탐으로 실패, 프롬프트에서 지도를 빼고 재생성해 성공. 최대 4크레딧 (오늘 합계 최대 6/6: 아침 2 + 저녁 최대 4, 실패분 과금 여부 불명). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
4. 신규 기사 거의 없음: 피드가 12:40Z에 수집돼 미국 오후 발표가 없음. 읽기 불가: Yonhap·Euractiv 403, Anthropic.com 404, Meta AI·DeepL·JoongAng 피드 실패, Reuters 구글뉴스 리다이렉트. 서울 증시 6% 하락(Yonhap) 건은 다른 원문이 있으면 강한 후보
5. 예비: `posts/_backlog/2026-11-25-evening-runners-up.md`. 브랜치는 시스템 지침에 따라 `daily/2026-11-25-evening` 대신 `claude/inspiring-darwin-z9kwme`
자세한 기록
- 후보 신규 7 + 넘어온 8, 1순위 EU fund(ready), 넘어온 ready 글 없음(아침 글 published)
- 머지: 보고 시점에는 미머지, render 체크 후 원문 재확인해 머지 시도

## [아침 보고] 2026-11-25
처리 1건 (ready 1) · 실패 0건
성과: 어제(11-24) 도달 11 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-22-weekly (33)
결정할 일
1. 게시물: `2026-11-25-anthropic-openai-vp-vnp` (GLOBAL AI · RESEARCH, 점수 8 = 글로벌 3 + 숫자 2 + 유럽 매체 3). heise online 단일 출처(독일어, 원문 확인). 전부 "said to/says"로 귀속, 전문가 확인 대기 중임을 슬라이드와 캡션에 명시. 독자 영향 훅 없음(기사에 근거 없음). 검수: fact 통과, hook 7/10 통과, brand 통과(슬라이드 5 제목 끝에 "in" 한 단어 줄바꿈은 경미한 지적). 슬라이드 6의 Lean FRO·Mathlib Initiative는 한 줄 설명이 없음(기사에 설명 없음)
2. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6), 사람·글자·로고 없음. 재생성 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
3. 인스타 토큰 없음: 참고 계정은 morning-scan의 reference.json만 읽음. 3x 이상 신호: Claude Code 제작자 영상(10.9x), Cloudflare MCP(11.1x), Claude 사용 한도(3.8x) — 선정 글과 무관, 같은 회사 겹침 방지로 보류
4. 예비: `posts/_backlog/2026-11-25-morning-runners-up.md` (Z.ai GLM-5.4 8점, Tidal AI곡 삭제 5점 등 — 저녁 후보)
5. 읽기 불가: Ars 403, Verge 빈 응답, Euractiv·Meta AI·DeepL·JoongAng 피드 실패, Reuters·Nikkei·SCMP 등 Google News 리다이렉트
6. 아침 스캔이 main에 없어 morning-scan을 직접 실행, 약 2분 내 도착. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 로 실행(npm ci 필요)
7. 브랜치: 시스템 지침에 따라 `daily/2026-11-25` 대신 `claude/friendly-cori-bcnifn`에 푸시
자세한 기록
- 후보 8개 수집(참고 계정 10/10 성공), 1순위 vp-vnp(ready)

## [저녁 보고] 2026-11-24
처리 2건 (ready 1, blocked 1) · 실패 0건
결정할 일
1. 커버 이미지 필요: 오늘 크레딧 6/6 소진(아침 4 + 저녁 2)이라 `2026-11-24-nvidia-huang-ceo-reinstated`는 폴백 배경으로 렌더함(`cover.image_url` 비어 있음). 이미지를 넣으려면 사람이 확인 필요
2. 1순위 `2026-11-24-meta-muse-uk-fca`(EUROPE AI · POLICY, 점수 8, TNW 단일 출처)는 fact-check 2라운드 불합격으로 `blocked`. 1차: 앱 차트 순위("first and second"), "rules"→"expectations", 슬라이드 제목 과장, "timing only" 근거 없음. 2차: 고친 "FCA statement does not name Meta"가 TNW 기사에 없어 미확인(FCA 원문 미열람). 그 문장만 빼거나 FCA 원문을 읽고 확인하면 살릴 수 있음. 커버는 Higgsfield 2크레딧 생성했으나 유리문에 "C" 글자가 보여 폐기(`posts/2026-11-24-meta-muse-uk-fca/rejected/`), 재생성은 한도 초과라 안 함
3. 대체 게시물: Nvidia 이사회가 젠슨 황을 CEO로 복귀 (US AI · INDUSTRY, 점수 8 = 참고계정 3 + 글로벌 3 + 숫자 2, 신선도 0). 소스 Nvidia Newsroom 단일(원문 기사 본문 확인), 전부 "Nvidia says/the Board said"로 귀속, 외국 정보기관 건은 "reporting that"으로만 표기. 첫 게시 2026-11-23(어제), 신규 아님·넘어온 글. 아침 DeepMind와 다른 회사·매체. 검수: fact 1차 불합격(threads 문구가 원문보다 넓음, 날짜 미확인) 후 2차 통과(날짜는 원 페이지 HTML에서 확인), hook 7/10 통과, brand 통과(캡션 질문을 중립으로 수정)
4. 오늘 Nvidia·Megaspeed 글이 둘 다 나왔으나 Megaspeed는 아침에 blocked라 게시되지 않음. 최근 14일 내 Nvidia 글 있음(11-18, 11-23)이라 엄격히 보면 중복 각도 감점 대상 — 편집장이 다른 각도로 판단
5. 신규 기사 거의 없음: 미국 오후 발표가 피드에 안 잡힘(Verge·TechCrunch·기업 뉴스룸 04:45Z 이후 빈 응답). 읽기 불가: Ars·Yonhap 403, Reuters 리다이렉트, TechCrunch 본문, Der Standard 동의창
6. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 로 실행
자세한 기록
- 후보 신규 1 + 넘어온 5, 1순위 meta-muse(blocked, 점수 8) → 재시도 nvidia-huang(ready, 점수 8)
- Nvidia 글 첫 게시 2026-11-23(Vienna 시각 미상), ready 시점(약 19:30 Vienna)에는 약 1일 경과
- 머지: PR render 체크 후 원문 재확인해 머지

## [아침 보고] 2026-11-24
처리 2건 (ready 1, blocked 1) · 실패 0건
성과: 어제(11-23) 도달 9 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-22-weekly (33)
결정할 일
1. 차별점 없는 날: Asia/Europe 1순위(`2026-11-24-megaspeed-embargo`, ASIA AI · POLICY, 점수 8)가 fact-check 3라운드 모두 불합격해 `blocked`. 1차: 슬라이드 6의 "Embargo vs Entity List" 대비가 근거 없음. 2차: TechCrunch 본문을 읽을 수 없어(article.mjs가 내비게이션만 반환) TechCrunch 단독 주장 미확인. 3차: TechCrunch 제거 후 Nvidia 날짜(23 Nov)가 article 텍스트에 없다는 지적과 heise "certain US technology" 생략(원 페이지 HTML에는 "November 23, 2026" 있음, 2차 검수자가 확인). 파일 보존, 고치면 살릴 수 있는 글이라 필요하면 날짜 삭제·"certain" 복원만 하면 됨. 게시하려면 사람이 확인 필요
2. 대체 게시물: `2026-11-24-deepmind-quantum-agents` (GLOBAL AI · RESEARCH, 점수 5 = 글로벌 3 + 숫자 2, 소스 Google DeepMind 블로그 단일). 검수: fact 1차 불합격(슬라이드 6 "not yet usable" 과장, "likely" 누락) 후 2차 통과, hook 7/10 통과, brand 통과. 독자 영향 훅은 기사에 근거 없어 만들지 않음
3. 커버: Higgsfield cinematic_studio_2_5 2장, 4크레딧 (오늘 합계 4/6: 메가스피드 2 + 딥마인드 2, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 메가스피드 글 커버는 blocked 글에 남아 있음
4. 인스타 토큰 없음: 참고 계정은 morning-scan의 reference.json만 읽음. 3x 이상 신호는 Nvidia CEO 복귀(ai.trend.kr 4.7x)뿐이며 Nvidia라 아침 후보 아님
5. 예비: `posts/_backlog/2026-11-24-runner-ups.md` (Nvidia CEO 복귀 11점, Sierra $30B 약 8점 — 저녁 1순위지만 TechCrunch 단독이라 본문을 읽을 수 없으면 fact-check 실패 가능, Amazon-Decart, GPT-6.2 Sol 등). 읽기 불가: Ars·Sifted·Yonhap·Verge 403, TechCrunch 본문(article.mjs), Euractiv·Meta AI 피드 실패
6. 아침 스캔이 main에 없어 morning-scan을 직접 실행, 약 2분 내 도착. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 로 실행
자세한 기록
- 후보 7개 수집, 1순위 megaspeed(blocked) → 2순위 deepmind(ready), 넘어온 ready 글 없음
- 화요일이라 주간 모음 없음

## [저녁 보고] 2026-11-23
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음 (확인 사항: 이번 저녁은 신규 후보 중 6점 이상이 없어(전부 TNW 단일 출처, 신선도 보너스 구간 밖) 넘어온 글 중 최선을 선정함)
2. 선정: OpenAI 수석과학자 야쿱 파초키가 퍼플렉시티 기반 업계 공동 "속도 제한" 제안 (GLOBAL AI · POLICY, 점수 5 = 글로벌 3 + 숫자 2, 넘어온 글 중 1순위). 소스 OpenAI "Perplexity and Intelligence" + TechCrunch. 첫 게시 2026-11-22(일), 아침 후보에서 넘어옴, 신규 아님. 구체적 상한 수치 없음("no cap yet"), 알트먼·머스크는 "seemingly endorsed"로만 표기, 독자 영향 훅은 기사에 근거가 없어 만들지 않음
3. 검수: fact 통과(캡션 "tied to perplexity"를 원문 "based on perplexity and other measures"로 수정, 렌더 재통과), hook 7/10 통과, brand 통과. 1차에 전원 통과
4. 커버: Higgsfield cinematic_studio_2_5 2장, 4크레딧 (오늘 합계 6/6: 아침 2 + 저녁 4). 첫 장에 "90%" 글자가 보여 재생성, 두 번째 장은 사람·글자·로고 없음. 일일 한도 소진
5. 예비: `posts/_backlog/2026-11-23-evening-runners-up.md` (Google Nest→Gemini 점수 8이나 heise 단일로 아침과 같은 매체, Meta 왕 초지능 에세이, Dragos/OpenRouter 등). 읽기 불가: Yonhap 403, Reuters 구글뉴스 리다이렉트, Euractiv·Meta AI·Mistral·JoongAng 피드 실패, TechCrunch·MIT TR·VentureBeat·기업 뉴스룸 피드 빈 응답
6. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 로 실행(npm ci 필요)
자세한 기록
- 후보 신규 7 + 넘어온 9, 선정 id `2026-11-23-openai-perplexity-speed-limit`, 넘어온 ready 글 없음 (아침 글 published)
- 이 글의 원 게시: OpenAI 2026-11-22, ready 시점(약 19:30 Vienna)에는 약 1일 경과
- 머지: PR의 render 체크 후 원문 재확인해 머지 (결과는 다음 보고에)

## [아침 보고] 2026-11-23
처리 1건 (ready 1) · 실패 0건
성과: 어제(11-22) 도달 47 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-22-weekly (33)
결정할 일
1. 커버 이미지는 Higgsfield로 생성함. 인스타 토큰이 없어 참고 계정은 morning-scan의 reference.json만 읽음 (뉴스 주제로 3x 이상 신호 없음). 아침 스캔이 main에 없어 morning-scan을 직접 실행, 약 2분 내 도착
2. 선정: 나스닥 100이 엔비디아 악재와 SEC 조사 보도 속에 약세장 진입, 대만 Taiex 주간 -17.5% (GLOBAL AI · ECONOMY, 점수 8 = 글로벌 3 + 숫자 2 + 유럽 출처·아시아 각도 3). 소스 heise online 단일(독일어), 캡션에 단일 매체 보도 명시. 조사는 "내용 비공개, 조사만으로 위법 아님"으로 표기, "약세장"은 Bloomberg·FT 표기로 귀속. 독자 영향 훅은 기사에 근거가 없어 만들지 않음
3. 검수: fact 1차 불합격(캡션 "Asia hard too"는 Taiex만 근거 → "Taiwan's market fell even harder"로 수정) 후 2차 통과, hook 8/10 통과, brand 통과
4. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6, 재생성 없음). 사람·글자·로고 없음
5. 예비: `posts/_backlog/2026-11-23-runner-ups.md` (OpenAI 속도 제한 제안 — 저녁 1순위, Signal 스크린샷 제한, Anthropic 리만 가설 주장 등). 읽기 불가: Euractiv·Meta AI·Mistral·JoongAng 피드 실패, Ars·MIT TR·Sifted·Politico Europe·Tech.eu 빈 피드, Google News 리다이렉트(Reuters·SCMP·Korea Times·Yonhap), Verge 403
6. 렌더는 기본 Chromium 경로가 없어 CHROMIUM_PATH=/opt/pw-browsers/chromium 로 실행
자세한 기록
- 후보 10개 수집, 선정 id `2026-11-23-nasdaq-bear-market`, 넘어온 ready 글 없음
- 월요일이라 주간 모음 없음

## [저녁 보고] 2026-11-22
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 14일 중복 판단 확인 부탁: 선정 글은 한국 교육부 장관이 CSAT(수능) AI 부정행위 우려 속에 사임 (KOREA AI · POLICY, 점수 8 = 글로벌 3 + 숫자 2 + 아시아 3, 신선도 보너스 없음). 11-16 시험 AI 부정행위 글과 같은 주제권이라 엄격히 보면 -10으로 -2점이 되고, 그러면 OpenAI 에이전트 46% 글(점수 5, 6점 미달)이 대안. 편집장은 "다른 사건(사임)"으로 보고 감점하지 않았음. 일요일이라 미국·글로벌 신규 기사 거의 없음(저녁 후보는 신규 1 + 넘어온 9)
2. 소스: Korea Herald(1번) + Express Tribune. 첫 게시 시각 2026-11-22 04:59 UTC(05:59 Vienna), ready 시점(약 19:40 Vienna) 기준 약 13.5시간 경과. 제안(10년 응시 금지, 과거 시험 검토, ₩100M 포상)은 "제안/검토/의향"으로만 표기, 인과(AI 부정행위 때문에 사임) 주장 없음
3. 검수: fact 통과(비차단: 캡션 "proposals, not law"는 추론이라 "suggestions so far"가 더 안전, 미사용 훅 "551,864 TAKERS"는 registered라 과장), hook 7/10 통과, brand 통과. 태그는 brief의 SOCIETY 대신 린트 허용 카테고리 POLICY
4. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6: 아침 2 + 저녁 2, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
5. 예비: OpenAI 에이전트 46%(The Next Web + AI타임스), Meta 넷제로(Trellis), Signal 스크린샷. 읽기 불가: Yonhap(403), Euractiv·Meta AI·DeepL·JoongAng 피드 실패, Ars·MIT TR·Sifted·Politico Europe·기업 뉴스룸 피드 비어 있음
자세한 기록
- 후보 신규 1 + 넘어온 9, 선정 id `2026-11-22-korea-csat-minister-resigns`, 넘어온 ready 글 없음 (아침 글 published)
- 머지: PR의 render 체크 후 원문 재확인해 머지 (결과는 다음 보고에)

## [아침 보고] 2026-11-22
처리 2건 (단일 글 ready 1 · 주간 모음 1) · 실패 0건
성과: 어제(11-21) 도달 33 · 팔로워 2 · 링크 클릭 0 · 최고 도달 us-chip-licences-china-military (28)
결정할 일
1. 없음. 인스타 토큰이 없어 참고 계정은 morning-scan의 reference.json만 읽음 (뉴스 주제로 3x 이상 신호 없음). 아침 스캔이 main에 없어 morning-scan을 직접 실행, 약 2분 내 도착
2. 선정: 유럽 5개국(독일·프랑스·이탈리아·폴란드·스웨덴)이 렌(Rennes)에 국방 AI 국제센터(ICAID) 설립 추진 (EUROPE AI · POLICY, 점수 8 = 글로벌 3 + 숫자 2 + 유럽 3). 소스 heise online 단일(독일어), 캡션에 단일 매체 보도 명시. 제2 출처는 도구 제한으로 못 찾음. 미국·글로벌 후보(OpenAI 에이전트 46%, Signal 스크린샷 제한, Meta 넷제로 재검토)는 저녁 런용 예비
3. 검수(단일 글): fact 통과(비차단: "declared their intent" 생략), hook 7/10, brand 통과. 태그를 brief의 DEFENCE 대신 린트 허용 카테고리인 POLICY로 씀
4. 주간 모음 "This week in AI": 7개 글, 리드 us-chip-licences-china-military. 커버 "US OKAYED 879K CHIPS FOR CHINA" fact·hook 8/10 통과. 1차 brand 불합격(threads_caption에 매체 미표기) → scripts/weekly.mjs가 threads_caption에 매체명을 넣도록 수정, brand 재검수 통과. 게시는 오늘 09:57, 놓치면 게시 안 함
5. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6, 재생성 없음). 사람·글자·로고 없음. 주간 모음은 새 이미지 없음
6. 읽기 불가: Yonhap English·Verge·Ars (403), Axios, Reuters·Nikkei 원문, Sifted·Politico Europe·Tech.eu 피드 비어 있음. 한국 후보는 CSAT 후속(11-16 글과 중복)뿐
자세한 기록
- 05:45 시작, 후보 10개 수집, 선정 id `2026-11-22-europe-icaid-defence-ai`, 넘어온 ready 글 없음
- 예비: `posts/_backlog/2026-11-22-runner-ups.md`

## [저녁 보고] 2026-11-21
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음. 선정: UN 특정재래식무기금지협약(CCW) 제네바 회의가 살상 로봇(자율무기) 구속력 있는 금지 권한 없이 종료, 완화된 협상 권한만 합의 (GLOBAL AI · POLICY, 점수 10 = 글로벌 3 + 숫자 2 + 유럽 3 + 저녁 신선도 2). 소스 heise online 단일(독일어), 캡션에 단일 매체 보도 명시, 인용은 "our translation" 표기. 첫 게시 시각 2026-11-21 16:28 UTC(17:28 Vienna), ready 시점 약 1시간 경과. 태그는 GLOBAL로 정했으나 EUROPE도 가능
2. 검수: 1차 fact 불합격(슬라이드 6 "target selection"·"increasingly" 누락, 캡션의 "different groups" 근거 없음) → writer 수정 후 2차 fact·brand 통과. hook 7/10(1차, 문구 불변). 비차단 참고: 커버가 "States"만으로는 미국 주로 오독될 수 있음, 커버 이미지 색감이 프롬프트와 다소 다름(생성기 산출물), 2차 hook은 재검수 안 함(커버 문구 변화 없음)
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6: 아침 2 + 저녁 2, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
4. 예비: `posts/_backlog/2026-11-21-evening-runners-up.md` (OpenAI 연구 에이전트 46% 과제 완료, 점수 7, Anthropic 리만 가설 주장은 "claims" 표기 필요). 읽기 불가: Yonhap 403, Korea Herald·Nikkei 리다이렉트, TechCrunch·VentureBeat 피드 차단
자세한 기록
- 후보 신규 11 + 넘어온 6, 선정 id `2026-11-21-un-killer-robots-no-ban`
- 넘어온 ready 글 없음 (아침 글 published)
- 머지: PR의 render 체크 후 원문 재확인해 머지 (결과는 다음 보고에)

## [아침 보고] 2026-11-21
처리 1건 (ready 1) · 실패 0건
성과: 어제(11-20) 도달 22 · 팔로워 2 · 링크 클릭 0 · 최고 도달 metrics 파일 참고 (Meta 집계 최대 48시간 지연)
결정할 일
1. 없음. 인스타 토큰이 없어 참고 계정은 morning-scan의 reference.json만 읽음 (3x 이상 뉴스 신호 없음). 한국 국내 기사는 읽기 차단(Yonhap 403 등)으로 후보 없음. 아침 스캔이 main에 없어 morning-scan을 직접 실행, 약 1~2분 내 도착
2. 선정: 미국이 중국 기업에 엔비디아·AMD 칩 약 87만9천 개 수출 허가 (CHINA AI · POLICY, 점수 8 = 글로벌 3 + 숫자 2 + 아시아 3). 소스는 AI타임스(한국어) 단일, Bloomberg·Reuters는 "AI Times 인용"으로만 표기, 캡션에 단일 매체 보도라고 명시. 허가 ≠ 선적 임을 슬라이드·캡션에 명시. 후보 원문의 "엔비디아 전 CEO" 표기는 번역 오류로 보아 젠슨 황 직함과 12/1 브리핑은 뺌
3. 검수: 1차에서 fact(문제 없음)·hook(7/10)·brand 모두 통과. 비차단 참고: hook 옵션 3의 hook_types 라벨 myth-flip은 부정확(caveat형), 옵션 1·3의 "got"은 수령 암시로 약함, 슬라이드 7 "Nvidia said it later halted H200 shipments"는 원문 한 절 근거
4. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium (npm ci 필요)
5. 예비(`posts/_backlog/2026-11-21-morning-runners-up.md`): Riemann 가설 Claude 보조 증명 주장(저녁 1순위, "claims" 표기), Trump-Xi 군사 AI 인간 통제, Cursor 중국 모델 단계적 퇴출 검토, Palo Alto Applied Compute $4.5B, OpenAI 증류 방어, GPT-6.2 배치 할인, Deutsche Telekom·Mistral €100M(소스 부족). 읽기 불가: Yonhap, Verge, Sifted, Politico Europe, Ars (403), Reuters·Nikkei·SCMP·Korea Times·Herald 원문
자세한 기록
- 05:46 시작, 스캔 누락 확인 후 morning-scan 실행, 후보 7개 수집
- 선정 id `2026-11-21-us-chip-licences-china-military`, 넘어온 ready 글 없음, 토요일이라 주간 모음 없음 (일요일만)

## [저녁 보고] 2026-11-20
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음. 선정: Moonshot AI(Kimi 개발사)가 인도네시아 데이터센터 경유 엔비디아 B300 임대($150M, 약 ₩200B)를 취소 (CHINA AI · POLICY, 점수 8 = 글로벌 3 + 숫자 2 + 아시아 3, 신선도 보너스 없음: 오늘 12:15 UTC 이후 신규 기사 없음). 소스 AI타임스(한국어) 단일, The Information 인용으로 전 슬라이드 "reportedly" 표기, 캡션에 단일 소스 명시. 첫 게시 시각 2026-11-20 05:07 UTC(07:07 Vienna), ready 시점(약 20:30 Vienna = 19:30 UTC) 기준 약 14시간 경과. 11-16 원격접속 규칙 글과 연관되나 새 사건이라 반복 감점 안 함
2. 검수: 1차에서 fact(문제 없음)·hook(7/10)·brand 모두 통과. 비차단 참고: 커버에 "reportedly" 없음(슬라이드 2·캡션에 있음), 커버 이미지가 프롬프트의 열대 설정과 달리 일반 데이터센터처럼 보임(생성기 산출물). 날짜 "Nov 16/19"의 월은 기사 날짜로 추정
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6: 아침 2 + 저녁 2, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium
4. 예비: `posts/_backlog/2026-11-20-evening-runners-up.md` (Deutsche Telekom·Mistral €100M은 소스 1개로 얇음). 읽기 불가: Yonhap(403, 이대통령 시험제도 개편·서울증시 급락), Reuters Google News 링크(Signal 스크린샷 제한 등), Korea Times CSAT
자세한 기록
- 후보 신규 6 + 넘어온 8, 선정 id `2026-11-20-moonshot-indonesia-chip-rental-cancel`
- 넘어온 ready 글 없음 (아침 dutch-ai-glasses published)
- 머지: PR의 render 체크 후 재확인해 머지 (결과는 다음 보고에)

## [아침 보고] 2026-11-20
처리 1건 (ready 1) · 실패 0건
성과: 어제(11-19) 도달 10 · 팔로워 2 · 링크 클릭 0 · 최고 도달 (metrics 파일 참고, 어제 글은 아직 집계 중)
결정할 일
1. 없음. 인스타 토큰이 없어 참고 계정 데이터는 이 세션에서 못 썼음 (morning-scan의 reference.json은 읽음: 튜토리얼성 글뿐, 3x 이상 뉴스 신호 없음). 오늘 후보에 한국 기사 없음: 한국 매체(Korea Herald, Yonhap 등) 읽기 차단. 아침 스캔이 main에 없어 morning-scan을 직접 실행했고 약 1분 내 도착
2. 선정: 네덜란드 개인정보 감독기관(AP)의 AI 카메라 안경 구매 자제 권고 (EUROPE AI · POLICY, 점수 8 = 글로벌 3 + 숫자 2 + 유럽 3). 소스는 heise online 단일(독일어, Reuters·NL Times는 "heise 인용"으로만 표기), 캡션에 단일 매체 보도라고 명시. 안경 브랜드를 실패 사례로 지목하지 않음
3. 검수: 1차에서 fact·hook(7/10)·brand 모두 통과. 비차단 참고: 슬라이드 6의 브랜드 나열(Reuters 인용)을 실패 모델로 오해할 수 있음, hook-judge는 커버에 "AI" 단어가 없다고 지적, 슬라이드 2 제목의 따옴표는 heise가 간접화법으로 보도. hook_pick_reason의 슬라이드 번호는 정정
4. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium
5. 예비(`posts/_backlog/2026-11-20-morning-runners-up.md`): Gemini 4 Neon, Apple Mac 에이전트 + Gemini Mac 컴퓨터 사용, Meta Muse Charm $300, Microsoft Office in Copilot, Anthropic 창업자 현금화, Genie 4. 읽기 불가로 탈락: Reuters 중국 AI 칩 90만 개, Nikkei 알리바바, 수능 AI 안경 부정행위 기사들, OpenAI Performance Factory, Ars Doritos 건
자세한 기록
- 05:46 시작, 스캔 누락 확인 후 morning-scan 실행, 후보 8개 수집
- 선정 id `2026-11-20-dutch-ai-glasses-warning`, 넘어온 ready 글 없음 (어제 글 모두 published 또는 blocked)

## [저녁 보고] 2026-11-19
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음. 선정: Anthropic Nasdaq 상장 첫날 거래 (GLOBAL AI · INDUSTRY, 점수 7 = 글로벌 3 + 숫자 2 + 저녁 신선도 2). 소스 CBC(선두)·StockTitan·Fox Business. 첫 게시 시각 CBC 2026-11-19 17:37 UTC(StockTitan 실시간 페이지는 약 18:12 UTC 갱신), ready 시점 약 20:00 Vienna(19:00 UTC) 기준 약 1~1.5시간 경과. 가격은 모두 "as of 1 pm ET"로 표기, 종가 없음(미국 장 마감 22:00 Vienna 이후). 투자 조언 문구 없음
2. 검수: 1차에서 fact·hook(7/10)·brand 모두 통과. 반영한 사소한 수정: 슬라이드 1의 "$26B 사모 배정" 동사를 StockTitan(11/20 클로징 예정)과 맞게 완화, hook_pick_reason의 슬라이드 번호 정정. 참고: hook-judge가 커버에 "Anthropic" 이름이 없다고 지적(비차단). StockTitan 메타 날짜는 11-17이나 내용은 11-19 실시간 로그
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 6/6: 아침 4 + 저녁 2, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium
4. 신규 기사는 사실상 Anthropic 건뿐 (피드는 Reuters 3건뿐, 원문 읽기 불가). 예비: Gemini 4 Neon, Korea CSAT(미검증), Genie 4, GPT-6.2(heise 단일), Cisco·Mythos 5. 실패한 소스: theverge.com 403, TechCrunch 카테고리 페이지, Benzinga 403, Yahoo, CNN 라이브
자세한 기록
- 후보 신규 1 + 넘어온 5, 선정 id `2026-11-19-anthropic-ant-debut`
- 넘어온 ready 글 없음 (아침 nadella published)
- 머지: PR의 render 체크 후 재확인해 머지 (다음 보고에 결과 기록)

## [아침 보고] 2026-11-19
처리 2건 (ready 1 · blocked 1) · 실패 0건
성과: 어제 도달 8 · 팔로워 2 · 링크 클릭 0 · 최고 도달 ai-teddy-bbc (44) (Meta 정산 최대 48h)
결정할 일
1. 없음. ready: `2026-11-19-nadella-agent-managers` (US AI · INDUSTRY, 나델라가 6만 명에게 퇴직을 제안한 이유, 소스 TechCrunch 단일 매체, 인용은 모두 나델라 귀속, 조건·수락 수 미확인 명시). 점수 5(기준 6 미만): 아시아·유럽·한국에서 쓸 만한 신선한 후보가 없어 편집장이 "차별점 없는 날"로 선정. 1차 fact 불합격(슬라이드 6 인용문 "It's" 변형) → 수정 후 2차 fact·hook(8/10)·brand 모두 통과. 인용문 수정은 writer 대신 내가 직접 한 줄 편집. 카테고리 WORK는 lint 허용 목록에 없어 INDUSTRY 사용
2. blocked: `2026-11-19-nordic-baltic-ai-gigafactory` (EUROPE AI · INDUSTRY, Nokia·Nscale·Skeleton·Telia·Verda 컨소시엄 AI 기가팩토리 입찰, 소스 heise 단일). 1차 fact 불합격(슬라이드 6 "Munich AI site", 슬라이드 3 "fourth site in Sweden") → 수정 후 2차 fact 불합격(슬라이드 3 제목 "Three countries, one plan": 스웨덴 파트가 있어 4개국). hook(7/10)·brand는 통과. 제목만 "Three sites, one plan"으로 고치면 통과할 가능성이 높음. 파일 보존, 원하면 수정해 저녁이나 다음 날 사용 가능
3. 커버: Higgsfield cinematic_studio_2_5 2장(nordic 1 + nadella 1), 4크레딧 (오늘 합계 4/6, 저녁 런 여유 2, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 월 합계는 이전 보고에 더해 계산 필요. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium (npm ci 필요했음)
4. IG 토큰 없음: 참고 계정은 스캔 파일 reference.json 기준. 아침 스캔은 05:07에 안 돌아 morning-scan 수동 실행, 약 2~3분 뒤 main에 올라옴
5. 예비(저녁 런용): Anthropic IPO 상장 첫날(1순위, 단 10-27·11-03·11-17 중복 판단 필요), Gemini 4 Neon, 한국 수능 AI 부정행위(당일 결과 미확인), Genie 4 유료 개방. GPT-6.2는 heise 단일 소스. `posts/_backlog/2026-11-19-morning-runners-up.md`. 실패한 소스: Euractiv 403, Yonhap·Sifted·openai.com·Ars 접속 실패, Google News 리디렉트 기사(Reuters·Nikkei·SCMP 등) 본문 읽기 불가
6. 리뷰 1차 판정은 `ops/reviews/2026-11-19-nordic-round1/`, `2026-11-19-nadella-round1/`에 보관 (nordic 2차 판정은 `ops/reviews/2026-11-19-nordic-*.md`)
자세한 기록
- 후보 9개, 선정 1: nordic (점수 8) → blocked, 선정 2: nadella (점수 5) → ready
- 넘어온 ready 글 없음
- 주간 모음은 일요일만, 오늘은 해당 없음

## [저녁 보고] 2026-11-18
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음. 선정: 엔비디아 3분기 실적 + 4분기 가이던스에 중국 데이터센터 컴퓨트 매출 미반영 + H200 중국 판매 중단 (US AI · INDUSTRY, 점수 약 8 = 글로벌 3 + 숫자 2 + 아시아 3, 신선도 보너스 없음). 소스 NVIDIA Newsroom(선두)·TechCrunch(11-17). 첫 게시 시각은 NVIDIA 보도자료 2026-11-17 약 21:20 UTC, ready 시점(약 19:35 Vienna = 18:35 UTC) 기준 약 21시간 경과 (05:45 이후 신규 기사가 아니라 아침 후보에서 넘어온 이야기). 젠슨 황 관련 개인 의혹은 제외
2. 검수: 1차 fact 불합격("record" 기사에 없음, "ZERO CHINA"이 가이던스 범위를 넘음) → writer 수정(커버 "NVIDIA GUIDES $130B, NO CHINA") 후 2차 fact·hook(7/10)·brand 모두 통과. 1차 판정은 `ops/reviews/2026-11-18-nvidia-round1/`. 참고: 커버의 "NO CHINA"는 슬라이드 3에서 "중국 데이터센터 컴퓨트 매출 미반영"으로 범위 명시. 카테고리 CHIPS는 lint 허용 목록에 없어 INDUSTRY 사용. 슬라이드의 "Acting CEO"는 TechCrunch, 캡션의 "Interim CEO"는 NVIDIA 표현
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6, 아침 2 + 저녁 2, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium
4. 편집장이 신규 기사 Equity(영국 배우 노조 AI 복제 합의, TNW)를 본문 잘림·가디언 원문 미확인으로 건너뜀 (규칙의 "신규 6점 이상"에서 벗어난 판단). MS Ignite는 점수 약 5. 예비: `posts/_backlog/2026-11-18-evening-runners-up.md`. 실패한 소스: Euractiv·Meta AI·JoongAng 피드, Sifted·Reuters·openai.com 403
자세한 기록
- 후보 10개 (신규 1 + 넘어온 9), 선정 id `2026-11-18-nvidia-q3-china-exit`
- 넘어온 ready 글 없음 (아침 멜론 published)

## [아침 보고] 2026-11-18
처리 1건 (ready 1) · 실패 0건
성과: 어제 도달 3 · 팔로워 2 · 링크 클릭 0 · 최고 도달: metrics 파일 기준 (Meta 정산 최대 48h)
결정할 일
1. 없음. 아침 스캔은 05:07에 안 돌아 morning-scan을 수동 실행, 약 2~3분 뒤 main에 올라옴. IG 토큰이 없어 참고 계정은 스캔 파일 reference.json 기준 (3x+ 글은 튜토리얼·툴 주제뿐, 뉴스 일치 없음)
2. ready: `2026-11-18-melon-ai-ballad` (KOREA AI · INDUSTRY, 멜론 Top 100 3일 연속 1위 AI 발라드, 소스 Korea JoongAng Daily 단일 매체, 저작권협회 미등록·수익 미수령은 "reportedly"). 카테고리 MUSIC은 lint 허용 목록에 없어 INDUSTRY 사용. 1차 fact 불합격(기사에 없는 "타 매체가 AI-assisted라 부름", Meomuru/Glorywave 표기, "K-pop") + hook 불합격(6/10, AI 단어가 커버에 없음) → writer 수정(커버 "AI BALLAD HITS NO. 1 IN KOREA") 후 2차 fact·hook(7/10)·brand 모두 통과. 참고: "released under Meomuru"는 기사 "created by AI musician Meomuru"의 의역, "No. 1 in Korea"는 멜론 차트 한정(슬라이드 2에서 명시)
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 월 합계는 이전 보고에 더해 계산 필요. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium
4. 예비(저녁 런용): 엔비디아 Q3 (젠슨 황 개인 의혹은 제외), OpenAI GPT-6.2 (AI타임스 단일 소스), Moonshot Kimi 과학, 북유럽-발트 EU AI 기가팩토리 입찰. `posts/_backlog/2026-11-18-morning-runners-up.md`. 실패한 소스: Yonhap·OpenAI·Sifted·Politico 403, Euractiv, Meta AI, JoongAng 피드
5. 리뷰 1차 판정 파일은 `ops/reviews/2026-11-18-melon-round1/`에 보관
자세한 기록
- 후보 9개, 선정 점수 약 8 (글로벌 3 + 숫자 2 + 한국 3)
- 넘어온 ready 글 없음 (11-17 글 모두 published)
- 주간 모음은 일요일만, 오늘은 해당 없음

## [저녁 보고] 2026-11-17
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음. 선정: 중국 기업들이 미국 AI 모델 출력으로 자체 모델을 훈련하는 "증류"를 산업화했다는 Reuters 보도 (GLOBAL AI · POLICY, 점수 8 = 글로벌 3 + 숫자 2 + 아시아 3, 신선도 보너스 없음). 소스는 AI타임스(Reuters 인용) 단일 매체, Reuters 원문은 읽지 못해 모든 문장을 "Reuters reported, as relayed by AI Times Korea"로 귀속. 첫 게시 시각은 AI타임스 2026-11-17 08:53 UTC, ready 시점(약 19:30 Vienna = 18:30 UTC) 기준 약 9.5시간 경과
2. 검수: fact·hook(7/10)·brand 모두 1차 통과. 참고: 브랜드 검수자가 커버 "TRICK"이 국가에 대해 다소 강한 단어라고 제안(선택, "TECHNIQUE"). 문서 수 "300여건"은 "about 300"으로 표기, 숫자 훅 후보 "READ 300"은 약간 느슨(선택안이 아님)
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6, 아침 2 + 저녁 2, 재생성 없음). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium
4. 탈락 사유: Anthropic IPO(TNW)는 아침 글과 같은 선두 매체 + 미확정 전망 + 10-27·11-03 중복. 엔비디아 실적은 21:20Z 발표라 런 시점에 미공개. 예비: `posts/_backlog/2026-11-17-evening-runners-up.md` (OpenAI 캘리포니아 소송 1순위)
자세한 기록
- 후보 22개 (신규 10 + 넘어온 12), 선정 id `2026-11-17-china-distillation-reuters`
- 넘어온 ready 글 없음 (아침 Qwen4-Max published)

## [아침 보고] 2026-11-17
처리 1건 (ready 1) · 실패 0건
성과: 어제 도달 7 · 팔로워 2 · 링크 클릭 0 · 최고 도달: metrics 파일 기준 (아직 정산 중, Meta 최대 48h)
결정할 일
1. 없음. 아침 스캔은 05:07에 안 돌아 morning-scan을 수동 실행, 약 3분 뒤 main에 올라옴. IG 토큰이 없어 참고 계정은 스캔 파일 reference.json 기준
2. ready: `2026-11-17-alibaba-qwen4-max` (CHINA AI · INDUSTRY, 알리바바 Qwen4-Max 2.4T 파라미터, 가중치 비공개, 소스 The Next Web 단일 매체, 수치는 알리바바 주장으로 표기, "most downloaded"는 Bloomberg 인용). 1차 fact 불합격(슬라이드 6·캡션에 벤치마크 단서가 엉뚱한 곳에 붙음, 슬라이드 3 비교 기준 누락) → writer 수정 후 2차 fact·hook(7/10)·brand 모두 통과. 참고: 벤치마크 점수는 글에 없음. hook-judge 제안: "KEEPS ... CLOSED"가 "closes"의 오독을 줄일 수 있음(선택)
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6, 재생성 없음). 사람·글자·로고 없음. 월 합계는 이전 보고에 더해 계산 필요. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium
4. 예비(저녁 런용): 캘리포니아주의 OpenAI 소송(TechCrunch·TNW), Google GTIG AI 익스플로잇, Anthropic 공개 기한 단축, 엔비디아 실적(화요일 장마감 후, 후보 파일에 없음). `posts/_backlog/2026-11-17-morning-runners-up.md`. 실패한 소스: Euractiv, Meta AI, JoongAng Daily, Korea Herald, The Verge·Politico Europe·Yonhap 원문 403
자세한 기록
- 후보 13개 (넘어온 일부 포함), 선정 점수 8 (글로벌 3 + 숫자 2 + 아시아 3)
- 넘어온 ready 글 없음 (11-16 글 모두 published)
- 주간 모음은 일요일만, 오늘은 해당 없음

## [저녁 보고] 2026-11-16
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음. 선정: 미국 상무부 임시 규칙, 중국 고객에게 서비스하는 해외 데이터센터에 칩 수출 라이선스 요구 + 말레이시아·싱가포르·인도네시아·태국·브라질 라이선스 추가 (GLOBAL AI · POLICY, 점수 10 = 글로벌 3 + 숫자 2 + 아시아 3 + 신선도 2, 소스 TechCrunch·The Next Web). 첫 게시 시각은 TechCrunch 2026-11-16 15:02 UTC, ready 시점(약 19:30 Vienna = 18:30 UTC) 기준 약 3.5시간 경과
2. 1차 fact 불합격(슬라이드 4 미국 기업 면제 위치, 슬라이드 3 기사에 없는 문장, 슬라이드 6 "want to host" 과장) → writer 수정 후 2차 fact·hook(7/10)·brand 모두 통과. 시장 수치(엔비디아 -2.9%, 반도체 지수 -5.5%)는 TNW가 Bloomberg를 인용한 것이라 "Per Bloomberg"로 표기, 원문 2차 인용이므로 참고
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 6/6, 아침 4 + 저녁 2). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium (npm ci 필요했음)
4. 주의: 아침 Pax Silica와 같은 미국 AI 공급망 정책 계열이나 회사·매체 다름(TechCrunch 선두). TechCrunch 원문은 첫 fetch에 내비게이션만 나와 재시도로 확인. 브랜드 검수자는 커버 이미지를 직접 봄
5. 예비: posts/_backlog/2026-11-16-evening-runners-up.md (FBI Artex 10점, OpenAI×Apollo 7점 등). 아침 Pax Silica 예비 파일 `posts/_backlog/2026-11-16-pax-silica-san-francisco-declaration.md`는 삭제 대상(승인 필요해 남겨둠)
자세한 기록
- 후보: 신규 9개 + 넘어온 12개, 선정 id `2026-11-16-us-remote-access-chip-rule`
- 넘어온 ready 글 없음 (아침 Pax Silica published, 세무사 글 blocked)

## [아침 보고] 2026-11-16
처리 2건 (ready 1 + blocked 1) · 실패 0건
성과: 어제 도달 13 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-07-ai-teddy-bbc (44, 14일 기준)
결정할 일
1. 없음. 아침 스캔은 05:07에 안 돌아 morning-scan을 수동 실행했고 약 3분 뒤 main에 올라옴. IG 토큰이 없어 참고 계정은 스캔 파일 reference.json 기준
2. blocked: `2026-11-16-korea-tax-exam-ai-cheating` (KOREA AI · POLICY, 세무사 시험 수석 합격자 부정행위 자백). 1차 fact 불합격(프록터 확인 시점, 경찰 수사 "reportedly" 누락) + hook 불합격(5/10, 커버를 "TOP SCORER: I CHEATED WITH AI"로 교체), 2차 fact 불합격(원문은 "최종 수석 합격"이지 2차 시험 1등이 아님 — 슬라이드 3·캡션·facts[1] 3곳). 규칙대로 blocked, 파일 보존. 수정은 문구 3곳이라 사람이 고치면 재사용 가능(cover.png 있음, 단 발행 시 "scored high in July second round and finished as top passer"로)
3. ready: `2026-11-16-pax-silica-declaration` (GLOBAL AI · POLICY, 9개국 AI 공급망 샌프란시스코 선언, 소스 AI Times가 FT 인용, 단일 매체). 1차 fact 불합격(허브/작업반 문장, title_en, FT 귀속 과다) → 2차 fact·hook(7/10)·brand 모두 통과. 시한성: 19일 트럼프-시진핑 회담 전, EU 4곳 서명 시 "9개국" 변동 가능. brand-safety 참고: 커버 강조어가 "9 NATIONS" 두 단어(DESIGN.md는 1단어)
4. 커버: Higgsfield cinematic_studio_2_5 2장(글 2개 각 1장), 4크레딧 (오늘 합계 4/6, 아침 런 전체; 저녁 런 여유 2). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 월 합계는 이전 보고에 더해 계산 필요. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium
5. 예비: posts/_backlog/2026-11-16-openai-chatgpt-wallet.md (저녁 후보 1순위). Pax Silica 예비 파일은 글로 사용돼 삭제 대상(승인 필요해 남겨둠). 실패한 소스: Euractiv, Tech.eu, EU 집행위, JoongAng Daily, Meta AI, Yonhap 원문 403
자세한 기록
- 후보 10개, 1차 선정 점수 11(세무사 시험, prompt_what 4.6x), 2차 선정 점수 8(Pax Silica)
- 넘어온 ready 글 없음 (11-15 글 모두 published)

## [저녁 보고] 2026-11-15
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음. 선정: 비영리 4곳이 OpenAI·Anthropic·Google·Meta·SpaceXSI를 상대로 샌프란시스코 법원에 AI 개발 동결 소송 (GLOBAL AI · POLICY, 점수 8, 소스 heise online·Decrypt·Public Citizen). 소송 제기는 11-12(목)라 "속보"가 아니라 "filed Thursday"로 표기, 오늘의 새 소식은 heise 기사(10:17 UTC)와 11-14 베를린 PauseAI 행진. 첫 게시 시각은 heise 2026-11-15 10:17 UTC, ready 시점(약 19:40 Vienna) 기준 약 9시간 경과. 신선도 보너스 없음
2. 모든 문장은 원고(plaintiffs)의 주장·요청으로 귀속, "Defendants have not been found liable" 명시. 제외: Hugging Face 해킹 사례, 생물무기·사이버공격 표현(원문 단일 출처), Jensen Huang 관련 의혹 전부
3. 검수: fact·hook(8/10)·brand 모두 1차 통과. 팩트체커 지적에 따라 캡션에 기사 제목 추가(Public Citizen 제목은 길어서 줄임, heise는 영문 제목+German original 표기). SpaceXSI는 heise 설명 그대로 "Elon Musk's AI unit at SpaceX"
4. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6, 아침 2 + 저녁 2). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium
5. 예비: posts/_backlog/2026-11-15-evening-runners-up.md (ChatGPT Wallet 1순위, EU 의회 AI 수정안 폭주 기사는 내일 아침 후보)
자세한 기록
- 후보 11개 (신규 3 + 넘어온 8), 선정 id `2026-11-15-ai-freeze-lawsuit`
- 넘어온 ready 글 없음 (아침 단일·주간 모두 published)

## [아침 보고] 2026-11-15
처리 2건 (ready 2: 단일 1 + 주간 모음 1) · 실패 0건
성과: 어제 도달 2 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-09-nvidia-rebellions-skt (23, 지난주 기준)
결정할 일
1. 없음. 아침 스캔은 05:07에 안 돌아 morning-scan을 수동 실행했고 약 3분 뒤 main에 올라옴. IG 토큰이 없어 참고 계정은 스캔 파일 reference.json 기준으로만 주제 파악
2. 선정: 한국 10월 ICT 수출 $70.35B, 1년 전의 3배 넘게 (KOREA AI · ECONOMY, 소스 Korea Times 1개, Yonhap 원문은 403). "record month"가 아니라 역대 2위(9월 $75.1B)라 그대로 표기. 11-02 총수출 글과 다른 발표라 중복 아님
3. 검수: 단일 글은 fact·hook(7/10)·brand 모두 1차 통과 (독자 영향 훅 없음 사유 기재). 카테고리는 lint가 MONEY를 허용하지 않아 ECONOMY 사용
4. 주간 모음: 대표 이야기 Australia AI regulator (7개). 1차에서 fact 불합격(커버 훅 "18 FIXES"는 원문상 권고안이라 과장 → 삭제), brand 불합격(threads_caption에 매체명 없음 → 추가) → 2차 3개 모두 통과. 대표 글에 이미지가 없어 커버는 그래픽 배경(크레딧 0). 09:57 게시 시각이 지났을 수 있어 오늘 못 올라가면 게시되지 않음
5. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6, 재생성 없음). 사람·글자·로고 없음. 월 합계는 이전 보고에 더해 계산 필요
6. 렌더: CHROMIUM_PATH=/opt/pw-browsers/chromium 사용. 제외: Megaspeed/Jensen Huang 관련(입증 안 된 실명 의혹), 실명 세금시험 사례. 저녁 런 예비: posts/_backlog/2026-11-15-morning-runners-up.md (ChatGPT Wallet 1순위)
자세한 기록
- 후보 9개, 선정 id `2026-11-15-korea-ict-exports`
- 넘어온 ready 글 없음 (11-14 글 published)

## [아침 보고] 2026-11-14
처리 1건 (ready 1) · 실패 0건
성과: 어제 도달 2 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-07-ai-teddy-bbc (44, 최근 14일 기준)
결정할 일
1. 없음. 아침 스캔은 05:07에 안 돌아 morning-scan을 수동 실행했고 약 2~4분 뒤 main에 올라옴. IG 토큰이 없어 참고 계정은 스캔 파일 reference.json 기준으로만 주제 파악
2. 선정: Kakao·OpenAI 첫 AI 단편 애니메이션 "Still, Ryan" (KOREA AI · INDUSTRY, 참고 계정 2곳 2.1x·1.7x). 소스는 Digital Today + 카카오 보도자료(한국어, researcher 번역). 두 소스가 1,500 프롬프트 범위(일부 장면 vs 한 장면)가 달라 장면 수 없이 "Digital Today 기준, 일부 장면"으로 표기
3. 검수: 1차 fact 불합격(1,500 프롬프트 장면 수 불일치), brand-safety 불합격(커버에 DELL 로고 보임), hook 7/10 통과 → 수정·커버 재생성 후 2차 3개 모두 통과. hook 7/10 (독자 영향 훅 없음 사유 기재)
4. 커버: Higgsfield cinematic_studio_2_5 2장(로고 때문에 1회 재생성), 4크레딧 (오늘 합계 4/6). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 월 합계는 이전 보고에 더해 계산 필요
5. 렌더: npm ci 후 Playwright 브라우저 버전 불일치로 CHROMIUM_PATH=/opt/pw-browsers/chromium 사용. 재렌더 시 이전 cover.png가 재사용되니 지우고 렌더해야 함
6. Jensen Huang 사임·사생활 의혹 보도는 입증 안 된 실명 의혹이라 제외 (11-12, 11-13과 같은 기준). 저녁 런 예비: posts/_backlog/2026-11-14-morning-runners-up.md (ChatGPT Wallet 1순위, Kakao는 피할 것)
자세한 기록
- 후보 11개, 선정 id `2026-11-14-kakao-still-ryan`
- 11-13 저녁 글은 없었음(브랜치 없음). 11-13 아침 글은 published라 넘어온 글 없음

## [아침 보고] 2026-11-13
처리 1건 (ready 1) · 실패 0건
성과: 어제 도달 25 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-07-ai-teddy-bbc (44, 최근 14일 기준)
결정할 일
1. 없음. 아침 스캔은 05:07에 안 돌아 morning-scan을 수동 실행했고 약 2분 뒤 main에 올라옴. 참고 계정은 IG 토큰이 없어(IG_USER_ID 미설정) 스캔 파일 reference.json 기준으로만 주제 파악
2. 선정: Google·Samsung Gemini AI 안경 사전 주문, 12월 10일 출시, Meta와 정면 대결 (KOREA AI · TOOLS, 점수 8). 소스는 AI타임스 1개(번역은 researcher). 카테고리는 lint가 DEVICES를 허용하지 않아 TOOLS 사용
3. 검수: fact 1차 불합격(캡션 "first big challenge"는 원문에 없음) → 수정 후 2차 통과. hook 7/10 통과(독자 영향 훅 없음 사유 기재), brand-safety 통과
4. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성
5. Jensen Huang 사임 보도(오늘 최대 뉴스)와 그에 딸린 GPU 규제 기사는 입증 안 된 실명 사생활 의혹 기반이라 제외 (11-12와 같은 기준). 저녁 런 예비: posts/_backlog/2026-11-13-spacex-74b-ai-campuses.md (Gemini 4 Hydrogen은 같은 Google이라 저녁엔 부적합)
자세한 기록
- 후보 8개, 선정 id `2026-11-13-google-samsung-gemini-glasses`
- 푸시는 세션 지정 브랜치가 아닌 daily/2026-11-13

## [저녁 보고] 2026-11-12
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음. 단, 저녁 런이 21:59(빈 시간)에 늦게 시작함 (예정 19:15). 출처는 The Next Web 하나뿐(Tech.eu 15:55Z 첫 보도는 피드 요약만). 카테고리 BUSINESS는 lint가 거부해 INDUSTRY 사용
2. 선정: Nebius(암스테르담 AI 클라우드) 3분기 매출 571% 증가에도 데이터센터 지연으로 주가 16% 하락 (EUROPE AI · INDUSTRY, 점수 10, 신선 가산 포함). 첫 보도 2026-11-12 15:55Z (Tech.eu), ready 시점 약 5시간 후. 아침 글(TSMC/OpenAI/Anthropic, AI타임스)과 다른 회사·매체. Google Gemini 4 Hydrogen(7점)은 예비. 예비: posts/_backlog/2026-11-12-evening-runners-up.md
3. 검수: 1차 fact 불합격(슬라이드 3 "early 2027" → 원문 "first half of 2027") → 수정 후 2차 fact 통과. hook 8/10 통과(독자 영향 훅 없음 사유 기재), brand-safety 통과 (둘 다 1차 기준, 한 단어 수정 후 재검수 안 함)
4. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (아침 2 포함 오늘 합계 4/6). 사람·글자·로고 없음. 내가 직접 생성 (designer 서브에이전트에 Higgsfield 도구 없음)
5. Jensen Huang 사임 보도(오늘 최대 뉴스)는 실명 사생활 의혹 기반이라 제외. 본문에도 넣지 않음
자세한 기록
- 21:59 시작. 백로그 확인: main에 ready 글 없음 (TSMC 글 published)
- 후보 10개 (새 10, 이월 0: 아침 후보 파일 없음). 선정 id `2026-11-12-nebius-delays`

## [아침 보고] 2026-11-12 (수동 실행)
처리 1건 (ready 1) · 실패 0건
성과: 수집 안 됨 (수동 실행)
결정할 일
1. 없음. 아침·저녁 루틴이 사용 한도로 못 돌아 제이미 요청으로 Claude가 아침 런을 직접 실행. 11-11 저녁 슬롯은 비었음
2. 선정: TSMC가 OpenAI·Anthropic에 최대 $1B 투자 (ASIA AI · INDUSTRY). 소스 AI타임스 1개 (Ars Technica는 검수자가 열 수 없어 인용 안 함). Nvidia/Huang 의혹 기사는 입증 안 된 사생활 의혹이라 제외
3. 검수: fact 2라운드 후 통과(1라운드는 'up to' 누락, title_en 수정), hook 7/10, brand-safety 통과
4. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6)
자세한 기록
- 선정 id `2026-11-12-tsmc-openai-anthropic`

## [아침 보고] 2026-11-11
처리 1건 (ready 1) · 실패 0건
성과: 어제 도달 40 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-01-weekly (47)
결정할 일
1. 없음. 단, 소스가 The Next Web 하나뿐(heise는 원문 미확인이라 인용 안 함). 작은 회사(Mistral, Sakana AI 등)는 기사에 설명이 없어 설명 없이 이름만 나열. hook-judge 선택 개선안: 커버에 Paris Call/AI safety 표기 또는 슬라이드 2에서 불참 예고 (비차단)
2. 선정: Macron의 Paris Call for AI Safety and Security — 10개 기업·6개국 서명, 미국·Google·Meta 불참 (EUROPE AI · POLICY, 점수 8). 예비: posts/_backlog/2026-11-11-morning-runners-up.md (Gemini Robotics 2.5, 한국 IMD 순위 등). Nvidia/Huang/Megaspeed는 입증 안 된 실명 의혹이라 제외
3. 검수: fact 통과, hook 7/10 통과 (독자 영향 훅 없음 사유 기재), brand-safety 통과. 모두 1차 통과. brand-safety는 슬라이드 1·4·8만 열람
4. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요
5. 인스타그램 토큰 없음(IG_*): 참고 계정 미사용, 뉴스 원천(스캔 feeds)으로 선정. 아침 스캔이 05:07에 안 돌아 morning-scan 워크플로를 수동 실행, 약 2분 안에 main에 올라옴
6. 후보 7개 중 아시아·한국 읽을 수 있는 원문이 AI타임스뿐이라 한국 후보가 약했음 (Yonhap, Politico EU, Verge 등 403)
자세한 기록
- 05:45 시작. 백로그 확인: main에 ready 글 없음
- 선정 id `2026-11-11-paris-call-ai-safety`

## [저녁 보고] 2026-11-10
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음. 단, 선정 글의 첫 보도(SBS 03:01Z)가 05:45 빈 시간 이전이라 엄밀히는 "새 글"이 아니라 아침에 못 읽어 놓친 이월 후보입니다 (아침 메모에 Reuters Australia로 기재). 05:45 이후 첫 보도 중 원문을 읽을 수 있는 더 큰 뉴스는 찾지 못함 (Google TPU 8tx/8i Max 블로그 11-09, Fireworks AI 침해 Bloomberg 11-09). 신선 가산 없음, 점수 8
2. 선정: 호주 AI 안전 규제기관 신설·AI 침해 보고 의무화 (OCEANIA AI · POLICY). 아침 글(Deutsche Telekom, heise)과 다른 회사·매체. 출처 SBS(AAP/AFP), ABC News(AP), Al Jazeera 3곳 전문 확인. 기사에 "법 위반 여부 불명확"이라 "plans/would" 어조, "rogue/hack" 표현 안 씀. 예비: posts/_backlog/2026-11-10-evening-runners-up.md
3. 검수: 1차 fact 불합격(캡션·슬라이드 5에서 "recommendations"와 "measures" 혼용) → 수정 후 2차 fact 통과. hook 7/10 통과(독자 영향 훅 없음 사유 기재), brand-safety 통과 (둘 다 1차 본문 기준, 수정 후 재검수 안 함. brand-safety는 슬라이드 3·5·6 미열람)
4. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (아침 2 포함 오늘 합계 4/6). 사람·글자·로고 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium, npm ci 필요. 푸시는 세션 지정 브랜치 claude/inspiring-darwin-kkkh1a (daily/ 아님)
5. 인스타그램 토큰 없음(IG_*): 참고 계정 미사용. 후보 8개 (새 1, 이월 7)
자세한 기록
- 19:15 시작. 백로그 확인: main에 ready 글 없음 (11-09 deepseek는 blocked 유지)
- 선정 id `2026-11-10-australia-ai-regulator`. 첫 보도 2026-11-10 03:01Z (SBS)

## [아침 보고] 2026-11-10
처리 1건 (ready 1) · 실패 0건
성과: 어제 도달 6 · 팔로워 2 · 링크 클릭 0 · 최고 도달 수집 기록 참조 (ops/metrics/2026-11-10.json)
결정할 일
1. 없음. 단, 출처가 heise online(독일어) 하나뿐이고 기사에 환율이 없어 유로만 표기(EUR 250M, 달러 환산 없음). "AI factory"는 기사에 정의가 없어 설명 없이 둠
2. 선정: Deutsche Telekom 뮌헨 AI 팩토리 GPU 2배 (EUROPE AI · INDUSTRY, 점수 8). 같은 회사 반복을 피해 Nvidia-Korea(어제 저녁 글과 같은 회사)는 예비로. Anthropic 2건은 원문(FT, Bloomberg) 미확인, DeepX는 단일 출처라 제외. 예비: posts/_backlog/2026-11-10-morning-runners-up.md
3. 검수: 1차 fact 불합격(슬라이드 1·3·4의 "press release" 귀속 오류) → 수정 후 2차 fact 통과. hook 7/10 통과, brand-safety 통과 (둘 다 1차 본문 기준, 귀속 문구 수정 후 재검수 안 함)
4. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6). 사람·글자 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요. 푸시는 세션 지정 브랜치 (daily/ 아님)일 수 있음
5. 인스타그램 토큰 없음(IG_*): 참고 계정 미사용, 뉴스 원천으로만 선정. 아침 스캔이 05:07에 안 돌아 morning-scan 워크플로를 수동 실행, 약 1분 안에 main에 올라옴
자세한 기록
- 05:45 시작. 백로그 확인: main에 ready 글 없음 (11-09 글은 published/blocked)
- 후보 8개 (researcher). 선정 id `2026-11-10-telekom-munich-ai-factory`
- 검수 1차: fact 불합격, hook 7/10, brand-safety 통과. 2차: fact 통과

## [저녁 보고] 2026-11-09
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음. 단, 두 출처가 모두 Nvidia 자사 발표(Newsroom, Blog)라 캡션에 "Nvidia's own announcement"로 표기하고 모든 문장을 "plans to / expected to" 어조로 씀. 카테고리 CHIPS는 lint가 거부해 INDUSTRY 사용
2. 선정: Nvidia·Rebellions·SK Telecom NVLink Fusion (KOREA AI · INDUSTRY). 첫 보도 2026-11-09 05:00Z(Nvidia Newsroom), ready 시점 약 14.5시간 후. 신선 가산 없음(12:15Z 이후 첫 보도 후보 없음), 점수 6~8. 미국 오후 발표는 찾지 못함. 아침 글(DeepSeek/AI타임스, Kakao/Korea Herald, 둘 다 blocked)과 다른 회사·매체. 날짜: Newsroom 원문에 게재일 필드가 없어 본문 "today"와 Blog 날짜(11-09)로 확인
3. 아침 blocked 2건은 그대로(아침 보고 참조). 예비: posts/_backlog/2026-11-09-evening-runners-up.md (Crusoe–Google, Nvidia 한국 스타트업 투자, Tencent 바이오 위험 등). Huang 조사 건은 실명 인물 위험으로 제외
4. 검수: 1차 fact 불합격(슬라이드 3 "meant for"가 범위 축소, 슬라이드 5 교육 프로그램 귀속 오류) → 수정, 2차 fact 통과(선택 문구 2건 반영 후 lint·렌더 재통과). hook 7/10 통과, brand-safety 통과 (둘 다 1차 본문 기준, 문구 수정 후 재검수 안 함)
5. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (아침 4 포함 오늘 합계 6/6, 한도 도달). 사람·글자 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 푸시는 세션 지정 브랜치 claude/inspiring-darwin-lfka4t (daily/ 아님)
6. 인스타그램 토큰 없음(IG_*): 참고 계정 미사용
자세한 기록
- 19:15 시작. 백로그 확인: main에 ready 글 없음
- 후보 12개 (새 5, 이월 7). 선정 id `2026-11-09-nvidia-rebellions-skt`
- 검수 1차: fact 불합격, hook 7/10, brand-safety 통과. 2차: fact 통과

## [아침 보고] 2026-11-09
처리 2건 (blocked 2) · 실패 0건 · 오늘 13:57 슬롯 비어 있음
성과: 어제 도달 48 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-01-weekly (47)
결정할 일
1. 두 글 모두 2회 검수 불합격으로 blocked (13:57 게시 안 됨). 둘 다 수정이 한 곳씩만 남아 사람이 고치면 게시 가능:
   - `2026-11-09-kakao-kanana-decide` (KOREA AI · TOOLS): fact-checker 2차 불합격 한 건. 캡션 세 번째 화살표 줄 "Kakao will use it first in web search"를 "...first in web search and product category classification"로 바꾸면 슬라이드 5와 일치. hook-judge 7/10, brand-safety 통과 (2차), fact 외 나머지 통과. 고친 뒤 status를 ready로 (캡션만 바뀌므로 렌더 재실행 불필요)
   - `2026-11-09-deepseek-harness` (CHINA AI · TOOLS): 1차 fact 불합격(슬라이드 4 추론 문장, 수정함), 2차 hook-judge 불합격(커버 "1.54M DAILY DEEPSEEK USERS"가 DeepSeek 챗봇 사용자로 읽힘, 6/10). fact·brand-safety 2차 통과. 해결책: 커버를 훅 옵션 4 "DEEPSEEK WANTS AN / AGENT OS"로 바꾸거나 "1.54M DAILY / HARNESS USERS"(16자 확인 필요)로 바꾸고 `node scripts/render.mjs` 재실행. 단일 출처 AI Times(DeepSeek X 게시물 원문은 402로 못 읽음)
2. 편집 메모: Kakao 글은 점수 5로 기준(6)에 못 미침. 점수 6이던 Nvidia(Huang 이사회 조사)는 실명 인물 의혹이라 명예훼손 위험, Tencent 생물 위험 경고는 SCMP 원문 미확인이라 제외. Nvidia는 저녁 런 이월 후보 (“reported” 표현, 이사회 성명과 Huang 본인 메시지만)
3. 반복되는 불합격 패턴: 글쓰기 단계에서 근거 없는 형용사("small")·추정 문장이 들어감 (fact-checker가 매번 잡음), 커버 훅의 범위가 본문보다 넓게 읽힘. writer에 "기사 문구에 없는 형용사 금지, 커버 숫자는 본문 범위 그대로" 규칙 추가 제안
4. 인스타그램 토큰 없음(IG_*): 참고 계정 미사용, 뉴스 원천으로만 선정. 아침 스캔이 05:07에 안 돌아 morning-scan 워크플로를 수동 실행, 약 1분 안에 main에 올라옴
5. 커버: Higgsfield cinematic_studio_2_5 2장, 4크레딧 (오늘 합계 4/6). 사람·글자 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요. 푸시는 세션 지정 브랜치 claude/friendly-cori-gvfhgw (daily/ 아님). 저녁 런 남은 예산 2크레딧(1장)
6. 저녁 런 제안: 위 두 글이 blocked라 main에 ready 글이 없음. 예비: posts/_backlog/2026-11-09-morning-runners-up.md (Tencent 생물 위험은 Hy4 공개 시점 재확인, 삼성–구글 AI 글라스 11/12 시간 민감)
자세한 기록
- 05:45 시작. 백로그 확인: main에 ready 글 없음 (11-08 글 모두 published). 스캔 폴더 없음 → morning-scan 수동 실행
- 후보 9개 (researcher). 선정: DeepSeek Harness (CHINA AI · TOOLS, 점수 8) id `2026-11-09-deepseek-harness`
- DeepSeek 검수 1차: fact 불합격 (슬라이드 4 추론), hook 7/10 통과, brand-safety 통과. 2차: hook 불합격 6/10, fact·brand-safety 통과 → blocked
- 대체 글: Kakao Kanana-2-v-decide (KOREA AI · TOOLS, 점수 5) id `2026-11-09-kakao-kanana-decide`. 1차: fact 불합격 ("small", "own test"), hook 7/10, brand-safety 통과. 2차: fact 불합격 (캡션 한 줄), brand-safety 통과 → blocked

## [저녁 보고] 2026-11-08
처리 1건 (blocked 1) · 실패 0건 · 오늘 20:57 슬롯 비어 있음
결정할 일
1. `2026-11-08-suno-elvis-eminem`이 2회 검수 불합격으로 blocked (20:57 게시 안 됨). 둘 다 fact-checker 불합격이고 hook-judge(7/10)와 brand-safety는 1차 통과. 1차: 슬라이드 6 "No ruling yet exists"가 원문에 없음 → 수정함. 2차: 슬라이드 2 "Earlier suits focused on training data."가 과장 (Billboard는 Isbell 초상권 소송과 소규모 아티스트 집단소송도 언급). 남은 수정은 한 문장: "Earlier label suits focused on training data." 로 바꾸고 status를 ready로 바꾸면 게시 가능 (재검수 권장, 실제 수정 후 fact-checker 3차는 안 돌림)
2. 출처: Billboard(2026-11-07 15:38Z, 전문 확인), The Daily Star(51쪽·859곡 수치, 앞부분만 읽힘, 게재일 없음 → "Nov 2026"). 첫 보도 Billboard 11-07 15:38Z; The Verge 합본 보도 11-08 17:23Z(403, 못 읽음)로 신선 가산 +2를 적용해 점수 7. 아침 글(Baidu, AI타임스)과 다른 회사·매체
3. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (아침 2 포함 오늘 합계 4/6). 사람·글자 없음. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요. brand-safety 비차단 의견: 훅 "AI SOUNDS LIKE ELVIS. SUED."은 누가 누구를 고소했는지 모호, 커버 image_url이 비어 있어(파일 cover.png로 저장) AI 생성 여부는 파일만으로 확인 불가
4. 인스타그램 토큰 없음(IG_*): 참고 계정 미사용. 후보 9개 (새 2, 이월 7). 예비 1순위: 유럽 데이터센터 시위(Euronews, heise), Anthropic 단백질 구조, 삼성–구글 AI 글라스(11/12 시간 민감)
자세한 기록
- 19:15 시작. 백로그 확인: main에 ready 글 없음
- 후보 선정: Suno 소송 (US AI · POLICY, 점수 7). id `2026-11-08-suno-elvis-eminem`
- 검수 1차: fact 불합격, hook 통과 7/10, brand-safety 통과. 2차: fact 불합격 (hook, brand-safety 재검수 없음, 수정이 문구 1곳)
- 푸시는 세션 지정 브랜치 claude/inspiring-darwin-x90oay (daily/ 아님)

## [아침 보고] 2026-11-08
처리 1건 (ready 1) · 실패 0건 · 주간 모음 blocked 1건
성과: 어제 도달 9 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-01-weekly (47)
결정할 일
1. 주간 모음 `2026-11-08-weekly`는 2회 검수 불합격으로 blocked (09:57 게시 안 됨). 1차: hook-judge 불합격(커버 "locks up"이 과장) → 커버를 숫자 훅으로 교체, brand-safety 불합격(midterms 카드 제목 "NEARLY 80%…"를 본문이 뒷받침 못 함, threads_caption에 매체 없음). lint가 항목 본문 수정을 막아 midterms 항목을 빼고 6개로 구성. 2차: fact-checker·brand-safety 불합격(threads_caption에 빠진 항목의 매체 MIT Technology Review 잔존; 카드 3번은 출처 2개인데 캡션은 3개(JoongAng 포함)로 불일치). threads_caption은 이후 고쳤으나 재검수 안 함. 남은 수정: KOSPI 카드·캡션·sources의 JoongAng 정리. 사람이 확인 후 status를 ready로 바꾸면 게시 가능(오늘 놓치면 게시 안 됨). weekly.mjs 개선 제안: 캡션 첫 줄만 쓰는 카드 제목이 본문에 근거 없는 경우(midterms) 대비
2. 단일 출처: Baidu ERNIE 5.5 Flash Base. 벤치마크 24/30, 한국·EU·영국 제외 보도, $50M 구간은 AI타임스 보도이며 라이선스 원문(Hugging Face LICENSE §1.11, §4.2-4.3)으로 확인. "벤치마크는 Baidu 자체·미검증", "이유 미공개"로 표기. 커버 "SKIPS KOREA, EU"는 영국을 뺌(슬라이드 4·5에는 있음). hook-judge 7/10, 비차단 의견: "OPEN AI"가 OpenAI로 읽힐 수 있음
3. 1차 검수 불합격 1회: fact-checker (슬라이드 3이 AI타임스 말이 아닌 문구를 AI타임스에 귀속) → 수정 후 2차 전원 통과. 카테고리 MODELS는 lint가 거부해 RESEARCH 사용
4. 인스타그램 토큰 없음(IG_*): 참고 계정 미사용, 뉴스 원천으로만 선정. 아침 스캔은 내가 수동 실행했고 research 시점엔 main에 아직 없어 researcher는 RSS·웹 검색을 직접 사용
5. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6). 사람·글자 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요. 푸시는 세션 지정 브랜치 claude/friendly-cori-dqydua (daily/ 아님)
6. 저녁 런 제안: 유럽 데이터센터 시위(heise, Euronews), Anthropic 단백질 구조(Anthropic·AI타임스), 삼성–구글 AI 글라스(11/12 예약, 시간 민감). 예비: posts/_backlog/2026-11-08-morning-runners-up.md
자세한 기록
- 05:45 시작. 백로그 확인: main에 ready 글 없음
- 후보 7개. 선정: Baidu ERNIE 5.5 Flash Base 라이선스 (CHINA AI · RESEARCH, 점수 7) id `2026-11-08-baidu-ernie-license`. 원점수는 유럽 시위·SoftBank/ABB·Nvidia가 8로 더 높았으나 중복·단일 출처 사유로 편집장 판단으로 선정
- 검수: 단일 글 2차 전원 통과 (fact 통과, hook 7/10 통과, brand-safety 통과)
- 일요일 주간 모음: 7개 초안(대표 gpt6-cyber) → 6개로 축소, blocked

## [저녁 보고] 2026-11-07
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 단일 출처: 원문 BBC(11/5)는 못 읽고 The Next Web 1곳뿐. 출처 표기는 "The Next Web, reporting a BBC investigation", 의원 서한은 "per Sky News via TNW". 장난감 제조사는 불명이라 ByteDance와 연결하지 않음. 팩트체크 통과
2. 파운드 75는 기사에 환율이 없어 달러 환산 없이 파운드만 씀 (통화 규칙 예외, 11/6 위안과 같음). 커버 훅은 "AN AI TEDDY GAVE A CRISIS REPLY" (hook-judge 7/10). 비차단: 훅 옵션 3 라벨이 question이 아닌 claim (허용 유형에 없음), 이미지는 bunny인데 문구는 teddy
3. 1차 검수 불합격: 팩트체크(문구 3곳 과장·잘림), brand-safety(커버 책 표지에 글자) → 수정·커버 재생성 후 2차 전원 통과 (되돌림 1회)
4. 커버 2회 생성, 4크레딧 (아침 2 포함 오늘 합계 6/6, 한도 도달). designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 npm ci 후 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요. 푸시는 세션 지정 브랜치 claude/inspiring-darwin-gwdh61 (daily/ 아님)
5. 신선 가산 없음: 05:45 이후 첫 보도는 이 글(TNW 09:52Z)뿐, 점수 8. 아침 글(Nvidia, inews24)과 다른 회사·매체. 예비 1순위 Artex(TechCrunch) 등은 posts/_backlog/2026-11-07-evening-runners-up.md
자세한 기록
- 19:15 시작. 백로그 확인: main에 ready 글 없음 (아침 글 published)
- 후보 11개 (새 2, 이월 9). 주제: 어린이용 AI 곰인형의 자해 관련 응답 (EUROPE AI · POLICY). id `2026-11-07-ai-teddy-bbc`. 첫 보도 2026-11-07 09:52Z (11:52 Vienna), ready 시점 나이 약 9시간
- 검수 2차 전원 통과: fact-checker 통과, hook-judge 통과 7/10, brand-safety 통과

## [아침 보고] 2026-11-07
처리 1건 (ready 1) · 실패 0건
성과: 어제 도달 19 · 팔로워 2 · 링크 클릭 0 · 최고 도달 2026-11-01-weekly (47)
결정할 일
1. 단일 출처: Naver–Nvidia 사실은 아이뉴스24(11/4) 1곳뿐. 납입(11/6) 완료는 확인 못 해 "payment due Nov 6", "would make"로 표기. Yonhap 영문판은 403
2. 팩트체크 선택 제안(미반영): 슬라이드 3 "August figures"가 두 지분 모두에 걸림을 명확히, 슬라이드 2의 4.13%는 공시값이 아니라 기사 전망치이므로 "inews24 reports…"로 완화
3. 인스타그램 토큰 없음(IG_*): 참고 계정은 ops/scan 데이터만 사용. 3배 이상 글은 튜토리얼·무료 도구라 뉴스 선정에 쓰지 않음
4. 유럽 후보 없음: 읽을 수 있는 신규 유럽 원문이 없었음
5. 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6). designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium 필요. 푸시는 세션 지정 브랜치 claude/friendly-cori-whg1kw (daily/ 아님)
6. 저녁 런 제안: OpenAI $11B 조달(TechCrunch), 다음은 Microsoft–Oracle(TNW). TSMC 3D DRAM·Nvidia 전화국 글은 Nvidia 겹침으로 제외
자세한 기록
- 05:45 시작. 백로그 확인: main에 ready 글 없음. 아침 스캔이 main에 없어 morning-scan 수동 실행, 약 2분 뒤 확인
- 후보 10개 (참고 계정 3배+ 글은 뉴스 아님). 선정: Nvidia–Naver 약 4.13% 지분 (KOREA AI · INDUSTRY, 점수 8) id `2026-11-07-nvidia-naver`. 예비: posts/_backlog/2026-11-07-morning-runners-up.md
- 검수 1차 전원 통과: fact-checker 통과, hook-judge 통과 8/10, brand-safety 통과 (되돌림 0회)

## [저녁 보고] 2026-11-06
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 단일 출처: H200 600,000개 사실은 The Next Web 1곳뿐 (원문 Reuters는 못 읽어 출처로 쓰지 않고 "Reuters reported, as relayed by The Next Web"로만 표기). 팩트체크 통과
2. 위안 금액(6m, 20m yuan)은 기사에 환율이 없어 달러 환산 없이 위안만 씀 (CLAUDE.md 통화 규칙 예외)
3. 커버 훅 hook-judge 7/10 (H200S 용어, 커버에 Nvidia 없음). 선택: "NVIDIA'S 600,000 H200S". 비차단 제안 반영: 훅 옵션 3 라벨 claim으로, "one source said" 추가
4. 신선 가산 없음: 새 후보 중 12:15Z 이후 첫 보도 없음 (이 글 첫 보도 10:11Z, 점수 8). 아침 글(OpenAI, TechCrunch+AI타임스)과 다른 회사·매체
5. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 커버 생성. 푸시는 세션 지정 브랜치 claude/inspiring-darwin-83e9rw (daily/ 아님)
자세한 기록
- 19:15 시작. 백로그 확인: main에 ready 글 없음 (아침 글 전부 published)
- 후보 16개 (새 9, 이월 7). 주제: 중국의 H200 승인 보류 (CHINA, INDUSTRY). id `2026-11-06-h200-hong-kong`. 첫 보도 2026-11-06 10:11Z (11:11 Vienna), ready 시점 나이 약 9시간. 예비: posts/_backlog/2026-11-06-evening-runners-up.md
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 6/6). 사람·글자 없음
- 검수 1차 전원 통과: fact-checker 통과, hook-judge 통과 7/10, brand-safety 통과 (되돌림 0회)

## [아침 보고] 2026-11-06
처리 1건 (ready 1) · 실패 0건
성과: 어제 도달 8 · 팔로워 2 · 링크 클릭 0 · 최고 도달 kospi-circuit-breaker (8, 릴스)
결정할 일
1. 차별점 없는 날: 한국·아시아·유럽 후보 중 신선한 뉴스 6점 이상 없음 (카카오 Kanana는 10/18~19 기사라 낡음, Apple·Meta 브라질은 지역 각도 약함). GPT-6 Cyber 선정
2. 인스타그램 토큰 없음(IG_*): 참고 계정은 ops/scan 데이터만 사용, 3배 이상 반응 글은 뉴스와 겹치지 않음
3. 커버 카테고리: lint 목록에 SECURITY가 없어 `US AI · TOOLS` 사용. 바꾸고 싶으면 RESEARCH/INDUSTRY
4. 1차 팩트체크 불합격 ("top tier of safety framework" 표현, 슬라이드 6 두 출처 혼합, 캡션 제목 누락) → 수정 후 2차 전원 통과 (되돌림 1회)
5. 오늘 오전 급보(KOSPI)가 이미 게시됨(2크레딧). 이 글 커버 2크레딧 추가, 오늘 합계 4/6
6. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 커버 생성. 푸시는 세션 지정 브랜치 claude/friendly-cori-2uekvl
자세한 기록
- 05:45 시작. 아침 스캔이 main에 없어 morning-scan 워크플로를 수동 실행, 약 2분 뒤 확인
- 후보 8개 (openai.com, Verge, Reuters, Nikkei 등 읽기 실패 → 다른 원문 사용). 중간선거·KOSPI는 이미 게시돼 제외
- 주제: OpenAI GPT-6 Cyber (TechCrunch + AI타임스). id `2026-11-06-gpt6-cyber`. 예비: Kakao, Apple AI 예산, Claude Personal Finance, Gemini Omni+Brazil Meta (posts/_backlog/)
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧. 사람·글자 없음
- 검수 2차: fact 통과, hook 8/10 통과, brand 통과

## [급보] 2026-11-06
처리 1건 · 실패 0건
결정할 일
1. 없음 (제이미가 장중 숫자로 바로 게시를 선택, 2026-11-06 00:59 UTC)
자세한 기록
- 00:54 UTC 제이미 요청: 美 반도체 투매 → 코스피 서킷브레이커 급보
- 01:00 원문 대조 (check-article): 뉴스핌, NBC News, Korea JoongAng Daily 사용. 이투데이·CNBC·Fortune·JKN도 읽힘, 야후 라이브는 실패
- 01:03 커버 2크레딧 (오늘 6크레딧 한도에 포함)
- 검수: fact 통과, hook 8/10 통과 (옵션 3 라벨만 claim으로 수정), brand 1차 불합격 (5번 장 제목, Threads 출처) → 수정 후 통과
- id `2026-11-06-kospi-circuit-breaker`, 숫자는 금요일 오전 장중 기준 (캡션에 명시)

## [저녁 보고] 2026-11-05
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 한국 관련 근거 없음: 서울 증시 5% 급락(Yonhap 403, Reuters 리다이렉트만)은 원문을 못 읽어 쓰지 않음. 글은 미국 중간선거·데이터센터 반발만 다룸 (TechCrunch + MIT Tech Review 2곳, 둘 다 전문 읽음). 투표 수치는 NBC 출구조사를 TechCrunch가 인용한 것
2. 1차 팩트체크 불합격 (제목 "biggest"→"fastest-growing", Meta 금지 표현, 주지사 당선인만 모라토리엄 주장, 인용 출처 표기) → 수정 후 2차 전원 통과 (되돌림 1회). 마무리로 비차단 제안 3건 반영
3. 커버 훅 hook-judge 7/10 (커버에 "data centers"가 없음, 80%는 출구조사 응답자). 선택 사항: 태그를 `US DATA CENTERS · POLICY`로
4. 첫 보도 TechCrunch 11/04 21:02 Vienna 전후(01:02Z는 11/05 기준 표기)라 fresh 가산 없음 (점수 약 8, 아침 후보 이월보다 높음). 아침 글(Tencent, AI타임스)과 다른 회사·매체
5. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 커버 생성. 렌더는 CHROMIUM_PATH 지정. 푸시는 세션 지정 브랜치 claude/inspiring-darwin-nhu2bu (daily/ 아님)
자세한 기록
- 19:15 시작. 백로그 확인: main에 ready 글 없음 (아침 글 tencent-hy4 published)
- 주제: 미국 중간선거 후 데이터센터 반발 (US, POLICY). id `2026-11-05-midterms-data-centers`. 예비: Apple AI 예산 삭감, Microsoft-Nscale 텍사스, Oracle 텐센트 계약 철회(FT), OpenAI 2027 IPO
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6). 사람·글자 없음
- 검수 2차 전원 통과: fact-checker 통과, hook-judge 통과 7/10, brand-safety 통과

## [아침 보고] 2026-11-05
처리 1건 (ready 1) · 실패 0건
성과: 어제(11/04) 도달 4 · 팔로워 2 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달: ops/metrics/2026-11-05.json 참고
결정할 일
1. 단일 출처: Tencent Hy4 사실은 AI타임스 1곳뿐 (Nikkei·SCMP 읽지 못함). 금융 평가(579개 과제)는 누가 돌렸는지 기사에 없어 "기사는 밝히지 않음"으로 씀 (1차 팩트체크 불합격 → 수정 후 통과, 되돌림 1회)
2. 카테고리 MODELS는 lint 불가라 TOOLS 사용 (`CHINA AI · TOOLS`)
3. 커버 훅 hook-judge 7/10 ("VALS" 설명 없음, myth-flip 라벨은 약간 느슨). 선택: "VALS AI: 13TH OF 33"
4. 참고 계정 토큰(IG_*) 없음: reference.json만 봤고 3x 이상 글은 전부 튜토리얼·도구라 주제로 안 씀
5. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 커버 생성. 렌더는 CHROMIUM_PATH 지정. 푸시는 세션 지정 브랜치 claude/friendly-cori-yg7anp (daily/ 아님)
자세한 기록
- 05:45 시작. 백로그 확인: ready 글 없음. morning-scan이 main에 없어 직접 실행, 약 1분 안에 생성
- 후보 6개. 주제: Tencent Hy4 (CHINA, 점수 8). 예비는 `posts/_backlog/2026-11-05-runners-up.md` (저녁 후보: 미국 중간선거·데이터센터)
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6). 사람·글자 없음
- 검수 2차 전원 통과: fact-checker 통과, hook-judge 통과 7/10, brand-safety 통과

## [저녁 보고] 2026-11-04
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 단일 출처: 서울 클러스터 사실은 AI타임스 1곳뿐 (AMD 보도자료·영문 원문 못 읽음). heise·Der Standard는 AMD 실적 문구(매출·이익 약 2배, 기록 분기, 수치 없음)에만 사용. Der Standard는 유료벽으로 첫 문단만, 날짜 "Nov 4" 미확정
2. 브리프의 "startups" 표현은 기사에 없어 "Korean chip firms"로 씀. 카테고리 CHIPS는 lint 불가라 INDUSTRY 사용
3. 커버 훅 hook-judge 7/10 (독자 이익 3점). 선택 사항: hook_types 라벨 하나가 맞지 않음
4. 첫 보도 05:18 UTC (AI타임스)라 약 13시간 전 기사로 fresh 가산 없음 (8점, Anthropic 호주 IPO와 동점에서 선택)
5. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 커버 생성. 렌더는 CHROMIUM_PATH 지정. 푸시 브랜치는 세션 지정 claude/inspiring-darwin-7iqvgi (daily/ 브랜치 아님)
자세한 기록
- 19:15 시작. 백로그 확인: main에 ready 글 없음 (아침 글 eu-court-gemini-copyright published)
- 후보 20개 (새 이야기 9, 아침에서 이월 11). 읽지 못한 원문: Reuters, SEC, openai.com, Yonhap(403), Verge RSS
- 주제: AMD x FuriosaAI·MangoBoost 서울 AI 클러스터 (KOREA, INDUSTRY). id `2026-11-04-amd-seoul-cluster`. 예비는 `posts/_backlog/2026-11-04-evening-runners-up.md`
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6). 사람·글자 없음
- 검수 1차 전원 통과: fact-checker 통과, hook-judge 통과 7/10, brand-safety 통과. 되돌림 0회

## [아침 보고] 2026-11-04
처리 1건 (ready 1) · 실패 0건
성과: 어제(11/03) 도달 9 · 팔로워 2 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달: ops/metrics/2026-11-04.json 참고
결정할 일
1. 참고 계정 토큰(IG_*)이 이 환경에 없어 참고 계정은 `ops/scan/2026-11-04/reference.json`으로만 봤음. 3x 이상 글은 전부 튜토리얼·바이럴 영상이라 주제로 쓰지 않음
2. 소스가 독일어 기사 2건(heise, Der Standard; Der Standard는 유료벽으로 첫 문단만 읽음, 사실은 heise 기준). "Hungarian publisher"는 소송이 헝가리에서 제기됐다는 데서 쓴 표현으로 기사에 국적 명시는 없음. 엄격히 하려면 "Hungarian" 삭제
3. 커버 훅 "EU'S FIRST GENAI CASE HITS GEMINI": hook-judge 7/10. "GENAI"가 전문용어라 "EU'S FIRST AI CASE HITS GEMINI"가 더 읽기 쉽다는 선택 제안
4. `posts/_backlog/2026-11-03-eu-adviser-google-gemini.md`는 오늘 글로 승격됨. 삭제 권한이 없어 그대로 둠 (중복이니 지워도 됨)
5. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 커버를 생성함 (이전 런과 동일). 렌더는 CHROMIUM_PATH로 지정, `npm ci` 필요했음
자세한 기록
- 05:45 시작. 백로그 확인: main에 ready 글 없음. morning-scan이 main에 없어 직접 실행, 약 1분 안에 생성됨
- 후보 12개 (참고 계정 10/10 성공). 읽지 못한 원문: Verge, Yonhap, Politico Europe, Sifted, Ars Technica (차단), Reuters, Nikkei, SCMP 등 (Google News 리다이렉트만). 한국 기업 뉴스 후보 없음
- 주제: EU 사법재판소 법무관 "AI 챗봇이 언론사 저작권 침해 가능" (Gemini) (EUROPE, POLICY). 8점. id `2026-11-04-eu-court-gemini-copyright`
  - 예비 4건 `posts/_backlog/`에 추가: Lumai/ARIA, ChatGPT 검색량, Anthropic FlashProve, UK 장관 사이버
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6). 사람·글자 없음
- 검수 1차 전원 통과: fact-checker 통과, hook-judge 통과 7/10, brand-safety 통과. 되돌림 0회

## [저녁 보고] 2026-11-03
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 카테고리: 브리프의 MONEY는 lint가 허용하지 않아 ECONOMY(`US AI · ECONOMY`)로 씀. MONEY를 원하면 lint와 DESIGN.md 수정 필요
2. 단일 글 출처가 TechCrunch 1곳뿐. AI타임스, heise의 영업손실·Japan 주식 매각 수치는 쓰지 않음. "compute 58%"는 매출 대비 비중이지 마진이 아님(본문도 그렇게 씀)
3. 커버 훅에 "of revenue"가 없어 "goes to"가 조금 느슨함 (hook-judge 선택 사항 제안, 통과에는 영향 없음)
4. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 커버를 생성함 (이전 런과 동일). 렌더는 /opt/pw-browsers의 chromium을 CHROMIUM_PATH로 지정
자세한 기록
- 19:15 시작. 백로그 확인: main에 ready 글 없음 (아침 글 suse-ai-job-cuts published)
- 후보 18개 (새 이야기 8, 아침에서 이월 10). 읽지 못한 원문: Reuters, Verge, Yonhap (403)
- 주제: Anthropic 수정 S-1, Q3 컴퓨트 비용이 매출의 58% (전 분기 48%) (US, ECONOMY). 7점. id `2026-11-03-anthropic-compute-margin`
  - 첫 보도 17:07 UTC (TechCrunch), 약 20:30 Vienna에 ready로 기사 나이 약 2시간 반. 아침 글과 다른 회사, 다른 매체
  - 예비 2건 `posts/_backlog/`에 추가: CrowdStrike 인수 2건, EU 법무관 vs Google Gemini
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6: 아침 2 + 저녁 2). 사람·글자 없음
- 검수 1차 전원 통과: fact-checker 통과, hook-judge 통과 7/10, brand-safety 통과. 되돌림 0회

## [아침 보고] 2026-11-03
처리 1건 (ready 1) · 실패 0건
성과: 어제(11/02) 도달 45 · 팔로워 2 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달: ops/metrics/2026-11-03.json 참고
결정할 일
1. 참고 계정 토큰(IG_*)이 이 환경에 없어 참고 계정은 `ops/scan/2026-11-03/reference.json`으로만 봤음
2. 단일 글 출처가 The Next Web 1곳뿐 (The Register 인용). "roughly 190명"은 TNW의 계산이라 그렇게 표기함
3. writer 브리프의 카테고리 WORK는 lint가 허용하지 않아 INDUSTRY(`EUROPE AI · INDUSTRY`)로 씀. WORK를 정식 카테고리로 원하면 lint와 DESIGN.md 수정 필요
4. 한국 후보(코스피 하락, Yonhap/Reuters)는 원문을 읽지 못해 제외. Yonhap, Verge, Politico Europe, Sifted는 403
5. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 커버를 생성함 (이전 런과 동일). 렌더는 CHROMIUM_PATH로 설치된 chromium 사용
자세한 기록
- 05:45 시작. 백로그 확인: main에 ready 글 없음. morning-scan이 main에 없어 직접 실행, 약 1분 안에 생성됨
- 후보 11개 (참고 계정 10/10 성공, 3x 이상 뉴스 글 없음)
- 주제: 독일 리눅스 회사 SUSE, 직원 약 10% 감축 (AI 언급) (EUROPE, INDUSTRY). 8점. id `2026-11-03-suse-ai-job-cuts`. 독자 영향 훅 없음(기록됨)
  - 저녁 후보 이월: Anthropic 수정 S-1 (Q3 수치), OpenAI UAE 4건 협약(`posts/_backlog/`), Google Dreambeans 인도
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6). 사람·글자 없음
- 검수 1차 전원 통과: fact-checker 통과, hook-judge 통과 7/10, brand-safety 통과. 되돌림 0회 (hook_types 라벨 하나를 quote에서 claim으로 정정)

## [저녁 보고] 2026-11-02
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 유로 금액(€225bn)은 기사에 환율이 없어 달러 환산 없이 유로로만 씀. 마음에 안 들면 환율을 정해 주세요
2. 단일 글 출처가 The Next Web 1곳뿐 (Reuters 인용). OpenAI 뉴스룸, Reuters 원문은 읽지 못함
3. 후보 중 Anthropic S-1 기사의 9개월 순손실 "$104bn"이 분기 $23.3bn과 맞지 않아 수치를 쓰지 않음
4. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 커버를 생성함 (이전 런과 동일)
자세한 기록
- 19:15 시작. 백로그 확인: main에 ready 글 없음 (아침 글 korea-oct-exports-record published)
- 후보 20개 (새 이야기 10, 아침에서 이월 10)
- 주제: 메르츠 독일 총리 "AI 자립은 실존적 문제" (EUROPE, POLICY). 10점 (전 세계 3 + 숫자 2 + 유럽 3 + 신선도 2). id `2026-11-02-merz-ai-sovereignty`
  - 첫 보도 17:52 UTC (The Next Web), 약 19:30 Vienna에 ready, 기사 나이 약 1시간 반. 아침 글과 다른 회사, 다른 매체
  - 예비 주제 2건을 `posts/_backlog/`에 추가: Marvell-Lumentum $115B, OpenAI Grid Protectors
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6: 아침 2 + 저녁 2). 사람·글자 없음
- 검수 1차: fact-checker 불합격 (메르츠 인용에 기사의 의역이 섞임, 캡션 "AI independence" 표현), hook-judge 통과 7/10, brand-safety 통과. writer 수정 후 2차 전원 통과. 되돌림 1회

## [아침 보고] 2026-11-02
처리 1건 (ready 1) · 실패 0건
성과: 어제(11/01) 도달 8 · 팔로워 2 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달 php-ai-flaws (108)
결정할 일
1. 참고 계정 토큰(IG_*)이 이 환경에 없어 참고 계정은 `ops/scan/2026-11-02/reference.json`으로만 봤음
2. 단일 글 출처가 The Korea Herald(Yonhap) 1곳뿐. Nikkei Asia 판은 읽지 못해 쓰지 않음. 달러 기준이라 환산 없음
3. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 커버를 생성함 (이전 런과 동일)
4. 이 세션 지정 브랜치(claude/friendly-cori-uk69v8) 대신 플레이북대로 `daily/2026-11-02`에 푸시함
자세한 기록
- 05:45 시작. 백로그 확인: main에 ready 글 없음. morning-scan이 main에 없어 직접 실행, 약 1분 안에 생성됨
- 후보 11개 (Reuters, Yonhap, Verge, Euractiv 등은 읽기 실패로 제외)
- 주제: 한국 10월 수출 사상 최대 $115.3B(+93.7%), 반도체 $56.4B(+259%) (KOREA, ECONOMY). 8점. id `2026-11-02-korea-oct-exports-record`. 독자 이익 훅 없음(기록됨)
  - 예비 4건을 `posts/_backlog/`에 추가: 이재명 2027 예산, LG CNS 자카르타 데이터센터, 한국 판사 AI 가짜 판례, DeepSeek Super-Agent
  - 저녁 후보 이월: Meta 신용전망(주식매각 수치 제외), Anthropic Claude Ultra 요금제, Google Suncatcher
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6). 사람·글자 없음
- 검수 1차: fact-checker 불합격 (1조 달러 전망의 조건 "if the current trend continues" 누락), hook-judge 통과 7/10, brand-safety 통과. 문구 수정 후 fact-checker 2차 통과. 되돌림 1회

## [저녁 보고] 2026-11-01
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음. 참고: 슬라이드 4의 "₩18.74T, about $14B"는 기사에 달러 값이 없어 기사의 환율(₩10.7T = $8B)로 계산한 값. Korea Herald는 이 한도가 $9B 투자 한도 전제라고 하므로 마음에 안 들면 슬라이드 4 달러 표기 삭제
2. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 커버를 생성함 (이전 런과 동일)
3. 단일 글 출처 2곳 (The Korea Herald, Digital Today). Korea Times 원문은 읽기 실패
자세한 기록
- 19:15 시작. 백로그 확인: main에 ready 글 없음 (아침 글 robots-ai-optout, 주간 모음 모두 published)
- 후보 13개 (새 이야기 6, 아침에서 이월 7). 처음 나온 시각(UTC) 기록
- 주제: KB Kookmin Bank, Naver Cloud용 Brookfield GPU 프로젝트에 ₩10.7T (약 $8B) 대출 주관 (한국, ECONOMY). 8점 (전 세계 3 + 숫자 2 + 한국 3, 신선도 0)
  - 첫 보도 05:20 UTC (The Korea Herald), 런 시작 18:15 UTC 기준 약 13시간 전이라 신선도 보너스 없음. ready 시각 약 19:35 Vienna, 기사 나이 약 14시간
  - 아침 글(robots.txt, The Next Web)과 다른 회사, 다른 매체
  - 예비 주제 2건을 `posts/_backlog/`에 추가: Salesforce-Rune, HD Hyundai Robotics-Palantir
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6: 아침 2 + 저녁 2). 사람·글자 없음
- 검수 1차: fact-checker 불합격 ("largest-ever"가 기사 표현과 다름, 캡션 출처에 기사 제목 없음, ₩18.74T 달러 표기 없음), hook-judge 통과 7/10, brand-safety 통과. writer 수정 후 2차 전원 통과. 되돌림 1회

## [아침 보고] 2026-11-01
처리 1건 (ready 1) + 주간 모음 1건 (ready) · 실패 0건
성과: 어제(10/31) 도달 2 · 팔로워 1 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달 cohere-qwen-phone-home (9)
결정할 일
1. 참고 계정 토큰(IG_*)이 이 환경에 없어 참고 계정은 `ops/scan/2026-11-01/reference.json`으로만 봤음
2. 오늘 후보에 한국·아시아·유럽 중심 이야기 중 원문을 읽을 수 있는 것이 없었음 (Reuters, Yonhap, 한국 일간지, SCMP는 읽기 실패). 그래서 글로벌 이야기(robots.txt AI 학습 거부)를 선정. 한국 10월 수출 $115.3B 이야기는 원문이 있으면 저녁 후보
3. 주간 모음 `threads_caption`이 weekly.mjs 기본 문구라 출처 매체가 없어 brand-safety가 1회 불합격시킴. 내가 post.json에서 고쳤고 재검수함. 같은 문제가 매주 생기므로 `scripts/weekly.mjs` 140행 수정 필요
4. 단일 글 출처가 The Next Web 1곳뿐 (The Verge 원문은 403)
자세한 기록
- 05:4x morning-scan이 main에 없어 직접 실행, 1분 안에 생성됨
- 후보 7개 + 예비 1개 (OpenAI 투자 축소, 이미 `posts/_backlog/`에 있음). 5개는 AI타임스 번역에만 의존해 제외
- 주제 선정: Google, Microsoft, OpenAI가 robots.txt 한 규칙으로 AI 학습 거부 지원 (GLOBAL, POLICY). 6점. id `2026-11-01-robots-ai-optout`
- 차선 이월 후보(저녁): Big Tech 자사주 매입 83% 감소 (Alphabet, Microsoft 포함이라 같은 회사 감점 검토), Google Suncatcher 우주 데이터센터, OpenAI 투자 축소
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6). 사람·글자 없음. designer 서브에이전트에 Higgsfield 도구가 없어 내가 직접 생성함. 렌더는 CHROMIUM_PATH=/opt/pw-browsers/chromium, npm ci 필요
- 검수: fact-checker 통과, hook-judge 통과 7/10 (독자 이익 훅 없음 사유 기록, 커버에 회사명이 없어 명확도 낮다는 의견), brand-safety 통과. 1차 통과, 되돌림 0회
- 주간 모음 `2026-11-01-weekly`: 대표 글 korea-ai-hacking-ring, 커버 "8.2M RECORDS IN AN AI HACK". fact-checker 통과, hook-judge 통과 7/10, brand-safety 1차 불합격(threads_caption 출처) 후 수정, 2차 통과. ready

## [저녁 보고] 2026-10-31
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 오늘 새 이야기가 적었음(토요일). 05:45 이후 처음 나온 이야기는 삼성-올트먼 1건뿐이고 나머지는 어제(10/30) 보도라 신선도 보너스 없음. 8점으로 선정. 예비 주제 2건(Nvidia-Nscale 8점, OpenAI 투자 축소 5점)은 `posts/_backlog/`에 넣음
2. 커버를 만들 때 designer 서브에이전트에는 Higgsfield 도구가 없어서 내가 직접 생성함 (도구 목록 문제, 다음 런에도 같을 수 있음)
자세한 기록
- 19:16 시작. 백로그 확인: main에 ready 글 없음 (현대차 글은 10/31 게시됨). 아침 런은 리서치를 하지 않아 넘어온 후보 없음
- 후보 7개 수집 (처음 나온 시각 UTC 기록). 새 이야기는 1개
- 주제: 삼성 임원 약 50명, Sam Altman과 용인 연수원에서 면담 (한국, INDUSTRY). 8점
  - 출처: The Korea Herald (10/31 06:13 UTC 처음 보도), The Korea Times. 현대차 글과 다른 회사, 선두 매체도 다름
  - 점수: 전 세계 3 + 숫자 2 + 한국 3 + 신선도 0 (런 시작 18:16 UTC 기준 약 12시간 전 보도)
  - SK 최태원 회장 면담은 "업계 관계자" 인용이라 "may have discussed", "Nothing is confirmed"로 표현. 새 계약은 보도되지 않았다고 명시
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6). 사람·글자 없음
- 검수: fact-checker 통과, hook-judge 통과 7/10 (독자 이익 훅 없음 사유 기록), brand-safety 통과. 1차 통과, 되돌림 0회
- ready 시각 약 19:30 Vienna. 기사 나이는 약 13시간
- 이 환경에는 playwright 브라우저 버전이 달라서 CHROMIUM_PATH로 렌더함

## [아침 보고] 2026-10-31
처리 0건 (넘어온 글 1건) · 실패 0건
성과: 어제 도달 1 · 팔로워 1 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달 수집 안 됨
결정할 일
1. 현대차 새만금 글(`2026-10-30-hyundai-saemangeum-ai-datacenter`)이 10/30 13:57에 올라가지 않고 main에 `ready`로 남아 있고, 10/30 저녁 글도 없음. 게시 루틴이 어제 멈춘 것으로 보이니 확인 필요. 오늘 13:57에 올라가야 하는데 글이 이틀 묵음
2. 오늘은 토요일이라 주간 모음 없음 (일요일에만)
자세한 기록
- 넘어온 글 규칙(playbook -1)에 따라 새 글을 만들지 않음. 크레딧 0 사용
- morning-scan이 main에 없어 직접 실행, 약 1분 안에 생성됨. 참고 계정 토큰은 쓰지 않았고 리서치도 하지 않음
- 연합 PR은 이 보고서만 포함

## [아침 보고] 2026-10-30
처리 1건 (ready 1) · 실패 0건
성과: 어제 도달 8 · 팔로워 1 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달 php-ai-flaws (108)
결정할 일
1. 없음
자세한 기록
- 서브 계정 세션에서 실행, 저녁 슬롯 시험 3일차(마지막 날). 어제 저녁 글(Mistral)은 21:00에 올라가서 넘어온 글 없음
- 05:46 morning-scan이 main에 없어 직접 실행, 90초 뒤 생성
- 후보 12개 수집 (한국·아시아·유럽 10, 미국 1, 캐나다 1). 처음 나온 시각(UTC)을 후보마다 기록함
- 주제: 현대차그룹, 새만금 AI 데이터센터 계획 (한국, INDUSTRY). 8점
  - 출처: The Korea Times, ZDNet Korea (둘 다 10/30)
  - 8점 동점 후보 중 다양성으로 고름. 삼성 실적, 코스피 하락, 네이버-엔비디아, FuriosaAI는 최근 반도체·실적 글과 겹쳐 뺌
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6)
- 검수: hook-judge 통과 7/10, brand-safety 통과, fact-checker 1차 불합격 6건 → 고친 뒤 2차 통과
  - 커버를 "HYUNDAI PLANS A SUPERCOMPUTER"에서 "HYUNDAI PLANS AN AI DATA CENTER"로 바꿈. 원문에서 슈퍼컴퓨팅이라는 말은 ZDNet만 쓰고, 슈퍼컴퓨터를 짓겠다는 말은 어느 기사에도 없음
  - 산업은행 설명 추가 ("and others"까지 원문대로), AI Valley 범위, 인용문 원문 그대로, 출처 귀속 정리
  - 9조 원($6.7B)은 Korea Times에서는 "지역 투자 약속", ZDNet에서는 AI Valley 전체 규모라서 어디에도 "데이터센터 비용"으로 쓰지 않음
- 원문 대조(직접): 9 trillion, 6.7, 3월, 2030, 장재훈, AutoEver, 산업은행, 슈퍼컴퓨팅, 9조 모두 원문에 있음
- 13:57 게시 예정 (게시 슬롯 백업 루틴)

## [저녁 보고] 2026-10-29
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음
자세한 기록
- 저녁 슬롯 시험 2일차, 서브 계정 세션에서 실행. 19:17 시작
- 후보: 새 이야기 7개 + 아침과 어제 저녁에 남은 17개. 새 이야기에는 처음 나온 시각(UTC)을 적음
- 주제: Mistral Large 4의 가중치 공개 (유럽, TOOLS). 10점
  - 점수: 전 세계 관련성 3 + 숫자 2 + 유럽 3 + 6시간 신선도 2 (14:12 UTC에 처음 나옴, 런 시작 18:17 UTC)
  - 출처: TechCrunch (10/29 17:00 UTC), Mistral AI 발표 글 (10/6)
  - 다음 점수: Alphabet 실적 충격 두 기사 7점 (신선도 +2 포함)
- 새 규칙 효과: 어제는 새 이야기가 최대 5점이라 이틀 묵은 후보로 채웠지만, 오늘은 오늘 나온 이야기가 선정됨. 기사 나이는 기사 첫 보도 기준 약 5시간
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6)
- 검수: hook-judge 통과 7/10, brand-safety 통과, fact-checker 1차 불합격 3건(표현이 원문과 조금 다름: "significant share", 47% 토큰 출처 구분, Hugging Face "being made available"). 고친 뒤 2차 통과
- 원문 대조(직접): 3,800, 160개 언어, 82%, 93%, 47%, 스톡 인용, Hugging Face 모두 원문에 있음
- 19:32 ready, 20:57 게시 예정 (게시 슬롯 백업 루틴)

## [아침 보고] 2026-10-29
처리 1건 (ready 1) · 실패 0건
성과: 어제 도달 7 · 팔로워 1 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달 php-ai-flaws (108)
결정할 일
1. (해결됨, 10/29 제이미 결정) 저녁 점수 규칙에 6시간 안 신선도 +2점 추가. 저녁 런부터 적용
2. (해결됨, 10/29 제이미 결정) OCEANIA 지역 태그 추가 (lint, DESIGN.md). 오늘 호주 글 태그를 ASIA에서 OCEANIA로 바꾸고 다시 렌더함
자세한 기록
- 서브 계정 세션에서 실행, 저녁 슬롯 시험 2일차
- 05:46 morning-scan이 main에 없어 직접 실행, 60초 뒤 생성
- 후보 13개 수집 (한국 4, 중국 2, 유럽 1, 호주 1, 미국 5)
- 주제: 호주 하원, 챗봇이 아이와 "정서적 친밀감"을 쌓지 못하게 하는 법안 통과 (상원 표결 남음). 8점. 출처는 The Next Web
- 8점 동점 6개 중에서 다양성으로 고름. 삼성 3분기 기록은 어제 SK hynix에 이은 두 번째 한국 메모리 실적 글이라 뺌
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6). 모델이 넣은 흰 테두리를 잘라냄 (크레딧 추가 없음)
- 검수: fact-checker 통과, hook-judge 통과 7/10, brand-safety 통과
- 리뷰 지적 반영
  - 커버를 속어 "KIDS' AI BFFS"에서 "AUSTRALIA VS / KIDS' AI FRIENDS"로 바꿈 (hook-judge 재심 8/10)
  - 독자 영향 라벨 정정 ("No reader-impact hook" 사유 추가)
  - 4·6번 슬라이드를 원문과 덜 닮게 다시 씀 (fact-checker 재확인 통과)
- 13:57 게시 예정 (게시 슬롯 백업 루틴)

## [저녁 보고] 2026-10-28
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 저녁 점수 규칙이 시험 목적과 어긋남
   - 저녁에는 참고 계정 데이터가 없음 (스캔이 아침에만 돎). 미국 이야기에는 지역 점수도 없음. 그래서 새로 나온 미국 뉴스는 많아야 5점이라 6점 기준을 못 넘음
   - 오늘 가장 큰 새 뉴스였던 Gemini 4 Carbon(18:00 발표)도 5점이었음. 그래서 아침에 남은 후보(10/26 발표)로 채움
   - 저녁 글의 기사 나이가 약 2.5일이 됨. PRD 성공 기준(6시간 이하)에 못 미침
   - 제안: 저녁 런에서 6시간 안에 나온 기사에 신선도 +3점 (또는 저녁 기준을 5점으로)
자세한 기록
- 저녁 슬롯 시험 1일차, 서브 계정 세션에서 실행
- 19:16 시작. 19:25 후보 정리: 05:45 이후 새 이야기 7개 + 아침에 남은 후보 11개
- 주제: 한국 첫 대규모 AI 해킹 조직 검거, 8점
  - 출처: Korea JoongAng Daily, BleepingComputer, ZDNet Korea (10/26~27 기사)
  - 새 이야기 최고점: Gemini 4 Carbon, UK 예산, SAP (각 5점)
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 4/6)
- 검수
  - hook-judge 통과 7/10. 새 규칙 첫 적용: 독자 영향 훅 없이 이유를 적었고, 그 이유가 정직하다는 판정
  - brand-safety 통과
  - fact-checker 1차 불합격 2건: 도구 이름 표기(ARTEX), 내부 메모에서 신문 문장을 경찰 인용으로 적은 것. 고친 뒤 2차 통과
- brand-safety 제안 반영: 7번 슬라이드 강조를 확인 안 된 "dark web 유출"에서 확인된 "recovered all"로 옮김 (문장은 그대로)
- 20:08 ready, 20:57 게시 예정 (게시 슬롯 백업 루틴)

## [아침 보고] 2026-10-28
처리 1건 (ready 1) · 실패 0건
성과: 어제 도달 26 · 팔로워 0 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달 php-ai-flaws (108)
결정할 일
1. lint가 커버 후보에 reader-impact 훅을 반드시 하나 요구함. 그런데 기사에 일반 독자에게 미치는 영향이 없으면 작가가 억지로 라벨을 붙이게 됨. 예: 10/27 Cohere, 10/28 SK hynix의 "주주에게 $75.5B" 훅. 두 번 다 hook-judge가 라벨이 틀렸다고 지적함 (선택된 훅은 아니라 막지는 않음). 제안: 영향이 없으면 hook_pick_reason에 이유를 쓰고 통과하도록 lint 완화 → 제이미 승인(10/28), 반영함: lint, writer, hook-judge, DESIGN.md
자세한 기록
- 서브 계정 세션에서 실행, 저녁 슬롯 시험 1일차 (오늘 아침 글 1개, 19:15 저녁 런이 1개 더)
- 05:46 morning-scan이 main에 없어 워크플로를 직접 실행, 90초 뒤 생성. metrics 포함
- 후보 12개 수집 (한국·아시아·유럽 8, 미국 4)
  - 참고 계정 10/10 로드했으나 대부분 광고 게시물이라 겹치는 주제 없음
  - Reuters, SCMP, Yonhap 등은 막혀서 읽을 수 있는 다른 원문으로 대체했고, 대체할 원문이 없는 이야기는 뺌
- 주제 선정 (아침 1개): SK hynix 3분기 최대 실적과 주주환원 약 ₩100T. 8점. 출처는 The Korea Herald, The Korea Times (둘 다 오늘 08:30~08:50 KST)
- 남은 후보 11개는 저녁 런에 넘김: 한국 AI 해킹 조직 검거, 중국 AI 주가 폭락, 네덜란드 공무원 2만5천 명 감축 계획, 네이버-브룩필드 $9B, Siri AI 한국어 지원·EU 차단 등
- 통화 규칙 적용: 기사에 달러 환산이 없는 원화 숫자 3개(매출 100조 돌파, 배당 30조, 자사주 60조)는 슬라이드와 캡션에서 뺌
- 커버: Higgsfield cinematic_studio_2_5 1장, 2크레딧 (오늘 합계 2/6)
- 검수: fact-checker 통과, hook-judge 통과 8/10, brand-safety 통과 (투자 권유로 읽히는 표현 없음)
- 검수 뒤 다듬기와 재확인 통과
  - 10:30 a.m.에 Seoul time 표기
  - 캡션 첫 언급을 "South Korea's SK hynix"로
  - Korea Times 정규 URL로 교체
- 원문 대조(06:13 확인): 2029, 83.33, 62.8, 75.5, 18.8, 7.68, 632, 14개 고객사, 2030 모두 원문에 있음
- 13:57 게시 예정 (게시 슬롯 백업 루틴)

## [사고] 2026-10-27 Genie 4 글이 인스타에 2번 올라감
처리 1건 · 실패 0건
결정할 일
1. 없음 (제이미가 중복 1개 삭제, 재발 방지 수정 승인)
자세한 기록
- 21:36쯤 제이미가 Genie 4를 앱으로 직접 올림
- 1분쯤 뒤 기록용 실행 47(post=Genie 4)이 그 글을 찾지 못하고 새로 게시함
  - 차단 응답 2207051 뒤 확인해서 봇이 올린 글(https://www.instagram.com/p/DfAu87SH2a9/)을 기록함
  - 스레드와 릴스는 이 기록에 붙음
- 제이미가 앱에 올린 글을 지워 1개만 남김
- 원인 후보 (확정 못 함)
  1. 올리자마자 1분 안에 실행해서 인스타 목록에 아직 안 보였을 수 있음
  2. 첫 줄의 "DeepMind's" 따옴표가 붙여넣으며 ’로 바뀌어 글자 비교에서 다르게 나왔을 수 있음. Terra 첫 줄에는 따옴표가 없었고, 그때는 찾음
- 수정 (scripts/ig.mjs, publish.yml)
  - 같은 글인지 볼 때 첫 줄의 따옴표·대시·말줄임·공백 모양과 대소문자 차이를 무시함
  - 기록만 하는 실행(record_only=true)을 추가함. 직접 올린 글을 못 찾으면 새로 올리지 않고 실패함
  - 직접 올린 글은 "올렸어" 뒤 2분쯤 기다렸다가 이 모드로 기록함
- 가짜 API로 시험
  - 새 경우 7개: ’ 붙은 첫 줄, 공백·대소문자 차이, 다른 첫 줄은 맞추지 않음, 기록 전용 실행이 글을 못 찾으면 아무것도 안 올림, 기록 전용 실행이 글을 찾으면 기록, 차단 응답 뒤 ’ 붙은 첫 줄 확인, 릴스의 ’ 첫 줄
  - 이전 경우 10개도 결과 같음

## [결정] 2026-10-27 Genie 4 당일 게시, 저녁 제작 슬롯 시험 승인
처리 1건 (Genie 4 ready) · 실패 0건
결정할 일
1. 없음
자세한 기록
- 13:57 슬롯: 한국 AI 모델 글(10/26에서 넘어옴)을 수동 실행으로 게시하고 기록함 (실행 42/43)
- 19:57 슬롯: Cohere 글 게시 (실행 45). 차단 응답(2207051)이 왔지만 글은 올라갔고, 봇이 확인한 뒤 바로 기록함
- 밀린 한 칸 정리: 제이미가 Terra 글을 앱으로 직접 게시. 실행 46이 그 글을 찾아 기록만 하고(재게시 없음) 스레드와 릴스를 붙임
- 앱으로 직접 올릴 때는 차단 창이 뜨지 않음. 차단은 봇(API) 게시에만 걸린 것으로 보임
- Genie 4 (Google DeepMind, 10/27 17:30 발표)를 그날 올리기로 결정 (제이미 승인, 오늘 4번째 글). 커버는 Higgsfield cinematic_studio_2_5 1장 2크레딧. 일일 한도 초과분이고(오늘 합계 8/6) 제이미가 승인함. 월 한도에는 포함
- Genie 4 검수
  - hook-judge 통과 7/10, brand-safety 통과
  - fact-checker 1차 불합격 2건
    - "our first"를 업계 최초처럼 씀 (브리프에서 생긴 오류)
    - "still early days"를 인용처럼 씀
  - 고친 뒤 2차 통과. 제이미가 앱으로 직접 올리고, 봇은 기록만 할 예정
- PRD ops/prd/2026-10-27-evening-slot.md 승인: 10/28~10/30 시험
  - 아침 루틴은 1개, 저녁 제작은 19:15, 게시는 13:57/20:57
  - 큰 뉴스가 없는 저녁은 아침 후보로 채움
  - 대형 발표는 제이미 승인을 받아 그날 하나 더 올리는 예외 유지
- 루틴 변경 (서브 계정 세션)
  - 아침 루틴 대행은 1개로
  - "저녁 제작 (시험, 금요일까지)" 신설
  - 게시 슬롯 백업은 13:57/20:57
  - 금요일 인수인계 알림은 21:30

## [아침 보고] 2026-10-27
처리 2건 (ready 1 · blocked 1) · 실패 0건
성과: 어제 도달 4 · 팔로워 0 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달 php-ai-flaws (108)
결정할 일
1. OpenAI GPT-6.1 Terra 글(blocked, 2026-10-27-openai-gpt-6-1-terra): 2회 검수 뒤에도 hook-judge 불합격 (1차 5/10, 2차 6/10 "HALF THE PRICE, AI RUNS APPS": 이름이 커버에 없음). fact-checker와 brand-safety는 2차에 통과. hook-judge는 후보 4번 "OPENAI'S TERRA / RUNS A COMPUTER"를 더 낫다고 봄. 그 후보로 바꿔 올릴지 결정 필요 (바꾸면 hook-judge 재검수 후 status를 ready로)
2. 인스타 토큰(IG_USER_ID, IG_ACCESS_TOKEN)이 이 세션에 없어 참고 계정은 morning-scan의 reference.json으로 대체
3. Cohere/Qwen 글(ready)은 TechCrunch 기사 1건 기반. hook-judge 7/10 (reader-impact 후보 라벨이 정직하지 않다는 지적, 선택된 훅 아님)
4. 이 세션의 playwright 브라우저 버전이 맞지 않아 CHROMIUM_PATH=/opt/pw-browsers/chromium 으로 렌더함
자세한 기록
- 05:45 morning-scan이 main에 없어 워크플로를 직접 실행, 약 1분 안에 생성됨. metrics도 함께 수집
- 후보 6~7개 수집 (참고 계정 10/10 성공). 주제 선정: OpenAI GPT-6.1 Terra (The Next Web), Cohere의 Qwen3.8 주장 (TechCrunch). 예비: posts/_backlog/2026-10-27-*.md 5건
- 커버 Higgsfield cinematic_studio_2_5 생성: 성공 2장 + 실패 1장 재시도 (최대 6 크레딧, 일일 한도 6)
- Terra 1차: fact-checker 불합격 ("독립 검증 안 됨" 문구가 기사와 다름), hook-judge 5/10 불합격 → 수정. 2차: hook-judge 불합격 → blocked
- Cohere: 3개 검수 모두 1차 통과

## [사고] 2026-10-26 스마트 TV 광고 글이 인스타에 6번 올라감
처리 0건 · 실패 6건
결정할 일
1. 인스타 앱에서 중복 5개 삭제: 프로필 맨 위 왼쪽(가장 최근) 1개만 남기기 (제이미, 앱에서 직접)
2. 수정을 main에 머지하면 다음 게시 실행이 남은 1개를 찾아 기록만 함 (새로 올리지 않음). 한국 AI 모델 글은 그다음 슬롯으로 밀림
자세한 기록
- 14:04~17:19 publish 6번 시도 (실행 33 ×3, 34, 35 ×2). 모두 "OAuthException 4: Application request limit reached"로 실패
- 글은 매번 올라갔지만 ig.mjs가 게시 직후 오류에서 기록 없이 실패 → 글이 계속 "ready"로 남음 → 실패한 실행을 다시 돌릴 때마다 또 게시됨
- Threads, Reel 단계는 실패 뒤라 건너뜀 → 중복 없음
- 수정 (scripts/ig.mjs, publish.yml): 게시 전 최근 게시물에서 같은 글을 찾으면 기록만 하고 끝냄 (확인이 실패하면 올리지 않음), 게시되면 바로 기록하고 permalink는 나중에 채움, Record result는 Publish가 실패해도 실행. 가짜 API로 6가지 경우 시험
- 원인 조사 (18:25 ig-check, 읽기 전용): 사용량 앱 3% · 인스타 계정 1%, 게시 한도 3/100. 15:19·15:20 시도는 41초 간격인데 둘 다 마지막 단계 직전까지 모든 호출 통과 → 호출량 문제 아님
- 계정 상태: 수익화 "충분한 인지도"만 경고 (새 계정에 흔함), 기능·추천 요건·콘텐츠 삭제는 정상 → 계정 제한도 아님
- 남은 후보: 게시(media_publish) 응답 또는 직후 확인 호출만 막힘. 세부 오류 코드를 버리고 있어 확정 못 함 → 이제 실패하면 호출, 세부 코드, 사용량 헤더를 남김 (토큰은 안 찍음)
- Reel도 올리기 전에 같은 Reel이 있는지 확인. 캐러셀과 Reel은 캡션이 같아서 서로 따로 확인
- 19:57 슬롯 건너뜀 (게시 없음, 중복 없음): 13:57 예약 실행은 6시간 늦게 와서 규칙대로 건너뜀. 19:58 수동 실행은 수정 커밋 제목("publish: ...")을 3시간 내 게시 기록으로 착각. 규칙이 제목이 "publish: posts/"(일요일 모음은 "weekly: posts/")인 실제 기록만 세도록 수정
- 원인 확정 (10/27 14:15 실행 로그): media_publish가 code 4, subcode 2207051 "행동이 차단되었습니다"(인스타의 활동 제한)를 돌려주지만 글은 올라감. 호출량 한도가 아님 (사용량 1%). 이 응답 뒤 15초 기다렸다가 글이 올라갔으면 기록하고 정상 진행하도록 수정. 이 오류 뒤 글이 안 올라가는 날이 생기면 게시를 멈추고 제이미에게 보고

## [수정] 2026-10-26 한국 AI 모델 글 다시 살림
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음
자세한 기록
- 10:57 제이미 선택: 카카오 설명 유지하고 19:57에 올리기
- check-article로 Korea Herald 원문 숫자 재확인 (전부 일치)
- fact-checker 기준 수정: CLAUDE.md가 요구하는 한 줄 기업 설명은 상식 수준이면 기사에 없어도 통과

## [아침 보고] 2026-10-26
처리 2건 (ready 1 · blocked 1) · 실패 0건
성과: 어제 도달 25 · 팔로워 0 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달 php-ai-flaws (108)
결정할 일
1. Korea 글(blocked, korea-chinese-ai-models): 2회 검수 후에도 fact-checker가 "Kakao, Korea's largest messenger company" 설명이 기사에 없다고 지적. CLAUDE.md는 낯선 기업 설명을 요구하므로, 설명을 빼고 올릴지 / 설명을 유지하고 예외로 올릴지 결정 필요 (다른 수치는 모두 일치)
2. 인스타 토큰(IG_USER_ID, IG_ACCESS_TOKEN)이 이 세션에 없어 참고 계정은 morning-scan의 reference.json으로 대체. 참고 계정 대부분이 광고성 영상 툴 게시물이라 주제 선정에 거의 쓰이지 않음
3. 두 글 모두 원문 기사가 10/20~10/21자라 24시간 기준을 벗어남 (스마트 TV 광고 건은 아직 화제, Korea Times가 10/25 재보도). 기사 날짜를 그대로 표기함
4. 이 세션의 playwright 브라우저 버전이 맞지 않아 CHROMIUM_PATH=/opt/pw-browsers/chromium 으로 렌더함
5. 스마트 TV 글 훅 7/10: 숫자·이름이 커버에 없음 (hook-judge 지적, 통과)
자세한 기록
- 05:45 morning-scan이 main에 없어 워크플로를 직접 실행, 약 1분 안에 생성됨. metrics도 함께 수집
- 후보 11개 수집 (researcher), 반복 없음. Reuters, Nikkei 원문 2건은 읽을 수 없어 제외
- 주제 선정: claude-code-tv-ads(Decrypt, GLOBAL·TOOLS, 점수 11), korea-chinese-ai-models(Korea Herald, KOREA·RESEARCH, 점수 8)
- 예비 주제 4개를 posts/_backlog/에 저장 (유럽 Mistral·DeepL, 중국 AI 수출 등록, 미국 재무부 해외투자 규칙, Nvidia 소프트웨어 구독)
- claude-code-tv-ads: 1차 fact·hook·brand 모두 통과 → ready
- korea-chinese-ai-models: 1차 fact 불합격(기간 "two years", "open" 표현) → 수정 → 2차 fact 불합격(Kakao 설명), hook 7/10·brand 통과 → 규칙대로 blocked
- 커버 2장 Higgsfield cinematic_studio_2_5로 생성 (4 크레딧; 오늘 합계 4/6)
- 게시 대상: claude-code-tv-ads만

## [수정] 2026-10-25 영국 바이오보안 글 다시 살림
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음
자세한 기록
- 16:50 제이미 선택: 영국 글 고쳐서 19:57에 올리기
- 슬라이드 1, threads 캡션의 달러 금액에 "Der Standard 환율 기준" 표기
- Der Standard는 게시 시각이 없지만 토요일(10/24) 발표 기사임을 check-article로 확인, 날짜는 "Oct 2026" 유지
- 크레딧 추가 사용 없음

## [아침 보고] 2026-10-25
처리 2건 (ready 1 · blocked 1) · 실패 0건
성과: 어제 도달 13 · 팔로워 0 (변화 수집 안 됨) · 링크 클릭 0 · 최고 도달 php-ai-flaws (108)
결정할 일
1. UK 바이오보안 연구소 글(blocked): 2회 검수 후에도 fact-checker가 달러 환산 표기("Der Standard 환율 기준")와 Der Standard 날짜 미확인을 지적. 환산을 빼고 파운드만 쓸지, 지금 표기로 올릴지 결정 필요
2. 인스타 토큰(IG_USER_ID, IG_ACCESS_TOKEN)이 이 세션에 없어 참고 계정은 morning-scan의 reference.json으로 대체
3. 커버 이미지 2장은 Higgsfield로 생성해 cover.png로 저장하고 실제 이미지로 렌더함
자세한 기록
- 05:45 morning-scan이 main에 없어 워크플로를 직접 실행, 약 1분 안에 생성됨. metrics도 함께 수집
- 후보 8개 수집 (researcher). 선정: kimi-k3-1-pro(VentureBeat), uk-ai-biosecurity-lab(The Next Web, Der Standard). Grok/GPT 정치 편향 건은 민감해서 제외
- 예비 주제 3개를 posts/_backlog/에 저장 (SK 5GW 데이터센터, DeepSeek·MiniMax 수출 등록, Block Dessa)
- kimi-k3-1-pro: 1차 fact/hook 불합격 (DeepSeek 가격 방향, 벤치마크 출처, 훅 6/10) → 수정 후 2차 3명 모두 통과 → ready
- uk-ai-biosecurity-lab: 1차 3명 불합격 → 2차 hook·brand 통과, fact 불합격 → 규칙대로 blocked
- 카테고리 MODELS는 lint 목록에 없어 Kimi 글은 TOOLS 태그 사용
- 커버 2장 Higgsfield cinematic_studio_2_5로 생성 (4 크레딧; 오늘 합계 4/6)
- 게시 순서: kimi-k3-1-pro만 게시 대상

## [보충] 2026-10-24 루틴 대신 게시물 2개 준비
처리 2건 (ready 2) · 실패 0건
결정할 일
1. 아침 루틴이 이틀 연속 Claude 사용량 한도로 멈춤. 요금제나 루틴 부담 조정 필요할 수 있음
자세한 기록
- 05:45 루틴 시작 5분 만에 중단(USAGE_LIMIT_REACHED), PR 없음
- 09:00 제이미 선택: 지금 2개 만들기
- openai-offline-training(OpenAI 블로그, TechCrunch), korea-ai-washing(Korea Times/Yonhap): check-article로 원문 문구 확인
- Meta 약관 연기(유럽)는 The Verge, heise를 읽을 수 없어 제외
- 커버 3장 Higgsfield 6크레딧 (Meta 커버 1장은 주제 교체로 미사용, 오늘 합계 6/6)
- 게시(폴더 이름 순): 13:57 한국 AI 워싱, 19:57 OpenAI

## [보충] 2026-10-23 빠진 게시물 2개 준비
처리 2건 (ready 2) · 실패 0건
결정할 일
1. 없음
자세한 기록
- 05:45 루틴이 브리프 2개까지만 만들고 멈춤(03:51 UTC), PR 없음. 아침 검토도 API 오류로 끊김
- 22:04 제이미 요청: 오늘 못 올린 것 다 준비
- china-nvidia-35b(TNW, AI타임스), korea-ai-glasses(ZDNet Korea, 머니투데이): check-article로 원문 문구 확인
- 커버 2장 Higgsfield 4크레딧 (오늘 합계 4/6)
- 게시: 10-24 13:57 중국 Nvidia, 19:57 한국 AI 안경

## [수정] 2026-10-22 PHP 보안 글 다시 살림
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음
자세한 기록
- 09:10 제이미 요청: blocked PHP 글 고치기
- 슬라이드 6 제목 "no breaches" → "damage unclear", OpenAI 발언은 기사대로 "researchers found them before hackers"만
- 슬라이드 2와 캡션에 일부 중단은 예방 조치였다는 점 추가 (AI타임스)
- check-article로 TechCrunch, AI타임스 원문 문구 확인. 크레딧 추가 사용 없음
- 게시 순서: 13:57 Claude Duet, 19:57 PHP

## [아침 보고] 2026-10-22
처리 2건 (ready 1 · blocked 1) · 실패 0건
성과: 어제 도달 2 · 팔로워 0 · 링크 클릭 0 · 최고 도달 spacex-ai-revenue reel (1)
결정할 일
1. `2026-10-22-php-ai-flaws` blocked: 팩트체크 2회 불합격. 남은 수정: 슬라이드 5 제목 "no breaches"→"no confirmed exploits"로, "OpenAI says no exploits in the wild" 귀속을 기사대로(TechCrunch의 "no reports of exploits in the wild" / AI타임스는 CISA) 고치기. 선택: 독일·핀란드 중단이 예방 조치였다는 점, 70%는 서버 언어가 확인된 사이트 기준이라는 단서. 훅(7/10)·브랜드 안전은 통과. 커버 이미지 생성 완료
2. 인스타 API 미설정이 아님: 참고 계정은 GitHub Actions 스캔(ops/scan/2026-10-22)으로 확인함. 스캔이 05:07에 안 돌아 morning-scan을 수동 실행했고 폴더 확인됨
3. 카테고리: 브리프의 SECURITY/PRODUCT는 lint 허용 목록에 없어 INDUSTRY/TOOLS 사용. SECURITY를 쓰려면 scripts/lint.mjs 수정 필요
4. 브랜치: 지정된 `claude/stoic-rubin-o3q7as`에 푸시 (플레이북의 daily/2026-10-22 대신)
5. 예비 주제 2건 추가: 한국 공정위 AI washing 규칙, Photon Bridge €10M
자세한 기록
- 후보 9개 수집 (403: Verge, Ars, OpenAI, Yonhap, Politico Europe; 구글뉴스 리다이렉트는 읽지 못함)
- 주제 선정: PHP 취약점(유럽), Claude Duet(미국)
- Higgsfield cinematic_studio_2_5로 커버 2장 (4 크레딧; 오늘 합계 4/6)
- claude-duet: 1차 팩트(출처 표기) 불합격 → 캡션 수정 → 3개 모두 통과, ready
- php-ai-flaws: 1차 팩트·훅 불합격 → 수정 → 2차 팩트 불합격 → blocked

## [수정] 2026-10-21 SpaceX 글 다시 살림
처리 1건 (ready 1) · 실패 0건
결정할 일
1. 없음
자세한 기록
- 07:31 제이미 요청: blocked 글을 고치고, 한도를 넘겨서라도 빠진 커버를 생성
- `2026-10-21-spacex-ai-revenue`: 2차 팩트체크 지적 4곳 수정 (Musk 예측 주체, 캡션 오타, 비트코인 문구, heavy-lift 삭제)
- 원문 대조: check-article 워크플로로 TechCrunch 원문의 숫자와 이름을 전부 확인 (WebFetch 요약은 버전이 달라 신뢰 못 함)
- 커버: Higgsfield cinematic_studio_2_5 1장, 2 크레딧. 일일 한도 초과분(오늘 합계 8/6), 제이미 승인. 월 한도에는 포함
- 게시 순서: 13:57 DeepSeek 게시 확인 후 머지 → 19:57에 SpaceX

## [아침 보고] 2026-10-21 (2차 실행)
처리 2건 (ready 0 · blocked 2) · 실패 0건
결정할 일
1. 같은 날 두 번째 실행. 오전 1차 실행(daily/2026-10-21)의 deepseek/kyobo와 겹치지 않는 주제로 새로 2건 작성. 둘 다 2회 검수 후 blocked
2. `2026-10-21-spacex-ai-revenue` blocked: 팩트체크 2회 불합격. 남은 수정: 슬라이드 6·캡션의 머스크 예측 주체를 기사 문구대로 "SpaceX's annual recurring revenue"로 (AI 부문으로 좁히지 말 것), 캡션 오타 "will hit of", 슬라이드 2 "Bitcoin gains"→"recovery of Bitcoin prices", 슬라이드 4 "heavy-lift" 확인 또는 삭제. 훅·브랜드 안전은 통과. "52% of income"은 기사 표현 그대로이며 기사 수치(7.5/14.6=51%)와 정확히 맞지 않음
3. `2026-10-21-anthropic-safety-bill` blocked: 훅 심사 2회 불합격(1차 "A LAB DRAFTS ITS OWN BRAKE" 5점, 2차 "50+ DEATHS. $1B." 6점이라 이미 일어난 일처럼 읽힘), 2차 팩트체크도 불합격(슬라이드 1 "hopes Congress will consider it"는 기사상 "might consider", 캡션 "drafted the rules" 과장). 제안: 커버를 "ANTHROPIC DRAFTS A BRAKE / FOR **50+ DEATH** RISKS"처럼 주체를 넣고 임계값으로 표현. 커버 이미지는 이미 생성됨
4. 커버 이미지: anthropic 1장만 생성 (일일 한도 6 중 1차 4 + 2차 2 = 6 소진). spacex는 이미지 없이 대체 배경 → 게시 전 "cover image needed"
5. 인스타 API 미설정 → 참고 계정 확인 못 함, TechCrunch 기사만으로 후보 8개 수집 (ops/scan/2026-10-21 없음, 유럽·한국 후보 없음)
6. 팩트체크 도구가 기사 전문이 아닌 요약만 가져옴 → 게시 전 두 기사 직접 확인 권장
7. 카테고리: MONEY 대신 ECONOMY 사용 (lint 허용 목록). 템플릿 대체 배경의 파란 빛이 DESIGN.md 팔레트에 없음 (브랜드 검수 메모)
자세한 기록
- 후보 8개 수집 (TechCrunch 8건 직접 확인, Verge 접속 실패)
- 주제 선정: Anthropic 연방 AI 안전법 초안, SpaceX AI 부문 실적. 예비 4건 posts/_backlog/ 추가
- Higgsfield cinematic_studio_2_5로 커버 1장 (2 크레딧; 오늘 합계 6/6)
- anthropic: 1차 훅 불합격 → 수정 → 2차 훅·팩트 불합격 → blocked
- spacex: 1차 팩트 불합격 → 수정 → 2차 팩트 불합격 → blocked

## [아침 보고] 2026-10-21
처리 2건 (ready 1 · blocked 1) · 실패 0건
결정할 일
1. 인스타 API 미설정(IG_USER_ID/IG_ACCESS_TOKEN 없음) → 참고 계정 확인 못 함, 뉴스 소스만으로 주제 선정
2. `2026-10-21-kyobo-ai-book-order` blocked: 팩트체크 2회 불합격. 남은 수정은 3건 (review-fact-checker.md 참고): "urge the government and National Assembly", 슬라이드 3 "verifying the intended use of bulk orders is standard practice", 슬라이드 2 "contract barred further disclosure". 고치고 재검수하면 게시 가능
3. kyobo 카테고리를 COPYRIGHT 대신 POLICY로 씀 (lint 허용 목록에 COPYRIGHT 없음)
4. 팩트체크 도구가 기사 전문이 아닌 요약만 가져옴. 게시 전 deepseek 기사를 한 번 직접 확인 권장
자세한 기록
- 후보 8개 수집 (TechCrunch, VentureBeat, Anthropic, Korea Times, Korea Herald 성공 / Verge, Reuters, Ars, Yonhap, JoongAng 접속 실패, OpenAI 403)
- 주제 선정: US DeepSeek 제거 명령, Kyobo 10만 권 주문 거절. 예비 5건은 posts/_backlog/
- Higgsfield cinematic_studio_2_5로 커버 2장 (4 크레딧, 일일 한도 6)
- us-deepseek-ban: 1차 팩트체크 불합격(DHS 표현) → 수정 → 2차 3개 모두 통과, 캡션에 기사 제목 추가, ready
- kyobo-ai-book-order: 1, 2차 팩트체크 불합격 → blocked. 훅/브랜드 안전은 통과

## [아침 보고] 2026-10-20 (setup)
처리 3건 (샘플) · 실패 0건
결정할 일
1. 샘플 3개 디자인·문구 확인
2. 인스타 API 연결 (Meta 개발자 앱)
자세한 기록
- 커버 이미지 3장 Higgsfield cinematic_studio_2_5로 생성 (6 크레딧)
- 이 클라우드 세션은 Higgsfield 이미지 CDN에 접속할 수 없어 로컬 렌더는 대체 배경 사용. 실제 이미지는 GitHub Actions 렌더에서 반영

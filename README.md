# 🚀 2026 인기 AI 에이전트 스킬 Top 50 가이드

> 📅 **기준 시점:** 2026년 11월 하순 ~ 12월 1일 ([Linkly AI](https://linkly.ai/blog/state-of-ai-agent-skills-2026-11), [skills.sh](https://www.skills.sh/), [Velox Themes](https://veloxthemes.com/blog/impeccable-vs-taste-skill), [r/hermesagent 집계](https://www.reddit.com/r/hermesagent/comments/1y1z0zb/top_10_hermes_skill_repos_november_2026_stars/))  
> 🔍 **선정 원칙:** GitHub 스타 수와 `skills.sh` 설치 지표를 교차 검증했으며, 설치 수만 부풀려진 저신뢰 클론 저장소(스타 0~35개 수준의 모방 `superpowers` 저장소 등)는 제외했습니다.

---

## 🧭 한눈에 보는 목차

- [⚡ 공통 설치 및 트리거 원리](#-공통-설치-및-트리거-원리)
- [🎨 1. 프론트엔드 · UI/UX 디자인 Top 10](#-1-프론트엔드--uiux-디자인-top-10)
- [⚙️ 2. 소프트웨어 엔지니어링 · 코딩 워크플로 & DB Top 10](#️-2-소프트웨어-엔지니어링--코딩-워크플로--db-top-10)
- [📚 3. 문서 · 오피스 · 리서치 & 생산성 Top 10](#-3-문서--오피스--리서치--생산성-top-10)
- [🛡️ 4. 클라우드 · 인프라 · 테스트 · 보안 & 자동화 Top 10](#️-4-클라우드--인프라--테스트--보안--자동화-top-10)
- [🎬 5. 미디어 생성 · 영상 · 마케팅 & 그로스 Top 10](#-5-미디어-생성--영상--마케팅--그로스-top-10)
- [✅ 설치 전 실전 체크리스트](#-설치-전-실전-체크리스트)

---

## ⚡ 공통 설치 및 트리거 원리

대부분의 스킬은 오픈 표준인 `SKILL.md` 폴더 형식을 따르며, [`npx skills add`](https://github.com/vercel-labs/skills) CLI 하나로 **Claude Code, Cursor, Codex, GitHub Copilot(VS Code), Windsurf, Gemini CLI, Cline, OpenCode** 등 20~75개 이상의 에이전트·IDE에 공통 설치할 수 있습니다.

| 트리거 아이콘 | 방식 | 작동 원리 |
| :--- | :--- | :--- |
| ⚡ **자동 트리거** | Auto-Match | 프롬프트가 `SKILL.md`의 `description` 조건과 맞으면 에이전트가 알아서 스킬을 로드합니다. |
| ⌨️ **명령어 호출** | Slash / Dollar | `/skill-name`(Claude Code·Cursor·Hermes) 또는 `$skill-name`(Codex)으로 직접 호출합니다. |
| 🔌 **훅 · MCP 연동** | Hook / CLI / MCP | `SessionStart`·`PreToolUse` 훅이나 동봉된 MCP 서버·CLI를 통해 실제 리소스를 제어합니다. |
| 🤖 **역할 활성화** | Persona Mode | 특정 직무 페르소나를 지정해 해당 워크플로와 산출물 기준을 세션에 적용합니다. |

---

## 🎨 1. 프론트엔드 · UI/UX 디자인 Top 10

> 💡 **핵심 트렌드:** 천편일률적인 'AI 슬롭(AI slop)' UI를 피하고, React/Next.js 성능 규칙과 디자인 검수(`/critique`, `/polish`, `/audit`)를 결합하는 워크플로가 대세입니다.

| 순위 | 스킬명 & 저장소 | 설치 방법 | 트리거 방식 | 지원 에이전트 / IDE |
| :-: | :--- | :--- | :--- | :--- |
| 🥇 **1** | **[vercel-react-best-practices](https://github.com/vercel-labs/agent-skills)**<br>&lt;sub&gt;`vercel-labs/agent-skills` · 953.0K 설치&lt;/sub&gt; | `npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices` | ⚡ **자동 트리거**<br>React/Next.js 70개 성능 규칙 적용 | Claude Code, Cursor, Codex, Copilot, Windsurf, Gemini CLI 등 |
| 🥈 **2** | **[frontend-design](https://www.skills.sh/anthropics/skills/frontend-design)**<br>&lt;sub&gt;`anthropics/skills` · 824.8K · 202.8K★&lt;/sub&gt; | `npx skills add anthropics/skills --skill frontend-design` | ⚡ **자동 트리거**<br>코딩 전 미학·타이포그래피 시스템 수립 | Claude Code, Claude.ai, Cursor, Codex, Copilot, Gemini CLI 등 |
| 🥉 **3** | **[taste-skill](https://github.com/leonxlnx/taste-skill)**<br>&lt;sub&gt;`leonxlnx/taste-skill` · 458.9K · 123K★&lt;/sub&gt; | `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"` | ⚡ **자동 트리거** + 🔌 **내장 스크립트**<br>아트 디렉션 및 브라우저 자동 검증 | Claude Code, Codex 등 *(Node 22+ · Chrome 필요)* |
| **4** | **[impeccable](https://github.com/pbakaus/impeccable)**<br>&lt;sub&gt;`pbakaus/impeccable` · 373.8K · 119K★&lt;/sub&gt; | `npx impeccable install` 또는 `npx skills add pbakaus/impeccable` | ⌨️ **슬래시 명령어(24종)** + 🔌 **디자인 훅**<br>`/impeccable init`, `critique`, `polish`, `audit` | Claude Code, Cursor, Codex CLI, Copilot, Devin, Replit, Gemini CLI 등 20+ |
| **5** | **[ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)**<br>&lt;sub&gt;`nextlevelbuilder/ui-ux-pro-max-skill`&lt;/sub&gt; | `npm install -g ui-ux-pro-max-cli` 또는 `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` | ⚡ **자동 트리거**<br>80종 스타일·194종 팔레트 BM25 로컬 검색 | Claude Code 및 `.agents/plugins` 호환 에이전트 |
| **6** | **[emil-design-eng & animate](https://github.com/emilkowalski/skills)**<br>&lt;sub&gt;`emilkowalski/skills`&lt;/sub&gt; | `npx skills@latest add emilkowalski/skills` | ⚡ **자동 트리거** + ⌨️ **슬래시 명령어**<br>`/emil:animate`, `/emil:review-animations` | Claude Code, Cursor, Codex 등 Agent Skills 호환 에이전트 |
| **7** | **[web-design-guidelines](https://www.skills.sh/vercel-labs/agent-skills/web-design-guidelines)**<br>&lt;sub&gt;`vercel-labs/agent-skills`&lt;/sub&gt; | `npx skills add vercel-labs/agent-skills --skill web-design-guidelines` | ⚡ **자동 / 파일 지정 감사**<br>여백·접근성 위반을 `file:line` 단위로 출력 | Claude Code, Cursor, Codex, Copilot, Windsurf, Gemini CLI 등 |
| **8** | **[vercel-composition-patterns](https://www.skills.sh/topic/design)**<br>&lt;sub&gt;`vercel-labs/agent-skills`&lt;/sub&gt; | `npx skills add vercel-labs/agent-skills --skill vercel-composition-patterns` | ⚡ **자동 트리거**<br>확장 가능한 React 컴포넌트 합성 패턴 적용 | Claude Code, Cursor, Codex, Copilot, Windsurf, Gemini CLI 등 |
| **9** | **[ui-design](https://www.skills.sh/trending)**<br>&lt;sub&gt;`uxpilot-ai/frontend-design-skill` · 주간 44.6K&lt;/sub&gt; | `npx skills add uxpilot-ai/frontend-design-skill --skill ui-design` | ⚡ **자동 트리거**<br>화면 계층 구조 및 인터랙션 UI 설계 | Claude Code, Cursor, Codex, Copilot, Gemini CLI 등 20+ |
| **10** | **[design-mobile-apps](https://www.skills.sh/trending)**<br>&lt;sub&gt;`designed-by-ai/skills` · 주간 22.2K&lt;/sub&gt; | `npx skills add designed-by-ai/skills --skill design-mobile-apps` | ⚡ **자동 트리거**<br>iOS·Android 제스처 및 안전 영역 설계 | Claude Code, Cursor, Codex, Copilot, Gemini CLI 등 20+ |

---

## ⚙️ 2. 소프트웨어 엔지니어링 · 코딩 워크플로 & DB Top 10

> 💡 **핵심 트렌드:** 단순 코드 생성이 아니라 **TDD 강제(`superpowers`), 과잉 구현 억제(`ponytail`), 코드베이스 지식 그래프(`graphify`), 토큰 절감(`caveman`)**이 10만~30만 스타를 돌파했습니다.

| 순위 | 스킬명 & 저장소 | 설치 방법 | 트리거 방식 | 지원 에이전트 / IDE |
| :-: | :--- | :--- | :--- | :--- |
| 🥇 **1** | **[superpowers](https://github.com/obra/superpowers)**<br>&lt;sub&gt;`obra/superpowers` · 326K★ · 442K 설치&lt;/sub&gt; | `npx skills add obra/superpowers` | ⚡ **자동 워크플로 강제**<br>TDD·4단계 디버깅·완료 전 검증 체이닝 | Claude Code, Cursor, Codex, Copilot, Gemini CLI 등 |
| 🥈 **2** | **[find-skills](https://github.com/vercel-labs/skills)**<br>&lt;sub&gt;`vercel-labs/skills` · 4.6M 설치&lt;/sub&gt; | `npx skills add vercel-labs/skills --skill find-skills` | ⚡ **자동 트리거** + 🔌 **CLI**<br>"~하는 스킬 찾아줘" 요청 시 자동 탐색·설치 | Claude Code, Cursor, Codex, OpenCode, Gemini CLI 등 75+ |
| 🥉 **3** | **[ponytail](https://github.com/dietrichgebert/ponytail)**<br>&lt;sub&gt;`DietrichGebert/ponytail` · 195.3K★&lt;/sub&gt; | GitHub 또는 npm(`@dietrichgebert/ponytail`) 설치 | 🔌 **세션 상시 활성** + ⌨️ **명령어**<br>`/ponytail-review`, `/ponytail-audit`, `$ponytail:...` | Claude Code, Codex, Devin CLI, OpenCode, Gemini, Hermes Agent 등 |
| **4** | **[graphify](https://github.com/Graphify-Labs/graphify)**<br>&lt;sub&gt;`Graphify-Labs/graphify` · 150.9K★&lt;/sub&gt; | `uv tool install graphifyy && graphify install` *(Cursor: `graphify cursor install`)* | ⌨️ **슬래시 명령어**<br>`/graphify .` (Codex: `$graphify`) AST 지식 그래프 질의 | Claude Code, Cursor, Codex, Gemini CLI, GitHub Copilot 등 20+ |
| **5** | **[gstack](https://github.com/garrytan/gstack)**<br>&lt;sub&gt;`garrytan/gstack` · 142.2K★&lt;/sub&gt; | GitHub 저장소 안내에 따라 플러그인 설치 | ⌨️ **역할별 명령어(23종)**<br>`/plan-ceo-review`, `/design-review`, QA·릴리즈 가드 | Claude Code 및 주요 코딩 에이전트 |
| **6** | **[caveman](https://github.com/juliusbrussee/caveman)**<br>&lt;sub&gt;`JuliusBrussee/caveman` · 124.0K★&lt;/sub&gt; | `npx skills add JuliusBrussee/caveman -g` | 🔌 **자동 시작** + ⌨️ **토글 명령어**<br>`/caveman`, `/ultracave` (종료: `stop caveman`) | Claude Code, Cursor, Codex, Gemini CLI, Claude 앱 등 |
| **7** | **[Understand-Anything](https://github.com/Egonex-AI/Understand-Anything)**<br>&lt;sub&gt;`Egonex-AI/Understand-Anything` · 93.4K★&lt;/sub&gt; | `/plugin marketplace add Egonex-AI/Understand-Anything && /plugin install understand-anything` | ⌨️ **슬래시 명령어** + 🔌 **Git 훅**<br>`/understand-dashboard`, `/understand-onboard` | Claude Code, Devin, Codex, Cursor, Copilot, Gemini CLI 등 |
| **8** | **[grill-with-docs & to-spec](https://github.com/mattpocock/skills)**<br>&lt;sub&gt;`mattpocock/skills` · 1.4M / 876.3K 설치&lt;/sub&gt; | `claude plugin install mattpocock-skills@claude-plugins-official` 또는 `npx skills add mattpocock/skills` | ⌨️ **명령어** + ⚡ **자동 트리거**<br>`grill-with-docs`, `to-spec`, `implement`, `pr` | Claude Code, Codex, GitHub Copilot(VS Code·CLI), Gemini CLI |
| **9** | **[supabase-postgres-best-practices](https://www.skills.sh/supabase/agent-skills/supabase-postgres-best-practices)**<br>&lt;sub&gt;`supabase/agent-skills` · 503.4K 설치&lt;/sub&gt; | `npx skills add supabase/agent-skills --skill supabase-postgres-best-practices` | ⚡ **자동 트리거**<br>SQL 튜닝·인덱싱·RLS 보안 규칙 적용 | Claude Code, GitHub Copilot, Cursor, Cline 등 18+ |
| **10** | **[mcp-builder & skill-creator](https://www.skills.sh/anthropics/skills/mcp-builder)**<br>&lt;sub&gt;`anthropics/skills` · 202.8K★&lt;/sub&gt; | `npx skills add anthropics/skills --skill mcp-builder` *(및 `--skill skill-creator`)* | ⚡ **자동 트리거**<br>MCP 서버 제작 및 `SKILL.md` 패키지 표준 생성 | Claude Code, Claude.ai, Cursor, Codex, Copilot, Gemini CLI 등 |

---

## 📚 3. 문서 · 오피스 · 리서치 & 생산성 Top 10

> 💡 **핵심 트렌드:** 직무별 페르소나를 묶은 에이전시 팩(`agency-agents`), 소셜·웹 교차 리서치(`last30days-skill`), 오피스·과학 논문 정밀 처리 스킬이 비개발 업무까지 빠르게 확장되고 있습니다.

| 순위 | 스킬명 & 저장소 | 설치 방법 | 트리거 방식 | 지원 에이전트 / IDE |
| :-: | :--- | :--- | :--- | :--- |
| 🥇 **1** | **[agency-agents](https://github.com/msitarzewski/agency-agents)**<br>&lt;sub&gt;`msitarzewski/agency-agents` · 169.6K★&lt;/sub&gt; | `brew install --cask msitarzewski/agency-agents/agency-agents` 또는 `./scripts/install.sh` | 🤖 **자연어 역할 활성화**<br>"activate Frontend Developer mode" 등으로 직무 전환 | Claude Code, Cursor, Codex, Gemini CLI, OpenCode, Qwen, Osaurus |
| 🥈 **2** | **[last30days-skill](https://github.com/mvanhorn/last30days-skill)**<br>&lt;sub&gt;`mvanhorn/last30days-skill` · 71.2K★&lt;/sub&gt; | `/plugin marketplace add mvanhorn/last30days-skill && /plugin install last30days` | ⌨️ **슬래시 명령어** + ⚡ **자동**<br>`/last30days <주제>`로 Reddit·X·YouTube·HN 교차 조사 | Claude Code 및 Agent Skills 호환 에이전트 |
| 🥉 **3** | **[i-have-adhd](https://github.com/ayghri/i-have-adhd)**<br>&lt;sub&gt;`ayghri/i-have-adhd` · 61.8K★&lt;/sub&gt; | GitHub 저장소 `AGENTS.md` 안내에 따라 설치 | 🔌 **세션 상시 적용**<br>결론을 최상단에 배치하는 간결한 출력 구조 강제 | Claude Code 등 CLI 코딩 에이전트 |
| **4** | **[Scientific Agent Skills](https://github.com/k-dense-ai/scientific-agent-skills)**<br>&lt;sub&gt;`K-Dense-AI/scientific-agent-skills` · 57.9K★&lt;/sub&gt; | `npx skills add K-Dense-AI/scientific-agent-skills` | ⚡ **자동 트리거**<br>문헌 검토·논문 작성·PK/PD 모델링 177개 워크플로 | Claude Code, Codex, Gemini CLI, Cursor 등 |
| **5** | **[lark-doc & lark-drive](https://github.com/larksuite/cli)**<br>&lt;sub&gt;`larksuite/cli` · 961.5K 설치&lt;/sub&gt; | `npx skills add larksuite/cli` | 🔌 **CLI · 스킬 호출**<br>Lark/Feishu 문서·드라이브·회의록 200+ 명령 실행 | AI 에이전트 및 터미널 CLI 환경 |
| **6** | **[paper-context-resolver](https://www.skills.sh/)**<br>&lt;sub&gt;`lllllllama/rigorpilot-skills` · 510.8K 설치&lt;/sub&gt; | `npx skills add lllllllama/rigorpilot-skills --skill paper-context-resolver` | ⚡ **자동 트리거**<br>학술 논문 인용 맥락 및 핵심 논지 추적·해석 | Claude Code, Cursor, Codex, Copilot, Gemini CLI 등 |
| **7** | **[pdf](https://www.skills.sh/anthropics/skills/pdf)**<br>&lt;sub&gt;`anthropics/skills` · 241.3K · 202.8K★&lt;/sub&gt; | `npx skills add anthropics/skills --skill pdf` | ⚡ **자동 트리거**<br>표 추출·병합·분할·OCR·양식(Form) 작성 일괄 처리 | Claude Code, Claude.ai, Cursor, Codex, Copilot, Gemini CLI 등 |
| **8** | **[docx · xlsx · pptx](https://www.skills.sh/anthropics/skills/docx)**<br>&lt;sub&gt;`anthropics/skills` · 202.8K★&lt;/sub&gt; | `npx skills add anthropics/skills --skill docx` *(및 `xlsx`, `pptx`)* | ⚡ **자동 트리거**<br>Word XML 편집, Excel 수식 검증, PPT 시각 QA | Claude Code, Claude.ai, Cursor, Codex, Copilot, Gemini CLI 등 |
| **9** | **[Google Workspace CLI Skills](https://github.com/googleworkspace/cli)**<br>&lt;sub&gt;`googleworkspace/cli` · 40+ 번들&lt;/sub&gt; | `googleworkspace/cli` 설치 후 `gws auth login` 연동 | 🔌 **CLI · 스킬 호출**<br>Gmail·Drive·Calendar·Sheets JSON API 직접 제어 | Gemini CLI 및 주요 AI 코딩 에이전트 |
| **10** | **[tech-due-diligence](https://www.skills.sh/bg-szy/top-skills/tech-due-diligence)**<br>&lt;sub&gt;`bg-szy/top-skills` · Snyk 통과&lt;/sub&gt; | `npx skills add https://github.com/bg-szy/top-skills --skill tech-due-diligence` | ⚡ **자동 트리거**<br>코드베이스·GitHub URL 대상 10단계 기술 실사 수행 | Claude Code, Cursor, Codex, Copilot, Gemini CLI 등 |

---

## 🛡️ 4. 클라우드 · 인프라 · 테스트 · 보안 & 자동화 Top 10

> 💡 **핵심 트렌드:** `SKILL.md` 지침과 **전용 CLI·MCP 서버**를 결합해 브라우저 조작, 클라우드 리소스 배포, 에러 수정, 자율 모의해킹까지 실환경에서 실행하는 것이 특징입니다.

| 순위 | 스킬명 & 저장소 | 설치 방법 | 트리거 방식 | 지원 에이전트 / IDE |
| :-: | :--- | :--- | :--- | :--- |
| 🥇 **1** | **[agent-browser](https://github.com/vercel-labs/agent-browser)**<br>&lt;sub&gt;`vercel-labs/agent-browser` · 1.8M 설치&lt;/sub&gt; | `npm install -g agent-browser && agent-browser install` | 🔌 **CLI · MCP 호출**<br>`open`, `snapshot -i`, `click @e1` 접근성 트리 제어 | Claude Code, Cursor, Codex, MCP 클라이언트(`agent-browser mcp`) |
| 🥈 **2** | **[microsoft-foundry](https://github.com/microsoft/azure-skills)**<br>&lt;sub&gt;`microsoft/azure-skills` · 809.0K 설치&lt;/sub&gt; | VS Code Azure MCP Extension 또는 Cursor·Claude Code 플러그인 설치 | ⌨️ **명령어(`/skill:azure`)** + ⚡ **자동**<br>Foundry MCP로 AI 모델 탐색 및 배포 실행 | GitHub Copilot(VS Code·IntelliJ·CLI), Claude Code, Cursor 등 |
| 🥉 **3** | **[azure-enterprise-infra-planner](https://github.com/microsoft/azure-skills)**<br>&lt;sub&gt;`microsoft/azure-skills` · 669.9K 설치&lt;/sub&gt; | `microsoft/azure-skills` 공식 플러그인 일괄 설치 | ⚡ **자동 트리거** + 🔌 **Azure MCP**<br>아키텍처 설계, 비용 추정, 신뢰성·로그 진단 | GitHub Copilot(VS Code·IntelliJ·CLI), Claude Code, Cursor 등 |
| **4** | **[setup-pre-commit & git-guardrails](https://github.com/mattpocock/skills)**<br>&lt;sub&gt;`mattpocock/skills` · 590.3K 설치&lt;/sub&gt; | `npx skills add mattpocock/skills --skill setup-pre-commit` | ⚡ **자동 트리거** + 🔌 **Git 훅**<br>커밋 전 자동 검증 및 위험한 Git 강제 조작 차단 | Claude Code, Codex, GitHub Copilot(VS Code·CLI), Gemini CLI |
| **5** | **[cloudflare](https://github.com/cloudflare/skills)**<br>&lt;sub&gt;`cloudflare/skills` · 공식 저장소&lt;/sub&gt; | `npx skills add https://github.com/cloudflare/skills` | ⚡ **자동 트리거**<br>Workers, Wrangler, Agents SDK 엣지 배포 안내 | Claude Code, Cursor, VS Code, OpenCode, Codex |
| **6** | **[n8n Official Skills](https://github.com/n8n-io/skills)**<br>&lt;sub&gt;`n8n-io/skills` · 14개 번들&lt;/sub&gt; | `/plugin marketplace add n8n-io/skills && /plugin install n8n-skills@n8n-io` | 🔌 **`SessionStart`·`PreToolUse` 훅**<br>동봉된 `n8n-mcp`로 워크플로 구축·디버깅 | Claude Code, Codex, OpenCode, Google Antigravity 등 |
| **7** | **[sentry-debug-issue & instrument](https://github.com/getsentry/sentry-for-ai)**<br>&lt;sub&gt;`getsentry/sentry-for-ai` · 공식 저장소&lt;/sub&gt; | 에이전트별 플러그인 설치 (`skills.sentry.dev` 연동) | ⚡ **자동 트리거** + 🔌 **Sentry MCP**<br>SDK 자동 설정, 에러 조회, Seer 근본 원인 수정 | Claude Code, GitHub Copilot, Cursor, Codex, Antigravity, Grok |
| **8** | **[webapp-testing](https://github.com/anthropics/skills)**<br>&lt;sub&gt;`anthropics/skills` · 202.8K★&lt;/sub&gt; | `npx skills add anthropics/skills --skill webapp-testing` | ⚡ **자동 트리거**<br>로컬 웹 앱 E2E·UI 동작 검증 시 Playwright 실행 | Claude Code, Cursor, Codex, Copilot, Gemini CLI 등 |
| **9** | **[Shannon (AI Pentester)](https://github.com/KeygraphHQ/shannon/)**<br>&lt;sub&gt;`KeygraphHQ/shannon` · XBOW 96.15%&lt;/sub&gt; | 로컬 CLI 설치 또는 GitHub Actions(`KeygraphHQ/shannon-action@v1`) | 🔌 **CLI 실행 / CI·PR 트리거**<br>스테이징 환경 대상 실제 익스플로잇 PoC 검증 | 독립 CLI 에이전트, GitHub Actions, 주요 LLM API 연동 |
| **10** | **[qdrant-advisor](https://github.com/qdrant/skills)**<br>&lt;sub&gt;`qdrant/skills` · 공식 저장소&lt;/sub&gt; | `npx skills add qdrant/skills/meta/qdrant-advisor` | ⚡ **자동 트리거**<br>`skills.qdrant.tech` 실시간 탐색으로 RAG 품질 진단 | Claude Code, Cursor, Codex 등 *(`claude.ai`는 URL 프롬프트)* |

---

## 🎬 5. 미디어 생성 · 영상 · 마케팅 & 그로스 Top 10

> 💡 **핵심 트렌드:** React/HTML 코드로 영상을 직접 렌더링하는 `remotion`·`hyperframes` 계열과, SEO·AI 검색 최적화(GEO·AEO)·CRO를 한 번에 묶어주는 마케팅 스킬 번들이 강세입니다.

| 순위 | 스킬명 & 저장소 | 설치 방법 | 트리거 방식 | 지원 에이전트 / IDE |
| :-: | :--- | :--- | :--- | :--- |
| 🥇 **1** | **[remotion-best-practices](https://www.skills.sh/remotion-dev/skills/remotion-best-practices)**<br>&lt;sub&gt;`remotion-dev/skills` · 977.9K 설치&lt;/sub&gt; | `npx skills add https://github.com/remotion-dev/skills --skill remotion-best-practices` | ⚡ **자동 트리거**<br>React 기반 영상·애니메이션·3D·차트 30+ 규칙 로드 | Claude Code, Cursor, Codex, Copilot, Gemini CLI 등 |
| 🥈 **2** | **[ai-music & image-to-video](https://www.skills.sh/trending)**<br>&lt;sub&gt;`gencraft-labs/skills` · 817.3K 설치&lt;/sub&gt; | `npx skills add gencraft-labs/skills --skill ai-music` *(및 `image-to-video`)* | ⚡ **자동 트리거**<br>배경음악·사운드트랙 및 이미지 기반 영상 생성 | Claude Code, Cursor, Codex, Copilot, Gemini CLI 등 |
| 🥉 **3** | **[hyperframes & motion-graphics](https://github.com/heygen-com/hyperframes)**<br>&lt;sub&gt;`heygen-com/hyperframes` · 514.8K 설치&lt;/sub&gt; | `npx skills add heygen-com/hyperframes` *(CLI: `npx hyperframes init`)* | ⌨️ **명령어(`/hyperframes`)** + ⚡ **자동**<br>HTML 작성 → 프리뷰 → MP4 영상 렌더링 | Claude Code, Codex, Cursor, Gemini CLI, IBM Bob, Studio |
| **4** | **[copywriting](https://www.skills.sh/coreyhaines31/marketingskills/copywriting)**<br>&lt;sub&gt;`coreyhaines31/marketingskills` · 63.6K+★&lt;/sub&gt; | `npx skills add coreyhaines31/marketingskills --skill copywriting` | ⚡ **자동 트리거**<br>랜딩·가격표 전환 카피 및 CTA 프레임워크 적용 | Claude Code, Codex, Cursor, Windsurf 등 |
| **5** | **[seo-audit & cro / ab-testing](https://github.com/coreyhaines31/marketingskills)**<br>&lt;sub&gt;`coreyhaines31/marketingskills` · 43개 번들&lt;/sub&gt; | `npx skills add coreyhaines31/marketingskills` | ⚡ **자동 트리거**<br>기술적 SEO 감사, CRO, A/B 테스트 설계 자동 로드 | Claude Code, Codex, Cursor, Windsurf 등 |
| **6** | **[suede-creator-skills](https://github.com/JasonColapietro/suede-creator-skills)**<br>&lt;sub&gt;`JasonColapietro/suede-creator-skills` · 79개 번들&lt;/sub&gt; | `/plugin marketplace add JasonColapietro/suede-creator-skills` | ⌨️ **명령어(`/suede-seo-audit` 등)** + ⚡ **자동**<br>SEO·GEO·AEO·캠페인 기획 및 앱 출시 팩 | Claude Code, Codex, Hermes Agent 등 |
| **7** | **[reddit-automation](https://www.skills.sh/trending)**<br>&lt;sub&gt;`flowkit-labs/skills` · 주간 15.0K&lt;/sub&gt; | `npx skills add flowkit-labs/skills --skill reddit-automation` | ⚡ **자동 트리거**<br>레딧 커뮤니티 모니터링 및 오가닉 배포 자동화 | Claude Code, Cursor, Codex, Copilot, Gemini CLI 등 |
| **8** | **[canvas-design & algorithmic-art](https://github.com/anthropics/skills)**<br>&lt;sub&gt;`anthropics/skills` · 202.8K★&lt;/sub&gt; | `npx skills add anthropics/skills --skill canvas-design` *(및 `algorithmic-art`)* | ⚡ **자동 트리거**<br>PNG·PDF 시각 아트워크 및 p5.js 제너레이티브 아트 | Claude Code, Claude.ai, Cursor, Codex, Copilot, Gemini CLI 등 |
| **9** | **[higgsfield-youtube-thumbnail](https://www.skills.sh/trending)**<br>&lt;sub&gt;`higgsfield-ai/skills` · 주간 1.9K&lt;/sub&gt; | `npx skills add higgsfield-ai/skills --skill higgsfield-youtube-thumbnail` | ⚡ **자동 트리거**<br>유튜브 CTR 최적화 썸네일 구도 및 타이포그래피 연출 | Claude Code, Cursor, Codex, Copilot, Gemini CLI 등 |
| **10** | **[brand-guidelines & slack-gif-creator](https://github.com/anthropics/skills)**<br>&lt;sub&gt;`anthropics/skills` · 202.8K★&lt;/sub&gt; | `npx skills add anthropics/skills --skill brand-guidelines` *(및 `slack-gif-creator`)* | ⚡ **자동 트리거**<br>브랜드 컬러·폰트 일관성 적용 및 슬랙용 GIF 제작 | Claude Code, Claude.ai, Cursor, Codex, Copilot, Gemini CLI 등 |

---

## ✅ 설치 전 실전 체크리스트

1. **🔍 원본 저장소 확인:** 유명 저장소 이름(예: `superpowers`)을 모방해 설치 수만 높인 클론 저장소가 많습니다. 설치 전 GitHub 스타 수와 원작자 계정을 반드시 확인하세요.
2. **🛡️ 셸 명령어·스크립트 검수:** 스킬은 에이전트의 권한으로 실행됩니다. `SKILL.md` 내 `!command` 지시어나 `scripts/` 폴더 내용을 5분 정도 훑어보고, `skills.sh`의 Socket·Snyk 감사 통과 여부를 확인하세요.
3. **🎯 목적별 3~5개 최소 조합:** 스킬을 너무 많이 설치하면 컨텍스트가 분산됩니다. 주력 도메인 스킬 3~5개에 `caveman`·`ponytail` 같은 효율화 스킬을 조합해 쓰는 것이 가장 효과적입니다.

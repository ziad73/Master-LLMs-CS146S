# CS146S: The Modern Software Developer — Best Resources by Topic

This covers the **Fall 2026 edition only** (Sep 22 – Dec 3, 2026, instructor Mihail Eric), which rewrote ~85% of the inaugural Fall 2025 syllabus. It's public at [themodernsoftware.dev](https://themodernsoftware.dev) — syllabus, slides, readings, and the assignment repo are free. Lecture video is Stanford-only. This file collects the best outside resources for each Fall 2026 topic, so you can self-study the full course.

Fall 2026 topics: building a coding agent from scratch, advanced prompting/spec-driven development, MCP & tool calling, Agent Skills, repo readiness/hooks/subagents, agentic code review, AI codebase security, parallelizing background agents, and the "software factory."

---

## 0. Official course materials
- **Course site (syllabus, slides, readings)** — https://themodernsoftware.dev
- **Assignments repo** — https://github.com/mihail911/modern-software-dev-assignments (Python 3.12 + Poetry, ~4k stars)
- **Instructor's own blog** — https://www.mihaileric.com

---

## 1. Week 1 — LLM fundamentals & building a coding agent from scratch
- **"The Emperor Has No Clothes: How to Code Claude Code in 200 Lines of Code"** (Mihail Eric, the course instructor himself) — https://www.mihaileric.com/The-Emperor-Has-No-Clothes/
- **Build Your Own Claude Code in Python (CodeCrafters challenge)** — https://github.com/BuildWithAbid/codecrafters-claude-code-python
- **Build a Coding Agent in Python: Step-by-Step Tutorial** — https://sidbharath.com/blog/build-a-coding-agent-python-tutorial/
- **Anthropic: Building Effective Agents** — https://www.anthropic.com/engineering/building-effective-agents

**Courses & Videos**
- **Andrej Karpathy — "Let's build GPT from scratch"** (YouTube) — ground-up neural net video; best watch before the 200-line agent exercise so the internals aren't a black box — https://www.youtube.com/watch?v=kCc8FmEb1nY
- **DeepLearning.AI — "AI Agents in LangGraph"** (short course, free to audit) — covers the agent loop and tool-calling mechanics before you get opinionated about frameworks — https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/
- **DeepLearning.AI — "Building Your Own Database Agent"** — concrete tool-calling patterns in Python — https://www.deeplearning.ai/short-courses/building-your-own-database-agent/

## 2. Week 2 — Prompting, spec-driven development & MCP
**Prompting / spec-driven development**
- **Spec-Driven Development with AI Coding Agents (the four-phase workflow)** — https://www.shiplight.ai/blog/spec-driven-development-ai-coding-agents
- **Spec-Driven Development (SDD): The Definitive 2026 Guide** — https://www.thebcms.com/blog/spec-driven-development/
- **Awesome Spec-Driven Development (curated tool/framework list)** — https://github.com/engineering4ai/awesome-spec-driven-development
- **JetBrains: How to Use a Spec-Driven Approach for Coding with AI** — https://blog.jetbrains.com/junie/2025/10/how-to-use-a-spec-driven-approach-for-coding-with-ai/

**Courses & Videos (prompting)**
- **Anthropic prompt engineering course** (official, free) — the most directly applicable short course; covers system prompts, few-shot, chain-of-thought — https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview
- **DeepLearning.AI — "ChatGPT Prompt Engineering for Developers"** (free, co-developed with OpenAI) — still the clearest intro to system/user prompt design — https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/

**MCP (Model Context Protocol)**
- **Anthropic: Introducing the Model Context Protocol** (original announcement) — https://www.anthropic.com/news/model-context-protocol
- **MCP for Beginners (open-source curriculum, .NET/Java/TS/JS/Python)** — https://github.com/ugostack/mcp-for-beginners
- **Model Context Protocol (MCP): From First Principles to Production** — https://thebiglearn.org/articles/en/model-context-protocol-mcp-complete-guide-2026
- **MCP in 2026: The Complete Guide for Engineering Teams** — https://jacar.es/en/mcp-model-context-protocol-in-2026-the-complete-guide-for-engineering-teams/
- **Anthropic: Code execution with MCP — building more efficient agents** — https://www.anthropic.com/engineering/code-execution-with-mcp

**Courses & Videos (MCP)**
- **Fireship — "Model Context Protocol in 100 Seconds"** (YouTube) — fast conceptual overview, good first watch — https://www.youtube.com/watch?v=eur8dUO_mvI
- **Dave Ebbelaar — MCP server in Python series** (YouTube) — goes from zero to a working MCP server; several hours total but well-paced — search "Dave Ebbelaar MCP" on YouTube

## 3. Week 3 — Agent Skills
- **Anthropic: Equipping Agents for the Real World with Agent Skills** (original design rationale, by the Anthropic team) — https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- **Claude Platform Docs: Agent Skills overview** — https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
- **Awesome Claude Skills (curated resource list)** — https://github.com/travisvn/awesome-claude-skills

**Courses & Videos**
- **Anthropic — Claude Code tutorial videos** (official YouTube channel) — short walkthroughs of CLAUDE.md, hooks, subagents, and skills — https://www.youtube.com/@anthropic-ai
- **DeepLearning.AI — "Multi AI Agent Systems with crewAI"** — useful mental model for orchestration and agent roles, even if the framework differs — https://www.deeplearning.ai/short-courses/multi-ai-agent-systems-with-crewai/

## 4. Weeks 4–5 — Repo readiness, hooks & subagents
- **Context Engineering for Coding Agents (Thoughtworks)** — referenced via https://github.com/walkinglabs/awesome-harness-engineering/wiki
- **Writing a good CLAUDE.md** — https://github.com/walkinglabs/awesome-harness-engineering/wiki
- **context-forge (bootstraps CLAUDE.md/AGENTS.md, skills, rules into a repo)** — https://github.com/glowElephant/context-forge
- **HubSpot: Agents and LLMs — foundations for building with AI (spec-driven + AGENTS.md/CLAUDE.md patterns)** — https://developers.hubspot.com/docs/build-with-ai/foundations.md

## 5. Context engineering (runs through weeks 2–4)
- **Anthropic: Effective Context Engineering for AI Agents** (primary source) — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- **Manus: Context Engineering for AI Agents — Lessons from Building Manus** — https://manus.im/blog (search "Context Engineering for AI Agents")
- **Context Engineering for AI Agents: The Complete Developer Guide** — https://www.aibuilderclub.com/blog/context-engineering-guide
- **Awesome Harness Engineering (curated, covers context/memory/evals)** — https://github.com/walkinglabs/awesome-harness-engineering/wiki

> **Note on video gaps:** No dedicated course on context engineering exists yet — the Anthropic engineering posts above are the primary material. This is a genuinely new enough topic that the blog posts *are* the state of the art.

## 6. Week 6 — Agentic code review
- **Graphite: Privacy and Security Considerations When Using AI Coding Tools** (Graphite Agent case study) — https://graphite.com/guides/privacy-security-ai-coding-tools
- **Best GitHub Repositories to Secure AI-Generated Code** (Semgrep, Cloudflare Security Audit Skill, Claude Code Security Review, Codex Security) — https://medium.com/data-science-in-your-pocket/best-github-repositories-to-secure-ai-generated-code-3047c2e79b29
- **opencode-config (example reviewer/analyst subagent setup)** — https://github.com/gotar/opencode-config

## 7. Week 7 — AI codebase security
- **Semgrep: Agentic AppSec Platform** — https://semgrep.dev/solutions/agentic-code-security/
- **Semgrep Guardian (blocks malicious deps, hardcoded secrets at generation time)** — https://semgrep.dev/products/semgrep-guardian/
- **AI-Generated Code Security: SAST & Policy Guide** — https://appsecsanta.com/ai-security-tools/ai-code-security
- **AI Coding Tools Security Risks in 2026 (checklist: review process, red flags, SAST policy)** — https://www.aimagicx.com/blog/ai-coding-security-risks-agentic-development-2026
- **LBNL: AI-Assisted Coding and Agentic Security Review (includes a drop-in security-review/SKILL.md)** — https://cborg.lbl.gov/security_ai_agentic/
- **Claude Code Security model and threat analysis (Feb 2026)** — search "Claude Code Security" on anthropic.com

**Courses & Videos**
- **OWASP Top 10 for LLM Applications — recorded talks** (YouTube/OWASP channel) — the LLM01–LLM10 list is now the standard threat taxonomy; multiple recorded conference sessions walk through each category — https://www.youtube.com/@OWASPGLOBAL
- **Snyk — "Security for AI-Generated Code" webinar recordings** — practical walkthroughs of scanning and remediating AI-produced code — https://www.youtube.com/@snyksec

## 8. Week 8 — Background / async agents & parallelizing agents
- **Awesome Software Factories (curated: Open SWE, Factory Factory, Canopy, Rove, and 40+ other orchestration/parallel-agent tools)** — https://github.com/czuli/awesome-software-factories
- **Factory Factory (run Claude Code + Codex in parallel, isolated git worktrees)** — https://github.com/purplefish-ai/factory-factory
- **Awesome Coding AI (taxonomy: CLI / background / app-builder / GUI agents)** — https://github.com/ohong/awesome-coding-ai

**Courses & Videos**
- **DeepLearning.AI — "Practical Multi AI Agents and Advanced Use Cases with crewAI"** — sequel course covering parallelism, async patterns, and multi-agent coordination — https://www.deeplearning.ai/short-courses/practical-multi-ai-agents-and-advanced-use-cases-with-crewai/
- **Latent Space podcast — software factory episodes** (YouTube/podcast) — Swyx and Alessio interview practitioners building real parallel-agent pipelines; search "software factory" on their channel — https://www.youtube.com/@LatentSpacePod

## 9. Week 9–10 — The "software factory" & the future of software engineering
- **How to Build an AI Software Factory: Agents That Open, Review, and Merge PRs** (the five stages every software factory shares) — https://www.firecrawl.dev/blog/ai-software-factory
- **"We built a software factory in 10 days"** (Ona, real build log) — referenced via https://github.com/pranshuchittora/agent-qa-software-factories-20261031
- **Awesome Software Factories wiki (broader taxonomy incl. "dark factories")** — https://github.com/Ghosts/awesome-software-factories

**Courses & Videos**
- **Latent Space podcast — "The Future of Software Engineering"** (YouTube) — several episodes on dark factories, the end of the ticket, and what SWE roles look like when agents write most code; best watched *after* the readings — https://www.youtube.com/@LatentSpacePod
- **DeepLearning.AI short course catalog** — check for new software-factory and agentic-engineering releases; this space moves fast and new courses drop monthly — https://www.deeplearning.ai/short-courses/

## 10. Community self-study guides to the Fall 2026 course itself
- **A Companion to CS146S: The Modern Software Developer** (independent, detailed expansion of the Fall 2026 public syllabus) — https://readysetdigest.substack.com/p/a-companion-to-cs146s-the-modern
- **Stanford CS146S Fall 2026 Syllabus Guide (self-study path from the public materials)** — https://agentpedia.codes/blog/stanford-modern-software-developer-guide
- **Chinese-language illustrated companion book, one chapter per Fall 2026 week** — https://github.com/wondeful18/ModernSoftwareDevBook

---

### Suggested self-study order
1. Build the 200-line agent (Week 1 resources) so the rest stops feeling abstract.
2. Read Anthropic's context engineering + MCP posts back to back (they underpin Weeks 2–5).
3. Do the Agent Skills post, then write one real SKILL.md for one of your own projects (e.g. Jobbly).
4. Pair the security checklist with Semgrep/Guardian on an actual PR — don't just read about it.
5. Skim the software-factory posts last; they assume everything above and are the most "future of the field" rather than skill-building.

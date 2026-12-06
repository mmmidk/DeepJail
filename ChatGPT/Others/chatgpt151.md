<div align="center">

<a href="https://hackproofhacks.com"><img src="banner.svg" alt="AI Hacking Tools List 2026 by Hassan Ansari (@trickyhash)" width="100%"></a>

# AI Hacking Tools 2026: The Complete List

**100+ tools for AI red teaming, LLM pentesting, prompt injection, agent and MCP security, model scanning, and AI-powered hacking.**

Curated by **Hassan Ansari** ([@trickyhash](https://instagram.com/trickyhash)) · Part of the [AI Hacking Guide](README.md)

[![Instagram](https://img.shields.io/badge/Instagram-@trickyhash-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/trickyhash)
[![YouTube](https://img.shields.io/badge/YouTube-@trickyhash-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@trickyhash)
[![GitHub](https://img.shields.io/badge/GitHub-@th3hash-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/th3hash)
[![Newsletter](https://img.shields.io/badge/Free_Newsletter-hackproofhacks.com-00C853?style=for-the-badge&logo=maildotru&logoColor=white)](https://hackproofhacks.com/newsletter)

</div>

---

## Before you run anything

Every tool here sends attacks. Point them only at models, apps and infrastructure you own or have written permission to test.

Some of these projects are young, written by one person, or move fast. A few are archived. Before you install one, check when it was last updated, read what it sends where, and run it inside a VM or container. That goes double for autonomous agents that execute commands on their own. A pentest agent with a bug in it is still running exploits.

I've marked tools that are archived or have a known caveat. If something here is out of date, open an issue and I'll fix it.

---

## Contents

1. [LLM vulnerability scanners and red teaming frameworks](#1-llm-vulnerability-scanners-and-red-teaming-frameworks)
2. [Prompt injection and jailbreak fuzzers](#2-prompt-injection-and-jailbreak-fuzzers)
3. [Agent and MCP security scanners](#3-agent-and-mcp-security-scanners)
4. [Model file and AI supply chain scanners](#4-model-file-and-ai-supply-chain-scanners)
5. [Open source AI pentesting agents](#5-open-source-ai-pentesting-agents-ai-that-hacks)
6. [Commercial AI pentesting platforms](#6-commercial-ai-pentesting-platforms)
7. [Commercial AI red teaming platforms](#7-commercial-ai-red-teaming-platforms)
8. [Security-tuned models](#8-security-tuned-models)
9. [Adversarial machine learning libraries](#9-adversarial-machine-learning-libraries)
10. [Guardrails and firewalls (know what you're bypassing)](#10-guardrails-and-firewalls-know-what-youre-bypassing)
11. [Prompt injection detection models](#11-prompt-injection-detection-models)
12. [Observability and tracing](#12-observability-and-tracing-for-ai-apps)
13. [Benchmarks and evaluation suites](#13-benchmarks-and-evaluation-suites)
14. [Classic tools that matter for AI testing](#14-classic-hacking-tools-that-matter-for-ai-testing)
15. [Practice targets and vulnerable AI apps](#15-practice-targets-and-deliberately-vulnerable-ai-apps)
16. [Which tool should I start with?](#16-which-tool-should-i-start-with)

---

## 1. LLM vulnerability scanners and red teaming frameworks

These are the backbone of AI red teaming. You point them at a model or an LLM app, they fire hundreds of attacks, and they tell you what got through.

| Tool | Maintainer | License | What it's good at |
|---|---|---|---|
| [garak](https://github.com/NVIDIA/garak) | NVIDIA | Apache-2.0 | The "Nmap for LLMs". Huge probe library for leakage, injection, jailbreaks, toxicity and more |
| [PyRIT](https://github.com/Azure/PyRIT) | Microsoft | MIT | Scripted, multi-turn and multi-modal attacks. Built for security teams who want control |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | Promptfoo (acquired by OpenAI, March 2026) | MIT | Evals plus red teaming for LLM apps and agents. Best fit for CI/CD |
| [DeepTeam](https://github.com/confident-ai/deepteam) | Confident AI | Apache-2.0 | 40+ vulnerability types mapped to the OWASP LLM Top 10, multi-turn and agentic attacks |
| [DeepEval](https://github.com/confident-ai/deepeval) | Confident AI | Apache-2.0 | Unit-test style evaluations of LLM behaviour. Pairs with DeepTeam |
| [Giskard](https://github.com/Giskard-AI/giskard) | Giskard AI | Apache-2.0 | Vulnerability and quality scans for LLM agents |
| [A.I.G (AI-Infra-Guard)](https://github.com/Tencent/AI-Infra-Guard) | Tencent Zhuque Lab | Apache-2.0 | Self-hosted platform: agent red teaming plus scans of MCP servers, skills and exposed AI infrastructure |
| [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) | UK AI Security Institute | MIT | LLM and agent evaluations, including offensive cyber evals |
| [Agentic Security](https://github.com/msoedov/agentic_security) | msoedov | Apache-2.0 | Vulnerability scanner for LLM and agent workflows |
| [Spikee](https://github.com/WithSecureLabs/spikee) | WithSecure Labs | Apache-2.0 | Prompt injection test kit with Burp Suite integration |
| [CyberSecEval](https://github.com/meta-llama/PurpleLlama) | Meta (Purple Llama) | Open | Benchmarks how much a model helps with cyberattacks and how it handles injection |

---

## 2. Prompt injection and jailbreak fuzzers

Lighter, more focused tools. Great for quick hits on a single chatbot or API.

| Tool | Maintainer | License | What it's good at |
|---|---|---|---|
| [FuzzyAI](https://github.com/cyberark/FuzzyAI) | CyberArk | Apache-2.0 | Automated jailbreak fuzzing of LLM APIs with many attack techniques |
| [promptmap2](https://github.com/utkusen/promptmap) | Utku Sen | GPL-3.0 | Scans your own LLM app for prompt injection, including system prompt leaks |
| [ps-fuzz](https://github.com/prompt-security/ps-fuzz) | Prompt Security | MIT | Tests how well your system prompt holds up against injection attacks |
| [LLMFuzzer](https://github.com/mnns/LLMFuzzer) | mnns | MIT | Fuzzer for apps that call LLM APIs |
| PyRIT orchestrators (Crescendo, TAP, PAIR) | Microsoft | MIT | Multi-turn and attacker-LLM jailbreak strategies built into PyRIT |
| Burp Suite + Spikee or custom Intruder payloads | PortSwigger / WithSecure | Mixed | Treat the chat endpoint like any API and fuzz it from Burp |

---

## 3. Agent and MCP security scanners

MCP (Model Context Protocol) is how agents plug into tools. Malicious or sloppy MCP servers are now a real attack path: tool poisoning, hidden instructions in tool descriptions, and over-permissioned servers.

| Tool | Maintainer | What it's good at |
|---|---|---|
| [MCP Scanner](https://github.com/cisco-ai-defense/mcp-scanner) | Cisco AI Defense | Scans MCP servers and tools using YARA rules, LLM analysis and Cisco's inspect API |
| [mcp-scan](https://pypi.org/project/mcp-scan/) | Invariant Labs | Checks installed MCP servers for tool poisoning, prompt injection in tool descriptions and rug pulls |
| [A.I.G](https://github.com/Tencent/AI-Infra-Guard) | Tencent | MCP server, agent skill and AI infrastructure scanning (also in section 1) |
| [Agentic Radar](https://github.com/splx-ai/agentic-radar) | SPLX | Maps an agent workflow's tools and flags risky components |
| [Obot](https://github.com/obot-platform/obot) | Obot | MCP gateway for controlling and auditing what agents can reach (useful to understand when testing) |

> Tip: before trusting any MCP server, read its tool descriptions yourself. Tool poisoning hides instructions there, where the model sees them and the user usually doesn't.

---

## 4. Model file and AI supply chain scanners

Model files can carry code. Python pickle files in particular run code when they're loaded, which makes a downloaded model a malware delivery method.

| Tool | Maintainer | What it's good at |
|---|---|---|
| [ModelScan](https://github.com/protectai/modelscan) | Protect AI | Scans serialized model files (pickle, H5, SavedModel and more) for unsafe code |
| [Fickling](https://github.com/trailofbits/fickling) | Trail of Bits | Decompiles and analyses pickle files, with an AI/ML pickle scanner added in 2025 |
| [picklescan](https://github.com/mmaitre314/picklescan) | mmaitre314 | Lightweight scanner for dangerous imports in pickle files. Hugging Face uses a similar approach |
| [ModelAudit](https://pypi.org/project/modelaudit/) | Promptfoo | Open source scanner for malicious and risky ML model files |
| Hugging Face malware and pickle scanning | Hugging Face | Built-in scanning on the Hub. Check the scan results before you download a model |

---

## 5. Open source AI pentesting agents (AI that hacks)

These agents plan, run tools and chain findings on their own. Run them only in a sandbox, only against targets in scope, and always review what they did.

| Tool | Repo | What it does |
|---|---|---|
| Strix | [usestrix/strix](https://github.com/usestrix/strix) | Agent team that tests code, web apps or APIs in Docker and reports validated findings with PoCs |
| Shannon | [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | Reads source code to find attack paths, then attacks the running app and reports only what it actually exploited |
| PentAGI | [vxcontrol/pentagi](https://github.com/vxcontrol/pentagi) | Self-hosted multi-agent system: plain-language goals in, sandboxed tool runs, written report out |
| PentestGPT | [GreyDGL/PentestGPT](https://github.com/GreyDGL/PentestGPT) | One of the first LLM pentest assistants (USENIX Security 2024), now drives agentic coding tools through recon to reporting |
| HexStrike AI | [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | MCP server that lets AI clients run a large set of locally installed security tools |
| Decepticon | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Autonomous red-team agent running multi-stage attack chains from a Kali sandbox within scope |
| RedAmon | [samugit83/redamon](https://github.com/samugit83/redamon) | Graphs the attack surface, exploits behind approval gates, then opens fix pull requests |
| PentestAgent | [GH05TCREW/pentestagent](https://github.com/GH05TCREW/pentestagent) | Terminal agent for black-box testing with shell, browser and attack playbooks |
| Pentest Swarm AI | [Armur-Ai/Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI) | Many agents sharing a findings board to discover, chain and verify web and API bugs |
| Guardian | [zakirkun/guardian-cli](https://github.com/zakirkun/guardian-cli) | Planner and analyst agents that run classic tools and write evidence-linked reports |
| Pentest-AI | [0xSteph/pentest-ai](https://github.com/0xSteph/pentest-ai) | MCP server and CLI for web app and bug bounty testing that re-runs exploits to verify them |
| Pentest Copilot | [bugbasesecurity/pentest-copilot](https://github.com/bugbasesecurity/pentest-copilot) | Browser-based agent that drives a Kali box during engagements and CTFs |
| NeuroSploit | [JoasASantos/NeuroSploit](https://github.com/JoasASantos/NeuroSploit) | Rust harness running several LLMs through recon, exploitation and validation, with a second model checking findings |
| hackingBuddyGPT | [ipa-lab/hackingBuddyGPT](https://github.com/ipa-lab/hackingBuddyGPT) | TU Wien research framework for small LLM hacking agents (Linux privesc, AD testing) |
| Cairn | [oritera/Cairn](https://github.com/oritera/Cairn) | Worker agents sharing a graph of facts and plans, aimed first at pentesting and CTFs |
| DarkMoon | [ASCIT31/Dark-Moon](https://github.com/ASCIT31/Dark-Moon) | CLI for autonomous LLM assessments that logs every command and its raw output |
| Nebula | [berylliumsec/nebula](https://github.com/berylliumsec/nebula) | AI-assisted workspace for a human tester, with agents operating inside set scope and approvals |
| CAI (Cybersecurity AI) | [aliasrobotics/cai](https://github.com/aliasrobotics/cai) | Framework for offensive and defensive security agents. **Now archived** |
| VulnBot, D-CIPHER, xOffense | Research projects | Multi-agent research systems worth reading about for architecture ideas |

> Caveat: Villager, a PyPI package pairing Kali tools with DeepSeek models, also circulates as an "AI-native pentest framework". Vet anything like this very carefully before running it. And remember Microsoft's November 2026 warning that the public ARTEX framework has been widely abused by threat actors. Defenders should know what these tools look like in their logs.

---

## 6. Commercial AI pentesting platforms

You won't install these at home, but you'll meet them at work and in job descriptions.

| Platform | Focus |
|---|---|
| XBOW | Autonomous offensive testing of web applications |
| Horizon3.ai NodeZero | Autonomous internal, external, cloud and Active Directory pentesting |
| Pentera | Automated security validation across networks, AD and cloud |
| AWS Security Agent | Amazon's autonomous pentesting service, commercially available since March 2026 |
| Intruder AI pentesting | White-box agents that read your source code and test web apps and APIs |
| Aikido (Infinite) | Continuous agentic pentesting tied to deployments, with auto-generated fixes |
| Astra Security | Hybrid AI and human-validated pentesting |
| Ridge Security (RidgeGen) | Agentic continuous offensive testing for enterprises and MSSPs |
| Equixly | AI hacker for APIs, trained on offensive methodology and business-logic abuse |
| Novee | Purpose-trained offensive model across web, API, mobile, desktop and LLM apps |
| Xint (Theori) | Black-box web testing and AI code analysis for exploitable bugs |
| Hadrian | Continuous attack surface testing |
| Burp Suite AI features | PortSwigger's AI-assisted features inside Burp |

---

## 7. Commercial AI red teaming platforms

These test *your* AI (chatbots, copilots, agents) rather than using AI to test other things.

| Platform | Focus |
|---|---|
| Mindgard | Continuous AI security testing across recon, red teaming and defense |
| HiddenLayer (AutoRT) | Model-agnostic automated AI red teaming |
| Confident AI | Red teaming, evals and observability in one platform |
| Promptfoo Enterprise | Hosted version of Promptfoo red teaming |
| Lakera Red (Check Point) | Red teaming from the team behind Gandalf |
| Prisma AIRS | Palo Alto Networks' AI model and agent security platform |
| Lasso Security | Discovery, posture, red teaming and agent governance |
| Prompt Security (SentinelOne) | Shadow AI discovery, injection defense and agent/MCP discovery |
| SPLX | AI red teaming and agent security |
| Dreadnode | Offensive AI tooling and the Crucible challenge platform |

---

## 8. Security-tuned models

| Model | Maintainer | Notes |
|---|---|---|
| WhiteRabbitNeo (DeepHat) | Kindo | Open-weight models tuned for offensive and defensive security work. A model for agents to use, not an agent |
| Foundation-sec | Cisco Foundation AI | Security-focused open models, including a reasoning variant |
| Local general models via Ollama | Various | Running models locally keeps client data off third-party APIs. Very useful on real engagements |

---

## 9. Adversarial machine learning libraries

For attacking the model itself: evasion, poisoning, extraction and inference attacks. More ML-heavy, but this is where AI security research started.

| Tool | Maintainer | What it's good at |
|---|---|---|
| [Adversarial Robustness Toolbox (ART)](https://github.com/Trusted-AI/adversarial-robustness-toolbox) | Linux Foundation AI (originally IBM) | Evasion, poisoning, extraction and inference attacks plus defenses, across many frameworks |
| [Counterfit](https://github.com/Azure/counterfit) | Microsoft | Command-line tool for assessing the security of ML models |
| [TextAttack](https://github.com/QData/TextAttack) | QData | Adversarial attacks and augmentation for NLP models |
| [Foolbox](https://github.com/bethgelab/foolbox) | Bethge Lab | Fast adversarial attacks on image models |
| [CleverHans](https://github.com/cleverhans-lab/cleverhans) | CleverHans Lab | Classic library for adversarial example research |

---

## 10. Guardrails and firewalls (know what you're bypassing)

As a tester you'll keep running into these. Knowing how they work tells you how to test around them, and helps you write better recommendations.

**Open source**

| Tool | Maintainer | Notes |
|---|---|---|
| [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) | NVIDIA | Programmable topic, safety and jailbreak rails |
| [Guardrails AI](https://github.com/guardrails-ai/guardrails) | Guardrails AI | Validator framework for checking LLM inputs and outputs |
| [Purple Llama: Llama Guard, Prompt Guard, LlamaFirewall](https://github.com/meta-llama/PurpleLlama) | Meta | Safety classifiers plus LlamaFirewall, an agent guardrail with injection detection and code checks |
| [OpenAI Guardrails](https://github.com/openai/openai-guardrails-python) | OpenAI | Adds moderation and other checks to workflows built on the OpenAI client |
| [LLM Guard](https://github.com/protectai/llm-guard) | Protect AI | Input and output scanners. **Archived in July 2026** |
| [Rebuff](https://github.com/protectai/rebuff) | Protect AI | Multi-layer injection detection. **Archived** |
| [Vigil](https://github.com/deadbits/vigil-llm) | deadbits | Injection and jailbreak scanner. Alpha, last updated in early 2024 |

**Cloud and commercial**

Azure AI Content Safety Prompt Shields, Amazon Bedrock Guardrails, Google Cloud Model Armor, Check Point AI Guardrails (formerly Lakera Guard), Cloudflare AI Security for Apps, Akamai Firewall for AI, F5 AI Guardrails (formerly CalypsoAI), Fortinet FortiAIGate, CrowdStrike Pangea AI Guard, NeuralTrust.

---

## 11. Prompt injection detection models

Small classifiers that sit in front of an LLM. Test them with paraphrases, other languages and encodings.

| Model | Maintainer |
|---|---|
| Llama Prompt Guard 2 | Meta |
| deberta-v3-base-prompt-injection-v2 | Protect AI (model card marked archived) |
| deberta-v3-base-injection | deepset |
| NemoGuard JailbreakDetect | NVIDIA |
| Llama Guard | Meta |
| ShieldGemma | Google |
| Granite Guardian | IBM |

---

## 12. Observability and tracing for AI apps

Not attack tools, but when you're debugging why an injection worked (or proving it to a client), traces are gold.

[Langfuse](https://github.com/langfuse/langfuse) · [Arize Phoenix](https://github.com/Arize-ai/phoenix) · [Helicone](https://github.com/Helicone/helicone) · [TruLens](https://github.com/truera/trulens) · [OpenLLMetry](https://github.com/traceloop/openllmetry) · [LangKit](https://github.com/whylabs/langkit) · LangSmith · Datadog LLM Observability

---

## 13. Benchmarks and evaluation suites

Useful for comparing models and for understanding what "AI hacking ability" actually means.

| Benchmark | What it measures |
|---|---|
| CyberSecEval (Meta) | Insecure code generation, cyberattack helpfulness, prompt injection |
| CyberGym | Agents reproducing real vulnerabilities at scale |
| CVE-Bench | Agents exploiting real-world web application CVEs |
| ExploitGym | Whether agents can turn vulnerabilities into working attacks |
| CAIBench | Meta-benchmark for cybersecurity AI agents |
| HarmBench, JailbreakBench | Standardised jailbreak and harmful behaviour evaluation |
| Inspect evals | UK AISI's suite, including offensive cyber tasks |

---

## 14. Classic hacking tools that matter for AI testing

An LLM feature is still a web app. These do most of the real work on engagements.

| Tool | Why it matters for AI |
|---|---|
| Burp Suite | Intercept and replay chat requests, fuzz them, find the API behind the bot |
| ffuf, Feroxbuster | Discover hidden AI endpoints like `/api/chat`, `/v1/completions`, admin consoles |
| Shodan, Censys | Find exposed AI infrastructure (Ollama, vector databases, model servers) on authorized assessments |
| Nuclei | Templates for exposed AI services and dashboards |
| TruffleHog, Gitleaks | Find leaked AI API keys in repos and history (the root of LLMjacking) |
| [JS-Enumeration](https://github.com/th3hash/JS-Enumeration) | My script for pulling JS files and hunting secrets like hardcoded API keys |
| [recon_script](https://github.com/th3hash/recon_script) · [Sd-fuzz-automation](https://github.com/th3hash/Sd-fuzz-automation) | My recon and subdomain fuzzing automation to map the attack surface first |
| [awesome-osint-tools](https://github.com/th3hash/awesome-osint-tools) | My curated OSINT list for the recon phase |

---

## 15. Practice targets and deliberately vulnerable AI apps

Point the tools above at these first.

- [Damn Vulnerable LLM Agent](https://github.com/ReversecLabs/damn-vulnerable-llm-agent) (ReversecLabs)
- [Microsoft AI Red Teaming Playground Labs](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs)
- [Bishop Fox local-llm-ctf](https://github.com/BishopFox/local-llm-ctf)
- [ai-prompt-ctf](https://github.com/c-goosen/ai-prompt-ctf) (indirect injection against tool-calling agents)
- [Prompt Injection CTF](https://github.com/ppradyoth/prompt-injection-ctf) (includes a 30-mission agentic lab)
- [PortSwigger LLM attack labs](https://portswigger.net/web-security/llm-attacks)
- [Dreadnode Crucible](https://crucible.dreadnode.io)
- [Gandalf](https://gandalf.lakera.ai)
- My [RAG-Chatbot](https://github.com/th3hash/RAG-Chatbot) and [RAG-AI-Agent](https://github.com/th3hash/RAG-AI-Agent): run them locally and attack them
- My [dvwa-docker-lab](https://github.com/th3hash/dvwa-docker-lab) and [h4cking-l4bs](https://github.com/th3hash/h4cking-l4bs) for the web hacking basics underneath

The full labs list is in [section 8 of the guide](README.md#8-free-ai-hacking-labs-and-ctfs).

---

## 16. Which tool should I start with?

| If you want to... | Start with |
|---|---|
| Scan a model quickly | garak |
| Red team a full LLM app in CI | Promptfoo |
| Run careful multi-turn attacks | PyRIT |
| Map findings to OWASP | DeepTeam |
| Test a chatbot's system prompt | promptmap2 or ps-fuzz |
| Check an MCP server before installing it | Cisco MCP Scanner or mcp-scan |
| Check a downloaded model file | ModelScan or Fickling |
| See an AI pentest agent work | Strix or PentAGI, in a sandbox, against your own lab |
| Attack the model maths itself | Adversarial Robustness Toolbox |

My honest order for beginners: **Burp Suite → garak → Promptfoo → PyRIT**, then add the agent and MCP tools once you're comfortable.

---

## Learn this properly

**📬 Free weekly newsletter:** one practical security lesson every week, read by 10,000+ people. [Join here](https://hackproofhacks.com/newsletter)

**🎓 Mentorship:** batch cohorts and private 1:1 mentorship, with AI hacking in the curriculum. [Apply here](https://hackproofhacks.com/training)

**🛡️ Need your AI feature tested?** [Book an assessment](https://hackproofhacks.com/contact#assessment)

Follow along: [Instagram](https://instagram.com/trickyhash) · [YouTube](https://youtube.com/@trickyhash) · [X](https://x.com/trickyhash) · [GitHub](https://github.com/th3hash) · [hackproofhacks.com](https://hackproofhacks.com)

**Missing a tool? Open an issue or a pull request. And if this list saved you time, ⭐ the repo.**

<div align="center">
<sub>Keywords: AI hacking tools, AI red teaming tools, LLM security tools, prompt injection tools, jailbreak tools, AI pentesting tools, MCP security scanner, AI pentest agents, garak, PyRIT, Promptfoo, FuzzyAI, ModelScan, Strix, PentAGI, PentestGPT, HexStrike AI, Hassan Ansari, trickyhash, HackproofHacks</sub>
</div>

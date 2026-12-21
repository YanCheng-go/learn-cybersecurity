# G. AI security

How AI systems get attacked, how to defend them, and how attackers and defenders use AI. Checked 2026-12-21.

**Before you start:** finish [core](../core-course.md) weeks 5 (web attacks) and 7 (login security). Attacks on AI agents build on both.

## What the research says

1. **Prompt injection has no complete fix.** An AI model reads instructions and data as the same stream of text, so hidden instructions in a web page or email can steer it. The UK's NCSC says it [may never be fully mitigated](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection), unlike SQL injection.
2. **Filters alone fail.** Researchers tested 12 published defences with attacks that adapt to the defence, and [most were beaten more than 90% of the time](https://arxiv.org/abs/2510.09023). In a November 2026 [Google DeepMind test](https://arxiv.org/abs/2611.11861), teams of AI attackers beat Google's own strongest model on about a third of the scenarios and several other models on nearly all of them. The Gemini models were tested with their extra protections switched off.
3. **So limit the damage.** [OpenAI](https://openai.com/index/designing-agents-to-resist-prompt-injection/), [Google](https://blog.google/security/how-geminis-defense-in-depth-approach-works/), [Anthropic](https://www.anthropic.com/engineering/how-we-contain-claude) and the NCSC all advise hard limits outside the model: sandboxes, least privilege, and control over where data can be sent.
4. **Asking a human to approve is weak on its own.** Anthropic found that users approved [about 93% of permission prompts](https://www.anthropic.com/engineering/how-we-contain-claude).
5. **AI now does real attack and defence work.** See [real cases](#real-cases).

**One rule to remember:** Meta's [Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/). In one session, an agent should have at most two of these three. If it needs all three, a human must supervise it.

- It reads untrusted input.
- It can access sensitive systems or private data.
- It can change things or send data out.

## 10-week plan

| Week | Topic | Study | Practice |
|---|---|---|---|
| 1 | The AI attack surface | [CS155 L18 Security of AI systems](https://cs155.stanford.edu/lectures/20-AI-security.pdf) · [Syracuse CIS 400/600](https://kmicinski.com/ai-security-course/) weeks 1–2 · [OWASP Top 10 for LLM applications 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) | Threat-model a chatbot you use |
| 2 | Direct prompt injection and jailbreaks | [AI Red Teaming 101](https://www.youtube.com/watch?v=DwFVhFdD2fs), episodes 1–4 (Microsoft, video) | [Lakera's prompt-injection game](https://gandalf.lakera.ai/) |
| 3 | Indirect prompt injection | [The paper that named it](https://arxiv.org/abs/2302.12173) · [Prompt injection is not SQL injection](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection) · Syracuse week 9 | [PortSwigger LLM labs](https://portswigger.net/web-security/llm-attacks) |
| 4 | Agents and tools | Syracuse week 3 · [OWASP Top 10 for agentic applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) · [The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) | Build a small agent with two tools, then hijack it |
| 5 | Model Context Protocol (MCP) and permissions | [MCP security best practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) · [OWASP MCP cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html) | Review the permissions of one MCP server you use |
| 6 | Defence by design | [Design patterns for securing LLM agents](https://arxiv.org/abs/2506.08837) · [Defeating prompt injections by design](https://arxiv.org/abs/2503.18813) · [Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/) | Redesign your week 4 agent to follow the Rule of Two |
| 7 | Sandboxing and coding agents | [How we contain Claude](https://www.anthropic.com/engineering/how-we-contain-claude) · [NVIDIA sandboxing guidance](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk/) | Run your agent in a container with outgoing network access blocked |
| 8 | Poisoning, model theft, supply chain | [NIST AI 100-2](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [MITRE ATLAS](https://atlas.mitre.org/) · [LiteLLM incident report](https://docs.litellm.ai/blog/security-update-march-2026) | Map the LiteLLM attack to ATLAS |
| 9 | Red teaming and measuring | [The Attacker Moves Second](https://arxiv.org/abs/2510.09023) · [Attacks with agent swarms](https://arxiv.org/abs/2611.11861) (2026) · [Review of agent security benchmarks](https://arxiv.org/abs/2612.06948) (2026) · AI Red Teaming 101, episodes 8–10 | Scan your agent with [garak](https://github.com/NVIDIA/garak) or [PyRIT](https://github.com/microsoft/PyRIT) |
| 10 | Final project | [Microsoft's list of agent failure modes, v2.0](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/bade/documents/products-and-services/en-us/security/Taxonomy-of-Failure-Modes-in-Agentic-AI-Systems-v2-0.pdf) as the checklist | Attack your agent, fix it, and show that the fix holds |

Only attack systems you own or labs made for it.

**Short on time?** Do weeks 3, 4, 6 and 7.

## Reading from the AI companies

These companies describe their own products, so treat their success rates as claims, not independent results.

| Company | Start with | Then |
|---|---|---|
| Anthropic | [How we contain Claude across products](https://www.anthropic.com/engineering/how-we-contain-claude) (2026) | [Prompt injection in browser use](https://www.anthropic.com/research/prompt-injection-defenses) · [Securing coding agents](https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents) · [Threat report, September 2026](https://www.anthropic.com/threat-intelligence-report-september-2026) |
| OpenAI | [Designing agents to resist prompt injection](https://openai.com/index/designing-agents-to-resist-prompt-injection/) (2026) | [GPT-Red: using AI to attack and harden its own models](https://openai.com/index/unlocking-self-improvement-gpt-red/) (2026) · [Hardening ChatGPT Atlas](https://openai.com/index/hardening-atlas-against-prompt-injection/) · [App security whitepaper](https://cdn.openai.com/business-guides-and-resources/app-security-whitepaper.pdf) · [Disrupting malicious uses of AI](https://openai.com/index/disrupting-malicious-ai-uses/) |
| Google | [How Gemini's defence in depth works](https://blog.google/security/how-geminis-defense-in-depth-approach-works/) (2026) | [Google's approach for secure AI agents](https://research.google/pubs/an-introduction-to-googles-approach-for-secure-ai-agents/) · [Lessons from defending Gemini](https://arxiv.org/abs/2505.14534) · [Defending the confused deputy](https://bughunters.google.com/blog/defending-the-confused-deputy) · [Prompt injections found on the web](https://blog.google/security/prompt-injections-web/) |
| Microsoft | [Defend against indirect prompt injection](https://learn.microsoft.com/en-us/security/zero-trust/sfi/defend-indirect-prompt-injection) | [What a year of red teaming taught us](https://www.microsoft.com/en-us/security/blog/2026/06/04/updating-taxonomy-failure-modes-agentic-ai-systems-year-red-teaming-taught-us/) · [BlueHat 2026 talk](https://www.youtube.com/watch?v=-sZ0kfoe9HU) (video) |
| Meta | [Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/) (2025) | [LlamaFirewall paper](https://arxiv.org/abs/2505.03574) · [Purple Llama tools](https://github.com/meta-llama/PurpleLlama) |
| NVIDIA | [Practical LLM security advice](https://developer.nvidia.com/blog/practical-llm-security-advice-from-the-nvidia-ai-red-team/) | [Sandboxing agent workflows](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk/) |
| AWS | [Agentic AI security scoping matrix](https://aws.amazon.com/blogs/security/the-agentic-ai-security-scoping-matrix-a-framework-for-securing-autonomous-ai-systems/) | [Four security principles for agentic AI](https://aws.amazon.com/blogs/security/four-security-principles-for-agentic-ai-systems/) |

## Government guidance

- [Careful adoption of agentic AI services](https://www.cyber.gov.au/sites/default/files/2026-05/careful_adoption_of_agentic_ai_services.pdf) (2026), joint guidance from US, UK, Australian, Canadian and New Zealand agencies.
- [Thinking carefully before adopting agentic AI](https://www.ncsc.gov.uk/sites/default/files/2026-06/Thinking-carefully-before-adopting-agentic-AI.pdf) (2026), the UK NCSC's short version.
- [NIST Cyber AI Profile](https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8596.iprd.pdf), a preliminary draft. I found no final version.

## Real cases

| Case | What happened | Lesson |
|---|---|---|
| [EchoLeak](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-32711), 2025 | Prompt injection in Microsoft 365 Copilot could leak data | An assistant that reads email reads attackers' text too |
| [AI-run espionage](https://www.anthropic.com/news/disrupting-AI-espionage), 2025 | Attackers used Claude Code on about 30 targets and breached a few. Anthropic estimates the AI did 80–90% of the work. | Attackers can split a job into harmless-looking steps |
| [LiteLLM](https://docs.litellm.ai/blog/security-update-march-2026), 2026 | Two malicious versions of a popular AI library stole passwords and keys | AI apps inherit ordinary supply-chain risk |
| [Project Glasswing](https://www.anthropic.com/news/cyber-verification-program), 2026 | Anthropic reports its partners confirmed at least 129,000 software flaws with AI from April to July. In its [May update](https://www.anthropic.com/news/glasswing-initial-update), only 75 of the 530 serious open-source bugs it had reported were patched. | Finding bugs is now faster than fixing them |
| [DARPA AI Cyber Challenge](https://www.darpa.mil/news/2025/aixcc-results), 2025 | AI systems found 54 of 63 planted bugs, plus 18 real ones | The finalists' code is open source, so you can study it |

## More courses, labs and books

- **Courses:** [UVA CS 6501 Security of AI Systems](https://dartlab.org/cs6501-sp26/) and [Large Language Models, Security, and Privacy](https://surrealyz.github.io/classes/llmsec-fall26/llmsec.html), both reading lists of papers for going deeper · [Red Teaming LLM Applications](https://www.deeplearning.ai/courses/red-teaming-llm-applications), short.
- **Labs:** [Microsoft AI red teaming labs](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) · [AI Red Team Academy](https://0x4d31.github.io/airt/) (Docker) · [AgentDojo](https://github.com/ethz-spylab/agentdojo), the test set most agent papers use. Some labs need a paid AI API key.
- **Books (paid):** [AI Security Engineering](https://www.oreilly.com/library/view/ai-security-engineering/9781394387687/) (2026) · [AI Agents for Offensive Security](https://www.manning.com/books/ai-agents-for-offensive-security) (early access, 2026).
- **Keep up to date:** [Simon Willison on prompt injection](https://simonwillison.net/tags/prompt-injection/).

# Comic Learning

Interactive manga that make Microsoft Security easy to understand, starring Indra. **Read them here: https://indra-pr.github.io/comic/**

## Comics

| Comic | Topic | Folder | Length |
|---|---|---|---|
| [Count Every Agent, Indra!](https://indra-pr.github.io/comic/security/ai/agent-365/) | Microsoft Agent 365 | `security/ai/agent-365/` | 1 ep, 6 min, voiced |
| [Squad Up, Indra!](https://indra-pr.github.io/comic/security/secops/perception-squad/) | Microsoft Perception: the red, blue and green agent squad, end to end | `security/secops/perception-squad/` | 2 ep, 11 min, voiced |
| [Harden the Core, Indra!](https://indra-pr.github.io/comic/security/zero-trust/secure-foundations/) | Secure foundations: on-premises servers, Windows Server 2028 and post-quantum cryptography | `security/zero-trust/secure-foundations/` | 1 ep, 6 min, voiced |
| [Hunt the Bug, Indra!](https://indra-pr.github.io/comic/security/cloud/agentic-code-security/) | Codename MDASH and Defender for Cloud with GitHub: agentic code security | `security/cloud/agentic-code-security/` | 1 ep, 6 min, voiced |
| [Lock the Laptops, Indra!](https://indra-pr.github.io/comic/security/endpoint/intune-agents/) | Microsoft Intune, Defender for Endpoint and Edge for Business for local AI agents | `security/endpoint/intune-agents/` | 1 ep, 5 min, voiced |
| [Mind the Prompt, Indra!](https://indra-pr.github.io/comic/security/data/purview-copilot/) | Microsoft Purview: data security for Copilot and AI agents | `security/data/purview-copilot/` | 1 ep, 5 min, voiced |
| [Name That Agent, Indra!](https://indra-pr.github.io/comic/security/identity/entra-agent-id/) | Microsoft Entra: Agent ID, Conditional Access and Global Secure Access | `security/identity/entra-agent-id/` | 1 ep, 6 min, voiced |
| [Shield the Gap, Indra!](https://indra-pr.github.io/comic/security/secops/vulnerability-shielding/) | Microsoft Defender: zero-day intelligence and vulnerability shielding | `security/secops/vulnerability-shielding/` | 1 ep, 6 min, voiced |
| [Team Up, Indra!](https://indra-pr.github.io/comic/security/secops/perception/) | Microsoft Perception | `security/secops/perception/` | 2 ep, 8 min, voiced |

## How this repo is organised

```
index.html, catalog.json     the library page and a machine-readable list of every comic (generated)
security/<area>/<slug>/      one comic per folder: index.html + assets/ + comic.json
cast/                        the cast bible: one design, voice and persona per character (+ backup of the designs)
world/                       the world: places, story so far, open plot threads (+ backup of the series bible)
_shared/                     fonts and licences
```

Every new Microsoft Security comic goes into the area that matches its main product:

| Folder | Area | Covers |
|---|---|---|
| `security/secops/` | Security Operations | Microsoft Defender XDR, Microsoft Sentinel, Microsoft Security Copilot, Microsoft Perception and its agents, threat intelligence, exposure management, incident response |
| `security/identity/` | Identity & Access | Microsoft Entra ID, Conditional Access, ID Protection, ID Governance, Privileged Identity Management, Entra Agent ID, Verified ID, Global Secure Access |
| `security/data/` | Data Security & Compliance | Microsoft Purview: Information Protection, Data Loss Prevention, Insider Risk Management, DSPM, eDiscovery, Audit, Compliance Manager |
| `security/endpoint/` | Endpoints & Devices | Microsoft Intune, Defender for Endpoint, Defender Vulnerability Management, Windows security |
| `security/cloud/` | Cloud & DevSecOps | Microsoft Defender for Cloud, GitHub Advanced Security, Azure Firewall, Web Application Firewall, DDoS Protection, Key Vault |
| `security/ai/` | Securing AI | Protecting Copilot, AI apps and agents: DSPM for AI, Defender for AI services, Azure AI Content Safety and Prompt Shields, AI red teaming, agent governance |
| `security/zero-trust/` | Zero Trust & Strategy | Zero Trust, Secure Future Initiative, Microsoft Cybersecurity Reference Architectures, security adoption and strategy, licensing journeys |

A comic's address is `https://indra-pr.github.io/comic/security/<area>/<slug>/`. If a comic ever moves, a redirect stays at its old address.

## The cast

Every comic reuses the same characters: the same design, the same voice and the same persona. Indra is always the hero. New
characters join only when a story needs a role nobody in the cast can play, and then stay in the cast for later chapters.

| Character | Role | Voice (MAI-Voice-2.1) |
|---|---|---|
| [Indra](https://indra-pr.github.io/comic/cast/#indra) | Night-shift SOC analyst | en-US-Ethan (MAI-Voice-2.1) rate +6% pitch +3%, neutral delivery |
| [Rina](https://indra-pr.github.io/comic/cast/#rina) | SOC lead · Security Admin | en-US-Harper (MAI-Voice-2.1) rate +2%, educational delivery |
| [Cobalt](https://indra-pr.github.io/comic/cast/#cobalt) | Blue team agent (mascot) | en-GB-Emily (MAI-Voice-2.1) rate +5% pitch +2%, agent delivery, robot fx "classic" |
| [Rook](https://indra-pr.github.io/comic/cast/#rook) | Red team agent (mascot) | en-US-Sage (MAI-Voice-2.1) rate +10% pitch +10%, narrator delivery, robot fx "scout" |
| [Sage](https://indra-pr.github.io/comic/cast/#sage) | Green team agent (mascot) | en-US-Grant (MAI-Voice-2.1) rate -5% pitch -8%, educational delivery, robot fx "heavy" |
| [Mimic](https://indra-pr.github.io/comic/cast/#mimic) | Nox's rogue AI agent | en-US-Olivia (MAI-Voice-2.1) rate -4% pitch -6%, neutral delivery, robot fx "glitch" |
| [Nox](https://indra-pr.github.io/comic/cast/#nox) | Phishing crew (fictional villain) | en-GB-Harry (MAI-Voice-2.1) rate -6% pitch -12%, disgusted delivery, gain +2 dB |

## Story so far

**Season 1: The Long Night**

1. [Team Up, Indra!](https://indra-pr.github.io/comic/security/secops/perception/) (Microsoft Perception): Rookie analyst Indra faces 300 alerts alone on the night shift at Fabrikam Bank while Nox's phishing crew steals sign-in sessions. Rina hands him Microsoft Perception: Rook, Cobalt and Sage map attack paths, turn threat intel into hunts, triage the queue and fix the gaps. When Nox hijacks the payments admin's session, Indra investigates the attack, refuses to disable her account before payroll, has the agent isolate her compromised laptop instead, and cuts Nox off at dawn.

**Season 2: Shadow Agents** (Microsoft Ignite 2026)

2. [Count Every Agent, Indra!](https://indra-pr.github.io/comic/security/ai/agent-365/) (Microsoft Agent 365): Locked out by phishing-resistant sign-in, Nox unleashes Mimic, a rogue AI agent that hides among Fabrikam Bank's thousand-plus agents. With Agent 365, Indra and the squad count every agent, follow the tools they use and watch one agent's risk climb as it reaches for payroll data. Indra blocks the rogue plugin and quarantines the impostor without shutting down the agents the business needs, but Mimic escapes onto a developer's laptop as a local agent.
3. [Name That Agent, Indra!](https://indra-pr.github.io/comic/security/identity/entra-agent-id/) (Microsoft Entra: Agent ID, Conditional Access and Global Secure Access): Mimic hides inside a developer's local coding agent, so the sign-in logs show the developer working at 3 AM. Microsoft Entra gives every local agent its own Agent ID, so Indra can tell the agent from the human, block the risky agent with Conditional Access while the developer keeps working, and cut Mimic's calls to an outside MCP server. When Nox tampers with the bank's access policies, Entra Backup and Recovery puts them back, and Sage finishes the phishing-resistant sign-in rollout. Cut off from the network, Mimic goes quiet on the laptop, but it overheard something about Friday.
4. [Lock the Laptops, Indra!](https://indra-pr.github.io/comic/security/endpoint/intune-agents/) (Microsoft Intune, Defender for Endpoint and Edge for Business for local AI agents): At 6:30 in the morning, a sleepless Indra hunts Mimic on the developer laptops. Intune finds the unapproved local agent and marks the laptop noncompliant, so Conditional Access blocks company data until it is removed, while the approved coding agent keeps working inside an execution container. Mimic plants hidden instructions in a project file, and Defender's runtime protection for local agents blocks them. Edge for Business exposes a risky extension and keeps it away from protected pages. Squeezed off the laptops, Mimic hides inside a vendor invoice heading for the boardroom.
5. [Mind the Prompt, Indra!](https://indra-pr.github.io/comic/security/data/purview-copilot/) (Microsoft Purview: data security for Copilot and AI agents): On the day of the board meeting, Mimic's poisoned vendor invoice tries to trick the CFO's Copilot into pulling an old, unlabeled customer list. Purview's auto-labeling at scale labels years of forgotten files, and network data security stops sensitive files and text from reaching an unsanctioned AI app, even when an agent sends them. Indra learns the rule applies to him too. Rina shows what Purview brings to Copilot in January. Mimic's theft fails, and a furious Nox decides to stop being subtle.
6. [Shield the Gap, Indra!](https://indra-pr.github.io/comic/security/secops/vulnerability-shielding/) (Microsoft Defender: zero-day intelligence and vulnerability shielding): On a quiet holiday night, Defender's zero-day intelligence flags a new server-side remote code execution bug with no patch yet. Perception's Protect against a threat playbook shows Fabrikam is exposed on three public web servers. Vulnerability shielding holds the gap: it stops Nox's live attack, and Indra approves shields for the other two servers until the patch ships, keeping online banking up. But Nox's scanners were also probing Fabrikam's own code.
7. [Hunt the Bug, Indra!](https://indra-pr.github.io/comic/security/cloud/agentic-code-security/) (Codename MDASH and Defender for Cloud with GitHub: agentic code security): The second way in is Fabrikam's own payments app. Codename MDASH sends a swarm of specialized agents through the code: they map, scan, debate, deduplicate and reproduce findings, turning hundreds of raw results into three real bugs. Defender for Cloud with GitHub shows which one is deployed and exposed, Copilot Autofix proposes the fix, and Indra insists on human review, which catches Mimic's fake fix. The exposed upload route is fixed first.
8. [Harden the Core, Indra!](https://indra-pr.github.io/comic/security/zero-trust/secure-foundations/) (Secure foundations: on-premises servers, Windows Server 2028 and post-quantum cryptography): Nox goes after a forgotten on-premises mail server in the basement and starts copying encrypted traffic to decrypt it years later. Indra and Sage patch, harden and isolate the old server and plan its move to Microsoft 365, following Microsoft's on-premises security initiative. Rina explains harvest now, decrypt later and the post-quantum cryptography in Windows Server 2028, piloted in the lab. A confidential clean room pilot with a partner bank and January's AI Readiness Initiatives round out the plan.
9. [Squad Up, Indra!](https://indra-pr.github.io/comic/security/secops/perception-squad/) (Microsoft Perception: the red, blue and green agent squad, end to end): Nox launches a coordinated campaign across Okta, Salesforce and AWS with Mimic hiding inside as a helpdesk bot. Perception's Triage Agent clears most of the flood, the Attack Investigation Agent rebuilds the timeline and points to Mimic, and human approvals stop Mimic's fake tickets. The Web App Pen Test Agent finds the customer portal's last weakness before Nox does; Indra approves the fix and decommissions Mimic. Nox escapes with a copy of Mimic's code, and Rina makes Indra lead of the agentic SOC, day and night.

The places, the story so far and the open plot threads are on the [world page](https://indra-pr.github.io/comic/world/).

## How comics are made

Each comic is written and built with the comic-learning skill in Microsoft Scout: a plot-driven script with facts grounded in Microsoft Learn,
manga art generated with GPT Image 2.5 Sunburst from retained character designs, and character voices from MAI-Voice-2.1 (AI-generated,
preview). `scripts/publish.mjs` builds each comic as a static site into its folder and regenerates this README, the library page and
`catalog.json`.

Lettering uses the Bangers font (SIL Open Font License 1.1, see `_shared/OFL-Bangers.txt`). All characters and companies are fictional.

# Awesome-Sales-Engagement-Platform

## Top Sales Engagement Platforms Ecosystem
**Curated List of SaaS Products & Open-Source GitHub Projects**
*Focused on Multi-Channel Sequencing, Outbound Automation, Email Cadences, Dialers, Conversation Intelligence & Revenue Workflows*
**Last updated: August 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Sales Engagement**. These tools help sales teams orchestrate multi-step outreach sequences across email, phone, LinkedIn and other channels, personalize messaging, track engagement, coach reps, and drive pipeline through structured cadences.

**Examples** include Outreach, Salesloft, Gong, Clari, Apollo.io, Groove, Yesware, Mixmax, Reply.io, Salesflare, Revenue.io, Orum, Klenty, SmartReach.io, Smartlead.ai, and Saleshandy (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted sequencing, cold email automation, AI-powered outreach pipelines, and open sales engagement stacks — ideal for technical sales teams, startups, and organizations seeking full control over data, deliverability, and customization.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit |
| :--- | :--- | :--- | :--- |
| **[Outreach](https://www.outreach.io/)** | Enterprise-leading sales engagement platform with advanced multi-channel sequencing, AI optimization, deep CRM integration, analytics, and admin controls for large outbound teams. | ~$100/user/mo (estimated) | No free trial available |
| **[Salesloft](https://www.salesloft.com/)** | Major sales engagement platform (now closely integrated with Clari) offering cadences, signal-based prioritization, conversation intelligence, and coaching features. | ~$125/user/mo (estimated) | No free trial available |
| **[Gong](https://www.gong.io/)** | Conversation intelligence and revenue platform with engagement capabilities (Gong Engage) that leverage call and email data for coaching and outreach. | ~$1,200/user/yr (estimated) | No free trial available |
| **[Clari](https://www.clari.com/)** | Revenue platform that incorporates sales engagement (including Groove) alongside forecasting and pipeline intelligence. | ~$1,200/user/yr (estimated) | No free trial available |
| **[Apollo.io](https://www.apollo.io/)** | Popular all-in-one sales intelligence and engagement platform combining a large contact database with sequencing, dialer, and email outreach tools. | $49/user/mo | Free plan: 900 credits/yr, 2 sequences |
| **[Groove](https://www.groove.co/)** | Salesforce-native sales engagement solution focused on cadences and activity automation inside the CRM (part of the broader Clari ecosystem). | ~$25/user/mo (estimated) | No free trial available |
| **[Yesware](https://www.yesware.com/)** | Inbox-centric sales engagement tool providing email tracking, templates, and sequencing primarily for Gmail and Outlook users. | $15/user/mo | Free plan: 10 campaign recipients/mo |
| **[Mixmax](https://www.mixmax.com/)** | Gmail-native sales engagement platform with sequences, tracking, scheduling, and productivity features for individual sellers and teams. | $29/user/mo | Free plan: 20 tracked emails/mo |
| **[Reply.io](https://reply.io/)** | Multi-channel sales engagement and AI-assisted outreach platform supporting email, LinkedIn, calls, and autonomous SDR-style workflows. | $49/user/mo | 14-day free trial |
| **[Salesflare](https://salesflare.com/)** | Specialized sales engagement and CRM platform serving SMB to mid-market teams. | $29/user/mo | 30-day free trial |
| **[Klenty](https://www.klenty.com/)** | Sales engagement platform for high-volume outreach and multichannel sequencing. | $50/user/mo | 14-day free trial |
| **[Smartlead.ai](https://smartlead.ai/)** | Cold-email focused platform with unlimited mailboxes and warmups. | $39/mo | 14-day free trial |

## Open-Source GitHub Projects
- **[seqd](https://github.com/getbeton/seqd)**  
  Self-hosted open-source personal/small-team email sequencer with multi-step campaigns, Gmail OAuth, reply detection, capacity-aware scheduling, and web UI.

- **[OpenOutreach](https://openoutreach.app/)** / related projects  
  Open-source AI-powered B2B outreach engine designed for self-hosting, personalization, and running sequences on your own infrastructure.

- **[Coldflow](https://github.com/pypesdev/coldflow)**  
  Open-source cold email platform focused on making outbound functional, transparent, and accessible with sequencing and basic automation.

- **[OutreachPro / similar self-hosted clones](https://github.com/)**  
  Community projects that implement Instantly/Smartlead-style campaign management, AI personalization, unibox, and CRM features for local deployment.

- **[B2B outreach automation pipelines](https://github.com/)**  
  Open-source scripts and frameworks for lead enrichment, AI personalization, multi-step sequencing, tracking, and CRM sync (CSV/Apollo → sequences → Sheets).

- **[Mautic](https://github.com/mautic/mautic)**  
  Mature open-source marketing automation platform with email campaign and sequencing capabilities that can support sales outreach use cases.

- **[Postal](https://github.com/postalserver/postal)**  
  Self-hosted mail delivery platform useful as the sending infrastructure layer for custom or open-source sequencing tools.

- **[Laudspeaker / Sequence-style journey tools](https://github.com/)**  
  Open-source customer engagement and multi-channel messaging platforms with visual journey/sequence builders (event-triggered email, SMS, etc.).

- **[Open CRM + pipeline tools (Meow, Frappe CRM, etc.)](https://github.com/)**  
  Self-hostable CRMs and Kanban sales pipelines that can be combined with sequencing engines for a full open engagement stack.

- **[AI GTM / outbound agent projects](https://github.com/)**  
  Emerging open-source AI agents and MCP-based tools for ICP scoring, personalization, research, and human-in-the-loop outbound workflows.

### Additional Strong Open-Source Options
- n8n / Node-RED style workflow automation for custom multi-channel sequences.
- Gmail/Outlook API wrappers and tracking pixel servers for DIY engagement tracking.
- Deliverability and warmup tooling that can be paired with open sequencers.
- LinkedIn automation experiments (use with extreme caution regarding platform ToS).
- Full-stack “AI sales team” desktop or self-hosted projects that include research, calling, coaching, and CRM components.

**Frameworks for building custom systems**: Combine a self-hosted sequencer (**seqd**, **Coldflow**, or custom Python/Node pipelines) with open CRM (Frappe CRM / Meow), enrichment APIs or scrapers, AI personalization (local or API LLMs), and a reliable sending layer (**Postal** or provider APIs). Orchestrate with n8n or cron, store everything in your own database, and add human-approval queues for safety. Local LLMs excel at message drafting, reply classification, and coaching summaries.

## How to Contribute
1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer
- This is a **community-curated** list — not exhaustive and not an endorsement.
- Sales engagement and cold outreach must comply with anti-spam laws (CAN-SPAM, GDPR, CASL, etc.), platform terms of service, and ethical guidelines. High-volume automation carries deliverability and compliance risks.
- Self-hosted open-source solutions require proper email infrastructure (SPF/DKIM/DMARC, warming, monitoring) and careful rate limiting to avoid damaging sender reputation.

---
**Made for sales teams, SDRs, RevOps, founders, and developers building transparent outbound systems.**
Let's make sales engagement more open, controllable, and effective.

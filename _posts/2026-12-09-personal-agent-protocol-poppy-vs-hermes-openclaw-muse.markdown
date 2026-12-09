---
layout: post
title: "Personal Agent Protocol (Poppy): How AI Agents Should Log In to Companies"
seo_title: "Personal Agent Protocol (Poppy) vs Hermes, OpenClaw, Muse"
date: 2026-12-09
published: true
categories: [ai-agents, protocols]
tags: [Personal Agent Protocol, Poppy, AI Agents, OAuth, Hermes Agent, OpenClaw, Meta Muse, MCP]
description: "Poppy is an open protocol for how personal AI agents access company accounts. How it works, a hotel example, and where Hermes, OpenClaw and Muse fit."
keywords: "Personal Agent Protocol, Poppy protocol, personal AI agent, Hermes Agent vs OpenClaw vs Muse, agent authentication, Meta Muse, poppy.json"
image: /public/img/personal-agent-protocol-poppy.png
---

A personal AI agent can write your emails and run your calendar, but it hits a wall at the front door of a company's website. Today the hotel either blocks your agent or lets it sign in as you, with every power you have. The Personal Agent Protocol, nicknamed Poppy, proposes the levels in between. This post covers what it is, walks through one short example, and compares it with Hermes Agent, OpenClaw and Meta's Muse. Those three solve a different half of the problem, which turns out to be the interesting part.

<img src="https://maikotrindade.com/public/img/personal-agent-protocol-poppy.png" width="720" height="378" alt="Diagram of the Personal Agent Protocol: you send your AI agent to a company, the agent reads the company's poppy.json file, and the company offers limited access levels such as search, see bookings, and book with your approval"/>

## What is the Personal Agent Protocol?

The <a href="https://personalagentprotocol.org/" target="_blank" rel="noopener noreferrer" title="Personal Agent Protocol official site">Personal Agent Protocol</a> is an open spec for how a personal AI agent, acting for one person, works with a company. The company publishes what agents may do. The agent signs in and reaches the user's account with only the access both sides agreed to.

The spec covers discovery, identity and account access. It also defines three ways to interact: APIs, browsing the website, and talking to the company's own agent. The authors say the problem today is "all or nothing". A company can block agents and spend effort detecting them, or it can let an agent log in as the user and accept that the agent can do anything the user can. Poppy lets the company pick something in between.

I should be upfront about two things. I've read the introduction and the first part of the 1.0 spec, and I haven't built anything against it. And the pages I read don't name an author or a sponsoring company. They list design partners (Cloudflare, Shopify, OpenAI, Stripe, Visa, Okta, Meta and others), but those are partners who agreed to be listed, not confirmed authors.

## How Poppy works

The pieces are small, and most of them are standards you already know.

- **Discovery.** A company posts a file at `/.well-known/poppy.json`. It says what agents can do there: the company's access levels, APIs, website, tasks, and an optional company agent to talk to.
- **Sign-in.** It uses OAuth, the same mechanism behind most "sign in with" buttons, so refresh and revocation work the way you'd expect. Browsing without signing in needs no login server at all.
- **Sessions.** Each request carries a signed session token (a JWT) and a version header, so the company knows which agent is calling and which protocol version it speaks.
- **Extensions.** Optional add-ons. The one that matters most is Operations, where you approve the exact terms of an action. Others cover links, disclosures and checkout.

## A short example: booking a hotel room

The protocol's own example is a hotel. Instead of blocked or fully open, the hotel defines a ladder of access:

| Level | What the agent can do |
| --- | --- |
| 0 | Nothing, agents are blocked |
| 1 | Search rooms and rates without signing in |
| 2 | See the user's reservations after sign-in |
| 3 | Book a room, but only with the user's approval of the exact terms |
| 4 | Full access to the account |

An agent working for you finds the hotel's file first, then talks to it with the version header:

```bash
# 1. Discover what the hotel allows
curl https://hotel.example/.well-known/poppy.json

# 2. Every later request names the protocol version
curl https://hotel.example/api/rooms \
  -H "Poppy-Version: 1.0"
```

The discovery file declares `"protocol_version": "1.0"`. The hotel domain and endpoint above are made up for illustration, so check the <a href="https://personalagentprotocol.org/docs/1.0/spec" target="_blank" rel="noopener noreferrer" title="Personal Agent Protocol 1.0 specification">1.0 spec</a> for the real field layout. The point is level 3. The agent can prepare a booking, but you see the exact terms before anything is charged, which is what the Operations extension is for.

## Hermes Agent vs OpenClaw vs Muse vs Poppy: what's the difference?

People mix these four up, and it's easy to see why. They all show up in the same "personal AI agent" conversation, and the pitches sound alike. But they're different kinds of thing. Hermes Agent, OpenClaw and Muse are agents: apps that do tasks for you. Poppy isn't an agent. It's the rulebook that tells an agent how to deal with a company.

An agent is the assistant you send to the hotel. Poppy is the hotel's front-desk policy for assistants. You can use any of the three agents today without Poppy. Poppy starts to matter when companies publish a `poppy.json` for those agents to read.

| Project | What it is | Who runs it | Maker | License |
| --- | --- | --- | --- | --- |
| Poppy | A protocol, meaning a shared set of rules | The company publishes it, agents read it | Authors not named on the site | Apache 2.0 (spec and docs) |
| <a href="https://hermes-agent.nousresearch.com/" target="_blank" rel="noopener noreferrer" title="Hermes Agent by Nous Research">Hermes Agent</a> | A personal agent you install | You, on your own machine | Nous Research, released February 2026 | MIT |
| <a href="https://github.com/openclaw/openclaw" target="_blank" rel="noopener noreferrer" title="OpenClaw on GitHub">OpenClaw</a> | A personal agent you install | You, self-hosted | Peter Steinberger and community | MIT |
| <a href="https://about.fb.com/news/2026/09/introducing-muse-personal/" target="_blank" rel="noopener noreferrer" title="Meta announces Muse personal AI agent">Muse</a> | A personal agent you sign up for | Meta, in the cloud | Meta, announced September 8, 2026 | Hosted product |

**Hermes Agent** learns as it goes. It writes reusable skills from its own experience and improves them with use. It can also run scheduled jobs and report back through chat apps such as Telegram, Discord, Slack and WhatsApp, and it works with many AI model providers.

**OpenClaw** runs on your own computer or server, and you talk to it from the chat apps you already use. It used to be called Clawdbot and then Moltbot. Its README is blunt about the trade-off: by default the agent runs tools directly on your machine, so it has full access when it's just you.

**Muse** is the consumer version. It runs in a dedicated cloud machine that Meta calls the Muse Secure VM, and a second agent named Sentinel has to approve anything Muse sends to the internet. Purchases go through Link by Stripe, which creates one-time cards so websites never see your real payment details. Muse asks you first before sensitive actions like sending an email or buying something. It started rolling out in the US on September 8, 2026.

Here is what the three agents share. When they reach a company today, they do it the clumsy way: click through the website like you would, or log in as you. That's the all-or-nothing problem again, seen from the agent's side. Poppy is the proposed fix on the company's side, so agents and companies can agree on something smaller than "everything".

### Is Muse's protocol the same as Poppy?

Probably related, but I couldn't confirm it. Meta says it's working with Sierra and partners in retail, payments and customer experience on an open protocol for how personal agents deal with websites, APIs and company agents. Poppy covers the same ground, and Meta is on its partner list. But neither Meta's post nor the press coverage I read names Poppy, and Poppy's pages don't name Meta as an author. I'd treat them as likely connected and unproven.

## What to watch before you build on it

- **Status is mixed.** The site says version 1.0 is published, and the changelog dates it November 14, 2026. The GitHub README still calls it a draft specification. Draft 1.1 is already in progress.
- **Some pieces are temporary.** Mediated Sign-In is a transitional extension, and its retirement is planned for March 17, 2027.
- **Open questions are real.** The <a href="https://github.com/personal-agent-protocol/personal-agent-protocol" target="_blank" rel="noopener noreferrer" title="Personal Agent Protocol GitHub repository">GitHub repository</a> had 63 open issues and 205 stars as of December 9, 2026.
- **Adoption is a promise.** Being on a design partner list doesn't mean a company ships it.

## Should you care now?

If you run a product with an API, reading the spec costs you an afternoon and tells you which of your endpoints you'd put on which rung of that ladder. If you build agents, watch how the sign-in flow handles the "approve exact terms" step, since that's where most of the user trust gets decided. For everyone else, this is one to bookmark and revisit when the first real company publishes a `poppy.json`.

If this topic interests you, I also wrote about <a href="https://maikotrindade.com/ai-agents/engineering/2026/11/20/verification-phase-coding-agents.html" target="_blank" rel="noopener">why testing matters more when agents write the code</a>. Poppy raises a similar question one level up: who verifies what an agent is allowed to do?

## Sources

Checked December 9, 2026.

- <a href="https://personalagentprotocol.org/docs/introduction" target="_blank" rel="noopener noreferrer" title="Personal Agent Protocol introduction">Poppy introduction</a>, <a href="https://personalagentprotocol.org/docs/1.0/spec" target="_blank" rel="noopener noreferrer" title="Personal Agent Protocol 1.0 spec">1.0 spec</a> and <a href="https://personalagentprotocol.org/docs/changelog" target="_blank" rel="noopener noreferrer" title="Personal Agent Protocol changelog">changelog</a>
- <a href="https://about.fb.com/news/2026/09/introducing-muse-personal/" target="_blank" rel="noopener noreferrer" title="Meta Muse announcement">Meta's Muse announcement</a> and <a href="https://www.socialsamosa.com/news-2/muse-protocol-for-personal-ai-agents-interact-with-businesses-12636675" target="_blank" rel="noopener noreferrer" title="Social Samosa on Muse protocol for business agents">Social Samosa on the Meta and Sierra protocol</a>
- <a href="https://github.com/NousResearch/hermes-agent" target="_blank" rel="noopener noreferrer" title="Hermes Agent repository">Hermes Agent README</a> and <a href="https://github.com/openclaw/openclaw" target="_blank" rel="noopener noreferrer" title="OpenClaw repository">OpenClaw README</a>

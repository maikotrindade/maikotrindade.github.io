---
layout: post
title: "Personal Agent Protocol (Poppy): How AI Agents Should Log In to Companies"
seo_title: "Personal Agent Protocol (Poppy) vs Hermes, OpenClaw, Muse"
date: 2026-12-09
published: true
categories: [ai-agents, protocols]
tags: [Personal Agent Protocol, Poppy, AI Agents, OAuth, Hermes Agent, OpenClaw, Meta Muse, MCP]
description: "The Personal Agent Protocol (Poppy) explained: how AI agents get limited access to company accounts, and how it differs from Hermes, OpenClaw and Muse."
keywords: "Personal Agent Protocol, Poppy protocol, Poppy Sierra Meta, personal AI agent, Hermes Agent vs OpenClaw vs Muse, agent authentication, poppy.json"
image: /public/img/personal-agent-protocol-poppy.png
---

A personal AI agent can write your emails and run your calendar, but it hits a wall at the front door of a company's website. Today the hotel either blocks your agent or lets it sign in as you, with every power you have. The Personal Agent Protocol, nicknamed Poppy, proposes the levels in between. This post covers what it is, walks through one short example, and compares it with Hermes Agent, OpenClaw and Meta's Muse. Those three solve a different half of the problem, which turns out to be the interesting part.

<img src="https://maikotrindade.com/public/img/personal-agent-protocol-poppy.png" width="720" height="378" alt="Diagram of the Personal Agent Protocol: you send your AI agent to a company, the agent reads the company's poppy.json file, and the company offers limited access levels such as search, see bookings, and book with your approval"/>

## What is the Personal Agent Protocol?

The <a href="https://personalagentprotocol.org/" target="_blank" rel="noopener noreferrer" title="Personal Agent Protocol official site">Personal Agent Protocol</a> is an open spec for how a personal AI agent, acting for one person, works with a company. The company publishes what agents may do. The agent signs in and reaches the user's account with only the access both sides agreed to.

The spec covers discovery, identity and account access. It also defines three ways to interact: APIs, browsing the website, and talking to the company's own agent. The authors say the problem today is "all or nothing". A company can block agents and spend effort detecting them, or it can let an agent log in as the user and accept that the agent can do anything the user can. Poppy lets the company pick something in between.

Sierra announced Poppy with Meta on October 6, 2026. The posts are by Sierra's Bret Taylor and Clay Bavor, and the first design partners included Shopify, Stripe and Walmart. Sierra says more than 100 companies are design partners now, and that Muse, Meta's agent, already looks for Poppy first on every site it visits.

One caveat: I've read the introduction and the first part of the 1.0 spec, and I haven't built anything against it.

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

An agent is the assistant you send to the hotel. Poppy is the hotel's front-desk policy for assistants. You can use Hermes Agent or OpenClaw without Poppy, and Poppy only helps an agent when the company has published a `poppy.json` to read. Muse is the exception: Sierra says it already checks for Poppy first.

| Project | What it is | Who runs it | Maker | License |
| --- | --- | --- | --- | --- |
| Poppy | A protocol, meaning a shared set of rules | The company publishes it, agents read it | Sierra, with Meta | Apache 2.0 (spec and docs) |
| <a href="https://hermes-agent.nousresearch.com/" target="_blank" rel="noopener noreferrer" title="Hermes Agent by Nous Research">Hermes Agent</a> | A personal agent you install | You, on your own machine | Nous Research, released February 2026 | MIT |
| <a href="https://github.com/openclaw/openclaw" target="_blank" rel="noopener noreferrer" title="OpenClaw on GitHub">OpenClaw</a> | A personal agent you install | You, self-hosted | Peter Steinberger and community | MIT |
| <a href="https://about.fb.com/news/2026/09/introducing-muse-personal/" target="_blank" rel="noopener noreferrer" title="Meta announces Muse personal AI agent">Muse</a> | A personal agent you sign up for | Meta, in the cloud | Meta, announced September 8, 2026 | Hosted product |

**Hermes Agent** learns as it goes. It writes reusable skills from its own experience and improves them with use. It can also run scheduled jobs and report back through chat apps such as Telegram, Discord, Slack and WhatsApp, and it works with many AI model providers.

**OpenClaw** runs on your own computer or server, and you talk to it from the chat apps you already use. It used to be called Clawdbot and then Moltbot. Its README is blunt about the trade-off: by default the agent runs tools directly on your machine, so it has full access when it's just you.

**Muse** is the consumer version. It runs in a dedicated cloud machine that Meta calls the Muse Secure VM, and a second agent named Sentinel has to approve anything Muse sends to the internet. Purchases go through Link by Stripe, which creates one-time cards so websites never see your real payment details. Muse asks you first before sensitive actions like sending an email or buying something. It started rolling out in the US on September 8, 2026.

Here is what Hermes Agent and OpenClaw have in common. When they reach a company today, they do it the clumsy way: click through the website like you would, or log in as you. I haven't seen either project announce Poppy support. That's the all-or-nothing problem again, seen from the agent's side, and Poppy is the proposed fix on the company's side.

### Does Muse use Poppy?

Yes. Meta is co-developing the standard with Sierra, and Sierra's 1.0 announcement says Muse automatically looks for Poppy first on every site it visits. So Muse is the first big agent on the user's side of the door, and companies that publish a `poppy.json` are the other side.

## What to watch before you build on it

- **Status is mixed.** The site says version 1.0 is published, and Sierra announced it on November 13, 2026, with the spec frozen the next day. The GitHub README still calls it a draft specification. Draft 1.1 is already in progress.
- **Some pieces are temporary.** Mediated Sign-In is a transitional extension, and its retirement is planned for March 17, 2027.
- **Open questions are real.** The <a href="https://github.com/personal-agent-protocol/personal-agent-protocol" target="_blank" rel="noopener noreferrer" title="Personal Agent Protocol GitHub repository">GitHub repository</a> had 63 open issues and 205 stars as of December 9, 2026.
- **A partner list isn't a rollout.** Sierra names more than 100 design partners and says Shopify has enabled Poppy for every merchant. Most of the rest are still working through implementations.

## Should you care now?

If you run a product with an API, reading the spec costs you an afternoon and tells you which of your endpoints you'd put on which rung of that ladder. If you build agents, watch how the sign-in flow handles the "approve exact terms" step, since that's where most of the user trust gets decided. For everyone else, this is one to bookmark and revisit when the first real company publishes a `poppy.json`.

If this topic interests you, I also wrote about <a href="https://maikotrindade.com/ai-agents/engineering/2026/11/20/verification-phase-coding-agents.html" target="_blank" rel="noopener">why testing matters more when agents write the code</a>. Poppy raises a similar question one level up: who verifies what an agent is allowed to do?

## Frequently asked questions

### Who created the Personal Agent Protocol?

Sierra announced it with Meta on October 6, 2026. Sierra's Bret Taylor and Clay Bavor wrote the announcement posts. The draft came out on October 9, and version 1.0 on November 13.

### Is Poppy an AI agent?

No. Poppy is a protocol, a shared set of rules. Agents like Hermes Agent, OpenClaw and Muse follow rules like these when they deal with a company.

### Does Poppy replace MCP?

No. A company can list its APIs in `poppy.json` as OpenAPI or MCP. Poppy covers the parts around them: discovery, sign-in and approval of exact terms.

### Do I need Poppy to use Hermes Agent or OpenClaw?

No. Both work without it. Poppy only helps when the company you're dealing with has published a `poppy.json`.

### Is Poppy free to use?

The spec and docs are under the Apache 2.0 license. The names "Personal Agent Protocol" and "Poppy", the logo and the site design aren't covered by it.

## Sources

- <a href="https://personalagentprotocol.org/docs/introduction" target="_blank" rel="noopener noreferrer" title="Personal Agent Protocol introduction">Poppy introduction</a>, <a href="https://personalagentprotocol.org/docs/1.0/spec" target="_blank" rel="noopener noreferrer" title="Personal Agent Protocol 1.0 spec">1.0 spec</a> and <a href="https://personalagentprotocol.org/docs/changelog" target="_blank" rel="noopener noreferrer" title="Personal Agent Protocol changelog">changelog</a>
- <a href="https://sierra.ai/blog/poppy" target="_blank" rel="noopener noreferrer" title="Sierra: sharing a draft of the Personal Agent Protocol">Sierra's draft announcement</a> and <a href="https://sierra.ai/blog/releasing-poppy" target="_blank" rel="noopener noreferrer" title="Sierra: releasing Poppy 1.0">1.0 announcement</a>
- <a href="https://about.fb.com/news/2026/09/introducing-muse-personal/" target="_blank" rel="noopener noreferrer" title="Meta Muse announcement">Meta's Muse announcement</a>
- <a href="https://github.com/NousResearch/hermes-agent" target="_blank" rel="noopener noreferrer" title="Hermes Agent repository">Hermes Agent README</a> and <a href="https://github.com/openclaw/openclaw" target="_blank" rel="noopener noreferrer" title="OpenClaw repository">OpenClaw README</a>

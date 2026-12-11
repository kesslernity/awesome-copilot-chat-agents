# Background, costs and setup details

This page holds the detail that used to sit at the top of the README: who the agents are for, what they cost, how Copilot Chat compares with Microsoft 365 Copilot, and what to check when an agent misbehaves. The README now starts with the agents themselves.

[Back to the agent list](../README.md)

## Who This Is For

Most enterprise M365 deployments have a small cohort of users on M365 Copilot (the premium licence) and a much larger group on Copilot Chat, which is included with any commercial M365 licence at no extra licence cost. That larger group does not get email or calendar grounding, SharePoint search, or Teams integration. What they do get is a capable AI assistant with a custom agent builder, web search, and file analysis.

This repo serves the majority. Every agent here is designed for Copilot Chat's constraints:

- **Instruction-only**: no SharePoint knowledge sources required
- **No M365 data grounding**: everything works from pasted input or web search
- **No premium Copilot licence**: deploys on any commercial M365 licence. Note the billing path below: custom agents on Copilot Chat are metered, not free.
- **No coding**: paste the instruction block into the Copilot Studio builder and you are done

If your organisation is evaluating which users need premium Copilot licences, this repo demonstrates how much is possible without them.

### What this costs, stated plainly

Corrected 18 October 2026. An earlier version of this README said "no extra cost", which
was wrong, and this repo is the wrong place to be vague about a bill.

You do **not** need the premium Microsoft 365 Copilot licence to build or run these agents.
You **do** need a pay-as-you-go billing path, because on Copilot Chat custom agents are
metered. Microsoft's own comparison states that without a Copilot licence, Copilot Studio
access is "Pay-as-you-go", and its pricing page for the Copilot Chat tier states that agents
are "priced on a metered basis" and that "An Azure subscription is required to use agents".

So the honest shape is: the flat licence you already pay for is unchanged, and there is a
metered path beside it for unlicensed users. Set a spending policy and a budget before you
roll one of these out to a team, and price it against the per-seat licence rather than
against zero.

Sources, read 18 October 2026:
- https://www.microsoft.com/en-us/microsoft-365-copilot/chat (Copilot Chat tier: metered agents, Azure subscription required)
- https://support.microsoft.com/en-us/microsoft-365-copilot/how-copilot-chat-works-with-and-without-a-microsoft-365-copilot-license (Copilot Studio access: Pay-as-you-go)
- https://learn.microsoft.com/en-us/microsoft-365/copilot/pay-as-you-go/overview (billing policy linked to an Azure subscription)

---

## What This Is

These are **declarative agents** built in Microsoft Copilot Studio, the same builder available at [m365.cloud.microsoft](https://m365.cloud.microsoft). Each agent has:

- A name and description users see when they @mention it
- Conversation starters that guide first use
- An instruction block that defines the agent's role, output format, language rules, quality checks, and edge case handling

**How this differs from the companion premium repo:**

| | This repo (Copilot Chat) | [awesome-copilot-studio-agents](https://github.com/kesslernity/awesome-copilot-studio-agents) (M365 Copilot) |
|--|--------------------------|----------------------------------------------|
| Licence required | Any commercial M365 | M365 Copilot (premium) |
| SharePoint grounding | No | Yes |
| Email & calendar access | No | Yes |
| Teams integration | No | Yes |
| Web search | Yes (Bing, built-in) | Yes |
| File analysis | Yes (pasted) | Yes |
| Custom agents | Yes | Yes |
| Extra cost | Metered agent usage, billed pay-as-you-go via an Azure subscription | Copilot licence, agent usage included |

---

## Copilot Chat vs M365 Copilot: What Works Here

| Feature | Copilot Chat (included licence, metered agents) | M365 Copilot (premium) |
|---------|:----------------------:|:--------------------:|
| Custom declarative agents | ✓ | ✓ |
| Web search (Bing) | ✓ | ✓ |
| File analysis (pasted content) | ✓ | ✓ |
| @mention agents in Teams/Chat | ✓ | ✓ |
| Email and calendar grounding | ✗ | ✓ |
| Teams message search | ✗ | ✓ |
| SharePoint knowledge grounding | ✗ | ✓ |
| Word / Excel / PowerPoint integration | ✗ | ✓ |
| Graph-connected agents | ✗ | ✓ |

---

## How to Deploy Any Agent

1. Go to [m365.cloud.microsoft/chat/agent/new](https://m365.cloud.microsoft/chat/agent/new) (or search for "Copilot" in your M365 app launcher and select "Create an agent")
2. Paste the **Name** and **Description** from the agent file's front matter
3. Paste the **Conversation Starters** (up to 4)
4. Copy the full instruction block from the **Instructions** section and paste it into the Instructions field
5. Save and publish: the agent is immediately available via @mention in Copilot Chat

**For research-web agents (marked 🌐):** Enable web search in the agent's settings when creating it. Web grounding uses Bing and needs no additional licence. It does not make the agent itself free: agent usage on Copilot Chat is metered, see the costs section above.

No SharePoint connections, no Actions, no Graph connectors needed for any agent in this repo.

### If the agent does not behave as expected

Most failures here come from one of five things.

1. **Paste the whole instruction block, and only the block.** Copy everything inside the code block under **Instructions** on the agent's page, not the page text around it. Every block here is under 8,000 characters, the limit the builder enforces, so a character limit error usually means extra text came with it.
2. **Paste the content, not a link.** These agents work from pasted input only. They cannot open your Outlook, Teams messages or meeting transcripts. Export the text and paste it into the chat.
3. **Turn on web search for the 🌐 agents.** Without it, the research-web agents cannot check current sources, so their answers can be out of date.
4. **Start from a conversation starter.** The starters show the input each agent expects. If the input is too thin, the agents ask for more or mark the gap rather than invent. That is by design.
5. **Check the billing path.** If people without a Microsoft 365 Copilot licence cannot use the agent, read the costs section above and ask your Microsoft 365 admin whether pay-as-you-go billing is set up for Copilot Chat agents.

---

## Rules for new agents

Contributions welcome. See [CONTRIBUTING.md](../CONTRIBUTING.md) for the quality bar, file format requirements, and PR guidelines.

The two key constraints for this repo:
- **Copilot Chat tier only**: no SharePoint knowledge sources, no Graph connectors, no premium features
- Instruction blocks must be under 8,000 characters

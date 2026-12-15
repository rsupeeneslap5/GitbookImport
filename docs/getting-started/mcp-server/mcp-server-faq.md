---
description: >-
  This section contains frequently asked questions about connecting to
  SlapFive's MCP Server.
---

# MCP Server FAQ

SlapFive's MCP Server enables you to connect to SlapFive and access your data directly from your preferred AI assistant, including ChatGPT, Claude, and Microsoft Copilot, as well as from compatible custom-built AI agents.

### Can an AI assistant change my data?

Not today. The connector currently runs read-only with the exception that an AI assistant user can submit a new Reference Request.

We have more write features in development — for example, drafting stories and adding members to campaigns — but they're switched off while we finish adding the same "publish to AI" safeguards that govern reads. If we enable them in the future, they will still require the assistant to show you a preview and get an explicit confirmation before anything is saved, and every change will be recorded in your audit log.

If your organization wants a hard guarantee that writes stay off, we can restrict your tenant's connection so only read lookups are available.

### What can the AI assistant see?

An AI assistant user can only the records their SlapFive Role allows them to view, and only records your organization has chosen to publish for AI access. Publishing is off by default — nothing is shared until you enable it. The connector follows the same tenant isolation as the rest of SlapFive: it can only ever see your organization's data, never another client instance.

### How long does SlapFive keep what users ask?

SlapFive keeps records of connector activity — the questions asked and what was looked up — in audit logs used for debugging and security review, for these durations:

* Audit and activity logs: kept for 90 days, then automatically deleted.
* Temporary working data (drafts): cleaned up after 30 days.

Access to the logs is restricted to SlapFive security and engineering staff only.

### Does SlapFive use my data to train LLMs?

No. When your AI assistant asks a question, our connector translates it into a data lookup and returns the matching records directly. No customer content or questions are sent to an outside AI model in that process.

Your AI assistant itself (for example, Microsoft Copilot or Claude) may use its own provider's models to interpret the results — that part is governed by your agreement with that provider, not ours.

Separately, SlapFive's in-app AI Assistant uses Google's Gemini service, under terms where Google does not train on your data, keeps requests only briefly for abuse prevention (24–48 hours), and processes data in theUS. This is unrelated to the connector — traffic from your external Assistant never touches it.

### Who can connect?

Only people your organization authorizes. Access requires either an API key issued by your SlapFive administrator or signing in with your own SlapFive account. Access can be revoked at any time by removing the key or the user's access.

### Is this safe to pilot?

Yes. A pilot can be set up so that only a small group of users can connect, only read access is available, and only the records you publish are visible. If anything looks wrong during the pilot, revoking access is immediate.
